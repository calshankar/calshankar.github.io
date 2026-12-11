---
title: "EKS Node AMIs Migration from AL2 to AL2023: The cgroupV2, node consolidation Upgrade Wall that Blocks Your Kubernetes Upgrades"
description: "A blue/green playbook for migrating EKS nodes from AL2 to AL2023: nodeadm, Pod Identity, Kyverno AMI enforcement, Karpenter drift, GPU and Neuron pools, and the cgroup v2 checks to run before 1.32 extended support ends."
sidebar:
  order: 7
---

**By Shankar Ramanathan**

Your cluster runs fine on 1.32: pods schedule, deployments roll out, nothing looks broken. Then you try to upgrade to 1.33 and EKS refuses, because there is no AL2 AMI for it. AWS stopped publishing EKS-optimized AL2 images on 26 November 2025, and Amazon Linux 2 itself reached end of support on 30 June 2026.

This is not an OS upgrade. It is a migration that touches every layer of your node: the boot process, the metadata service, the cgroup hierarchy, the package manager, and the way your workloads get AWS credentials. Skip any one of those and your pods OOMKill, lose credentials, or refuse to start on the new nodes.

The part that surprised me is that the AMI swap is the easy half. The nodes are gone, but the pods that read credentials off them and the runtimes that misread cgroup v2 memory limits stay behind, and those show up as credential failures and OOMKills instead of an upgrade error. This is the order I would use again, and where each one of those bites.

## The Deadlines That Force Your Hand

Three dates define the urgency of this migration:

| Date | What Happened |
|------|--------------|
| **Kubernetes 1.32** | Last Kubernetes version with EKS-optimized AL2 AMIs |
| **26 Nov 2025** | EKS stopped publishing AL2 and AL2-accelerated AMIs for all versions |
| **30 Jun 2026** | Amazon Linux 2 operating system reached end of support |
| **23 Mar 2027** | EKS 1.32 extended support ends; control planes are auto-upgraded |
| **Kubernetes 1.35 (upstream Dec 2025; EKS 27 Jan 2026)** | `failCgroupV1` defaults to `true`; kubelet refuses to start on cgroup v1 nodes |

Paying for EKS extended support ($0.60 per cluster-hour, versus $0.10 in standard support) does not help. Extended support covers the Kubernetes version, not the underlying AL2 operating system. You are paying more for nodes that receive no kernel patches, no security fixes, and no AMI updates.

## Why AL2 Blocks Kubernetes Upgrades

```mermaid
graph LR
    A[Your Cluster on K8s 1.32] --> B{Try upgrading to 1.33}
    B --> C[No AL2 AMI exists for 1.33]
    C --> D[Node groups cannot be upgraded]
    D --> E[Control plane moves ahead]
    E --> F[Version skew grows]
    F --> G[Extended support costs mount]

    style A fill:#2d3748,stroke:#4a5568,color:#e2e8f0
    style C fill:#742a2a,stroke:#c53030,color:#fed7d7
    style G fill:#742a2a,stroke:#c53030,color:#fed7d7
```

A cluster on 1.32 with AL2 nodes cannot upgrade its node groups to 1.33 because no AL2 image exists for 1.33. The control plane can move ahead, but the version skew grows with every release. Meanwhile your nodes run an OS that no longer receives patches.

The only path forward is replacing AL2 nodes with AL2023 nodes before upgrading past 1.32.

## What Actually Changes Between AL2 and AL2023

The switch is more than an AMI ID swap. AL2023 replaces `bootstrap.sh` with `nodeadm`, requires IMDSv2 by default, runs cgroup v2, and drops tools such as `amazon-linux-extras` and EPEL. Here is a complete comparison:

### AL2 vs AL2023 at a Glance

| Area | Amazon Linux 2 | Amazon Linux 2023 |
|------|---------------|-------------------|
| Support end | **30 Jun 2026 (ended)** | **June 2029** |
| Kernel | 5.10 | 6.1 |
| Node bootstrap | `bootstrap.sh` flags | **nodeadm** `NodeConfig` YAML |
| Cluster discovery | `DescribeCluster` at boot | Explicit for custom setups |
| IMDS | v1 and v2 | **IMDSv2 required** |
| cgroup | v1 | **v2** |
| Package manager | yum, amazon-linux-extras | **dnf**, no extras or EPEL |
| Last EKS version | **1.32** | All current versions |
| 32-bit apps | Supported | **Deprecated** |
| CUDA driver | 12.x | 12.x, 13.x |
| NVIDIA GPU Driver | R570 | R580 |
| AWS Neuron Driver | 2.20+ (runtime unsupported) | 2.20+ (full support) |

Let us walk through each breaking change.

### 1. nodeadm Replaces bootstrap.sh

On AL2, user data called `/etc/eks/bootstrap.sh` with flags such as `--kubelet-extra-args`. On AL2023, node setup is handled by **nodeadm**, configured with a YAML `NodeConfig` object.

nodeadm runs in two systemd phases:

```mermaid
sequenceDiagram
    participant EC2
    participant nodeadm-config as nodeadm-config
    participant cloudinit as cloud-init
    participant nodeadm-run as nodeadm-run
    participant kubelet as kubelet

    EC2->>nodeadm-config: Launches instance
    nodeadm-config->>nodeadm-config: Reads NodeConfig from user data
    nodeadm-config->>nodeadm-config: Writes containerd + kubelet config
    EC2->>cloudinit: Runs shell user data parts
    cloudinit->>cloudinit: Custom scripts, sysctls, packages
    EC2->>nodeadm-run: Starts after user data
    nodeadm-run->>kubelet: Applies final settings, starts kubelet
    kubelet->>EC2: Registers with EKS API server
```

**Critical warning:** AWS explicitly warns against running `nodeadm init` yourself in user data or a custom AMI. Running it twice can misconfigure ENIs. Use drop-in files in `/etc/eks/nodeadm.d/` instead.

### 2. Cluster Details Must Be Explicit

AL2 discovered the API endpoint and certificate authority with a `DescribeCluster` call at boot. AL2023 does not, because that extra API call could be throttled during large scale-ups.

For self-managed nodes or launch templates with a custom AMI ID, you must supply `apiServerEndpoint`, `certificateAuthority`, and the service `cidr`. Managed node groups without a custom AMI and Karpenter fill these in for you.

### 3. IMDSv2 Required, Hop Limit 1 by Default

AL2023 requires IMDSv2. When you do not use a launch template, the metadata hop limit defaults to 1. This means containers cannot reach the node's instance metadata or its IAM credentials.

Pods that silently relied on the node role, such as older controllers or SDKs without IRSA, will fail with credential errors. The right fix is EKS Pod Identity or IRSA, not a wider hop limit.

### 4. cgroup v2 Only

AL2023 uses the unified cgroup v2 hierarchy. AWS states that cgroup v1 on AL2023 is not a recommended or supported configuration. This is the topic we will go deep on later in this post.

### 5. Packages and Tooling

- `yum` becomes `dnf` (a `yum` alias still exists)
- `amazon-linux-extras` is gone
- EPEL is not supported
- 32-bit applications are deprecated
- Kernel moves from 5.10 to 6.1

Any user data or AMI build script that installs packages needs review.

### 6. Accelerated Workloads: NVIDIA GPU, AWS Neuron, and Trainium

This section deserves its own callout because it trips up more teams than anything else in the migration.

#### NVIDIA GPU

