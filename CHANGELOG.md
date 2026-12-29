# Changelog

All notable changes to the American Cloud Go SDK are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
See [`VERSIONING.md`](./VERSIONING.md) for how SDK versions relate to the API version.

## [Unreleased]

## [1.14.0] - 2026-12-29

Tracks API 1.14.0. A DNS name can now hold several A, AAAA and SRV records. No
method or type is removed or renamed.

### Action needed: code that changes DNS records

- `DNSRecords.CreateDNSRecords` adds a second A, AAAA or SRV record on a name.
  Before, it replaced the first one. To change a record, use
  `DNSRecords.UpdateDNSRecords`.
- `DNSRecords.UpdateDNSRecords` needs `CurrentContent` when the name and the
  type hold more than one value. Without it, the call returns
  `*BadRequestError`. Before, the update added a value.
- `DNSRecords.UpdateDNSRecords` on a single MX, NS or TXT value replaces that
  value. Before, it added a value. To add a value, use
  `DNSRecords.CreateDNSRecords`.
- An update that moves a record to a different name or type adds it to the A,
  AAAA or SRV values that the new name holds. Before, it replaced those values.
  To replace a value, update the record on the new name, then delete the old
  record.

### Added

- `CurrentContent`, `CurrentPriority`, `CurrentWeight` and `CurrentPort` on
  `UpdateRecordDto` (`DNSRecords.UpdateDNSRecords`), and `Priority`, `Weight`
  and `Port` on `DeleteRecordBody` (`DNSRecords.DeleteDNSRecords`). They select
  one value of a name.

### Changed

- All A, AAAA and SRV values of one name share one TTL, as MX, NS and TXT do.
- `DNSRecords.CreateDNSRecords` and `DNSRecords.UpdateDNSRecords` return
  `*ConflictError` when the record exists already. This does not apply to
  `CNAME`, which holds one value.
- `Content` on `DeleteRecordBody` also selects one A, AAAA or SRV value.
  Before, the delete removed all of them.
- `Vms.ResetPasswordVms` returns `*ConflictError` when the VM is not stopped.
- `Databases.CreateDatabases` for new infrastructure returns `*BadRequestError`
  with `code` `ssh_key_not_found` when `SSHKey` is not the name of an SSH key
  on your account. The name is one line of at most 255 characters.
- `LoadBalancerIP` in `Databases.ModifyLoadBalancerDatabases` is an IPv4
  address. Other text gives a `400`.
- `DatabaseInfrastructure.CreateBackupRepoDatabaseInfrastructure` and
  `DatabaseInfrastructure.UpdateBackupRepoDatabaseInfrastructure` return
  `*BadRequestError` with `code` `backup_repo_value_invalid` when
  `AccessKeyID`, `AccessKeySecret` or `PathPrefix` holds a line break or a
  control character inside the value, or when a key holds only spaces. A space
  or a line break at an end of a value is ignored.

### Fixed

- An update that changes the name or the type of one DNS value no longer
  removes the other values of the old name.
- An update can change the type of a record to or from `CNAME` on the same
  name.
- A password reset that fails gives a `500` with a correct message.

## [1.13.0] - 2026-12-21

Tracks API 1.13.0. API 1.12.0 had no SDK release, so this version also holds its
changes. No method or type is removed or renamed.

### Added

- `ObjectStorage.SetUsageAlertObjectStorage`: sets the usage level, in GB, at
  which the storage unit sends one email alert
  (`PUT /object-storage/units/{storageUnitId}/usage-alert`). `ThresholdGb` is
  a whole number from 1 to 1,000,000, or `nil` to remove the alert. The alert
  does not limit storage. To limit storage, use
  `ObjectStorage.SetUserQuotaObjectStorage`. To remove the alert, call
  `SetThresholdGb(nil)` on the request. A `ThresholdGb` of `nil` in a struct
  literal leaves the field out of the request body, and the API answers `400`.
- `UsageAlertGb` on `ObjectStorageUnitDto`
  (`ObjectStorage.ListUnitsObjectStorage`,
  `ObjectStorage.CreateUnitObjectStorage`): the alert level in GB, or `nil`
  when the unit has no alert.
