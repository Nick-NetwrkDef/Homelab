# Ansible

Ansible provides a way to operate the homelab from a single control environment. It connects to the Proxmox hosts over SSH and executes tasks using Python on the managed hosts. Ansible itself does not need to be installed on the hypervisors.

The initial implementation focused on validating the manually configured infrastructure and automating Proxmox cluster formation. Ansible also stages and verifies the native Proxmox host firewall and registers the shared NFS library. Network interfaces, storage and existing workloads are outside the scope of changes made during controller setup.

## Control environment

The controller runs on Linux (WSL is used in the homelab). Keeping it outside the hypervisors allows the operator to use it even if a Proxmox guest or host is unavailable.

The project uses uv to manage an isolated Python 3.13 environment. `pyproject.toml` defines the dependencies, `.python-version` pins the Python release series, and `uv.lock` records the resolved package versions. Ansible Core is pinned to 2.21.7. The project virtual environment is ignored by Git.

With uv installed, run these commands from the `ansible/` directory:

```bash
uv python install 3.13
uv sync --locked
uv lock --check
uv run --locked ansible --version
```

Use `uv run --locked` rather than a standalone Ansible installation for project commands. The locked dependency environment is separate from the system Python installation.

The tested lockfile includes cryptography 51.0.0. Ansible may emit a DSA deprecation warning from its SSH agent implementation. This is a library warning, not an indication that an Ed25519 controller key uses DSA.

## Inventory

The [example inventory](inventories/example/hosts.yml) contains illustrative addresses and SSH settings. It uses three host groups:

- `proxmox`: all managed Proxmox hosts.
- `proxmox_seed`: the initial cluster member.
- `proxmox_joiners`: the hosts that will join the existing cluster.

Ansible connects to each host using `ansible_host`. The custom `corosync_address` variable supplies the separate cluster transport address passed to `pvecm` as Link 0. The `cluster_name` group variable identifies the intended cluster; the example inventory uses `example-cluster`.

Inspect the example without connecting to any hosts:

```bash
uv run --locked ansible-inventory -i inventories/example/hosts.yml --graph
```

To prepare a deployment inventory, create a local copy:

```bash
mkdir -p inventories/local
cp -nR inventories/example/. inventories/local/
chmod 600 inventories/local/hosts.yml
git check-ignore -v inventories/local/hosts.yml
```

Edit the local inventory to contain the actual hostnames, addresses, groups, cluster name and SSH identity path. The recursive copy includes the example firewall, storage, maintenance and health group variables and the seed's host variables. Review and replace their illustrative values before any firewall or storage operation. If the seed hostname differs from the example, rename its host variable file to match the inventory. Existing files are not overwritten by the copy, so review them for stale settings. Never run remote tasks against the example inventory. Keep deployment values and credentials outside the tracked files.

## SSH authentication

Use a dedicated Ed25519 key protected by a passphrase. The example key path is `~/.ssh/proxmox-automation`. If a new key is needed, create it under the operator's SSH directory without overwriting an existing identity:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/proxmox-automation
```

Install only the public key through a trusted administrative path. Verify each host's SSH fingerprint independently before trusting it. Cluster administration requires root-level access; the initial example uses root public-key authentication without password authentication. Preserve Proxmox-managed authorized keys and restrict administrative SSH access to authorized operators.

Use an SSH agent so the key can remain passphrase-protected while Ansible runs noninteractively. If no agent is running, start one in the working shell:

```bash
eval "$(ssh-agent -s)"
```

Load the key for the session (adjust the path to match the local inventory):

```bash
ssh-add -t 4h ~/.ssh/proxmox-automation
ssh-add -l
```

The inventory requires SSH host verification and disables agent forwarding. Do not disable these controls to resolve authentication failures. Recheck SSH access after a cluster join, and investigate any changed host key before accepting it.

## Execution

Run commands from the `ansible/` directory so relative paths resolve correctly and Ansible discovers [ansible.cfg](ansible.cfg). No default inventory is defined, so specify the intended inventory for every command.

Validate the local inventory before contacting the hosts:

```bash
uv run --locked ansible-inventory -i inventories/local/hosts.yml --graph
uv run --locked ansible-config dump --only-changed
```

After verifying that the local inventory targets authorized hosts and loading the intended SSH key, test remote Python execution and retrieve Proxmox versions:

```bash
uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.ping

uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command -a "pveversion"
```

The Ansible ping module tests remote module execution, not ICMP connectivity. The command module reports `CHANGED` by default even when the command is read-only. The preflight playbook explicitly reports no changes for its read-only command tasks.

Unload the key from the agent when finished with administrative work:

```bash
ssh-add -d ~/.ssh/proxmox-automation
```

## Cluster preflight

The [preflight playbook](playbooks/preflight.yml) checks a three-node Proxmox environment before the initial cluster is created. The first play validates inventory topology and address uniqueness on the controller. The second inspects the hosts over SSH and records a successful validation fact on each host. The creation playbook imports preflight and requires those facts in the same Ansible execution. The playbook stops on an unhandled failure and does not attempt to repair or persistently modify the infrastructure.

| Check | Requirement |
| --- | --- |
| Inventory | Three hosts, one seed, two distinct joiners, required connection variables and six unique Management and Cluster Transport addresses |
| Identity and privileges | Remote hostname matches the inventory; effective UID is 0 |
| Software | Proxmox manager version and build identifier and running kernel match across the hosts |
| Services | `pve-cluster`, `pvedaemon` and `pveproxy` are active |
| Network interfaces | `vmbr0` and `vmbr0.110` are up and have the expected IPv4 addresses with /24 prefixes |
| Routing | An IPv4 default route uses Management, no listed default route uses Cluster Transport, and direct peer route lookups use `vmbr0.110` without a gateway |
| Peer connectivity | Three ICMP replies per directed transport peer test within eight seconds; TCP/22 reachable between Management addresses |
| Cluster state | No `/etc/pve/corosync.conf` on any host |
| Guests | Both joiners have no guests in the Proxmox resource inventory; existing guest IDs are reported for comparison after clustering |

The playbook assumes the three-node topology, interface names, /24 networks and SSH port in the documented architecture. Hostnames and IP addresses come from the inventory. Review and test these assumptions before adapting the playbook to a different design.

From the `ansible/` directory, with the project dependencies installed, an authorized local inventory prepared and the SSH key loaded, run:

```bash
uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/preflight.yml --syntax-check

uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/preflight.yml --list-hosts

uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/preflight.yml
```

Do not execute remote tasks against the illustrative inventory. Use the complete authorized host set, without check mode, host limits, tags, task skipping, `--start-at-task`, step mode or extra variable overrides. The scope assertions reject check mode and host limits when they run, but execution options can bypass tasks or entire plays.

Require a successful exit code, the final `PREFLIGHT PASSED` message, a recap containing localhost and all three intended hosts, and no changed, failed or unreachable tasks. Review the full output and the reported guest IDs. The guest-empty assertion intentionally skips the seed. Keep actual output and guest IDs private. Do not run this standalone preflight against an existing cluster.

### Acceptance tests

Normal execution and two negative tests were completed in the homelab:

- Restricting execution to one joining node with `--limit` caused the host play's inventory-validation prerequisite to fail.
- Giving two hosts the same Corosync address in a temporary inventory caused the controller's address-uniqueness assertion to fail before remote tasks ran.

Neither negative test should reach the completion message. Use an ignored or temporary copy of an authorized local inventory for negative tests. These tests cover representative failures; they do not simulate every possible network or execution failure.

### Manual prerequisites

Time synchronization, system health, storage and backup readiness remain manual checks before cluster creation:

- Verify Chrony is active and the host clocks are synchronized (for example, `chronyc tracking` and `chronyc sources -v`). Investigate failed systemd services.
- Confirm the seed's configured backup destination is reachable and that application guests have recent successful backups. Review backup verification and the recovery procedure, including how to recover the backup infrastructure itself.
- Confirm the expected guest list, that the joining nodes still have no guests, and that the required cluster network access and SSH prerequisites are satisfied.

The automated checks establish basic IP reachability and TCP port availability, not Corosync UDP operation, authenticated peer SSH, sustained network latency or physical redundancy. They do not compare every installed software package, inspect the detailed VLAN tag or validate storage health or backup freshness. Verify cluster-wide storage availability after the hosts join.

Passing the preflight is not permission to change cluster state. Cluster creation requires a fresh full run, review of the manual prerequisites and separate authorization.

## Cluster formation

The creation and joining playbooks successfully formed the three-node cluster using native Proxmox commands and built-in Ansible modules. The formation procedure below is retained for reference and for separately authorized new deployments. Do not run these playbooks against an already formed cluster.

| File | Responsibility |
| --- | --- |
| [create_cluster.yml](playbooks/create_cluster.yml) | Import standalone preflight, require successful host validation, initialize the seed with `pvecm create`, and verify the single-member cluster |
| [join_cluster.yml](playbooks/join_cluster.yml) | Retrieve the seed's certificate fingerprint, prompt for authentication, check the joiners, execute `pvecm add` one node at a time, and verify the cluster before and after joining |
| [tasks/verify_cluster.yml](playbooks/tasks/verify_cluster.yml) | Query `pvesh get /cluster/status --output-format json` and require the intended cluster name, exact membership and count, online members and quorum |

The joining play uses `serial: 1` and `order: sorted`. Expected membership is calculated from the seed group and the joining node's position in the sorted inventory. After each join, the play checks status from the seed, resets the SSH connection to the joiner and checks status from that host. Read-only status checks retry while the cluster converges. The create and add commands are not retried automatically.

With the default one vote per node and no quorum device, the initial cluster requires one of one votes. The intermediate two-node cluster requires both votes; the final three-node cluster requires two. The final voting configuration was verified independently from all three hosts after formation.

### Authentication

The controller connects to the hosts using the dedicated SSH key. The native join command uses the seed's HTTPS API on TCP 8006. The playbook retrieves the SHA-256 fingerprint of the seed's custom API certificate, if present, or its default node certificate over the trusted SSH connection. This fingerprint is supplied to `pvecm add` so the joiner can verify the seed's identity.

Ansible prompts for the seed's root password with hidden input and passes it to the command through standard input. The password assertion and join task use `no_log: true` to suppress normal task output. This does not remove the password from process memory or make debug logging safe. Do not store credentials in the inventory, extra variables, command-line arguments or tracked files.

The noninteractive join requires a compatible password-based API authentication flow. An interactive MFA challenge is not handled by this playbook. Keep MFA enabled where possible and use a supported interactive join procedure if required by the authentication policy. If an operator explicitly authorizes a temporary MFA exception for deployment, restrict administrative access, minimize the exception window and restore MFA immediately after the attempt, including on failure. Do not enable SSH password authentication or disable certificate verification to make joining work.

### Validation and formation procedure

Syntax, host targeting, task order, standalone preflight and check-mode rejection were tested in the homelab. The offline status-fixture tests were deferred. Runtime API authentication, status parsing, delegation and both formation playbooks subsequently passed during live deployment. The deferred fixture tests mean that the verifier's negative cases have not been exhaustively tested.

The following commands change cluster state when executed normally. The creation playbook does not prompt for confirmation. Only run them after reviewing the code, completing the manual prerequisites, verifying the local inventory and authorizing live deployment. Do not target the example inventory, limit hosts, bypass tasks, override variables or use check mode to simulate formation.

1. Verify time synchronization, system health, recovery readiness, the existing seed guest inventory, and the required Corosync, peer SSH and API connectivity. Retain independent console access and keep the dedicated controller key loaded.
2. From `ansible/`, initialize the seed:

   ```bash
   uv run --locked ansible-playbook \
     -i inventories/local/hosts.yml \
     playbooks/create_cluster.yml
   ```

   Verify the cluster identity, single-member quorum, Corosync link address, existing workloads and effective SSH configuration before proceeding.
3. Recheck the joiners' network configuration and empty guest inventories. Verify that the seed authentication flow is compatible with the join procedure. After authorizing joining, run:

   ```bash
   uv run --locked ansible-playbook \
     -i inventories/local/hosts.yml \
     playbooks/join_cluster.yml
   ```

   Enter the seed root password at the hidden prompt. The playbook expects two online members after the first join and three after the second. If an MFA exception was approved, restore and verify MFA immediately after the attempt.
4. Verify membership, quorum, Corosync links, storage, existing workloads and SSH access from all nodes. Inspect effective SSH settings, including root login, public-key authentication, password authentication and keyboard-interactive authentication. Proxmox cluster setup can affect SSH configuration.

### Post-formation checks

Cluster creation and joining can alter SSH configuration. Verify the effective configuration using `sshd -T`, retain public-key authentication, prohibit root password authentication, and disable password and keyboard-interactive authentication according to the deployment policy. Check fresh SSH connections and Ansible access before relying on the new configuration. The intended SSH baseline was verified after formation. Administrative MFA enrollment and centralized access management were handled separately during Phase 3.

For routine checks, use read-only commands with an authorized local inventory:

```bash
uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command -a "pvecm status"

uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command -a "corosync-cfgtool -s"
```

The [cluster validation record](../docs/proxmox-cluster-validation.md) describes the checks of membership, transport, distributed configuration, peer SSH, storage and guest preservation, along with controlled shutdown and recovery results. The standalone preflight is not a health check for an existing cluster.

### Failure handling

These are one-time formation playbooks, not general reconciliation or repair procedures. If a command or a subsequent check fails, inspect the actual cluster state from the seed and affected host before making any further changes. Useful read-only commands include `pvecm status`, `pvecm nodes` and `pvesh get /cluster/status --output-format json`. Keep their output and troubleshooting logs private.

A failed verification can occur after a cluster-changing command has succeeded. Do not blindly rerun either playbook, force a join, override quorum, remove cluster configuration or weaken authentication to recover. Resolve any temporary authentication exception before investigating further. Recovery from an interrupted or partial join requires a separate decision.

## Proxmox firewall automation

Ansible manages the Proxmox firewall through the native `pvesh` API. This keeps firewall settings in the cluster filesystem and avoids introducing a separate host firewall configuration manager. The implementation uses the nftables backend.

The reusable playbooks below contain the same deployment logic used in the homelab. Actual values are supplied through an ignored local inventory. The original staging and verification were tested during deployment; the added pre-activation guard and the automated mutating path have the limitations described in the validation record.

| Playbook | Responsibility |
| --- | --- |
| [configure_firewall.yml](playbooks/configure_firewall.yml) | Check cluster state and initial rule lists. Write the shared policy once through the seed, explicitly disable host enforcement and prepare management allowances. Leave backend selection unchanged. |
| [activate_firewall.yml](playbooks/activate_firewall.yml) | Select one node, verify the staged policy and cluster state, require stopped guests if the backend must change, and enable enforcement only if needed. |
| [verify_firewall.yml](playbooks/verify_firewall.yml) | Check cluster health, firewall options, service activity and expected effective nftables rules without changing configuration. |

The example inventory includes the following inputs. They must be reviewed and replaced in the ignored local inventory before using the firewall playbooks.

| Example file | Variables |
| --- | --- |
| [group_vars/proxmox.yml](inventories/example/group_vars/proxmox.yml) | Authorized workstation IPv4 /32, DROP inbound and ACCEPT outbound policies, management ports as strings |
| [host_vars/server.yml](inventories/example/host_vars/server.yml) | Seed's Tailscale interface, authorized peer IPv4 /32 and UDP transport port as a string |

The example management source belongs to the illustrative Trusted Devices network. The example overlay source uses a documentation-only IPv4 address and is not a usable Tailscale peer. Replace both with the actual authorized addresses. The staging playbook assumes a three-node cluster and a Tailscale endpoint on the seed; the other two hosts have no custom node firewall rules. This is an initial policy rather than a general firewall role for arbitrary topologies. Review and adapt the implementation if those assumptions differ. Keep actual management sources and overlay settings outside the public repository.

### Deployment sequence

The firewall is already deployed in the homelab. The following procedure is for a separately authorized new deployment, not routine operation. Use the full authorized local inventory for staging and verification, and an exact single-node limit for activation.

Before connecting to any host, inspect the illustrative inventory and check the playbook syntax from `ansible/`:

```bash
uv run --locked ansible-inventory -i inventories/example/hosts.yml --graph

for playbook in configure_firewall activate_firewall verify_firewall; do
  uv run --locked ansible-playbook \
    -i inventories/example/hosts.yml \
    "playbooks/${playbook}.yml" --syntax-check || break