Use the AL2023 NVIDIA AMI variants. The EKS-optimized AL2023 accelerated AMIs ship with the NVIDIA R580 driver and CUDA 12.x/13.x. The supported instance types are extensive:

| EKS AMI Variant | EC2 Instance Types |
|-----------------|-------------------|
| AL2023 x86_64 NVIDIA | p6-b300, p6-b200, p5, p5e, p5en, p4d, p4de, p3, p3dn, g7, g7e, gr6, g6, g6e, g6f, gr6f, g5, g4dn |
| AL2023 ARM NVIDIA | p6e-gb200, p6e-gb300, g5g |

Confirm that your NVIDIA device plugin or GPU Operator version supports the AL2023 AMI before rotating GPU pools. Treat these as a separate migration wave since replacement capacity is usually scarce.

#### AWS Neuron (Inferentia and Trainium)

Starting from Neuron release 2.20, the Neuron Runtime (`aws-neuronx-runtime-lib`) no longer supports Amazon Linux 2. The Neuron Driver (`aws-neuronx-dkms`) is the only Neuron package that still supports AL2, so the driver can be installed on an AL2 AMI and Neuron workloads can run in a container image based on a supported distribution such as AL2023 or Ubuntu. Native Neuron workloads on AL2 are not possible. Because the driver is the sole lifeline, treat every Neuron SDK release as a potential break for AL2 nodes and check its release notes before you let a pipeline bump it.

The EKS-optimized AL2023 Neuron AMIs support:

| EKS AMI Variant | EC2 Instance Types |
|-----------------|-------------------|
| AL2023 x86_64 Neuron | inf1, inf2, trn1, trn2 |

The AL2023 Neuron AMIs include the Neuron driver, Neuron tools, and EFA minimal. They do not include the Neuron DRA driver, Neuron Kubernetes device plugin, or the Neuron Kubernetes scheduler extension. Those must be installed separately.

```mermaid
flowchart TB
    subgraph AL2["Amazon Linux 2 (Legacy)"]
        AL2_ND["Neuron Driver<br/>(aws-neuronx-dkms)"]
        AL2_NR["Neuron Runtime<br/>(UNSUPPORTED since 2.20)"]
        AL2_K510["Kernel 5.10"]
    end

    subgraph AL2023["Amazon Linux 2023 (Target)"]
        AL3_ND["Neuron Driver<br/>(aws-neuronx-dkms)"]
        AL3_NR["Neuron Runtime<br/>(aws-neuronx-runtime-lib)"]
        AL3_NK["Neuron K8s Device Plugin<br/>(install separately)"]
        AL3_K61["Kernel 6.1"]
    end

    AL2 -.->|"MUST MIGRATE"| AL2023

    style AL2 fill:#742a2a,stroke:#c53030,color:#fed7d7
    style AL2023 fill:#22543d,stroke:#38a169,color:#c6f6d5
```

#### AWS Trainium

Trainium workloads (trn1, trn2) use the same Neuron AMI variants as Inferentia. The migration path is identical: move to AL2023 Neuron AMIs, install the Neuron device plugin and scheduler extension separately, and ensure your Neuron SDK version is 2.20 or later.

When using Amazon Elastic Fabric Adapter (EFA) with the AL2023 Neuron AMIs for Trainium training workloads, you must install the EFA device plugin separately.

## Step-by-Step Migration: The Blue/Green Approach

The safest AL2 to AL2023 migration pattern is blue/green: create AL2023 node groups next to the AL2 ones, move workloads, then delete the old groups.

```mermaid
flowchart LR
    subgraph Wave1["Wave 1: Dev/Test"]
        D1[Create AL2023 nodes] --> D2[Validate user data]
        D2 --> D3[Run smoke tests]
    end

    subgraph Wave2["Wave 2: Stateless Production"]
        S1[Create AL2023 node group] --> S2[Cordon AL2 nodes]
        S2 --> S3[Drain gradually]
        S3 --> S4[Monitor error rates]
    end

    subgraph Wave3["Wave 3: Stateful/Batch"]
        B1[Verify PDBs exist] --> B2[Create AL2023 node group]
        B2 --> B3[Drain with timeouts]
        B3 --> B4[Validate data integrity]
    end

    subgraph Wave4["Wave 4: GPU/Neuron Pools"]
        G1[Confirm replacement capacity] --> G2[Create accelerated AL2023 group]
        G2 --> G3[Validate GPU workloads]
        G3 --> G4[Retire AL2 GPU nodes]
    end

    Wave1 --> Wave2 --> Wave3 --> Wave4

    style Wave1 fill:#2b6cb0,stroke:#3182ce,color:#bee3f8
    style Wave2 fill:#2b6cb0,stroke:#3182ce,color:#bee3f8
    style Wave3 fill:#d69e2e,stroke:#ecc94b,color:#fefcbf
    style Wave4 fill:#c53030,stroke:#fc8181,color:#fff5f5
```

### Step 1: Find Workloads That Depend on Node Credentials

Skip this step and the migration fails in the least obvious way possible. A pod that had been reading the node IAM role through IMDS loses its credentials the moment AL2023 enforces a hop limit of 1, and what you see is an AWS SDK error with nothing in it that says "node". The prerequisite is an inventory: every node group, every node class, every cluster. Any node reporting `Amazon Linux 2` with a `5.10` kernel is on the replacement list.

#### A Kyverno Audit Policy for Pods With No Per-Pod Identity

A one-off query tells you where you are today. A policy tells you where you are every hour, and produces a report you can hand to a team lead with names in it. This one flags any pod in a non-system namespace whose service account has no IRSA annotation *and* whose spec shows no injected Pod Identity credentials:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: audit-pod-identity-coverage
  annotations:
    policies.kyverno.io/title: Audit Pods Without IRSA or Pod Identity
    policies.kyverno.io/category: AWS, EKS Best Practices
    policies.kyverno.io/severity: medium
    policies.kyverno.io/subject: Pod, ServiceAccount
    policies.kyverno.io/description: >-
      Audits pods that may be relying on the node IAM role. IRSA coverage is read
      from the service account annotation. Pod Identity coverage is inferred from
      the credential environment variables the EKS controller injects into the pod
      spec, because the association itself lives in the EKS control plane and is
      not visible inside the cluster. Pods with neither will lose AWS credentials
      when nodes move to AL2023 with IMDSv2 hop limit 1.
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: check-pod-identity-coverage
      match:
        any:
          - resources:
              kinds:
                - Pod
              namespaces:
                - "!kube-system"
                - "!kyverno"
      context:
        - name: sa-data
          apiCall:
            urlPath: "/api/v1/namespaces/{{request.object.metadata.namespace}}/serviceaccounts/{{request.object.spec.serviceAccountName || 'default'}}"
            jmesPath: "metadata.annotations.\"eks.amazonaws.com/role-arn\" || ''"
      variables:
        # A Pod Identity association is a control-plane object that the cluster
        # never sees, so match on what its webhook leaves behind in the pod spec.
        # The `[]` literals are required: a container with no `env` key returns
        # null from the projection, and contains() rejects null.
        - name: pod-identity-env
          expression: >-
            contains([request.object.spec.containers[].env[].name || `[]`,
            request.object.spec.initContainers[].env[].name || `[]`][],
            'AWS_CONTAINER_CREDENTIALS_FULL_URI') && 'injected' || 'absent'
      validate:
        message: >-
          Pod "{{request.object.metadata.name}}" in namespace
          "{{request.object.metadata.namespace}}" uses service account
          "{{request.object.spec.serviceAccountName || 'default'}}", which has
          no IRSA annotation, and Pod Identity credentials were not injected.
          This pod is reading the node IAM role and will break when its node
          moves to AL2023 with IMDSv2 hop limit 1. Configure IRSA or an EKS
          Pod Identity association, then restart the workload.
        deny:
          conditions:
            all:
              - key: "{{sa-data}}"
                operator: Equals
                value: ""
              - key: "{{ pod-identity-env }}"
                operator: Equals
                value: "absent"
