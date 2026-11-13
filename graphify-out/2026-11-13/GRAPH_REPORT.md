# Graph Report - migratekit  (2026-11-12)

## Corpus Check
- Corpus is ~5,952 words - fits in a single context window. You may not need a graph.

## Summary
- 177 nodes · 292 edges · 13 communities (8 shown, 5 thin omitted)
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 11 edges (avg confidence: 0.84)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- CI Workflow Config
- OpenStack Cloud Client
- VMware Auth and Cloud Setup
- Network Mapping CLI Flags
- NBD Server Lifecycle
- Volume and VM Mapping
- Compression and NBD Builder
- Progress Reporting
- README Migration Docs
- Migration Cycle Snapshots
- Metadata and Utilities
- Renovate Config
- Module Root

## God Nodes (most connected - your core abstractions)
1. `NbdkitBuilder` - 12 edges
2. `NbdkitServers` - 12 edges
3. `with` - 9 edges
4. `NetworkMappingFlag` - 7 edges
5. `NbdkitServer` - 7 edges
6. `ClientSet` - 7 edges
7. `NbdkitServer` - 7 edges
8. `VMwareProgressBar` - 6 edges
9. `permissions` - 5 edges
10. `steps` - 5 edges

## Surprising Connections (you probably didn't know these)
- `VddkConfig` --references--> `CompressionMethod`  [EXTRACTED]
  internal/vmware_nbdkit/vmware_nbdkit.go → internal/nbdkit/builder.go
- `Run()` --calls--> `DataProgressBar()`  [EXTRACTED]
  internal/nbdcopy/nbdcopy.go → internal/progress/progress.go
- `NbdkitServer` --references--> `NbdkitServer`  [EXTRACTED]
  internal/vmware_nbdkit/vmware_nbdkit.go → internal/nbdkit/server.go

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Migration Workflow** — readme_migration_phase, readme_cutover_phase, readme_vddk, readme_network_mapping [INFERRED 0.75]

## Communities (13 total, 5 thin omitted)

### Community 0 - "CI Workflow Config"
Cohesion: 0.07
Nodes (26): permissions, runs-on, steps, jobs, image, name, on, pull_request (+18 more)

### Community 1 - "OpenStack Cloud Client"
Cohesion: 0.12
Nodes (3): NewNbdkitBuilder(), NewClientSet(), PortCreateOpts

### Community 2 - "VMware Auth and Cloud Setup"
Cohesion: 0.10
Nodes (5): NewNbdkitServers(), GetEndpointThumbprint(), BusTypeOpts, CompressionMethodOpts, VddkConfig

### Community 3 - "Network Mapping CLI Flags"
Cohesion: 0.14
Nodes (5): NetworkMappingFlag, NetworkMapping, GetChangeID(), ParseChangeID(), ChangeID

### Community 4 - "NBD Server Lifecycle"
Cohesion: 0.19
Nodes (4): Run(), NbdkitServer, DataProgressBar(), NbdkitServer

### Community 5 - "Volume and VM Mapping"
Cohesion: 0.35
Nodes (3): VolumeName(), VolumeNameOld(), ClientSet

### Community 8 - "README Migration Docs"
Cohesion: 0.20
Nodes (8): Cutover Phase, Containerized Development Environment, Docker Image Usage, Migratekit, Migration Phase, Network Mapping, VMware VDDK, Required VMware Privileges

### Community 11 - "Renovate Config"
Cohesion: 0.50
Nodes (3): local>vexxhost/.github, extends, $schema

## Knowledge Gaps
- **5 isolated node(s):** `github.com/vexxhost/migratekit`, `local>vexxhost/.github`, `Required VMware Privileges`, `Network Mapping`, `Containerized Development Environment`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 88 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `NbdkitBuilder` connect `Compression and NBD Builder` to `OpenStack Cloud Client`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **What connects `github.com/vexxhost/migratekit`, `local>vexxhost/.github`, `Required VMware Privileges` to the rest of the system?**
  _5 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `CI Workflow Config` be split into smaller, more focused modules?**
  _Cohesion score 0.07407407407407407 - nodes in this community are weakly interconnected._
- **Why does `NetworkMappingFlag` connect `Network Mapping CLI Flags` to `VMware Auth and Cloud Setup`, `Volume and VM Mapping`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Should `OpenStack Cloud Client` be split into smaller, more focused modules?**
  _Cohesion score 0.11692307692307692 - nodes in this community are weakly interconnected._
- **Why does `NbdkitServers` connect `Migration Cycle Snapshots` to `OpenStack Cloud Client`, `VMware Auth and Cloud Setup`, `NBD Server Lifecycle`, `Volume and VM Mapping`?**
  _High betweenness centrality (0.043) - this node is a cross-community bridge._
- **Should `VMware Auth and Cloud Setup` be split into smaller, more focused modules?**
  _Cohesion score 0.09782608695652174 - nodes in this community are weakly interconnected._