done
```

These are static checks only. Do not run live tasks against the illustrative inventory.

A new deployment starts by checking the existing rule lists, network access paths, guest firewall settings and independent console access. After reviewing the actual local inventory and authorizing staging, run:

```bash
uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/configure_firewall.yml
```

Staging requires disabled datacenter enforcement and empty custom rules. It writes rules and is not idempotent; do not rerun it on an active or partially staged firewall. Review the staged rule lists and options. Confirm enforcement is disabled on each host and guest-level filtering is in the intended state before separately authorizing the global datacenter switch. The switch affects the whole cluster and remains a manual operator decision.

The initial rollout enabled enforcement on an empty host, verified connectivity and quorum, then proceeded to the next host. The host with running workloads was handled during a maintenance window. Proxmox requires guest restarts when changing firewall backends, so the workloads were stopped before the transition and the intended running workloads were restored afterward.

The single-node activation playbook requires an exact host limit, checks cluster membership and quorum, and refuses to switch backends when local guests are running or host enforcement has not been disabled. A pre-activation guard checks the staged allow rules against the expected policy before changing the node's settings. It is deliberately strict about missing, disabled, additional or unexpectedly constrained rules. The guard does not establish actual network reachability or replace an operator's review. After datacenter activation, run the activation playbook for one authorized node (the host below is the illustrative inventory name; use the corresponding local name):

```bash
uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/activate_firewall.yml --limit pve-02
```

The activation task skips a node whose backend and enforcement are already enabled. It imports the verification playbook using the same host limit. Confirm fresh access, cluster status and any restarted workloads before proceeding to the next node. Do not use variable overrides or task-selection options to bypass the safeguards. The playbook does not stop or start guests or roll back failed activation automatically.

### Verification and recovery

Run the read-only verification against the entire authorized local inventory:

```bash
uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/verify_firewall.yml
```

The verification distinguishes configured settings from the rules loaded into the kernel. Useful read-only commands, run on an authorized host, include:

```bash
pvesh get /cluster/firewall/options --output-format json
pvesh get "/nodes/$(hostname)/firewall/options" --output-format json
systemctl is-active proxmox-firewall
nft list tables
nft list chain inet proxmox-firewall cluster-in
```

Inspect the node-specific rules as applicable. Follow the configuration checks with fresh SSH and certificate-verified HTTPS connections, Corosync status and workload connectivity tests. A service being active or an expected rule being present does not establish the full effective network policy.

Keep independent console access during activation. If a host becomes inaccessible, use a reachable quorate node or its local console to disable that host's firewall enforcement through the Proxmox API and inspect the effective rules. Avoid disabling the cluster-wide firewall to resolve an isolated node problem. Do not flush the entire nftables ruleset, since other services may manage independent rules.

The staging playbook completed successfully and the manual sequential rollout was validated. The read-only verification completed across all three hosts with no changes or failures. The activation playbook also completed its no-change path before the pre-activation guard was added. The added guard's live tests and the automated mutating activation path are not established by the recorded results. See the [security validation record](../docs/proxmox-security-validation.md).

## Shared NFS library registration

The [configure_nfs_storage.yml playbook](playbooks/configure_nfs_storage.yml) registers a shared NFS library using the Proxmox storage manager. A cluster-wide storage definition is distributed through pmxcfs, so the command runs only once on the seed. Proxmox manages the mounts on each node rather than requiring separate fstab entries.

The [example group variables](inventories/example/group_vars/proxmox.yml) contain the following illustrative values. Replace them in the ignored local inventory before deployment.

| Variable | Example |
| --- | --- |
| `nfs_storage_id` | `example-library` |
| `nfs_storage_server` | `10.200.70.10` |
| `nfs_storage_export` | `/example-library` |
| `nfs_storage_options` | Empty in the example; set `vers=<server-supported-version>` in the ignored local inventory. |
| `nfs_storage_content` | List containing `iso` and `vztmpl` |

The library holds installation media and templates. VM disks and LXC root filesystems remain on local SSDs, and PBS handles workload backups. The default hard mount is retained. Set the NFS version to match the server in the local inventory. The registration prerequisite rejects an empty or incorrectly formatted version option; it does not establish protocol compatibility.

### Registration procedure

The library is already registered in the homelab. The following procedure is for a separately authorized new deployment, not routine verification or repair.

The first play requires the full three-node inventory, rejects check mode and host limits, and uses the existing cluster verifier to check membership and quorum. It validates the intended content types, NFS version option and Management route through vmbr0, then tests TCP 2049 from each host. The second play runs on the seed, requires an unused storage ID, registers the storage with `pvesm add nfs` and reads back the resulting definition.

These checks assume the documented three-node topology and Management interface. They do not establish every export permission or prevent another operator from changing the cluster between checks and registration.

From `ansible/`, inspect the example inventory and perform static checks without contacting the hosts:

```bash
uv run --locked ansible-inventory -i inventories/example/hosts.yml --graph

