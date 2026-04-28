# Syncthing Hub-and-Spoke Deployment

Ansible project for deploying Syncthing in a hub-and-spoke topology where one
server sends data to many clients. Clients receive only and do not know about
each other.

## Topology

```
                ┌──────────┐
                │  Server  │  sendonly
                └────┬─────┘
           ┌─────────┼─────────┐
           ▼         ▼         ▼
       ┌───────┐ ┌───────┐ ┌───────┐
       │Client1│ │Client2│ │Client3│  receiveonly
       └───────┘ └───────┘ └───────┘
```

## Privacy

All public discovery, relays, NAT traversal, usage reporting, and crash
reporting are disabled. Only local LAN announce is left enabled.

## Quick Start

1. Install the required Ansible collections:

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

2. Copy the example inventory and edit it:

   ```bash
   cp inventory/hosts.yml.example inventory/hosts.yml
   vim inventory/hosts.yml
   ```

3. Set your API key (use Ansible Vault for production):

   ```bash
   ansible-vault edit group_vars/all.yml
   ```

4. Define shared folders in `group_vars/all.yml`:

   ```yaml
   syncthing_folders:
     - id: "shared-data"
       label: "Shared Data"
       server_path: "/srv/syncthing/shared-data"
       client_path: "/opt/syncthing/shared-data"
       include_paths:
         - "documents"
         - "photos/2025"
   ```

5. Run the playbook:

   ```bash
   ansible-playbook -i inventory/hosts.yml playbook.yml
   ```

## Variables

### Global (`group_vars/all.yml`)

| Variable                    | Default                        | Description                          |
|-----------------------------|--------------------------------|--------------------------------------|
| `syncthing_user`            | `syncthing`                    | System user that runs Syncthing      |
| `syncthing_gui_address`     | `127.0.0.1:8384`               | GUI listen address                   |
| `syncthing_listen_address`  | `tcp://:22000`                 | Syncthing protocol listen address    |
| `syncthing_api_key`         | `CHANGE-ME-PUT-IN-VAULT`       | API key for the GUI (vault this!)    |
| `syncthing_folders`         | *(see example)*                | List of folder definitions           |

Each folder definition supports an optional `include_paths` list. When set,
the role manages a root `.stignore` file that syncs only those relative
subpaths and ignores everything else in that shared folder.

```yaml
syncthing_folders:
  - id: "shared-data"
    label: "Shared Data"
    server_path: "/srv/syncthing/shared-data"
    client_path: "/opt/syncthing/shared-data"
    include_paths:
      - "documents"
      - "photos/2025"
```

This renders rules equivalent to:

```text
!/documents
!/documents/**
!/photos
!/photos/2025
!/photos/2025/**
*
```

Syncthing applies ignore rules from `.stignore` in the shared folder root; the
role writes the same allowlist on both server and clients so paths outside the
allowlist are ignored everywhere.

### Windows Notes

- Windows hosts are supported for both the sender and receivers.
- The roles install Syncthing with Chocolatey on Windows and manage a Windows
  service named `Syncthing`.
- The default Windows config directory is `C:\ProgramData\Syncthing`.
- By default the Windows service runs as `LocalSystem`. Override
  `syncthing_windows_service_username` and
  `syncthing_windows_service_password` if you need a different service account.
- Ensure the Windows service account can read and write the folders you assign
  to Syncthing.

### Per-Client Overrides (`host_vars/<client>.yml`)

A client can override the destination path for any folder:

```yaml
syncthing_client_folder_paths:
  shared-data: "/custom/path/shared-data"
```

If not set, the `client_path` from the folder definition is used.

Windows receivers can use the same override with a Windows path:

```yaml
syncthing_client_folder_paths:
  shared-data: "C:\\Syncthing\\shared-data"
```

### Per-Server Overrides (`host_vars/<server>.yml`)

The sender can override its source path for any folder:

```yaml
syncthing_server_folder_paths:
  shared-data: "C:\\Syncthing\\shared-data"
```

If not set, the `server_path` from the folder definition is used.

## Adding a New Client

1. Add the host to `inventory/hosts.yml` under `syncthing_clients`.
2. Optionally create `host_vars/<hostname>.yml` with path overrides.
3. Re-run the playbook — the server config is updated to include the new
   client, and the client is configured to talk to the server.

## Roles

- **`syncthing_base`** — Installs Syncthing, creates the Linux system user when
  needed, generates keys, collects device ID.
- **`syncthing_server`** — Templates server config (sendonly folders, all
  client devices).
- **`syncthing_client`** — Templates client config (receiveonly folders, server
  device only).

## Services

Linux uses the `syncthing@.service` template unit shipped with the package. The
service runs as the configured user (default: `syncthing`). Configuration lives
at `~/.local/state/syncthing/`.

Windows uses a `Syncthing` service created by Ansible. It runs Syncthing with a
fixed `--home` directory so key generation, config templating, and service
execution all use the same configuration path.
