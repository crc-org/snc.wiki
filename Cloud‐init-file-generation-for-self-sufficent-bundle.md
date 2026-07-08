# Generating cloud-init for self sufficient bundle

A step-by-step runbook for generating the cloud-init `user-data` file used to bootstrap an OpenShift Local instance

The guest VM runs CoreOS (the `core` user, systemd services, and `/opt/crc/` layout all assume this).

---

## Prerequisites

Two things must be in place before generating cloud-init: an SSH keypair and a loaded pull secret.

### 1. Set environment variables

| Variable | Required | Description |
|---|---|---|
| `PULL_SECRET_PATH` | Yes | Absolute path to your Red Hat pull secret JSON file |
| `PASS_KUBEADMIN` | No | Kubeadmin password (defaults to `P@sskub3admin`) |
| `PASS_DEVELOPER` | No | Developer password (defaults to `P@ssd3v3loper`) |

### 2. Generate a temporary SSH keypair

A 4096-bit RSA keypair is generated in the current working directory:

```
id_rsa_temp      # private key
id_rsa_temp.pub  # public key
```

The command run under the hood:

```bash
ssh-keygen -t rsa -b 4096 -f ./id_rsa_temp -N "" -C "crc-macadam-ci"
```

Any existing `id_rsa_temp` / `id_rsa_temp.pub` in the working directory is deleted first.

### 3. Load resources into memory

Before generation can proceed, two values are read from disk:

| Value | Source | Stored as |
|---|---|---|
| Public key contents | `id_rsa_temp.pub` (from step 2) | `state['pub_key']` |
| Pull secret contents | File at `PULL_SECRET_PATH` | `state['pull_secret']` |

Both are stripped of leading/trailing whitespace. If either file is missing, the script aborts.

---

## cloud-init generation

The script writes a single file called `user-data` in the current working directory. Any existing `user-data` file is deleted first.

The file is a standard `#cloud-config` YAML document with two top-level directives: `runcmd` and `write_files`.

All values are injected as **plaintext** — no base64 encoding is used anywhere in this cloud-init file.

### Sample `user-data` file

```yaml
#cloud-config
runcmd:
  - mount -o remount,rw /sysroot
  - xfs_growfs /sysroot
  - systemctl enable --now kubelet
  - echo "{{ .PublicIP }}" > /opt/crc/eip   <= This should be floating IP
  - chmod 0644 /opt/crc/eip
write_files:
- path: /home/core/.ssh/authorized_keys
  content: '<SSH_PUBLIC_KEY>'
  owner: core
  permissions: '0600'
- path: /opt/crc/id_rsa.pub
  content: '<SSH_PUBLIC_KEY>'
  owner: root:root
  permissions: '0644'
- path: /etc/sysconfig/crc-env
  content: |
    CRC_SELF_SUFFICIENT=1
    CRC_NETWORK_MODE_USER=0
  owner: root:root
  permissions: '0644'
- path: /opt/crc/pull-secret
  content: |
    <PULL_SECRET_JSON>
  permissions: '0644'
- path: /opt/crc/pass_kubeadmin
  content: '<KUBEADMIN_PASSWORD>'
  permissions: '0644'
- path: /opt/crc/pass_developer
  content: '<DEVELOPER_PASSWORD>'
  permissions: '0644'
```

### Placeholder reference

| Placeholder | Format | Encoding | Source |
|---|---|---|---|
| `<SSH_PUBLIC_KEY>` | Single-line SSH public key (e.g. `ssh-rsa AAAA... crc-macadam-ci`) | Plaintext | Contents of `id_rsa_temp.pub` |
| `<PULL_SECRET_JSON>` | Multi-line JSON object | Plaintext | Contents of the file at `PULL_SECRET_PATH` |
| `<KUBEADMIN_PASSWORD>` | String | Plaintext | `PASS_KUBEADMIN` env var or default `P@sskub3admin` |
| `<DEVELOPER_PASSWORD>` | String | Plaintext | `PASS_DEVELOPER` env var or default `P@ssd3v3loper` |

---

### Kubeadmin password — `/opt/crc/pass_kubeadmin`

Password for the `kubeadmin` cluster-admin account. Written in plaintext as a single-line string.

### Developer password — `/opt/crc/pass_developer`

Password for the `developer` user account. Written in plaintext as a single-line string.

---

## Output

After this step completes you will have a `user-data` file in your working directory. This file is passed to cloud provider during VM creation.

## Security notes

- The kubeadmin and developer passwords are written to the VM disk in plaintext. These are local-only credentials for a disposable test cluster — do not reuse them for any other purpose.
- The pull secret is also stored in plaintext on the VM. Treat the `user-data` file and the running VM image as sensitive.
- The generated SSH private key (`id_rsa_temp`) grants root-equivalent access to the VM. Do not commit it to version control.