uv run --locked ansible-playbook \
  -i inventories/example/hosts.yml \
  playbooks/configure_nfs_storage.yml --syntax-check

uv run --locked ansible-playbook \
  -i inventories/example/hosts.yml \
  playbooks/configure_nfs_storage.yml --list-hosts

uv run --locked ansible-playbook \
  -i inventories/example/hosts.yml \
  playbooks/configure_nfs_storage.yml --list-tasks
```

Check existing storage, the intended NAS export and host permissions, network connectivity and recovery access. After replacing the illustrative values with reviewed deployment values and explicitly authorizing the change, execute the entire playbook against the local inventory:

```bash
uv run --locked ansible-playbook \
  -i inventories/local/hosts.yml \
  playbooks/configure_nfs_storage.yml
```

Do not run remote tasks against the example inventory or bypass the prerequisite tasks using limits, task selection or variable overrides. Registration is a one-time operation. The expected result is one registration change on the seed and no changes on the other hosts. If a task fails, inspect the actual storage definition and mount state before retrying; registration may have succeeded before a later error occurred. An existing storage ID is rejected rather than overwritten.

### Read-only verification

Use the following commands with the actual storage ID. The name below matches the illustrative inventory.

```bash
pvesh get /storage/example-library --output-format json-pretty
```

From the controller, query all three nodes using an authorized local inventory:

```bash
uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command \
  -a "pvesm status --storage example-library"

uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command \
  -a "findmnt --mountpoint /mnt/pve/example-library"

uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.command \
  -a "ls -ld /mnt/pve/example-library/template/iso /mnt/pve/example-library/template/cache"
```

Confirm active storage, the intended export and client addresses, and NFS read/write hard mounts using the configured protocol version. The ISO directory is `template/iso`; container templates belong in `template/cache`. Ad hoc command tasks may report CHANGED even when the commands only read state.

The homelab validation used a unique temporary directory on the expected mount, separate writes from each node, reads of every file from every node and an ownership check to verify the existing root squash mapping. Only the test files and directory were removed, and their absence was confirmed across the cluster. See the [storage validation record](../docs/proxmox-storage-validation.md) for the evidence and limitations. Do not remove the working storage definition to repeat registration tests.

## Package maintenance

Phase 3H introduced three Ansible playbooks for the existing cluster. The public versions retain the maintenance workflow and use illustrative inventory settings in place of deployment-specific storage dependencies.

| Playbook | Scope | Responsibility |
| --- | --- | --- |
| [audit_packages.yml](playbooks/audit_packages.yml) | Full cluster | Report PVE, Debian and kernel versions, APT sources and priorities, filesystem capacity and storage status. Check dpkg integrity, failed services, cluster membership and quorum. |
| [plan_updates.yml](playbooks/plan_updates.yml) | Full cluster, no limits or check mode | Import the audit, reject held packages, refresh APT indexes, simulate upgrades and reject proposed package removals or unrecognized transaction summaries. |
| [apply_updates.yml](playbooks/apply_updates.yml) | One explicitly selected node | Check target identity, stopped guests, held packages and required storage; refresh indexes, simulate and request explicit approval. Verify cluster membership before installation and check package integrity, services and firewall configuration afterward. |

### Inventory settings

Use the [example group variables](inventories/example/group_vars/proxmox.yml) as a template for the ignored local inventory. Set the actual storage IDs and PBS VM host before running maintenance.

| Variable | Purpose |
| --- | --- |
| `maintenance_local_storage_ids` | Required local storage backends on the target |
| `nfs_storage_id` | Required shared library storage |
| `maintenance_pbs_storage_id` | Required PBS storage backend |
| `maintenance_pbs_host` | Inventory hostname of the node hosting the PBS VM |

The PBS backend is exempt from the apply playbook's storage assertion on the configured PBS host. This allows for its planned shutdown during maintenance. Verify PBS before shutdown and after startup; the exemption itself does not confirm that an outage is planned.

### Execution

From `ansible/`, use the locked environment and an authorized local inventory:

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/audit_packages.yml
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/plan_updates.yml
```