- `LegacyPlan` on `VMResponseDto` and `CreateVMResponseDto`. It is `true` for
  a VM on an older fixed-size plan.

### Fixed

- `Vms.ScaleVms` returns `*ConflictError` with `code`
  `vm_resize_not_supported` for a VM on an older fixed-size plan. Before, the
  API answered `500`. The VM does not change. When `LegacyPlan` is `true`,
  move the VM to a current plan in the console, then resize it.
- `S3Path` on `BucketDto` (`ObjectStorage.ListBucketsObjectStorage`) is now a
  URL that finds the bucket: `https://<endpoint>/<tenant>:<bucket>`. Before,
  it was `https://<endpoint>/<tenant>/<bucket>`, and that URL answered
  `404 NoSuchBucket`. A public object opens at `S3Path` followed by `/<key>`.

## [1.11.1] - 2026-12-17

Tracks API 1.11.1. No method or type is added, removed or renamed. The changes
are in the answers of the API and in the documentation comments.

### Action needed: firewall rules made with `type` `Egress`

- `FirewallRules.CreateFirewallRules` with `type` `Egress`: the API now answers
  `400`, and the SDK returns `*BadRequestError`. Before, the API accepted
  `Egress` and made an inbound rule that opened the ports to the source CIDR.
- If you sent `Egress`, check those rules and delete them with
  `FirewallRules.DeleteFirewallRules`. For outbound control, use
  `EgressRules.CreateEgressRules`.
- `type` on the request is deprecated. Send `Ingress` or omit it.

### Changed

- Rule conflicts: `FirewallRules.CreateFirewallRules`,
  `PortForwarding.CreatePortForwarding`,
  `LoadBalancerRules.CreateLoadBalancerRules` and
  `PublicIps.EnableStaticNatPublicIps` return `*ConflictError` when the request
  conflicts with the rules of the public IP. The message says what conflicts.
  Before, most of these answers were a `500`. A port range overlap has `code`
  `port_range_overlap` in the error body. Match on the code, not on the
  message.
- `EgressRules.CreateEgressRules` and `EgressRules.UpdateEgressRules`: the
  `409` answers of these two methods are now documented. The API gave them
  before.
- The error types do not change. Each `409` was a `*ConflictError` before
  also.
- `Kubernetes.CreateClusterKubernetes` and
  `Kubernetes.GetCostEstimateKubernetes`: the API answers `400` when
  `controlPackage` and `workerPackage` have different tiers.
  `Kubernetes.ListPackagesKubernetes` gives the `tier` of each package.
  Clusters that exist do not change.
- `PortForwarding.CreatePortForwarding` on a VPC public IP: the first rule sets
  the tier of the IP (`associatedNetworkId` of the public IP). A `tierId` that
  is not that tier, or a VM with no interface on it, answers `400`. With no
  `tierId`, the rule uses the tier of the IP.

### Fixed

- `PublicIps.EnableStaticNatPublicIps` works on a VPC public IP that has no
  tier. The IP takes the VPC tier of the VM.
- `PublicIps.EnableStaticNatPublicIps` and
  `PortForwarding.CreatePortForwarding`: a refusal now says what to change.
  This applies to a source NAT IP, to a VM that is not on the network of the
  IP, and to a VM that already has static NAT on another IP (`*ConflictError`).

### Documentation

- `EgressRules.CreateEgressRules`: a rule does the opposite of the
  `defaultEgressPolicy` of the network. `action` in the answer shows what the
  rule does.
- `EgressRules.UpdateEgressRules`: the update replaces the rule, and the answer
  holds the rule with a new `id`.
- `Vms.UpdateHostnameVms`: the new value also becomes the `name` of the VM. The
  operating system uses the new hostname after a stop and a start.
- `DNSRecords.CreateDNSRecords` and `DNSRecords.UpdateDNSRecords`: a request
  with no `ttl` uses 14400 seconds. For MX, NS and TXT records, the TTL applies
  to each value with that name and type.

## [1.11.0] - 2026-12-15

Tracks API 1.11.0. No method or type is removed or renamed.

### Added