```

Because the action is `Audit` and `background: true`, nothing is blocked and existing pods are evaluated too, so the violations land in PolicyReports. Read the result as a candidate list, not a verdict: a container that sets `AWS_CONTAINER_CREDENTIALS_FULL_URI` by hand looks covered and is not. If you push the policy centrally through GitOps, that report is your live inventory across the fleet:

```bash
kubectl get policyreports -A -o json | jq -r '
  .items[].results[]
  | select(.policy == "audit-pod-identity-coverage" and .result == "fail")
  | "\(.resources[0].namespace)/\(.resources[0].name)  \(.message)"' | sort -u
```

The `apiCall` in that policy runs as Kyverno's own ServiceAccount. Confirm it can read service accounts, or the rule lands in `error` instead of `pass`

For a one-off pass, the comparison you want is set arithmetic: service accounts in use, minus service accounts covered by either mechanism.

Two supplementary checks are worth running beside it, because they catch cases the service account lookup cannot:

```bash
# hostNetwork: true pods reach the node's IMDS even at hop limit 1, because they
# are not behind a pod network namespace to begin with.
kubectl get pods -A -o json \
| jq -r '.items[] | select(.spec.hostNetwork == true) | "\(.metadata.namespace)/\(.metadata.name)"'

# In-band check. The IRSA webhook injects AWS_ROLE_ARN; Pod Identity injects
# AWS_CONTAINER_CREDENTIALS_FULL_URI. A pod with neither is reading credentials
# off the node. Both are injected at pod creation only, so a workload whose
# service account gained its annotation afterwards is a false positive here
# until it is restarted: compare against `kubectl get events` age before panicking.
kubectl get pods -A -o json \
| jq -r '
  def envnames: [.spec.containers[]?.env[]?.name] + [.spec.initContainers[]?.env[]?.name];
  .items[]
  | select((envnames | any(. == "AWS_ROLE_ARN")) | not)
  | select((envnames | any(. == "AWS_CONTAINER_CREDENTIALS_FULL_URI")) | not)
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

### Step 2: Translate AL2 User Data into an AL2023 NodeConfig

A typical AL2 launch template ran `bootstrap.sh` script with kubelet arguments. AL2023 uses the nodeadm node initialization process that uses a YAML configuration schema. The intent becomes a MIME multi-part user data document with a `NodeConfig` part:

```text
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="BOUNDARY"

--BOUNDARY
Content-Type: application/node.eks.aws

---
apiVersion: node.eks.aws/v1alpha1
kind: NodeConfig
spec:
  cluster:          # This block required for self-managed nodes and custom AMIs
    name: prod-eu-1
    apiServerEndpoint: https://ABCDEF1234567890.gr7.eu-west-1.eks.amazonaws.com
    certificateAuthority: LS0tLS1CRUdJTi...
    cidr: 172.20.0.0/16
  kubelet:
    config:
      systemReserved:
        cpu: "250m"
        memory: "512Mi"
        ephemeral-storage: "1Gi"
      kubeReserved:
        cpu: "500m"
        memory: "1Gi"
        ephemeral-storage: "1Gi"
      evictionHard:
        memory.available: "250Mi"
        nodefs.available: "10%"
      maxPods: 58        # Omit this unless you are deliberately overriding the derived default
      registerWithTaints:
        - key: dedicated
          value: batch
          effect: NoSchedule
    flags:
      - "--node-labels=key=value"

--BOUNDARY--
Content-Type: text/x-shellscript;     # If you need extra config, you can use a shell part that writes a nodeadm drop-in

#!/bin/bash
  dnf install -y amazon-cloudwatch-agent
  sysctl -w vm.max_map_count=262144

--BOUNDARY--
```
>[!NOTE]
>The `cluster` block is only required for self-managed nodes and custom AMIs. For managed node groups using the EKS AMI, include just the `kubelet` section.

For most managed node groups you can leave nearly all of that out. nodeadm's defaults are reasonable, and every value you hardcode is a value you maintain forever. Before you override anything, know what the defaults actually are, because two of them surprise people:

