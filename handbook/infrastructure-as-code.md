# Infrastructure as code

> **Outline, not written yet.** What this page should cover, what our research platform does today, and where to read more. The opinions still have to be written.

## What this should cover

- Why infrastructure belongs in Git: reproducible, reviewable, and easy to rebuild after something breaks
- Declarative versus imperative: describing the end state instead of the steps
- The levels of the stack and the tool for each:
  - provisioning machines, networks and DNS: [OpenTofu](https://opentofu.org/) or [Terraform](https://developer.hashicorp.com/terraform), [Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) on Azure
  - configuring a server: [Ansible](https://docs.ansible.com/)
  - running services: [Docker Compose](https://docs.docker.com/compose/), and [Kubernetes](https://kubernetes.io/docs/concepts/overview/) when one server is no longer enough
- Environments: local, staging and production, and keeping them alike
- Secrets in infrastructure code, and keeping them out of Git
- Private networking with [Tailscale](https://tailscale.com/kb/1151/what-is-tailscale), and exposing services through a tunnel instead of open ports ([Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/))
- Deploying from CI: [GitOps](https://opengitops.dev/) and when it is worth it

## What our research platform does today

- Docker Compose files per environment: `compose.yml` for the stack, `compose.override.yml` for local development, and separate files for Traefik and for Cloudflare
- `cloudflared` runs on the server outside Compose and forwards public traffic to services bound to localhost (`deployment.md`)
- GitHub Actions workflows for deploying to staging and production, and a deploy script on the server (`scripts/server/deploy-from-server.sh`)
- No provisioning tool yet: the server itself is set up by hand

## Resources

- [Docker Compose documentation](https://docs.docker.com/compose/)
- [OpenTofu documentation](https://opentofu.org/docs/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [The Twelve-Factor App](https://12factor.net/)

---

[Back to the levels](../README.md#the-levels)