- `Snapshots.CreateSnapshotVM`: creates a VM from a root disk snapshot
  (`POST /storage/snapshots/{id}/create-vm`). The request takes `name`,
  `vmPackage`, `vmSpecs` and `subscriptionPeriod`, and optionally `network`,
  `tags`, `keypairs` and `userdata`. The VM is made in the region of the
  snapshot, with the image of the snapshot's source VM. The answer is the
  same VM object that `Vms.CreateVms` returns, with the status `creating`:
  poll `Vms.GetVms` until the VM runs. It returns `*NotFoundError` when the
  snapshot is not found, `*BadRequestError` for a data disk snapshot or a `rootDiskGb`
  below the snapshot size, and `*ConflictError` when the snapshot is not
  available, its image cannot be found, or the request does not fit the
  resource limit of your account.

### Changed

- `Vms.CreateVms`, `Vms.GetCostEstimateVms` and `Vms.ScaleVms`: the API answers `400`
  when the vCPU, the memory or the root disk is outside the range of the VM
  package, and the message names the field and the range. `vcpu`,
  `memoryMb` and `rootDiskGb` must be whole numbers of 1 or more. A scale
  checks only the values that it changes. The types in the SDK do not change.
- `Vms.DeleteVms`: the API also answers `409` while the VM is still being
  created. Send the delete again after a few minutes.

## [1.10.1] - 2026-12-08

Tracks API 1.9.0 through 1.10.1. No method or type is removed or renamed.

### Added

- `Vms.CreateVms`, `Vms.ScaleVms`, `BlockStorage.CreateBlockStorage` and
  `PublicIps.ReservePublicIps` return `*ConflictError` for a new documented
  case. The API answers `409` with `code` `resource_limit_reached` when the
  request does not fit the resource limit of your account. The same request
  gets the same answer, so do not send it again. Contact support to raise the
  limit, or remove resources that the account no longer uses. Match on `code`,
  not on the message.
- `GetBody()` on each typed error (`BadRequestError`, `UnauthorizedError`,
  `ForbiddenError`, `NotFoundError`, `ConflictError`, `InternalServerError`,
  `GatewayTimeoutError`): the `*APIErrorDto` body. It is safe to call on a nil
  error.
- `Ptr`: a generic helper that returns a pointer to a value.
- The doc comment of each client method holds an example call.

### Changed

**Client behaviour.**

- A response that fully arrived before the context ended is returned. Before,
  the call returned the context error.
- The wait between two attempts of a retry stops when the context is cancelled
  or its deadline passes.

**API answers that are different in these versions.** These need no SDK code
change.

- `Vms.CreateVms` and `Kubernetes.CreateClusterKubernetes` answer `400` with
  `code` `network_not_found` for a network that is not in your account or is
  in a different region. Before, the answer was a `500`.
- `PublicIps.ListByVpcPublicIps` and
  `PublicIps.ListByIsolatedNetworkPublicIps` answer `404` for a VPC or a
  network that does not exist in your account.
- `EgressRules.CreateEgressRules` and `EgressRules.UpdateEgressRules` answer
  `409` with `code` `egress_rule_overlap` when the rule conflicts with a
  different rule of the network.
- `Kubernetes.UpgradeClusterKubernetes` answers `400` when the cluster is not
  running, or when the version is not a valid upgrade.

## [1.8.0] - 2026-11-10

Tracks API 1.8.0.

### Changed