- **maxPods is derived, not configured.** nodeadm computes it strictly from ENI limits: `maxPods = (Maximum ENIs x (IPv4 addresses per ENI - 1)) + 2`. The `+2` is not padding. vpc-cni and kube-proxy run with `hostNetwork: true`, so they consume no pod IP, and the formula is counting only the IPs left for real pods on that instance type. See [increase the IP address density for your pods](https://docs.aws.amazon.com/eks/latest/userguide/cni-increase-ip-addresses-procedure.html).
- **Prefix delegation does not feed that formula.** It is opt-in through `ENABLE_PREFIX_DELEGATION`, and nodeadm's ENI math ignores it entirely. A cluster that depends on /28 prefixes for density is not getting the pod capacity it thinks it is, so set `maxPods` yourself rather than assuming the CNI and the kubelet agree.
- **Karpenter computes maxPods before the node exists**, from its own instance-type data, and writes that concrete number into the generated NodeConfig. Any value present in that config wins over nodeadm's own math. So on a Karpenter node you get Karpenter's view of your CNI, not your CNI's view, and with prefix delegation `spec.kubelet.maxPods` on the EC2NodeClass is still your number to own. The 110 you may have read about is kubelet's fallback when nodeadm cannot resolve the instance type, not a Karpenter default.
- **Newer Karpenter lets you express the formula instead of freezing it.** Behind the Alpha `NodeClassCEL` feature gate, off by default (`settings.awsFeatureGates.nodeClassCEL: true`), `maxPods`, `kubeReserved`, and `systemReserved` accept CEL expressions over the instance type, so one NodeClass scales a fleet from `large` to `16xlarge`. See [dynamic kubelet configuration via expressions](https://karpenter.sh/docs/concepts/nodeclasses/#dynamic-kubelet-configuration-via-expressions).
- **Daemon reservations are computed, not guessed:** `11 MiB x maxPods + 255 MiB` of memory, and CPU tiered at 6% of the first core, 1% of the second, 0.5% of the third and fourth, and 0.25% of everything above that. A 4 vCPU node that resolves to 58 pods therefore reserves 80m and 893Mi. The number tracks pod density rather than node size, which is exactly why capacity dashboards need re-baselining after the migration.
- **EKS on AL2023 sets no default `systemReserved`** for OS daemons, but it does set hard eviction thresholds: `memory.available: "100Mi"`, `nodefs.available: "10%"`, and `nodefs.inodesFree: "5%"`. The kubelet evicts a pod before the node hits an out-of-memory condition, which is a far better failure than letting the kernel choose the victim for you.

### Step 3: Create the AL2023 Managed Node Group

Create the new group beside the old one with identical labels, taints, and node selectors, so pending workloads schedule onto it with no manifest change. Drive it from the same Terraform, Pulumi, Crossplane pipeline, or packaged Helm chart you already use for node groups.

### Step 4: Drain and Terminate AL2 Nodes

Cordon all AL2 nodes first so nothing new lands there, then drain them gradually:

```bash
AL2_NG="${AL2_NG:?set AL2_NG to the AL2 node group name}"
kubectl cordon -l eks.amazonaws.com/nodegroup="$AL2_NG"

for node in $(kubectl get nodes -l eks.amazonaws.com/nodegroup="$AL2_NG" -o name); do
  kubectl drain "$node" --timeout=10m --ignore-daemonsets --delete-emptydir-data --force
  sleep 180
done
```

Watch your dashboards through the drain: error rates, pod restarts, and `OOMKilled` events. In a migration like this those signals almost always mean one of two things, cgroup v2 or IMDS, and both are cheaper to catch while the AL2 nodes are still cordoned but alive. When the new group is healthy, has no pending pods, and has absorbed traffic for a full business cycle, delete the old group through your GitOps pipeline.

If node groups are managed via Gitops, do not delete them from a terminal. A manual `aws eks delete-nodegroup` leaves the desired state pointing at a node group that no longer exists, and the next sync either fails or recreates it:

```bash
aws eks delete-nodegroup --region <your-region> --cluster-name "$CLUSTER" --nodegroup-name general-al2
aws eks wait nodegroup-deleted --region <your-region> --cluster-name "$CLUSTER" --nodegroup-name general-al2
```

## Karpenter Node Pool Migration

For Karpenter v1, point the `EC2NodeClass` at the AL2023 alias:

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  annotations:
    argocd.argoproj.io/tracking-id: <argo-resource-name-tracking>
    # Karpenter maintains these two annotations itself, and the hash is what
    # drives drift detection. Keep them out of Git: a stale value copied out of
    # `kubectl get -o yaml` is a claim about a spec you may not have anymore.
    karpenter.k8s.aws/ec2nodeclass-hash: "17184516201912004050"
    karpenter.k8s.aws/ec2nodeclass-hash-version: v2
  labels:
    ami-version: al2023@v20261001
    app.kubernetes.io/instance: karpenter-nodepool
  finalizers:
  - karpenter.k8s.aws/termination
  name: default
spec:
  amiFamily: AL2023
  amiSelectorTerms:
    - alias: al2023@v20261001      # pinned: no drift when AWS publishes a newer AMI
  blockDeviceMappings:
  - deviceName: /dev/xvda
    ebs:
      encrypted: true
      volumeSize: 120Gi
      volumeType: gp3
  metadataOptions:
    httpEndpoint: enabled
    httpProtocolIPv6: disabled
    httpPutResponseHopLimit: 1
    httpTokens: required
  role: eks-node-us-west-2
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: us-west-2
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: us-west-2
  userData: |
    MIME-Version: 1.0
    Content-Type: multipart/mixed; boundary="BOUNDARY"

    --BOUNDARY
    Content-Type: text/x-shellscript; charset="us-ascii"

    #!/bin/sh
    set -e
    --BOUNDARY--
```

>[!NOTE]
>Rebuild this from the NodeClass in Git, not from a `kubectl get -o yaml` dump. The shell part above is a placeholder: nodeadm reads `NodeConfig` from its own MIME part, so a `text/x-shellscript` section that only runs `set -e` buys you nothing except a slower boot. Put real config in a nodeadm drop-in instead.

### How Karpenter Drift Handles the Migration

Karpenter's drift detection automatically discovers that existing AL2 nodes no longer match the updated `EC2NodeClass` spec. Here is what happens:

```mermaid
sequenceDiagram
    participant Admin
    participant EC2NodeClass
    participant Karpenter
    participant OldNode as AL2 Node
    participant NewNode as AL2023 Node

    Admin->>EC2NodeClass: Update amiSelectorTerms to the AL2023 alias
    Karpenter->>EC2NodeClass: Recompute ec2nodeclass-hash
    Karpenter->>OldNode: Set Drifted condition (reason: NodeClassDrift)
    Karpenter->>Karpenter: Check NodePool disruption budget
    Karpenter->>Karpenter: Simulate scheduling for replacement
    Karpenter->>NewNode: Pre-spin replacement node
    NewNode->>NewNode: Boot AL2023, join cluster
    Karpenter->>OldNode: Taint karpenter.sh/disrupted:NoSchedule, then drain
    OldNode->>OldNode: Evict pods via Eviction API
    Karpenter->>OldNode: Terminate instance
    Karpenter->>Karpenter: Continue with next drifted node
```

Two drift reasons cover the AMI cases, and which one you get depends on what changed. `areStaticFieldsDrifted` runs first and compares the `karpenter.k8s.aws/ec2nodeclass-hash` annotation on the NodeClaim against the current NodeClass hash, so any edit to the spec, including your `amiSelectorTerms` change above, reports `NodeClassDrift`. `isAMIDrifted` runs after it and compares the instance's launched `Status.ImageID` against `EC2NodeClass.Status.AMIs`, the list Karpenter re-resolves from your terms, which reports `AMIDrift`. The practical difference is that `AMIDrift` fires when you changed nothing, because an alias is a dynamic selector term that now points at a different image. Both land on the same `Drifted` condition, so your budgets and wave plan hold either way. One caveat on the hash: it is only compared when `ec2nodeclass-hash-version` matches on both objects, so a Karpenter upgrade that bumps the algorithm version rehashes NodeClaims instead of drifting your fleet.

The critical point, and the one with a sting in it: Karpenter normally respects PodDisruptionBudgets through the Eviction API. A pod behind a blocking PDB (`maxUnavailable: 0`) keeps its node out of the disruption list, and Karpenter moves to another node and retries later.

That guarantee has one switch, and it is `terminationGracePeriod` on the NodePool's node template. Once it is set, drift selects the node even when pods have blocking PDBs or the `karpenter.sh/do-not-disrupt` annotation, because an expired grace period is the one case where Karpenter deletes the remaining pods and forcefully terminates the instance. AWS made that choice deliberately, so a misconfigured PDB cannot hold an AMI CVE fix hostage, but it does mean your safety net is conditional. Check it before you tell a team their database is safe:

```bash
kubectl get nodepool general -o jsonpath='{.spec.template.spec.terminationGracePeriod}'
```

The other exception is Node Auto Repair. An unhealthy node is force-terminated past both budgets and `do-not-disrupt`, so keeping a node warm for rollback does not protect it from the repair path.

### NodePool Disruption Budgets

Control the speed of the migration with disruption budgets. The default is `nodes: 10%`:

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  disruption:
    budgets:
      - nodes: "20%"           # allow up to 20% of nodes to drift at once
        reasons:
          - Drifted
      - nodes: "1"             # but never more than 1 node during the peak window
        schedule: "0 9 * * 1-5"  # cron runs in UTC. Karpenter has no timezone support
        duration: 10h
        reasons:
          - Drifted
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: "karpenter.k8s.aws/instance-category"
          operator: In
          values: ["c", "m", "r"]
        - key: "kubernetes.io/arch"
          operator: In
          values: ["amd64"]
```

For production, pin the alias instead of using `@latest`, and understand what pinning does and does not buy you:

| `amiSelectorTerms` | AWS publishes a newer AMI | Cluster minor version goes up |
|---|---|---|
| `al2023@latest` | Fleet drifts and rolls itself, no gate | Drifts |
| `al2023@v20261001` | No drift. You move when you edit the value | Drifts anyway |
| explicit AMI ID or tags | No drift from aliases at all | No drift, and no AL2023 update either |

`al2023@latest` is the default in most example setups, and it means every AMI AWS ships reaches production ungated. A pinned alias gives you a change control point, which is the whole reason the ConfigMap in the next section exists.

The catch is that a pinned alias is not permanent protection. An alias is a dynamic selector term, and Karpenter resolves it against your control plane's Kubernetes minor version into `EC2NodeClass.Status.AMIs`. Since AMI drift compares each node's launched image ID against that resolved list, moving from 1.32 to 1.33 resolves `al2023@v20261001` to the image built for 1.33 and the old nodes report `AMIDrift` with no edit from you. That is unavoidable, and it is also fine: you could not run 1.33 on AL2 anyway. What it means in practice is that the disruption budgets above must be in Git before the control plane upgrade, not written during it.

## Kyverno AMI Enforcement for Karpenter

In a multi-team environment, you need to ensure all Karpenter `EC2NodeClass` resources converge on AL2023, with an escape hatch for teams that need a specific AMI version. Here is a Kyverno ClusterPolicy that does exactly that:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: al2023-ami-enforcement
  annotations:
    policies.kyverno.io/title: AMI Enforcement for Karpenter EC2NodeClass
    policies.kyverno.io/category: AWS, Karpenter
    policies.kyverno.io/severity: high
    policies.kyverno.io/subject: EC2NodeClass, ConfigMap
    policies.kyverno.io/description: >-
      This policy manages AMI selection for Karpenter EC2NodeClass resources.
      Automatically flips the amiFamily to AL2023 and configures amiSelectorTerms
      using custom label or a centralized ConfigMap.
      When the ConfigMap is updated, it propagates changes to all EC2NodeClass resources.
spec:
  rules:
    # Rule 1: Escape hatch - teams can pin a specific AL2023 release
    # by adding the Al2023Version label to their EC2NodeClass
    - name: al2023-alias-from-label
      match:
        any:
          - resources:
              kinds:
                - EC2NodeClass
      preconditions:
        all:
          - key: "{{ request.object.metadata.labels.Al2023Version || '' }}"
            operator: NotEquals
            value: ""
      skipBackgroundRequests: true
      mutate:
        mutateExistingOnPolicyUpdate: true
        targets:
          - apiVersion: karpenter.k8s.aws/v1
            kind: EC2NodeClass
            name: "{{ request.object.metadata.name }}"
        patchesJson6902: |-
          - op: replace
            path: /spec/amiFamily
            value: AL2023
          - op: replace
            path: /spec/amiSelectorTerms
            value:
              - alias: "al2023@{{ request.object.metadata.labels.Al2023Version }}"

    # Rule 2: Default path - use the centralized ConfigMap
    - name: al2023-alias-from-configmap
      match:
        any:
          - resources:
              kinds:
                - EC2NodeClass
      preconditions:
        all:
          - key: "{{ request.object.metadata.labels.Al2023Version || '' }}"
            operator: Equals
            value: ""
      skipBackgroundRequests: true
      context:
        - name: al2023release
          configMap:
            name: karpenter-ami-config
            namespace: karpenter-platform-ns
      mutate:
        mutateExistingOnPolicyUpdate: true
        targets:
          - apiVersion: karpenter.k8s.aws/v1
            kind: EC2NodeClass
            name: "{{ request.object.metadata.name }}"
        patchesJson6902: |-
          - op: replace
            path: /spec/amiFamily
            value: AL2023
          - op: replace
            path: /spec/amiSelectorTerms
            value:
              - alias: "al2023@{{ al2023release.data.al2023 }}"

    # Rule 3: When the ConfigMap changes, propagate to all EC2NodeClass
    # resources that don't have a custom release label
    - name: push-configmap-changes
      skipBackgroundRequests: true
      match:
        any:
          - resources:
              kinds:
                - ConfigMap
              names:
                - karpenter-ami-config
              namespaces:
                - karpenter-platform-ns
      mutate:
        mutateExistingOnPolicyUpdate: true
        targets:
          - apiVersion: karpenter.k8s.aws/v1
            kind: EC2NodeClass
            selector:
              matchExpressions:
                - key: Al2023Version
                  operator: DoesNotExist
        patchesJson6902: |-
          - op: replace
            path: /spec/amiFamily
            value: AL2023
          - op: replace
            path: /spec/amiSelectorTerms
            value:
              - alias: "al2023@{{ request.object.data.al2023 }}"
```

### How This Policy Works

```mermaid
flowchart TD
    EC2NodeClass["EC2NodeClass<br/>created or updated"]
    HasLabel{"Has label<br/>Al2023Version?"}

    CustomPath["Rule 1: al2023-alias-from-label<br/>Pin to al2023@{label-value}"]
    ConfigMapPath["Rule 2: al2023-alias-from-configmap<br/>Use centralized ConfigMap value"]

    ConfigMapUpdate["ConfigMap karpenter-ami-config<br/>updated in karpenter-platform-ns"]
    PropagateRule["Rule 3: push-configmap-changes<br/>Update all EC2NodeClass without custom label"]

    EC2NodeClass --> HasLabel
    HasLabel -->|Yes| CustomPath
    HasLabel -->|No| ConfigMapPath
    ConfigMapUpdate --> PropagateRule

    style EC2NodeClass fill:#2b6cb0,stroke:#3182ce,color:#bee3f8
    style ConfigMapUpdate fill:#d69e2e,stroke:#ecc94b,color:#fefcbf
    style CustomPath fill:#22543d,stroke:#38a169,color:#c6f6d5
    style ConfigMapPath fill:#22543d,stroke:#38a169,color:#c6f6d5
```

The centralized ConfigMap in the `karpenter-platform-ns` namespace acts as the single source of truth for the AL2023 AMI version:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: karpenter-ami-config
  namespace: karpenter-platform-ns
data:
  al2023: "v20261001"    # pin to a specific release
```

When you update this ConfigMap, the Kyverno policy automatically propagates the new AMI version to all `EC2NodeClass` resources that do not have the `Al2023Version` escape-hatch label. Teams that need to stay on a specific AMI version for testing can add the label:

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: gpu-pool
  labels:
    Al2023Version: "v20260901"   # stay on older AMI for GPU validation
spec:
  # ... Kyverno overrides amiFamily and amiSelectorTerms
```

## cgroup v2: The Other Half of the Migration

The AMI swap is only half the story. AL2023 runs cgroup v2, and Kubernetes 1.35 (upstream since December 2025, on EKS from 27 January 2026) refuses to start the kubelet on cgroup v1 nodes. If you migrate nodes before understanding cgroup v2, your workloads will break in ways that look unrelated.

### Why cgroup v2 Migration Is Important

Control groups (cgroups) are the Linux kernel feature the kubelet and container runtime use to enforce CPU, memory, and I/O limits on every pod. Linux has shipped two incompatible versions.

```mermaid
flowchart LR
    subgraph v1["cgroup v1 (AL2)"]
        direction TB
        v1cpu["cpu/ controller"]
        v1mem["memory/ controller"]
        v1io["blkio/ controller"]
        v1pids["pids/ controller"]
        v1cpu --- v1mem
        v1mem --- v1io
        v1io --- v1pids
    end

    subgraph v2["cgroup v2 (AL2023)"]
        direction TB
        v2unified["Unified hierarchy<br/>/sys/fs/cgroup/"]
        v2cpu["cpu.max<br/>cpu.weight"]
        v2mem["memory.max<br/>memory.high"]
        v2io["io.max"]
        v2psi["*.pressure<br/>(PSI)"]
        v2unified --> v2cpu
        v2unified --> v2mem
        v2unified --> v2io
        v2unified --> v2psi
    end

    v1 -.->|"INCOMPATIBLE"| v2

    style v1 fill:#742a2a,stroke:#c53030,color:#fed7d7
    style v2 fill:#22543d,stroke:#38a169,color:#c6f6d5
```

**cgroup v1** uses many separate hierarchies. **cgroup v2** uses a single unified hierarchy with one consistent interface. They are not compatible. Your applications read different files, see different values, and behave differently depending on which version the node runs.

### Cgroup Deprecation Timeline

| Kubernetes Version | Date | cgroup Change |
|-------------------|------|---------------|
| v1.31 | Aug 2024 | cgroup v1 in maintenance mode |
| v1.35 | Dec 2025 | `failCgroupV1` defaults to `true`. Kubelet will not start on v1 nodes |
| v1.38+ | 2027 | v1 code removal targeted release (KEP-5573) |

The kubelet failure surfaces at the worst possible moment: mid-upgrade, after the control plane is already on the new version. That is why the migration must happen before you upgrade past 1.34.

### The cgroup v2 Resource-Management Chain

Understanding this chain explains most migration failures. Every pod goes through five steps from spec to enforcement:

```mermaid
flowchart TD
    PodSpec["Pod Spec<br/>resources.requests/limits"] --> Kubelet
    Kubelet["1. kubelet<br/>Computes QoS class and limits"] --> CRI
    CRI["2. CRI Runtime (containerd)<br/>gRPC call"] --> OCI
    OCI["3. OCI Runtime (runc)<br/>Creates container"] --> Systemd
    Systemd["4. systemd<br/>Creates slice/scope<br/>kubepods-burstable-pod{uid}.slice"] --> Kernel
    Kernel["5. Kernel<br/>Enforces limits via<br/>/sys/fs/cgroup/ unified files"]

    style PodSpec fill:#2b6cb0,stroke:#3182ce,color:#bee3f8
    style Kubelet fill:#553c9a,stroke:#805ad5,color:#e9d8fd
    style CRI fill:#553c9a,stroke:#805ad5,color:#e9d8fd
    style OCI fill:#553c9a,stroke:#805ad5,color:#e9d8fd
    style Systemd fill:#553c9a,stroke:#805ad5,color:#e9d8fd
    style Kernel fill:#22543d,stroke:#38a169,color:#c6f6d5
```

### What cgroup v2 Gives You that v1 Cannot

- **Memory QoS:** uses `memory.high` to throttle before a hard OOMKill
- **Pressure Stall Information (PSI):** the kubelet can expose CPU, memory, and I/O pressure per pod (`KubeletPSI` feature)
- **Node swap support:** Kubernetes swap requires cgroup v2
- **Safer rootless and user-namespace isolation**
- **Whole-container OOM kills**, so a crashed worker process does not leave a half-alive container

### cgroup v2 Checks Required Before Migration

Run these checks before your first AL2023 node joins the cluster.

#### 1. Inspect Node's cgroup Version

Use `kubectl debug` to inspect each node from an ephemeral container. Two things will get you here: without `--attach` the command returns before the probe has run, so you capture an empty string, and a single unreachable node will abort the whole sweep under `set -euo pipefail` unless you tolerate the failure:

```bash
#!/usr/bin/env bash
set -euo pipefail

for node in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  # amazonlinux:2023 because GNU stat prints the filesystem type; busybox's stat
  # is not guaranteed to name cgroup2
  fs=$(kubectl debug "node/${node}" --attach=true -q \
        --image=public.ecr.aws/amazonlinux/amazonlinux:2023 \
        --profile=general -- stat -fc %T /host/sys/fs/cgroup 2>/dev/null | tail -n1) \
    || fs="probe failed"
  echo "${node}  ${fs}"
done | sort -k2

# Clean up the debugger pods (grep exits 1 when none are left, which set -e would
# treat as a failure)
kubectl get pods -o name | { grep node-debugger || true; } | xargs -r kubectl delete
```

`cgroup2fs` unified cgroup V2 hierarcgy. `tmpfs` means v1 (needs migration). If the probe fails on a node, that is usually a DaemonSet scheduling the debugger off the node, not a cgroup problem, so run it again before you chase it.

#### 2. Check Application Runtime Versions

Your workloads must understand cgroup v2. Otherwise they misread their own memory and CPU limits:

| Runtime | Minimum Version for cgroup v2 |
|---------|------------------------------|
| OpenJDK 8 | **8u372+** |
| OpenJDK 11 | **11.0.16+** |
| OpenJDK 15+ | All versions |
| Go | **1.25+** for native `GOMAXPROCS` from the CPU limit; earlier releases need `uber-go/automaxprocs` |
| Node.js | **20.3.0+** per KEP-5573. `os.availableParallelism()` exists from 18.14 and 19.4, but the cgroup-aware defaults land in 20.3 |
| containerd | **1.4+** for cgroup v2 itself |
| runc | **v1.0.0-rc91+** |

The containerd number is a cgroup v2 floor, not a support statement: Kubernetes 1.35 is the last release documented to support containerd 1.x, so target 2.x for anything you build now, even though v2 works on 1.4 and later.

The most common failure is Java. JDK 8 builds older than 8u372 do not detect cgroup v2 memory limits and size the heap from host RAM, causing OOMKills.

#### 3. Verify Monitoring Agents

cAdvisor, node-exporter, Datadog, Dynatrace, and security agents (Falco, EDR sensors) must be on releases that read the unified hierarchy. If your monitoring still reads `/sys/fs/cgroup/memory/...` paths, those files no longer exist on cgroup v2.

#### 4. Test with a Container Script

Run this inside your container images to confirm they see their limits:

```python
#!/usr/bin/env python3
from pathlib import Path

root = Path("/sys/fs/cgroup")

if (root / "cgroup.controllers").exists():
    # memory.max is missing when the memory controller is not enabled for this
    # cgroup, which is normal on a node running with cgroup_enable=memory off
    mem = (root / "memory.max").read_text().strip() if (root / "memory.max").exists() else "n/a"
    cpu = (root / "cpu.max").read_text().strip() if (root / "cpu.max").exists() else "n/a"
    print(f"cgroup v2 | memory.max={mem} | cpu.max={cpu}")
else:
    v1 = root / "memory" / "memory.limit_in_bytes"
    print(f"cgroup v1 | memory.limit_in_bytes={v1.read_text().strip()}" if v1.exists()
          else "cgroup v1 | memory controller not mounted")
```

### Configuring the Runtime and Kubelet for cgroup v2

The kubelet and runtime must agree on the cgroup driver. On cgroup v2 hosts that use systemd, that driver is `systemd`.

For containerd 2.x (config version 3):

```toml
# /etc/containerd/config.toml
version = 3

[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc]
  runtime_type = 'io.containerd.runc.v2'

  [plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
    SystemdCgroup = true
```

For the kubelet:

```yaml
# /var/lib/kubelet/config.yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
failCgroupV1: true          # default from v1.35; keep it explicit
```

On AL2023 EKS-optimized AMIs, both of these are already configured correctly. You only need to worry about this if you are building custom AMIs or running self-managed nodes.

## Putting It All Together: The Complete Migration Flow

```mermaid
flowchart TB
    subgraph Pre["Pre-Migration Audit"]
        P1["Inventory AL2 nodes<br/>and AMI types"]
        P2["Find pods using<br/>node IAM credentials"]
        P3["Audit cgroup v1 nodes"]
        P4["Check JDK/Go/agent<br/>versions for cgroup v2"]
        P5["Validate NVIDIA/Neuron<br/>AMI requirements"]
        P1 --> P2 --> P3 --> P4 --> P5
    end

    subgraph CredFix["Fix Credentials First"]
        C1["Create IRSA or<br/>Pod Identity roles"]
        C2["Update service accounts<br/>with annotations"]
        C3["Verify pods use<br/>dedicated IAM roles"]
        C4["Deploy Kyverno audit<br/>policy for coverage"]
        C1 --> C2 --> C3 --> C4
    end

    subgraph NodePrep["Prepare New Nodes"]
        N1["Translate bootstrap.sh<br/>to NodeConfig"]
        N2["Create AL2023 launch<br/>templates (Terraform)"]
        N3["Configure Karpenter<br/>EC2NodeClass for AL2023"]
        N4["Deploy Kyverno AMI<br/>enforcement policy"]
        N1 --> N2 --> N3 --> N4
    end

    subgraph Roll["Roll Nodes Safely"]
        R1["Create AL2023 node groups<br/>beside AL2"]
        R2["Set NodePool disruption<br/>budgets"]
        R3["Cordon + drain AL2 nodes<br/>(respects PDBs)"]
        R4["Monitor OOMKilled,<br/>error rates, restarts"]
        R5["Delete AL2 node groups<br/>and launch templates"]
        R1 --> R2 --> R3 --> R4 --> R5
    end

    subgraph Upgrade["Unblock Upgrades"]
        U1["Upgrade control plane<br/>past 1.32"]
        U2["Leave extended<br/>support pricing"]
        U3["Re-baseline dashboards<br/>for cgroup v2 metrics"]
        U1 --> U2 --> U3
    end

    Pre --> CredFix --> NodePrep --> Roll --> Upgrade

    style Pre fill:#2b6cb0,stroke:#3182ce,color:#bee3f8
    style CredFix fill:#d69e2e,stroke:#ecc94b,color:#fefcbf
    style NodePrep fill:#553c9a,stroke:#805ad5,color:#e9d8fd
    style Roll fill:#c53030,stroke:#fc8181,color:#fff5f5
    style Upgrade fill:#22543d,stroke:#38a169,color:#c6f6d5
```

## Options That Look Cheaper, and Why They Are Not

Every one of these will be proposed in your planning meeting, usually by someone under deadline pressure. They are all real options, and each one trades a slow migration for a fast outage.

| Option | What it seems to save | Why I would not do it |
|---|---|---|
| Upgrade the launch template in place and let the ASG roll | A second node group | There is no rollback target. A kubelet that cannot start on cgroup v1 leaves the instance NotReady with no AL2 image behind it, and you are debugging on a node that has no pods and no capacity you can move traffic back to. |
| Move to Bottlerocket instead | One migration, two problems solved | A defensible choice, and Bottlerocket is cgroup v2 with a smaller surface. It is not this migration: no shell by default, so your host debugging runs through a control container, and any user data that installs packages or edits files needs reimagination through `user-data.toml`. Do it deliberately, not as a side effect of an AMI problem. |
| Raise the IMDS hop limit to 2 | Touching every workload | The hop limit is the only thing standing between a pod-level SSRF and your node IAM role. Raising it makes the credential audit disappear instead of getting fixed, and the permission you widen is the one that is hardest to narrow again later. |
| `failCgroupV1: false` | The kubelet refusal | It works, which is the danger. Your runtimes still misread memory limits on v1, so the OOMKills arrive later and with no obvious cause. As an emergency valve on a node you have already scheduled off, fine. As a plan, no. |
| Kyverno in `Enforce` on day one | AMI drift | Denying `EC2NodeClass` changes blocks a team from launching capacity during an incident. Run the policy in `Audit`, get the report clean, then flip the action. The AMI enforcement policy in this post is written to be flipped, not to be started in deny. |
| Let Karpenter consolidation do the rollout | Writing disruption budgets | Consolidation is a different disruption method gated by the same budgets, and it will happily pick the AL2 node you left running as your rollback target. Budgets and explicit waves exist so that nobody's capacity decision is made by the cheapest-node heuristic. |

## What This Plan Does Not Cover

- **Detection is not enforcement.** The credential audit finds pods that lack per-pod identity, and hop limit 1 stops most of them from using the node role. It does not stop a `hostNetwork: true` pod that has a correct IRSA annotation, because that pod is not in a separate network namespace. The only real control there is what the node IAM role can do, which is a permission review, not a policy. See the [EKS best practices guide on identity](https://docs.aws.amazon.com/eks/latest/best-practices/identity-and-access-management.html).
- **Pod Identity associations are invisible to the cluster.** The audit policy infers coverage from injected environment variables, so a workload that sets `AWS_CONTAINER_CREDENTIALS_FULL_URI` by hand passes the check while being precisely the thing you were looking for.
- **Nothing here converts a node.** An AL2 node cannot be made AL2023 in place. Anything pinned to specific instance identity, local disks that are not ephemeral, static pods, or kubelet config you cannot regenerate needs its own plan before you drain.
- **Accelerated pools have manual steps.** AL2023 Neuron AMIs ship the driver, tools, and EFA, but not the Neuron DRA driver, device plugin, scheduler extension, or EFA device plugin. If those live in your AMI today, a drift event will not reinstall them, and the wave needs an install step in it.
- **Prefix delegation changes pod density and therefore the reservation math.** The formulas above assume you know which nodes use it.
- **Extended support does not cover the operating system.** The $0.60 per cluster-hour buys you a Kubernetes version, not AL2 patches, and it runs out on 23 March 2027.

## Troubleshooting Common Migration Errors

### Pods Lose AWS Credentials, or the Node Never Joins

Two failures that look similar from the outside and have nothing in common.

If pods lost credentials, the workload was reading the node role. Attach Pod Identity or IRSA, then restart the pods, because both mechanisms inject at pod creation only and an existing pod will keep failing. Raising the hop limit to 2 is a short, reviewed exception with an owner and a date, not a fix.

If the node itself never joined, the user data is wrong. A `NodeConfig` has to sit in its own MIME part with `Content-Type: application/node.eks.aws`, and for custom AMIs the `cluster` block needs the endpoint, certificate authority, and service CIDR, because nodeadm does not call `DescribeCluster` the way AL2's bootstrap did. The two systemd units split the diagnosis cleanly:

```bash
journalctl -u nodeadm-config -u nodeadm-run --no-pager
```

`nodeadm-config` failing means the user data was rejected. `nodeadm-run` failing means the kubelet started but cannot reach or authenticate to the API server. Do not run `nodeadm init` by hand to debug it, since a manual init can leave the instance half-configured in ways the boot units will not repair.

### Java or Node.js Pods Get OOMKilled on the New Nodes

The runtime does not read cgroup v2 limits, so it sizes itself from host memory and then gets killed for it. Upgrade the runtime in the image rather than raising the limit. For Java, JDK 8u372+, 11.0.16+, or 15+; on an older image, `-XX:MaxRAMPercentage=75` is the workaround. For Node.js, 20.3.0+ reads the container limit, and older builds need `--max-old-space-size` set explicitly.

### GPU Pods Scheduling Failures

Use an AL2023 NVIDIA AMI type and confirm the NVIDIA device plugin or GPU Operator version supports it.

### Kubelet Exits with a cgroup v1 Error After the Upgrade

The node is still on v1 and `failCgroupV1` is `true`. Migrate the node. As a short-term emergency only, you can set `failCgroupV1: false` and restart the kubelet, and treat that as technical debt with a deadline.

If you provision nodes with kubeadm, the same condition shows up earlier and louder: the SystemVerification preflight phase becomes a hard error on a v1 host with kubelet 1.35 or later, so `kubeadm join` fails before the kubelet ever starts.

### "kubelet cgroup driver: systemd is different from containerd cgroup driver: cgroupfs"

The runtime and kubelet disagree about who owns the hierarchy. Set `SystemdCgroup = true` in containerd, restart containerd and the kubelet, and then understand that the flag applies only to containers created afterwards. Containers already running stay in their old cgroupfs paths, so the node is not fixed until its pods have rolled.

## Rollback Plan

Blue/green makes rolling back simple:

1. Keep the AL2 node group at its original size until the AL2023 group has run a full business cycle.
2. If problems appear, uncordon the AL2 nodes and cordon the AL2023 nodes.
3. Drain the AL2023 nodes so pods reschedule back onto AL2.
4. Fix the root cause, then repeat the move.

Karpenter has no rollback command, only a spec. Reverting means putting the previous `amiSelectorTerms` back, which Karpenter reads as drift and resolves in the same order as the way out: pre-spin the replacement, drain, terminate. Budgets and PDBs still apply, so the path back is exactly as slow as the path forward. If that is unacceptable for some workload, set `karpenter.sh/do-not-disrupt: "true"` on its pods before the wave starts and remove it afterwards, and remember it does not hold against Node Auto Repair.

Both paths have an expiry date. Rollback to AL2 only exists while the cluster is on 1.32: there is no AL2 AMI for 1.33, so once the control plane has moved there is nothing for the alias to resolve to, and the old OS receives no patches either way.

## FAQ

### Does Kubernetes 1.35 Remove cgroup v1 Support?

Not fully. Kubernetes 1.35 changes the kubelet `failCgroupV1` default to `true`, so the kubelet refuses to start on cgroup v1 nodes unless you explicitly set it to `false`. Per KEP-5573, actual code removal can happen no earlier than v1.38.

### Will migrating to cgroup v2 break my applications?

Check your runtimes against the table earlier in this post, before the wave rather than during it. OpenJDK 8u372+, 11.0.16+, and 15+ are cgroup v2-aware; older builds size the heap from host memory and then get OOMKilled. Go before 1.25 and Node.js before 20.3.0 have the same class of problem, and so does any agent reading `/sys/fs/cgroup/memory/...` directly.

None of that is exotic, which means the real risk is organisational: the service whose owner never saw the migration notice. Send each team the version table filtered to their own namespaces, with a date attached, and treat a non-response as an in-scope workload.

### Should I choose AL2023 or Bottlerocket for EKS nodes?

Choose AL2023 if you need familiar Linux tooling, custom packages, or host-level debugging. Choose Bottlerocket if you want a minimal, immutable, container-only OS with a smaller attack surface. Both use cgroup v2 and are fully supported for current EKS versions.

### How does Karpenter handle the AL2 to AL2023 migration?

When you update the `EC2NodeClass` to use AL2023, Karpenter's drift detection marks existing AL2 nodes as drifted, with `NodeClassDrift` as the reason since you changed the spec. It then pre-spins a replacement, taints the old node `karpenter.sh/disrupted:NoSchedule`, drains it through the Eviction API, and terminates it, all inside the disruption budgets you configured. The exception worth knowing: if the NodePool sets `terminationGracePeriod`, drift proceeds even against blocking PDBs and `karpenter.sh/do-not-disrupt`.

## Key Takeaways

1. **Migrate node groups before upgrading past 1.32.** There is no AL2 AMI for 1.33 or later.
2. **Fix credentials first.** Move every AWS-calling workload to Pod Identity or IRSA before touching nodes.
3. **Audit runtimes for cgroup v2.** JDK 8u372+ / 11.0.16+, Go 1.25+, Node.js 20.3.0+, current monitoring agents.
4. **Use blue/green node groups**, not in-place AMI swaps.
5. **Keep the IMDS hop limit at 1** and treat exceptions as security debt.
6. **Use Kyverno to enforce AL2023** across all Karpenter EC2NodeClass resources, with an escape hatch via custom labels.
7. **Pin AMI versions in production** and update them deliberately through the centralized ConfigMap.
8. **Let Karpenter handle the drain**, but read `terminationGracePeriod` on the NodePool first. With it set, drift overrides both blocking PDBs and `karpenter.sh/do-not-disrupt`.
9. **Delete the AL2 groups and launch templates** from code once the migration is done.
10. **Re-baseline dashboards** after migration. CPU weight values differ from v1 shares, and cgroup v2 exposes PSI metrics that v1 never had.

An AL2 to AL2023 migration is mostly a translation exercise: user data to NodeConfig, node credentials to Pod Identity, and old runtimes to cgroup v2-aware ones. Do those three things first, and the node swap itself becomes a routine blue/green rollout. The alternative is staying on an unsupported OS, paying extended support pricing, and watching the Kubernetes version skew grow until the upgrade path closes entirely.

## References & Technical Documentation

- [Upgrade from Amazon Linux 2 to Amazon Linux 2023](https://docs.aws.amazon.com/eks/latest/userguide/al2023.html) — official AL2 to AL2023 migration guidance for managed node groups and Karpenter
- [Comparing AL2 and Amazon Linux 2023](https://docs.aws.amazon.com/linux/al2023/ug/compare-with-al2.html) — package, tooling, and glibc differences that break custom AMIs
- [Manage Neuron devices on Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/device-management-neuron.html) — Neuron DRA driver vs device plugin, and which AMIs each supports
- [Kubernetes concepts: cgroups](https://kubernetes.io/docs/concepts/architecture/cgroups/) — the v2 support statement and `cgroupDriver: systemd`
- [Control Group v2 (kernel admin guide)](https://docs.kernel.org/admin-guide/cgroup-v2.html) — authoritative interface file list: `memory.max`, `cpu.weight`, `cpu.max`, PSI files
- [systemd: Control Group v2 delegation](https://systemd.io/CGROUP_DELEGATION/) — how the `kubepods-*.slice` hierarchy is meant to be managed
- [JEP 344: Container/Memory-Size-aware JVM command line flags](https://openjdk.org/jeps/344) — the 8u372 / 11.0.16 cgroup v2 awareness baseline
- [uber-go/automaxprocs](https://github.com/uber-go/automaxprocs) — Go `GOMAXPROCS` fix for v1 and v2 CPU limits
- [Mutating policies](https://kyverno.io/docs/writing-policies/mutate/) — the `patchesJson6902` and strategic-merge forms used by the AMI enforcement policy
- [Policy management with Kyverno on Amazon EKS](https://aws.amazon.com/blogs/containers/easy-as-one-two-three-policy-management-with-kyverno-on-amazon-eks/)
- [Node classes](https://karpenter.sh/docs/concepts/nodeclasses/) — `amiFamily`, `amiSelectorTerms`, and alias resolution
