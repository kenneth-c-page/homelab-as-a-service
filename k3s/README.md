After running the ansible playbook run-deployments, you will have to add the certmanager certificate to your trusted certificates by using the following command.

kubectl --kubeconfig ./k3s/k3s_config -n cert-manager get secret root-secret \
  -o jsonpath='{.data.tls\.crt}' | base64 -D > ./root-ca.crt

>[!note]
> For later documentation/IaC, to use longhorn, in each vm, add harddisk from lvm, format as ext4 and mount at a dedicated path, add mount to etc/fstab using uuid
> Will need this when using ansible on proxmox nodes or via terraform

## Authentik, Pi-hole and website

Each has its own directory; apply the files in the order shown in the first file's header.

- [authentik/](apps/authentik/): `authentik-data.yml` → `authentik-db.yml` → `authentik-app.yml`. UI on port 9000 of any node.
- [pihole/](apps/pihole/): `pihole-data.yml` → `unbound.yml` → `pihole-app.yml`. Admin UI on port 6789 of any node.
- [website/](apps/website/): `website-app.yml`, with the Astro source in [website/](../website/) at the repo root. Port 9876 of any node. The image is built by `.github/workflows/website-image.yml`; see [website/k3s-image.md](../website/k3s-image.md).
- Authentik and Pi-hole share the `homelab-secrets` Secret; create it first. See [backbone/homelab-secrets.md](backbone/homelab-secrets.md).

The old combined manifest's migration and Traefik-ingress notes are kept in [legacy/lucas/](../legacy/lucas/).

344 Project

Networking Services | K3s
https://docs.k3s.io/networking/networking-services

Persistent Volumes | Kubernetes
https://kubernetes.io/docs/concepts/storage/persistent-volumes/

local-path-provisioner/examples/pod-with-local-volume/pod.yaml at master · rancher/local-path-provisioner
https://github.com/rancher/local-path-provisioner/blob/master/examples/pod-with-local-volume/pod.yaml

Deploy Vaultwarden on Thalassa Cloud Kubernetes – Thalassa Cloud
https://docs.thalassa.cloud/docs/kubernetes/guides/apps/deploy-vaultwarden/

dani-garcia/vaultwarden: Unofficial Bitwarden compatible server written in Rust, formerly known as bitwarden_rs
https://github.com/dani-garcia/vaultwarden

vaultwarden/.env.template at main · dani-garcia/vaultwarden
https://github.com/dani-garcia/vaultwarden/blob/main/.env.template

Service | Kubernetes
https://kubernetes.io/docs/concepts/services-networking/service/

Ingress | Kubernetes
https://kubernetes.io/docs/concepts/services-networking/ingress/

kubectl apply - cert-manager Documentation
https://cert-manager.io/docs/installation/kubectl/

Annotated Ingress resource - cert-manager Documentation
https://cert-manager.io/docs/usage/ingress/

SelfSigned - cert-manager Documentation
https://cert-manager.io/docs/configuration/selfsigned/

SelfSigned - cert-manager Documentation
https://cert-manager.io/docs/configuration/selfsigned/#bootstrapping-ca-issuers

