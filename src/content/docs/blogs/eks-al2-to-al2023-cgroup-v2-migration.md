---
title: "EKS Node AMI Migration from AL2 to AL2023: The cgroup v2 Upgrade Wall That Blocks Your Kubernetes Upgrades"
description: "A playbook for migrating EKS nodes from AL2 to AL2023, handling cgroup v2, GPU's, Kyverno enforcement, Karpenter drift before your 1.32 extended support clock runs out."
sidebar:
  order: 7
---

**By Shankar Ramanathan**

Your cluster runs fine, Pods schedule, Deployments roll out in EKS release 1.32 but the moment you try to upgrade to 1.33, you realize that cluster upgrade got stuck on Kubernetes 1.32 for a while, you hit a wall: there are no AL2 AMIs for 1.33. Your nodes are on Amazon Linux 2, and AWS stopped publishing EKS-optimized AL2 images on 26 November 2025. Amazon Linux 2 itself reached end of support on 30 June 2026.

This is not an OS upgrade. It is a migration that touches every layer of your node: the boot process, the metadata service, the cgroup hierarchy, the package manager, and the way your workloads get AWS credentials. Skip any one of those and your pods OOMKill, lose credentials, or refuse to start on the new nodes.

Here is the full playbook for migrating EKS nodes from AL2 to AL2023, including the cgroup v2 migration that Kubernetes 1.35 now enforces by default. We will cover why this blocks upgrades, what actually changes under the hood, how to handle GPU and Neuron workloads, how to use Kyverno to enforce AMI selection across Karpenter node pools, and why the cgroup v2 resource-management chain matters more than you think.

## The Deadlines That Force Your Hand

Three dates define the urgency of this migration:

| Date | What Happened |
|------|--------------|
| **Kubernetes 1.32** | Last Kubernetes version with EKS-optimized AL2 AMIs |
| **26 Nov 2025** | EKS stopped publishing AL2 and AL2-accelerated AMIs for all versions |
| **30 Jun 2026** | Amazon Linux 2 operating system reached end of support |
| **23 Mar 2027** | EKS 1.32 extended support ends; control planes are auto-upgraded |
| **Kubernetes 1.35 (Dec 2025)** | `failCgroupV1` defaults to `true`; kubelet refuses to start on cgroup v1 nodes |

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

Starting from Neuron release 2.20, the Neuron Runtime (`aws-neuronx-runtime-lib`) no longer supports Amazon Linux 2. The Neuron Driver (`aws-neuronx-dkms`) was the last package supporting AL2, and that support ended with Neuron release 2.33.0. This means you cannot run Neuron-powered applications natively on an AL2-based AMI at all.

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

An underestimate step that can be easily missed. Pods without a Pod Identity association or an IRSA annotation may be using the node IAM role through IMDS. When AL2023 locks the hop limit to 1, those pods lose access. The assumption here is that you know the Inventory of all nodes including the node groups and AL2 Nodes running in your fleet of clusters. Ideally, any node showing `Amazon Linux 2` and a `5.10` kernel needs replacing.

#### Kyverno Policy to Audit Pod Credential Usage (recommended)

You can use a Kyverno audit policy to continuously identify pods that lack proper identity annotations. This policy flags any pod in non-system namespaces that does not have an IRSA-annotated service account:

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
      Audits pods that may be relying on the node IAM role by checking
      whether their service account has an IRSA annotation or Pod Identity
      association. Pods without either mechanism will lose AWS credentials
      when nodes move to AL2023 with IMDSv2 hop limit 1.
spec:
  validationFailureAction: Audit
  background: true
  rules:
    - name: check-irsa-annotation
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
      validate:
        message: >-
          Pod "{{request.object.metadata.name}}" in namespace
          "{{request.object.metadata.namespace}}" uses service account
          "{{request.object.spec.serviceAccountName || 'default'}}" which
          has no IRSA annotation. This pod may depend on the node IAM role
          and will break when migrating to AL2023 with IMDSv2 hop limit 1.
          Configure IRSA or EKS Pod Identity before migration.
        deny:
          conditions:
            all:
              - key: "{{sa-data}}"
                operator: Equals
                value: ""
