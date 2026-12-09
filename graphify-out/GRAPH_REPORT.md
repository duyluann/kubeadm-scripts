# Graph Report - kubeadm-scripts  (2026-12-09)

## Corpus Check
- 20 files · ~4,864 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 5 file(s) not represented in the graph (top: (none) 5)

## Summary
- 284 nodes · 321 edges · 23 communities (17 shown, 6 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `9d457ed3`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- labels
- variables.tf
- Deployment nginx-deployment
- Kubeadm Cluster Setup Scripts
- containers
- ports
- spec
- 2025-11-11 - Migration to containerd
- containers
- Local kubeadm Cluster With Vagrant
- roleRef
- with
- rules
- README.md
- verify-setup.sh
- kubeadm-full-set/scripts/common.sh
- kubeadm-full-set/scripts/control-plane.sh
- node.sh
- scripts/common.sh
- scripts/control-plane.sh
- hooks
- steps
- CLAUDE.md

## God Nodes (most connected - your core abstractions)
1. `labels` - 14 edges
2. `containers` - 11 edges
3. `aws_security_group.instance-sg` - 10 edges
4. `hooks` - 10 edges
5. `name` - 9 edges
6. `Kubeadm Cluster Setup Scripts` - 9 edges
7. `Local kubeadm Cluster With Vagrant` - 8 edges
8. `with` - 7 edges
9. `aws_instance.example` - 7 edges
10. `spec` - 7 edges

## Surprising Connections (you probably didn't know these)
- `aws_instance.example` --references--> `var.ami_id`  [EXTRACTED]
  terraform/aws/modules/ec2/main.tf → terraform/aws/modules/ec2/variables.tf
- `aws_instance.example` --references--> `var.instance_count`  [EXTRACTED]
  terraform/aws/modules/ec2/main.tf → terraform/aws/modules/ec2/variables.tf
- `aws_instance.example` --references--> `var.instance_type`  [EXTRACTED]
  terraform/aws/modules/ec2/main.tf → terraform/aws/modules/ec2/variables.tf
- `aws_instance.example` --references--> `var.key_name`  [EXTRACTED]
  terraform/aws/modules/ec2/main.tf → terraform/aws/modules/ec2/variables.tf
- `aws_instance.example` --references--> `var.subnet_ids`  [EXTRACTED]
  terraform/aws/modules/ec2/main.tf → terraform/aws/modules/ec2/variables.tf

## Import Cycles
- None detected.

## Communities (23 total, 6 thin omitted)

### Community 0 - "labels"
Cohesion: 0.08
Nodes (34): apiVersion, kind, metadata, apiVersion, kind, metadata, apiVersion, kind (+26 more)

### Community 1 - "variables.tf"
Cohesion: 0.13
Nodes (22): Terraform module: terraform/aws/instances, module.ec2_instance, provider.aws, aws_instance.example, aws_security_group.instance-sg, Terraform module: terraform/aws/modules/ec2, provider.aws, var.ami_id (+14 more)

### Community 2 - "Deployment nginx-deployment"
Cohesion: 0.10
Nodes (21): apiVersion, kind, metadata, spec, Deployment nginx-deployment, Service nginx-service, app, name (+13 more)

### Community 3 - "Kubeadm Cluster Setup Scripts"
Cohesion: 0.09
Nodes (21): 1. Setup Control Plane Node, 2. Setup Nodes, 3. Verify Setup, Check CRI-O status, Check kubelet status, common.sh, Components & Versions, control-plane.sh (+13 more)

### Community 4 - "containers"
Cohesion: 0.10
Nodes (20): command, image, imagePullPolicy, livenessProbe, name, ports, readinessProbe, resources (+12 more)

### Community 5 - "ports"
Cohesion: 0.09
Nodes (22): apiVersion, kind, spec, Service metrics-server, Deployment metrics-server, k8s-app, name, port (+14 more)

### Community 6 - "spec"
Cohesion: 0.22
Nodes (9): spec, name, namespace, group, groupPriorityMinimum, insecureSkipTLSVerify, service, version (+1 more)

### Community 7 - "2025-11-11 - Migration to containerd"
Cohesion: 0.17
Nodes (11): 2025-11-11 - Migration to containerd, 2026-04-30 - Update to Kubernetes v1.36, Changelog, Changes Made:, Changes Made:, Containerd Installation:, crictl Configuration:, Files Modified: (+3 more)

### Community 8 - "containers"
Cohesion: 0.20
Nodes (10): image, name, ports, resources, app, labels, containers, template (+2 more)

### Community 9 - "Local kubeadm Cluster With Vagrant"
Cohesion: 0.22
Nodes (8): File Layout, Local kubeadm Cluster With Vagrant, Requirements, Start The Cluster, Topology, Troubleshooting, Useful Commands, Verify

### Community 10 - "roleRef"
Cohesion: 0.21
Nodes (15): roleRef, subjects, roleRef, subjects, RoleBinding metrics-server-auth-reader, apiVersion, kind, roleRef (+7 more)

### Community 11 - "with"
Cohesion: 0.09
Nodes (21): runs-on, steps, jobs, autoupdate, name, on, schedule, workflow_dispatch (+13 more)

### Community 12 - "rules"
Cohesion: 0.60
Nodes (5): rules, rules, apiGroups, resources, verbs

### Community 13 - "README.md"
Cohesion: 0.40
Nodes (4): Kubeadm Cluster Setup Scripts, Kubernetes Certification Voucher (UpTo 38% OFF) 🎉, Kubernetes Learning Roadmap, Organized Kubernetes & CKA Learning

### Community 14 - "verify-setup.sh"
Cohesion: 0.83
Nodes (3): command_exists(), print_status(), verify-setup.sh script

### Community 20 - "hooks"
Cohesion: 0.14
Nodes (13): always_run, args, entry, exclude, id, language, name, pass_filenames (+5 more)

### Community 21 - "steps"
Cohesion: 0.10
Nodes (19): SKIP, jobs, pre-commit, name, on, pull_request, workflow_dispatch, permissions (+11 more)

## Knowledge Gaps
- **1 isolated node(s):** `DEBIAN_FRONTEND`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 160 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `spec` connect `containers` to `ports`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **What connects `DEBIAN_FRONTEND` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `labels` be split into smaller, more focused modules?**
  _Cohesion score 0.08403361344537816 - nodes in this community are weakly interconnected._
- **Why does `template` connect `ports` to `containers`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **Should `variables.tf` be split into smaller, more focused modules?**
  _Cohesion score 0.12666666666666668 - nodes in this community are weakly interconnected._
- **Why does `labels` connect `labels` to `ports`?**
  _High betweenness centrality (0.035) - this node is a cross-community bridge._
- **Should `Deployment nginx-deployment` be split into smaller, more focused modules?**
  _Cohesion score 0.09956709956709957 - nodes in this community are weakly interconnected._