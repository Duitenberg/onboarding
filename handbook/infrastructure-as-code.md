# Infrastructure as code

Your code runs somewhere: a server, a database, a DNS record, a storage bucket, the network between them. That is your infrastructure. Infrastructure as code (IaC) means you describe all of it in files, in Git, instead of clicking it together in a web portal.

The rule I keep: if it runs in production and it is not in Git, it does not really exist. Nobody can review it, nobody can rebuild it when it breaks, and in half a year nobody remembers why that one setting is different. Including you.

This helps you in a few different ways:

- **You can rebuild everything.** A server dies, a region goes down, you move to another provider: you run the same files again.
- **Changes get reviewed.** A firewall rule or a database size goes through a pull request, like any other code.
- **The files are the documentation.** What is running is exactly what is in the repository, not what someone remembers.
- **Environments stay alike.** Staging and production come from the same files with different parameters, so a test on staging actually tells you something.

## Declarative, not step by step

Most IaC tools are declarative. You describe the end state ("there is a Postgres server of this size, with these databases"), and the tool works out what to create, change or leave alone. Running it twice gives the same result as running it once. That property is called idempotency, and it is the thing that makes IaC safe to run from CI.

A script with ten `az` or `aws` commands is not the same thing. It works the first time, and the second time it fails halfway because the resource already exists.

## Which tool for which layer

There are a few layers, and each has its own tools:

| Layer | What it covers | Tools |
|---|---|---|
| Provisioning | Machines, managed databases, networks, DNS, storage | [OpenTofu](https://opentofu.org/) or [Terraform](https://developer.hashicorp.com/terraform), [Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) on Azure |
| Configuration | What is installed and set up on a server | [Ansible](https://docs.ansible.com/), or a container image so there is nothing to configure |
| Running services | Which containers run, how they talk to each other | [Docker Compose](https://docs.docker.com/compose/), [Kubernetes](https://kubernetes.io/docs/concepts/overview/) when one server is not enough |

Do not start with Kubernetes. For a student project, one server with Docker Compose goes a very long way. Kubernetes is great when you actually have many services across many machines, and a lot of extra work when you do not.

On Azure I use Bicep, because it is first-party and reads well. If you are not tied to one cloud, OpenTofu (the open-source fork of Terraform) is the safer bet. The ideas are the same in all of them.

## What a good infrastructure file looks like

The same things that make Python readable make IaC readable: clear names, typed parameters, and a short explanation of why. I always start a file with a comment on what it provisions and what it deliberately does not, and every parameter gets a description.

```bicep
// Shared resources for the research platform: one log workspace for all services.
// Per-service resources live in their own files and reference the outputs below.

@description('Short name used to derive every resource name, e.g. research -> log-research.')
param name string = 'research'

@description('Azure region. Defaults to the resource group location.')
param location string = resourceGroup().location

@description('Days to keep logs. Longer retention costs more per GB.')
param logRetentionDays int = 30

resource logs 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: 'log-${name}'
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: logRetentionDays
  }
}

output logWorkspaceId string = logs.id
```

A few habits I keep:

- **Derive names, do not type them.** One parameter, and every resource name is built from it. Then you never have to guess which database belongs to which app.
- **Write down the numbers you chose and why.** A database size, a connection limit, a retention period: put the reason in the description. Those are exactly the values someone will want to change later without knowing what they affect.
- **Alerts are infrastructure too.** "Tell me when the database disk is 70% full" belongs in the same file as the database.

## Docker Compose is infrastructure as code too

For most projects in this committee, Compose is all you need. Treat the compose file with the same care:

```yaml
services:
  db:
    image: postgres:18
    env_file: .env
    volumes:
      - app-db-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER}"]
      interval: 10s
      retries: 5

  backend:
    build: ./backend
    env_file: .env
    depends_on:
      db:
        condition: service_healthy

volumes:
  app-db-data:
```

- Pin your image versions, so a rebuild next month gives the same thing.
- Use health checks and `depends_on` conditions, so the backend does not start against a database that is still booting.
- Keep data in named volumes, so recreating a container does not delete your database.
- Use one base file and small override files per environment (`compose.override.yml` for local development), instead of copies that drift apart.

## Deploying from CI

I deploy infrastructure the same way I deploy code: from a GitHub Actions workflow on `main`, never from my laptop. Two things make that safe.

**No long-lived cloud keys in GitHub.** Use [OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect): the workflow proves to your cloud who it is, and gets a short-lived token. There is no key to leak.

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v5
  - uses: azure/login@v2
    with:
      client-id: ${{ vars.AZURE_CLIENT_ID }}
      tenant-id: ${{ vars.AZURE_TENANT_ID }}
      subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
  - run: az deployment group create --resource-group rg-research --template-file iac/main.bicep
```

**Prepare first, switch last.** A deployment is not one step. Create or update the infrastructure, back up the database, run the migrations, and only then point traffic at the new version. If anything before the switch fails, users are still on the old version and nothing is broken.

## Secrets and private networking

Secrets do not go in infrastructure files either. Your files declare that a secret exists and where it is read from; the value lives in a secret store. See [Authentication](authentication.md#secrets).

Do not open ports you do not need. Two things I like:

- [Tailscale](https://tailscale.com/kb/1151/what-is-tailscale) for reaching your own servers over a private network, with a stable address and no open SSH port to the internet.
- A tunnel like [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/) for exposing a web app: the server connects out to Cloudflare, so nothing on the server has to accept connections from the internet.

## Our research platform

Honestly, this is the part of our platform I would do differently today. What is in code:

- Docker Compose files per environment: `compose.yml` for the stack, `compose.override.yml` for local development, and separate files for Traefik and for Cloudflare
- `cloudflared` on the server, forwarding public traffic to services that only listen on localhost
- a deploy script on the server that pulls the latest code and rebuilds the stack

What is not: the server itself was set up by hand, and deploying means logging in and running that script. The repository also has GitHub Actions deploy workflows from the template, but they do not match the current server setup. If the server dies, rebuilding it means following `deployment.md` step by step. A good first contribution for anyone who wants to learn this: turn that document into code.

## Further reading

- [The Twelve-Factor App](https://12factor.net/), especially config, backing services and dev/prod parity
- [OpenTofu documentation](https://opentofu.org/docs/)
- [Bicep documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Docker Compose documentation](https://docs.docker.com/compose/)

---

[Back to the levels](../README.md#the-levels)