```

This gives you a running inventory of at-risk workloads in your Kyverno PolicyReport resources across cluster fleet assuming policy are pushed centrally via gitops, so you can fix them before the migration begins.

You can also get the info if you wish directly run kubectl command on the cluster:

```bash
# hostNetwork: true pods reach IMDS regardless of hop limit
kubectl get pods -A -o json \
| jq -r '.items[] | select(.spec.hostNetwork == true) | "\(.metadata.namespace)/\(.metadata.name)"'

# In-band check on the pod. The IRSA webhook injects AWS_ROLE_ARN; Pod Identity injects AWS_CONTAINER_CREDENTIALS_FULL_URI. A pod with neither pair is reading credentials off the node. Cross check if you are getting flase positives
kubectl get pods -A -o json \
| jq -r '
  def envnames: [.spec.containers[]?.env[]?.name] + [.spec.initContainers[]?.env[]?.name];
  .items[]
  | select((envnames | any(. == "AWS_ROLE_ARN")) | not)
  | select((envnames | any(. == "AWS_CONTAINER_CREDENTIALS_FULL_URI")) | not)
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

### Step 2: Map User Data in AL2 to NodeConfig in Al2023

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
      maxPods: 58        # Not needed unless you want override the default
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

For most use cases, the NodeConfig might not be required, unless you want to Customize Reservations for each of the configurable option as mentioned in the above explicit NodeCOnfig.

