# Infrastructure as code

## What infrastructure as code is

Your code always runs on something: a server, a database, a storage bucket, a DNS record that points your domain at the server, a network rule that decides who can reach it. All of that together is your infrastructure.

You can set up infrastructure by hand. You log into a cloud portal, click "create database", choose a size, type a name, and click through a few more screens. That works, once. Infrastructure as code (IaC) means you do the same thing by describing your infrastructure in files instead, and letting a tool create it from those files. The files live in Git, next to your application code, and go through pull requests like any other change.

Some of the tools you will see:

- **[Terraform](https://developer.hashicorp.com/terraform)** and its open-source fork **[OpenTofu](https://opentofu.org/)**, which work with almost every cloud provider and many other services
- **[Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)**, Microsoft's language for Azure
- **[Docker Compose](https://docs.docker.com/compose/)**, which describes which containers run together on one machine
- **[Kubernetes](https://kubernetes.io/docs/concepts/overview/)** manifests, which describe services running across many machines

## Why it matters

The rule I keep: if it runs in production and it is not in Git, it does not really exist. That sounds dramatic, so here is why:

- **You can rebuild everything.** Servers die, cloud accounts get mixed up, and sometimes you need to move to another provider. With the infrastructure in files, you run them again and get the same setup. Without them, you are trying to remember which 40 settings you clicked six months ago.
- **Changes get reviewed.** A firewall rule or a change in database size goes through a pull request, where someone else can ask "why?" before it happens. A click in a portal is reviewed by nobody.
- **The files are the documentation.** What is running is exactly what is in the repository. You never have to ask the one person who set it up, who might have left the committee by then.
- **Environments stay alike.** A staging and a production environment built from the same files, with different parameters, actually behave the same. That means testing on staging tells you something about production.

## Declarative: describe the result, not the steps

Most IaC tools are declarative. You do not write the steps to get there ("create a database, then set its size, then add a user"); you describe the end state ("there is a database of this size, with this user"). The tool compares that description with what currently exists, and works out what to create, change or leave alone.

That gives you the most important property of IaC: running it twice gives the same result as running it once. This is called idempotency, the same idea as in [Databases](databases.md#idempotency-safe-to-repeat). It is what makes it safe to run your infrastructure files on every change from CI: if nothing changed, nothing happens.

A script with ten cloud CLI commands in a row is not the same thing, even though it is also code. It works the first time. The second time, it fails halfway because the database already exists, and now your infrastructure is in a state that is half old and half new.

## Which tool for which layer

Infrastructure has layers, and each layer has its own tools:

| Layer | What it covers | Tools |
|---|---|---|
| Provisioning | Creating machines, managed databases, networks, DNS, storage | OpenTofu or Terraform, Bicep on Azure |
| Configuration | What is installed and set up on a server | [Ansible](https://docs.ansible.com/), or a container image so there is nothing left to configure |
| Running services | Which containers run, and how they talk to each other | Docker Compose, Kubernetes |

Do not start with Kubernetes. It is built for many services across many machines, with automatic scaling and recovery, and it brings a lot of concepts and moving parts with it. For a student project, one server running Docker Compose goes a very long way, and you will understand every part of it.

Which provisioning tool to pick mostly depends on your cloud. On Azure, Bicep is first-party, so it supports new features immediately and reads well. If you are not tied to one cloud, OpenTofu is the safer choice, because the same tool and the same skills work everywhere. The ideas in this guide are the same for all of them.

## What a good infrastructure file looks like

The same things that make Python readable make infrastructure files readable: clear names, typed parameters, and explaining why. Here is a small Bicep file:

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

A few habits, and why:

- **Start every file with what it creates, and what it deliberately does not.** Infrastructure is spread over several files, and the first question anyone has is "where is X defined?"
- **Give every parameter a description.** Parameters are the values someone will want to change later. The description is where you explain what changing it affects.
- **Derive names instead of typing them.** One `name` parameter, and every resource name is built from it. Then you can always tell which database belongs to which app, and two environments never collide.
- **Write down why you chose a number.** A database size, a connection limit, a retention period: the reason behind it ("enough for 30 days of debugging, longer costs more") is exactly what someone needs before changing it, and it is not visible in the number itself.
- **Alerts are infrastructure too.** "Tell us when the database disk is 70% full" belongs in the same file as the database, so a new database never goes live without it. See [Telemetry](telemetry.md#alerts).

## Docker Compose is infrastructure as code too

For most projects in this committee, Docker Compose is all the infrastructure you need, so treat the compose file with the same care:

```yaml
services:
  db:
    image: postgres:18.1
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

- **Pin exact image versions.** `postgres:latest` or even `postgres:18` can point to a different image next month, and then rebuilding the same file gives you a different setup. Pin at least the patch version, like `18.1`. A tag can still be moved by the publisher, so for a setup that should never change underneath you, pin the image digest (`postgres:18.1@sha256:...`), which always refers to exactly the same image.
- **Use health checks and `depends_on` conditions.** Without them, the backend starts the moment the database container starts, before Postgres is ready to accept connections, and fails on its first query.
- **Keep data in named volumes.** A container is meant to be thrown away and recreated. If the database files live inside the container, recreating it deletes your data.
- **One base file, small overrides per environment.** A `compose.yml` with everything shared and a small file per environment on top of it, instead of copies of the whole file that slowly drift apart. Be careful with the name `compose.override.yml`: Docker Compose [loads it automatically](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/) whenever you run `docker compose` without `-f`. That is convenient on your laptop, and dangerous on a server, where a plain `docker compose up` would quietly apply your local development settings to production. So on servers, always list the files explicitly, like `docker compose -f compose.yml -f compose.prod.yml up -d`, or give the development file its own name, like `compose.dev.yml`, so it is only ever used when you ask for it.

## Deploying from CI

Deploy infrastructure the same way you deploy code: from a GitHub Actions workflow on `main`, not from your laptop. On a laptop, it depends on which branch you had checked out, which local changes you forgot about, and which credentials happen to be logged in. From CI, every deployment comes from a reviewed commit, and there is a log of what ran.

The question is how CI gets access to your cloud. The old way is to create a long-lived cloud key and store it as a GitHub secret. That key gives access to your whole infrastructure, never expires, and sits in a place many people can configure. The better way is [OIDC](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect): your cloud trusts GitHub to say which repository and branch a workflow runs from, and gives that workflow a token that is only valid for a few minutes. There is no key to leak.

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

The order of a deployment matters too. Prepare everything first: update the infrastructure, back up the database, run the database migrations. Only then switch traffic to the new version. If any of the preparation fails, users are still on the old version and nothing is broken. If you switch first and migrate after, a failed migration means a broken app for everyone.

## Secrets and networking

Secrets do not go in infrastructure files either, for the same reasons they do not go anywhere else in Git. Your files declare that a secret exists and where the app reads it from; the value itself lives in a secret store. See [Authentication](authentication.md#secrets).

Every open port on a server is a door someone on the internet can try. Two tools help you keep them closed:

- **[Tailscale](https://tailscale.com/kb/1151/what-is-tailscale)** puts your own devices and servers on a private network. You reach your server over that network, with a stable address, and the server does not need an SSH port open to the whole internet.
- **A tunnel like [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/)** exposes a web app without opening ports at all: the server makes an outgoing connection to Cloudflare, and Cloudflare sends your users' traffic through it.

## Our research platform

What is in code today: Docker Compose files per environment (`compose.yml` for the stack, `compose.override.yml` for local development, and separate files for Traefik and Cloudflare), and `cloudflared` on the server, forwarding public traffic to services that only listen on localhost.

What is not: the server itself was set up by hand, and deploying means logging in and running a script there. If the server dies, rebuilding it means following `deployment.md` step by step. Turning that document into code would be a good first project for anyone who wants to learn this.

## Further reading

- [The Twelve-Factor App](https://12factor.net/), especially config, backing services and dev/prod parity
- [OpenTofu documentation](https://opentofu.org/docs/)
- [Bicep documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Docker Compose documentation](https://docs.docker.com/compose/)

---

[Back to the levels](../README.md#the-levels)
