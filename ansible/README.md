Edit the password vault file with

ansible-vault edit inventory/group_vars/nodes/vault.yml

The password protecting it is the same as the nodes' user passwords for this project

To use the password, run ansible-playbook playbooks/<playbook>.yml --ask-vault-pass. Run this from the ansible/ directory so it pulls ansible.cfg. If you depend on a hosts file at a position other than where hosts.ini is, specify that path when you run.

The Proxmox node's root password is kept in a separate vault, since it differs from the nodes' password. Create it once with

ansible-vault create --vault-id proxmox@prompt inventory/group_vars/proxmox/vault.yml

and put this line in it:

vault_proxmox_root_password: <proxmox root password>

Edit it later with ansible-vault edit --vault-id proxmox@prompt inventory/group_vars/proxmox/vault.yml. Playbooks that touch the Proxmox node (init-storage.yml) need both vault passwords:

ansible-playbook playbooks/init-storage.yml --vault-id nodes@prompt --vault-id proxmox@prompt

You'll need to install sshpass to get this setup to work. See more [here](https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-with-password-based-ssh-authentication/view)

If you're running a distro that doesn't come with sudo installed (which Ansible attempts to use by default) or python, run init-debian-targets.yml for debian-like targets, and modify as necessary per your distro.

Some connections will fail arbitrarily, just try running commands again as needed

To add Longhorn block storage, run init-longhorn.yml after k3s-clustering.yml:

ansible-playbook playbooks/init-longhorn.yml --ask-vault-pass

It checks the cluster's Kubernetes version against the Longhorn release pinned in playbooks/vars/longhorn.yml, installs the node prerequisites (open-iscsi with iscsid running, nfs-common, cryptsetup, dmsetup), installs Longhorn, and makes `longhorn` the default StorageClass. Before bumping `longhorn_version`, check the new release's Kubernetes requirement and update `longhorn_min_kubernetes_version` to match.

After running the k3s/run-deployments playbook, to see what nodes are running, run kubectl --kubeconfig /path/to/k3s_config get nodes
## Longhorn worker data disks (TODO)

The existing `init-longhorn.yml` installs Longhorn and its host prerequisites, but it does not prepare the extra worker disks or configure Longhorn to use them. After Terraform attaches a dedicated virtual disk to each worker (see [`terraform/README.md`](../terraform/README.md)):

- [ ] On `worker1`, `worker2`, and `worker3`, identify each new disk with `lsblk -f`; verify the device and size before formatting so the OS or existing data disk is not touched.
- [ ] Format each new disk with ext4 or XFS, mount it at `/mnt/longhorn-data`, and persist the mount by UUID in `/etc/fstab`. Automate this in Ansible so it survives rebuilds and remains repeatable.
- [ ] Register `/mnt/longhorn-data` as a schedulable filesystem disk in each worker's Longhorn node configuration.
- [ ] Add the `vw-storage` Longhorn node tag to each worker and the `vw-data` disk tag to each registered disk. Do not tag the master for this placement.
- [ ] Verify all three disks are schedulable and have enough capacity for one full replica each before creating the Vaultwarden claim.

The Vaultwarden-specific StorageClass, data migration, workload switch, and old NFS PVC/PV cleanup are tracked in [`k3s/deployments/kenneth/sequence.md`](../k3s/deployments/kenneth/sequence.md). Keep the old claim and PV until the Longhorn copy is verified and Vaultwarden is confirmed working; deleting storage may permanently delete its data depending on the reclaim policy.

## NFS app folders (manual setup)

Apps on the 2 TB NFS share use hand-written PVs that point at their own subfolder of `/srv/nfs/asus_nfs_2tb`. **Kubernetes does not create these folders.** If a PV's `nfs.path` doesn't exist, the pod gets stuck in `ContainerCreating` with a `mount.nfs: ... No such file or directory` error. Create the folder before applying the manifest.

Current layout:

| Folder | Used by | Owner |
|---|---|---|
| `immich/` | Immich uploads ([`k3s/immich/immich.yml`](../k3s/immich/immich.yml)) | root |
| `jellyfin/config/`, `jellyfin/media/` | Jellyfin data and media libraries ([`k3s/jellyfin/jellyfin.yml`](../k3s/jellyfin/jellyfin.yml)) | root |
| `obsidian/` | Obsidian ([`k3s/deployments/eddie.yml`](../k3s/deployments/eddie.yml)) | 1000:1000 |
| `navidrome/` | Navidrome data ([`k3s/deployments/Navidrome/navidrome.yml`](../k3s/deployments/Navidrome/navidrome.yml)) | 1000:1000 |
| `music/` | Navidrome music library (read-only in the pod) | 1000:1000 |

Checklist for adding a new app on the share:

- [ ] Pick a folder name for the app. Never point a PV at the share root: every app would see every other app's files. That is how Jellyfin ended up scanning its own data directory and Immich's uploads, which caused a crash loop.
- [ ] Create the folder, owned by the UID/GID the container runs as (`PUID`/`PGID` or `securityContext.runAsUser`). Either SSH to the storage VM (192.168.1.158):
  ```sh
  sudo mkdir -p /srv/nfs/asus_nfs_2tb/<app>
  sudo chown 1000:1000 /srv/nfs/asus_nfs_2tb/<app>
  ```
  or run a one-off pod from your machine:
  ```sh
  kubectl --kubeconfig k3s/k3s_config -n 344-group-project run nfs-mkdir --rm -i --restart=Never --image=busybox:1.36.1 \
    --overrides='{"spec":{"volumes":[{"name":"share","nfs":{"server":"192.168.1.158","path":"/srv/nfs/asus_nfs_2tb"}}],"containers":[{"name":"nfs-mkdir","image":"busybox:1.36.1","command":["sh","-c","mkdir -p /share/<app> && chown 1000:1000 /share/<app> && ls -lan /share"],"volumeMounts":[{"name":"share","mountPath":"/share"}]}]}}'
  ```
- [ ] In the PV, set `nfs.path` to the folder, plus `persistentVolumeReclaimPolicy: Retain`, `storageClassName: ""` and `mountOptions: [nfsvers=4.1]`.
- [ ] In the PVC, set `storageClassName: ""` and `volumeName: <the PV's name>`. Without `volumeName`, the claim can bind to any free static PV that happens to fit.
- [ ] Create any Secrets the Deployment references (`envFrom`/`secretKeyRef`) before applying. Otherwise the pod fails with `CreateContainerConfigError`. Don't commit real secret values.
- [ ] Apply the manifest, then check `kubectl get pvc` shows `Bound` and the pod becomes `Ready`. Large images (Obsidian is about 1.3 GB) can take several minutes to pull the first time.
- [ ] Add the folder to the table above.

To move or rename an app's folder later: scale the app to 0, `mv` the folder on the share (a rename, so no data is copied), delete and recreate the PVC and PV with the new `nfs.path` (a PV's path can't be edited in place; `Retain` keeps the files), then scale back up.

> **Future: switch to `csi-driver-nfs`.** Installing [csi-driver-nfs](https://github.com/kubernetes-csi/csi-driver-nfs) (one Helm chart) with a StorageClass pointing at `192.168.1.158:/srv/nfs/asus_nfs_2tb` would replace most of this checklist. Apps would just request a PVC with that StorageClass, and the driver creates a separate folder per claim automatically, the same way Longhorn already works. Set `reclaimPolicy: Retain` on the StorageClass; the driver's default `Delete` really does delete the folder when its PVC is removed. Existing apps can keep their static PVs until they're migrated.