- **Authentication is an API token.** Pass `option.WithToken` (or
  `option.WithTokenFunc` for a token that rotates); the client sends
  `Authorization: Bearer`. `option.WithAPIKey` and
  `option.WithAPIClientSecret` are gone. Create a token at
  [console.americancloud.com/api-tokens](https://console.americancloud.com/api-tokens).
  A legacy API key pair still works against the API: stay on 1.7.x, or set
  the two headers with `option.WithHTTPHeader`.

### Added

- `client.Whoami.GetWhoami`: the kind of credential, the account, and the
  permissions the credential has now. For an API token, also its name, last
  four characters, expiry and last use.
- Types `WhoamiDto`, `WhoamiAccountDto`, `WhoamiTokenDto`, `WhoamiAppDto`,
  `AccountUserSummaryDto`.

## [1.7.2] - 2026-10-29

Tracks API 1.7.1 and 1.7.2. No type or method changes.

### Changed

- The examples for `Kubernetes.CreateClusterKubernetes` and
  `Kubernetes.GetCostEstimateKubernetes` now set a package. One example sets
  `Package` for every node; the other sets `ControlPackage` and
  `WorkerPackage`. In 1.7.0 the example sent no package, and the API answers
  that request with `400`.
- `DatabaseBackups.CreateScheduleDatabaseBackups` and
  `DatabaseBackups.UpdateScheduleDatabaseBackups`: the API now checks each
  schedule entry. `CronExpression` must be five cron fields, for example
  `0 3 * * *`, or a macro such as `@daily`. `RetentionPeriod` must be one or
  more numbers with a unit of `y`, `mo`, `w`, `d`, `h` or `m`, for example
  `30d` or `1y6mo`. Another value answers `400`.

### Fixed

- `DatabaseBackups.TriggerDatabaseBackups` accepts a `RetentionPeriod` in the
  same units as a schedule. Before, `1y` and `2w` answered `400`.

## [1.7.0] - 2026-10-20

### Added

- Kubernetes: a cluster can use one package for its control-plane nodes and
  another for its worker nodes. `Kubernetes.CreateClusterKubernetes` and
  `Kubernetes.GetCostEstimateKubernetes` take two new optional fields on
  `CreateKubernetesClusterRequest`, `ControlPackage` and `WorkerPackage`. Each
  one overrides `Package` for its own node type.
  - Set `Package` alone to use one package for every node, as before.
  - Set `Package` and one override to change one node type.
  - Set `ControlPackage` and `WorkerPackage` without `Package` to set both.
  A request with all three answers `400`. The estimate prices each node type
  at its own package. The first control node is free up to the price of one
  worker; when the control package costs more, the first control node costs
  the difference.
- `KubernetesNodePool` has `Control` and `Worker` (`*KubernetesNodeTypeSpec`:
  `Package`, `CPUCores`, `MemoryMb`), one for each node type. `Package` is nil
  when the package of that node type is not known.

### Changed

- **Source change: `CreateKubernetesClusterRequest.Package` is now `*string`.**
  The field became optional in API 1.7.0, so code that sets it as a string no
  longer compiles. Use the pointer helper:

  ```go
  // 1.6.0
  Package: "basic",
  // 1.7.0
  Package: americancloudsdkgo.String("basic"),
  ```

  `GetPackage()` returns `*string` and `SetPackage()` takes `*string` for the
  same reason. The request on the wire does not change.
- An expired card on file: a request that creates or changes billable
  resources (`POST`, `PUT` and `PATCH` on the compute, Kubernetes, block
  storage, snapshot, object storage, networking, database, WordPress, SSH key
  and DNS operations) now fails with a `*core.APIError` with `StatusCode`
  `402` and `code: payment_method_expired`, and nothing changes. A card counts
  as expired from the first day of the month after its printed expiry month.
  `GET` and `DELETE` still work.
- `DatabaseBackups.UpdateConfigDatabaseBackups` with `EncryptionEnabled: true`
  and a new `Passphrase` changes the passphrase of a cluster that already
  encrypts its backups. Earlier backups still restore.
- The README links to the API reference at
  [americancloud.com/docs/api](https://americancloud.com/docs/api).

### Deprecated

These fields keep their values and describe the worker nodes only:

- `KubernetesClusterResponse.Package`: use `NodePool.Worker.Package` and
  `NodePool.Control.Package`.
- `KubernetesNodePool.CPUCores` and `MemoryMb`: use `NodePool.Worker` and
  `NodePool.Control`.

### Fixed

- `Kubernetes.ListPackagesKubernetes` no longer lists a region where a package
  is not offered, and leaves out a package that no region offers.
- `ControlNodes` and `WorkerNodes` on `Kubernetes.CreateClusterKubernetes` and
  `Kubernetes.GetCostEstimateKubernetes`, and `WorkerNodes`, `MinWorkers` and
  `MaxWorkers` on `Kubernetes.ScaleClusterKubernetes`, must be whole numbers of
  at least 1. Other values answer `400`, not `500`, and an estimate is never
  negative.
- `Kubernetes.ScaleClusterKubernetes` answers `400` when the autoscaling fields
  do not fit. With `AutoscalingEnabled: true`, set `MinWorkers` and
  `MaxWorkers`, with `MaxWorkers` greater than `MinWorkers`, and no
  `WorkerNodes`.

## [1.6.0] - 2026-10-10

### Added

- Object storage: `CostEstimateResponseDto.Metered` (`*MeteredRateDto`) on the
  estimate from `ObjectStorage.GetCostEstimateObjectStorage`. It carries
  `RatePerGbMonth` (`Base`, `Discount`, `Total`: the price of a GB stored for a
  month, before and after any discount) and `MinimumGb`, the storage that the
  monthly minimum covers. Nil on every other estimate.
- The operations that can refuse a change to a managed Kubernetes cluster's
  rules now document `409` with a `code`. `FirewallRules.DeleteFirewallRules`,
  `PortForwarding.DeletePortForwarding`, and `LoadBalancerRules.UpdateLoadBalancerRules`,
  `DeleteLoadBalancerRules`, `AssignVmsLoadBalancerRules` and
  `RemoveVmsLoadBalancerRules` answer `kubernetes_managed_rule` when the rule
  is one the cluster made on its address (the port 6443 load balancer rule, a
  port 2222+ SSH forward, or a firewall rule that opens them). So do
  `NetworkACLs.DeleteRuleNetworkACLs`, when the rule lets TCP 6443 into a tier
  that holds a cluster, and `NetworkACLs.ReplaceListNetworkACLs`, when the new
  list does not let it in. `PublicIps.ReleasePublicIps` answers
  `kubernetes_cluster_address` for the cluster's address, and
  `PublicIps.ChangeSourceNatIPPublicIps` answers `kubernetes_source_nat` on the
  cluster's network. `Kubernetes.ScaleClusterKubernetes` and
  `Kubernetes.UpgradeClusterKubernetes` answer `kubernetes_api_rule_missing`
  when the cluster's port 6443 rule is already gone. In every case nothing
  changed. Your own rules on the same address are not affected.
- `PublicIps.ChangeSourceNatIPPublicIps` and `NetworkACLs.ReplaceListNetworkACLs`
  document `400`: the address is not on the given network, or `NetworkID` is
  not a UUID.

### Changed

- `Kubernetes.GetClusterConfigKubernetes` needs Kubernetes manage access. The
  kubeconfig grants full access to the cluster, so a read-only API key no
  longer receives it and gets `403`. Use a read-write key for that call.
- `Vms.GetVms` and `Kubernetes.GetClusterKubernetes` find a resource right
  after its create call returns, with status `CREATING` and the requested
  specification. They previously answered `404` for some seconds.
- A storage unit name may hold hyphens and underscores: letters, digits,
  hyphens and underscores, up to 100 characters, starting and ending with a
  letter or digit. The names `anonymous` and `RGW` followed by 17 digits are
  reserved. A bucket name also refuses two dots together, a dot next to a
  hyphen, and the form of an IP address. Each refusal is `400` with a message
  that names the rule.
- `BlockStorage.AttachBlockStorage` and `BlockStorage.DetachBlockStorage` answer `400` while the VM
  starts, stops, or is otherwise between states, with a message that names
  the state. A detach also works on a destroyed VM.
- `Vms.GetMetricsVms` returns samples up to the current minute.

## [1.5.0] - 2026-10-05

### Added

- Object storage: manage the S3 access keys of a storage unit. List them with
  `GET /object-storage/units/{storageUnitId}/access-keys`, add one with a `POST`
  to the same path, and remove one with
  `DELETE /object-storage/units/{storageUnitId}/access-keys/{accessKey}`. A unit
  holds up to 10 keys, every key works at the same time, and a unit always keeps
  at least one key. A new key needs a `label` of 1 to 64 characters, which
  cannot be changed later. Each listed key carries its `label` and `createdAt`;
  both are `null` for the unit's original key.
- Access key operations document `409` with a `code`:
  `access_key_limit_reached` when the unit already holds 10 keys,
  `last_access_key` when you try to delete the only key, and `operation_busy`
  when another access key request is running. After `operation_busy` nothing
  has changed, so retry. `operation_in_progress` means the request ran past its
  deadline and can still change the keys: list the keys before you retry a
  create, or you can end up with an extra key.

### Changed

- `GET /object-storage/units/{storageUnitId}/keys` returns the unit's oldest key
  pair, which is its original key. The response shape does not change. To see
  every key, list the access keys.

## [1.4.0] - 2026-08-25

### Added

- WordPress: preview the cost of a plan change before you commit to it.
  `POST /wordpress/change-package/cost-estimate` returns the prorated charge for
  the rest of the current billing period, the difference in monthly rate, any
  account discount, and the period the charge covers. It changes nothing and
  charges nothing.
- WordPress: instance responses now carry `status` (`provisioning`, `active`,
  `failed` or `deleting`) and `failureReason`. Creating a site returns as soon
  as the request is accepted, with the new instance's `id` and `status` on the
  response — poll the instance until it reports `active`.
- Error responses carry an optional `code`, a machine-readable reason for the
  failure. Match on it rather than on `message`, which can be reworded at any
  time. It is present where one status code has more than one cause — for
  example a `409` that means `provisioning_in_progress` against one that means
  `deletion_in_progress`.
- WordPress: every operation on an existing instance now documents `409`. The
  `code` says which case it is: `provisioning_in_progress` while the site is
  still being set up, so retry once it is ready, or `deletion_in_progress`
  while the site is being removed.
- Databases: every backup operation now documents `409`. A backup needs the
  infrastructure cluster to be running, so the `code` is `infra_not_ready`
  while that cluster starts — retry once it is running — or `infra_deleting`
  while it is being removed. Destroying or retiring a backup repository that is
  still in use answers `409` with `backup_repo_in_use`.
- Isolated network responses carry `defaultEgressPolicy` (`allow` or `deny`):
  how outbound traffic is treated when the network has no egress rules. It is
  fixed when the network is created and cannot be changed afterwards.
- Egress rule responses carry `action` (`allow` or `deny`): whether the rule
  permits or blocks the traffic it matches. The rule's network decides this,
  not the rule itself.
- Deleting a virtual machine or a block storage volume answers `409` while the
  disk still has snapshots. The `code` is `volume_has_snapshots`, and the error
  body carries a `snapshots` array naming each one, so you can list what to
  remove without a second call. Delete the snapshots, then retry the delete.

### Changed

- Egress rule documentation no longer assumes that a rule permits traffic. A
  rule matches traffic, and the network's `defaultEgressPolicy` decides whether
  matching traffic is permitted or blocked. `sourceCidrList` selects which
  senders inside the network the rule matches; `destCidrList` selects where that
  traffic is headed.
- `networkAccess.allowOutbound` on VM creation now states both outcomes: `true`
  lets the new VM reach the internet, and `false` blocks all outbound traffic.
- The object storage cost estimate's `billing_note` now explains that nothing is
  charged up front and that usage appears on the monthly bill.
- `CreateVmDto.name` and the update-hostname request now state the naming rule
  and enforce it: 1 to 63 characters, starting with a letter, ending with a
  letter or a digit, and holding only letters, digits and hyphens. A name that
  breaks the rule is refused with `400` rather than failing later inside the
  platform.

### Fixed

- Error responses that carry a reason code now include `statusCode`, as the
  `ApiErrorDto` schema has always promised. Several of them built the body by
  hand and omitted it, which made the Python SDK raise a parsing error instead
  of a typed error, and left the field undefined in TypeScript and zero in Go.
  This affected the WordPress conflicts, the database backup conflicts, the
  suspended-account response, and the wallet and signup payment errors.
- `domain` on WordPress creation is a string. The schema described it as an
  object, so no SDK could send a custom domain.
- `VmResponseDto.subscriptionPeriod` is optional. It is absent for a few moments
  after a VM is created, while the billing term is still being recorded, and the
  schema previously said it was always present — so the Python SDK raised a
  parsing error for the whole listing whenever any VM was in that window. Poll
  until it appears. **This may need a change on your side**: in TypeScript the
  field is now `string | undefined`, and in Go it is a pointer. The create
  response, `CreateVmResponseDto`, still always carries it.

## [1.3.3] - 2026-07-27

### Added

- Port forwarding: optional `tierId` on rule creation — targets a specific VPC
  tier when the public IP is reserved in a VPC and the VM has interfaces in more
  than one tier. Otherwise the tier is inferred from the VM; ignored for IPs in
  an isolated network.

### Changed

- Deleting a VM now also deletes the network that was auto-created for it, once
  no other VMs remain on it, and releases that network's public IPs. A network
  you supply is never auto-deleted.

## [1.3.2] - 2026-06-17

### Added

- Database backup encryption: enable or disable encryption of a cluster's
  backups with a passphrase via `PATCH /databases/clusters/{id}/backups/config`
  (passphrase 12–256 printable-ASCII characters; AES-256-CFB). Backup
  configuration and backup-list responses now report encryption status
  (`enabled`, `algorithm`).

## [1.3.1] - 2026-06-05

### Added

- Typed `GatewayTimeoutError` (504): isolated-network and snapshot deletes now
  document their transient responses — `409` (the resource still has
  attachments releasing, e.g. a network's NICs or a snapshot's volume mid-
  modification) and `504` (deletion still in progress) — and both surface as
  typed errors. Both are retryable: retry the delete until it succeeds or the
  resource is gone (404).

## [1.3.0] - 2026-06-04

### Added

- VPC tier management: get, update (rename/description), restart, and delete a
  single network tier of a VPC (`/networks/vpc/{id}/tiers/{tierId}`). Tier
  objects — including the `tiers` array on a VPC detail — now carry `aclId`
  alongside `aclName`.
- Object storage unit create returns the created unit (`storageUnitId`,
  `createdAt`, `maxBuckets`) instead of a generic success acknowledgement; the
  returned `storageUnitId` is the identifier every other object-storage call
  takes.

### Changed

- **Breaking:** VM scale takes its parameters (`cpu`, `memoryMb`) in the JSON
  request body instead of query parameters — both integers ≥ 1, at least one
  required.
- **Breaking:** firewall, egress, and network ACL rule `startPort`/`endPort`
  are integers (1–65535) on create/update, matching the integer values
  already returned on read. They were previously strings.
- **Breaking:** object storage `maxBuckets` and `limitKb` are now a number or
  `null` (`null` means no limit); the previous `"unlimited"` string value is
  no longer returned.
- Isolated-network endpoints cover standalone networks only — VPC tiers are
  managed via the new tier endpoints and no longer appear in, or are
  addressable through, `/networks/isolated`. Isolated-network responses drop
  the tier-only `vpcId`/`vpcName`/`aclId`/`aclName` fields, and restart
  returns a plain success acknowledgement.
- VM `networkName`/`networkId`/`rootVolumeId` may be `null` while the VM is
  provisioning; `network` is optional on create (omit it to have an isolated
  network created automatically); the possible VM `status` values are now
  documented.
- Snapshot reads always include `type` (`DataDisk` or `RootDisk`).
- Isolated-network and VPC deletes wait for teardown completion and surface
  failures instead of reporting success on submission; the isolated-network
  delete response no longer carries an internal job identifier.

### Fixed

- Creating a snapshot of a volume that cannot be snapshotted returns a
  descriptive 400 instead of a 500; database backup operations on a deleted
  cluster return 404 instead of 500.

## [1.2.2] - 2026-06-02

### Added

- Initial public release of the American Cloud Go SDK.
- Versioned in lockstep with the API platform: SDK `x.y.z` is generated from
  OpenAPI document `x.y.z`. Targets American Cloud API `v1`.
- Coverage for compute, block storage, snapshots, networking (VPC, isolated
  networks, ACLs, firewall, port-forwarding, load-balancer and egress rules),
  public IPs, DNS, managed databases, Kubernetes, object storage, and WordPress.

[Unreleased]: https://github.com/American-Cloud/americancloud-sdk-go/compare/v1.14.0...HEAD
[1.14.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.14.0
[1.13.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.13.0
[1.11.1]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.11.1
[1.11.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.11.0
[1.10.1]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.10.1
[1.8.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.8.0
[1.7.2]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.7.2
[1.7.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.7.0
[1.6.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.6.0
[1.5.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.5.0
[1.4.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.4.0
[1.3.3]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.3.3
[1.3.2]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.3.2
[1.3.1]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.3.1
[1.3.0]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.3.0
[1.2.2]: https://github.com/American-Cloud/americancloud-sdk-go/releases/tag/v1.2.2