- The nodeadm calculate maxPods for each node strictly by the ENI limits i.e. maxPods = (Maximum ENIs × (IPv4 addresses per ENI - 1)) + 2. VPC CNI Prefix Delegation should be enabled by default anyways. See [aws doc](https://docs.aws.amazon.com/eks/latest/userguide/cni-increase-ip-addresses-procedure.html)
- If you provision AL2023 nodes with Karpenter without specifying spec.kubelet.maxPods in your EC2NodeClass, Karpenter bypasses nodeadm's ENI math and sets maxPods to 110 by default.
- In newer Karpenter versions ( NodeClassCEL feature gate enabled), you can define per-instance-type formulas directly in EC2NodeClass so a single class scales reservations dynamically across large to 16xlarge nodes, pretty slick!. Check [karpenter docs](https://karpenter.sh/docs/concepts/nodeclasses/#dynamic-kubelet-configuration-via-expressions)
- nodeadm automatically computes resource reservations for Kubernetes daemons (kubelet and containerd) using the formula `11 * maxPods + 255 MiB` for memory and a tiered percentage of the Vcpu's on the instance.
- AL2023 in EKS does not apply default values for systemReserved (OS daemons) and  sets default hard eviction thresholds such as memory.available: "100Mi", nodefs.available: "10%", and nodefs.inodesFree: "5%" to trigger pod eviction before the node suffers an out-of-memory (OOM) crash.

### Step 3: Create the AL2023 Managed Node Group

For managed-node groups, create the new group beside the old one with the same labels and taints so workloads can scheduled. You may use your existing terraform, plumi or crossplane pipeline or packaged helm chart to achieve this.

### Step 4: Drain and Terminate  AL2 Nodes

Cordon all AL2 nodes first so nothing new lands there, then drain them gradually:

```bash
AL2_NG=<AL2-nodeGroup-name>
kubectl cordon -l eks.amazonaws.com/nodegroup="$AL2_NG"

for node in $(kubectl get nodes -l eks.amazonaws.com/nodegroup="$AL2_NG" -o name); do
  kubectl drain "$node" --timeout=10m --ignore-daemonsets --delete-emptydir-data --force
  sleep 180
done
```

Watch for any workload compatibility issue by observing you monitoring and alerting tooling for error rates, pod restarts, and `OOMKilled` events during the drain. The issue may be related to cgroup v2 or IMDS issues. When the new node group is healthy with no pending pods and starts handling traffic successfully, you can delete the old Nodegroup via your Gitops pipeline.

```bash
## Manually delete via aws cli. Not recommended if you already h'v Gitops pipeline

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
    - alias: al2023@v20261001      # pin a version in production, e.g. al2023@v20261001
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
  role: role: eks-node-us-west-2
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

### How Karpenter Drift Handles the Migration

Karpenter's drift detection automatically discovers that existing AL2 nodes no longer match the updated `EC2NodeClass` spec. Here is what happens:

```mermaid
sequenceDiagram
    participant Admin
    participant EC2NodeClass
    participant Karpenter
    participant OldNode as AL2 Node
    participant NewNode as AL2023 Node

    Admin->>EC2NodeClass: Update amiSelectorTerms to al2023
    Karpenter->>OldNode: Detect drift (AMI mismatch)
    Karpenter->>OldNode: Add "marking drifted" annotation
    Karpenter->>Karpenter: Check NodePool disruption budget
    Karpenter->>Karpenter: Simulate scheduling for replacement
    Karpenter->>NewNode: Pre-spin replacement node
    NewNode->>NewNode: Boot AL2023, join cluster
    Karpenter->>OldNode: Cordon + drain (respects PDBs)
    OldNode->>OldNode: Evict pods via Eviction API
    Karpenter->>OldNode: Terminate instance
    Karpenter->>Karpenter: Continue with next drifted node
```

The critical point: Karpenter respects PodDisruptionBudgets. If a pod has a blocking PDB (`maxUnavailable: 0`), Karpenter will not evict it and will skip that node until the PDB allows disruption. This is your safety net for production workloads.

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
      - nodes: "1"             # but no more than 1 node during peak hours
        schedule: "0 9 * * 1-5"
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

For production, pin the AMI version instead of using `@latest`. Using `alias: al2023@v20261001` means nodes drift automatically every time AWS publishes an AMI, which is convenient but means every AMI release reaches production without a gate. Use `alias: al2023@v20261001` or an explicit AMI ID for controlled rollouts.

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
  mutateExistingOnPolicyUpdate: true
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

    CustomPath["Rule 1: al2023-alias-from-custom-label<br/>Pin to al2023@{label-value}"]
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

The AMI swap is only half the story. AL2023 runs cgroup v2, and Kubernetes 1.35 now refuses to start the kubelet on cgroup v1 nodes. If you migrate nodes before understanding cgroup v2, your workloads will break in ways that look unrelated.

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

**cgroup v1** uses many separate hierarchies, one per controller. **cgroup v2** uses a single unified hierarchy with one consistent interface. They are not compatible. Your applications read different files, see different values, and behave differently depending on which version the node runs.

### The Kubernetes Deprecation Timeline

| Kubernetes Version | Date | cgroup Change |
|-------------------|------|---------------|
| v1.25 | Aug 2022 | cgroup v2 support graduates to GA |
| v1.31 | Aug 2024 | cgroup v1 support moves into maintenance mode |
| v1.35 | Dec 2025 | `failCgroupV1` defaults to `true`. Kubelet will not start on v1 nodes |
| v1.38+ | 2027 (earliest) | Earliest release where v1 code removal can begin (KEP-5573) |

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

If step 4 uses `cgroupfs` while systemd also manages the tree, you get two managers fighting over one hierarchy. That is the root cause of many "pods randomly restart" incidents.

### v1 vs v2 Interface Files

| Purpose | cgroup v1 Path | cgroup v2 File |
|---------|---------------|----------------|
| Memory hard limit | `memory/memory.limit_in_bytes` | `memory.max` |
| Memory soft throttle | (none) | `memory.high` |
| CPU proportional share | `cpu/cpu.shares` | `cpu.weight` |
| CPU quota | `cpu/cpu.cfs_quota_us` | `cpu.max` |
| Pressure metrics | not available | `cpu.pressure`, `memory.pressure`, `io.pressure` |
| Group OOM kill | not available | `memory.oom.group` |

### What cgroup v2 Unlocks

- **Memory QoS:** uses `memory.high` to throttle before a hard OOMKill
- **Pressure Stall Information (PSI):** the kubelet can expose CPU, memory, and I/O pressure per pod (`KubeletPSI` feature)
- **Node swap support:** Kubernetes swap requires cgroup v2
- **Safer rootless and user-namespace isolation**
- **Whole-container OOM kills**, so a crashed worker process does not leave a half-alive container

### cgroup v2 Checks Required Before Migration

Run these checks before your first AL2023 node joins the cluster.

#### 1. Inspect Node's cgroup Version

Use `kubectl debug` to inspect each node from an ephemeral pod:

```bash
#!/usr/bin/env bash
set -euo pipefail

for node in $(kubectl get nodes -o jsonpath='{.items[*].metadata.name}'); do
  fs=$(kubectl debug "node/${node}" -q --image=busybox:1.36 \
        --profile=general -- stat -fc %T /host/sys/fs/cgroup 2>/dev/null | tail -n1)
  echo "${node}  ${fs}"
done

# Clean up the debugger pods
kubectl get pods -o name | grep node-debugger | xargs -r kubectl delete
```

`cgroup2fs` means v2 (good). `tmpfs` means v1 (needs migration).

#### 2. Check Application Runtime Versions

Your workloads must understand cgroup v2. Otherwise they misread their own memory and CPU limits:

| Runtime | Minimum Version for cgroup v2 |
|---------|------------------------------|
| OpenJDK 8 | **8u372+** |
| OpenJDK 11 | **11.0.16+** |
| OpenJDK 15+ | All versions |
| Go | **Go 1.25+** (native `GOMAXPROCS` from CPU limit) |
| Node.js | v16+ (uses `os.availableParallelism()`) |
| containerd | **2.x** (1.35 is the last release supporting 1.x) |
| runc | **v1.0.0-rc91+** |

The most common failure is Java. JDK 8 builds older than 8u372 do not detect cgroup v2 memory limits and size the heap from host RAM, causing OOMKills.

#### 3. Verify Monitoring Agents

cAdvisor, node-exporter, Datadog, Dynatrace, and security agents (Falco, EDR sensors) must be on releases that read the unified hierarchy. If your monitoring still reads `/sys/fs/cgroup/memory/...` paths, those files no longer exist on cgroup v2.

#### 4. Test with a Container Script

Run this inside your container images to confirm they see their limits:

```python
#!/usr/bin/env python3
"""cgcheck.py - report cgroup version and effective limits from inside a container."""
from pathlib import Path

root = Path("/sys/fs/cgroup")

if (root / "cgroup.controllers").exists():
    mem = (root / "memory.max").read_text().strip()
    cpu = (root / "cpu.max").read_text().strip()
    print(f"cgroup v2 | memory.max={mem} | cpu.max={cpu}")
else:
    mem = (root / "memory" / "memory.limit_in_bytes").read_text().strip()
    print(f"cgroup v1 | memory.limit_in_bytes={mem}")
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

## Troubleshooting Common Migration Errors

### Pods does not get IAM credentials or worse Nodes fails to Join the Cluster

The workload depended on node credentials. Add Pod Identity or IRSA. Only raise the hop limit to 2 as a short, reviewed exception.

Check the user data format. A `NodeConfig` must be in a MIME part with `Content-Type: application/node.eks.aws`. For custom AMIs, confirm the endpoint, certificate authority, and service CIDR are present. Read `journalctl -u nodeadm-config -u nodeadm-run` on the instance.

### Application on Java or Node.js getss OOMKilled

The runtime does not read cgroup v2 limits. Upgrade the runtime in the image. For Java, set `-XX:MaxRAMPercentage=75` and use JDK 8u372+, 11.0.16+, or 15+.

### GPU Pods Scheduling Failures

Use an AL2023 NVIDIA AMI type and confirm the NVIDIA device plugin or GPU Operator version supports it.

### Kubelet Exits with cgroup v1 Error After Upgrade

The node is still on v1 and `failCgroupV1` is `true`. Migrate the node. As a short-term emergency only, you can set `failCgroupV1: false` and restart the kubelet. Treat this as technical debt with a deadline.

### "kubelet cgroup driver: systemd is different from containerd cgroup driver: cgroupfs"

The runtime and kubelet disagree. Set `SystemdCgroup = true` in containerd and restart both services.

## Rollback Plan

Blue/green makes rolling back simple:

1. Keep the AL2 node group at its original size until the AL2023 group has run a full business cycle.
2. If problems appear, uncordon the AL2 nodes and cordon the AL2023 nodes.
3. Drain the AL2023 nodes so pods reschedule back onto AL2.
4. Fix the root cause, then repeat the move.

Remember that rollback to AL2 is temporary. It receives no patches.

## FAQ

### Kubernetes 1.35 remove cgroup v1 support?

Not fully. Kubernetes 1.35 changes the kubelet `failCgroupV1` default to `true`, so the kubelet refuses to start on cgroup v1 nodes unless you explicitly set it to `false`. Per KEP-5573, actual code removal can happen no earlier than v1.38.

### Will migrating to cgroup v2 break my applications?

Crosscheck all your App runtime comparability with CgroupV2. OpenJDK 8u372+, 11.0.16+, and 15+ are cgroup v2-aware. Older versions misread memory limits, which leads to oversized heaps and OOMKills. Advance communication with clear documented for teams is the Key in ensuring successful migration for teams.

### Should I choose AL2023 or Bottlerocket for EKS nodes?

Choose AL2023 if you need familiar Linux tooling, custom packages, or host-level debugging. Choose Bottlerocket if you want a minimal, immutable, container-only OS with a smaller attack surface. Both use cgroup v2 and are fully supported for current EKS versions.

### How does Karpenter handle the AL2 to AL2023 migration?

When you update the `EC2NodeClass` to use AL2023, Karpenter's drift detection marks existing AL2 nodes as drifted. It then automatically cordons, drains, and terminates those nodes while respecting PodDisruptionBudgets and NodePool disruption budgets. Replacement AL2023 nodes are pre-spun before old nodes are terminated.

## Key Takeaways

1. **Migrate node groups before upgrading past 1.32.** There is no AL2 AMI for 1.33 or later.
2. **Fix credentials first.** Move every AWS-calling workload to Pod Identity or IRSA before touching nodes.
3. **Audit runtimes for cgroup v2.** JDK 8u372+, Go 1.25+, current monitoring agents.
4. **Use blue/green node groups**, not in-place AMI swaps.
5. **Keep the IMDS hop limit at 1** and treat exceptions as security debt.
6. **Use Kyverno to enforce AL2023** across all Karpenter EC2NodeClass resources, with an escape hatch via custom labels.
7. **Pin AMI versions in production** and update them deliberately through the centralized ConfigMap.
8. **Let Karpenter handle the drain.** Its drift detection respects PDBs and disruption budgets automatically.
9. **Delete the AL2 groups and launch templates** from code once the migration is done.
10. **Re-baseline dashboards** after migration. CPU weight values differ from v1 shares, and cgroup v2 exposes PSI metrics that v1 never had.

An AL2 to AL2023 migration is mostly a translation exercise: user data to NodeConfig, node credentials to Pod Identity, and old runtimes to cgroup v2-aware ones. Do those three things first, and the node swap itself becomes a routine blue/green rollout. The alternative is staying on an unsupported OS, paying extended support pricing, and watching the Kubernetes version skew grow until the upgrade path closes entirely.

### Amazon EKS, Amazon Linux, and node bootstrapping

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