Review APT sources, proposed changes, held or kept-back packages, disk capacity and storage status. The audit reports storage status but does not assert that every backend is active. Verify recent backups, console access, all three members online and quorate, package and service health, and no active guest or backup operations. Keep raw audit and package output private.

After stopping or migrating the target's guests, select one inventory hostname. The following uses an illustrative node name:

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/apply_updates.yml --limit pve-02
```

Review the new simulation and type `UPDATE pve-02` (substitute the selected hostname) only if installation is authorized. The playbook uses APT's `--no-remove` option and retains existing dpkg-managed configuration files when conflicts arise. The second guest inventory is retrieved after approval but is not asserted, and the simulation is not repeated after approval. Keep guest and package state stable, recheck stopped guests before approval and prevent concurrent maintenance. Do not bypass scope or approval checks with task selection or variable overrides.

Inspect `pveversion -v`, `uname -r`, `dpkg --audit` and `apt-get -s dist-upgrade` after installation, and review any configuration warnings. Reboots and guest state changes remain manual. A missing reboot-required marker does not rule out a necessary reboot. Maintain one node at a time, leaving the other two online; restore intended guest states and PBS access before validating the entire cluster.

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/audit_packages.yml
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/verify_firewall.yml
```

Confirm required storage is active, running versions are expected and guests have their intended states. If any step fails, stop maintenance on the remaining nodes and inspect the actual package, service, cluster and storage state before retrying. Installation may have changed the system even if a later check fails.

See the [maintenance validation record](../docs/proxmox-maintenance-validation.md) for test results and the separate PBS procedure.

## Logging and health verification

Phase 3H H7 standardized persistent system journals across the hypervisors and established a repeatable read-only infrastructure health check. PBS is not a member of the Proxmox inventory and receives the equivalent logging policy manually.

| File | Purpose |
| --- | --- |
| [configure_logging.yml](playbooks/configure_logging.yml) | Apply the journal retention drop-in and inspect service and configuration state. |
| [90-homelab-retention.conf](files/90-homelab-retention.conf) | Reusable journal policy: persistent storage, compression, 2 GiB cap, 10 GiB keep-free setting and 90-day maximum retention. |
| [verify_health.yml](playbooks/verify_health.yml) | Read-only cluster, time, systemd, storage, filesystem, thin-pool and SMART checks. |

### Inventory settings

The [example group variables](inventories/example/group_vars/proxmox.yml) and [example host variables](inventories/example/host_vars/server.yml) show the inputs. Use an ignored local inventory and replace illustrative values with verified deployment values.

| Variable | Purpose |
| --- | --- |
| `maintenance_local_storage_ids` | Required local storage backends |
| `nfs_storage_id` | Required shared library backend |
| `maintenance_pbs_storage_id` | Required PBS storage backend |
| `health_thin_pool` | LVM pool to verify, expressed as VG/LV |
| `health_nvme_device` | NVMe controller device to query with smartctl |
| `health_extra_services` | Optional host-specific services to verify; the example adds Tailscale on the emergency-access host |

The health verifier reuses the local, shared library and PBS storage identifiers from the maintenance inventory. Review the thin pool and NVMe device on each host, overriding the illustrative group values in local host variables if needed. If no explicit additional service list exists, the playbook includes Tailscale on a host with the Tailscale firewall interface variable defined.

### Journal configuration

The logging playbook requires an active journal and an existing persistent journal directory. It installs a managed drop-in with a backup on replacement and uses a notified handler to restart journald only when the file changes. Hosts are processed individually.

Review available capacity and retention requirements before deployment. The drop-in can cause historical records to be removed under the new limits; it does not guarantee a minimum retention period. Static syntax validation does not contact the hosts:

```bash
uv run --locked ansible-playbook -i inventories/example/hosts.yml playbooks/configure_logging.yml --syntax-check
uv run --locked ansible-playbook -i inventories/example/hosts.yml playbooks/verify_health.yml --syntax-check
```

On a separately authorized local deployment, preview the change on one selected host. Substitute the actual hostname for the illustrative example:

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/configure_logging.yml --limit pve-02 --check --diff
```

Check mode reports proposed changes, while the configuration and service checks read the actual current state. If the preview is approved, apply to the same host without check mode, verify the journal is active and the expected drop-in and cap are present, and proceed to the remaining nodes individually or with the playbook's serial execution. A subsequent full run should report zero changes and failures. Do not purge history just to validate retention.

PBS uses the same reusable drop-in through a separately authorized local configuration. Review its actual persistent directory and capacity, install the file under `/etc/systemd/journald.conf.d/` with root ownership and mode 0644, restart journald only if changed, and check:

```bash
systemd-analyze cat-config systemd/journald.conf
systemctl is-active systemd-journald.service
journalctl --disk-usage
journalctl --list-boots --no-pager
```

Confirm the backup API, proxy and required remote-access services remain active. Do not target PBS with the PVE playbook.

### Read-only health verification

From `ansible/`, against the full authorized local inventory:

```bash
uv run --locked ansible-playbook -i inventories/local/hosts.yml playbooks/verify_health.yml
```

The playbook requires all three members in normal execution. It imports the shared cluster verifier, collects each class of health data once per node and asserts cluster connectivity, synchronization, required services, storage availability and capacity, root usage, thin-pool data and metadata capacity, and NVMe health. It rejects check mode and a partial cluster at the initial assertion. Do not bypass that assertion through task selection or variable overrides.

Require a successful recap with no changed or failed tasks. Investigate a failed assertion using the relevant command output rather than automatically restarting services or changing storage or quorum. Keep detailed results private.

PBS is verified separately. The following cache path is illustrative; substitute the actual authorized local path before execution.

```bash
cache_mount=/mnt/datastore/example-cache

systemctl --failed --no-pager
systemctl is-active proxmox-backup.service proxmox-backup-proxy.service systemd-journald.service
timedatectl
df -hT / "$cache_mount"
findmnt -T "$cache_mount"
proxmox-backup-manager datastore list
journalctl -u proxmox-backup.service -u proxmox-backup-proxy.service \
  --since "24 hours ago" -p warning --no-pager
```

Verify the relevant remote-access service as applicable. Confirm the actual cache mount matches the intended filesystem, and review backup and verification task history separately. A local capacity check is not a remote-object verification or an independent backup.

### Native notification delivery

Inspect the SMART daemon's effective configuration and review the PVE and PBS native notification matchers. To verify the downstream local root-mail route on an authorized deployment, send clearly labeled test messages with separate operator approval:

```bash
uv run --locked ansible proxmox \
  -i inventories/local/hosts.yml \
  -m ansible.builtin.shell \
  -a 'printf "To: root\nSubject: [TEST] H7 notification from %s\n\nLocal system mail delivery test.\n" "$(hostname)" | /usr/sbin/sendmail -t'
```

This sends one message per host and does not trigger a real SMART error. Verify receipt at the approved destination. In PBS, inspect the failure matcher and its target under Configuration → Notifications and use the target's Test action. Keep destinations, raw alerts and results private. NAS and UniFi logging and native alerting require separate validation.

See the [observability validation record](../docs/observability-validation.md) and [architecture](../architecture/observability/README.md) for the successful original deployment checks and their limitations. The sanitized inventory and health-check variable substitutions require local validation before live use.

## Implementation status

The control environment, dependency lockfile, SSH authentication and remote execution have been tested in the homelab. The public inventory is illustrative and contains no live deployment configuration.

The standalone preflight, creation, sequential joining and shared verification tasks passed during the live deployment. Post-formation validation and controlled node shutdown and recovery tests also passed. The cluster is operational. Further cluster changes require separate authorization.

See the [Proxmox architecture](../architecture/proxmox/README.md) for the virtualization and cluster design and the [configuration conventions](../docs/configuration.md) for repository security and contribution requirements.
