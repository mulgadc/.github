<p align="center">
  <a href="https://mulgadc.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mulgadc/.github/main/mulga-logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mulgadc/.github/main/mulga-logo-light.svg">
      <img alt="Mulga" src="https://raw.githubusercontent.com/mulgadc/.github/main/mulga-logo-light.svg" width="260">
    </picture>
  </a>
</p>

<h1 align="center">AWS-compatible infrastructure. On your hardware.</h1>

<p align="center">
  <a href="https://github.com/mulgadc/spinifex"><img alt="Spinifex" src="https://img.shields.io/badge/Spinifex-open%20source-EE4B12"></a>
  <a href="https://github.com/mulgadc/spinifex/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/mulgadc/spinifex?color=15191E&labelColor=15191E"></a>
  <a href="https://github.com/mulgadc/spinifex"><img alt="Written in Go" src="https://img.shields.io/badge/built%20in-Go-15191E"></a>
  <a href="https://github.com/mulgadc/spinifex/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-AGPL--3.0-15191E"></a>
  <a href="https://docs.mulgadc.com"><img alt="Docs" src="https://img.shields.io/badge/docs-docs.mulgadc.com-15191E"></a>
  <a href="https://mulgadc.com"><img alt="Website" src="https://img.shields.io/badge/web-mulgadc.com-15191E"></a>
  <a href="https://www.linkedin.com/company/mulga-defense-corporation/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Mulga-0A66C2"></a>
</p>

---

## Your software was built for AWS. That doesn't mean you're stuck in AWS.

Mulga builds **[Spinifex](https://github.com/mulgadc/spinifex)**: an open-source, AWS-compatible cloud that runs on infrastructure **you** control.

Point the AWS CLI somewhere else and keep going. EC2, EBS, S3, VPC, IAM, EKS — the services your code already calls, running on your own racks, on a partner Neocloud, or on a box at the edge with no link home. Same APIs. Same SDKs. Same Terraform.

**Repoint, don't re-platform.**

```console
$ aws configure set endpoint_url https://your-spinifex-node:9999

# Launch a VM
$ aws ec2 run-instances \
    --image-id ami-b22fd83de2d0eecf6 \
    --instance-type t3.micro \
    --subnet-id subnet-7aef6054a93e651b9
{ "InstanceId": "i-b1415da02b539f127", "State": { "Name": "pending" } }

# Make a bucket, put data in it
$ aws s3 mb s3://model-weights --endpoint-url=https://your-spinifex-node:8443
make_bucket: model-weights
$ aws s3 cp ./dataset.tar.gz s3://model-weights/ --endpoint-url=https://your-spinifex-node:8443
upload: ./dataset.tar.gz to s3://model-weights/dataset.tar.gz

# Stand up Kubernetes
$ aws eks create-cluster --name demo \
    --role-arn arn:aws:iam::000000000000:role/eks-cluster-role \
    --resources-vpc-config subnetIds=subnet-7aef6054a93e651b9,endpointPublicAccess=true \
    --access-config authenticationMode=API \
    --kubernetes-version 1.32
$ aws eks create-nodegroup --cluster-name demo --nodegroup-name default \
    --node-role-arn arn:aws:iam::000000000000:role/eks-node-role \
    --subnets subnet-7aef6054a93e651b9 \
    --scaling-config minSize=1,maxSize=3,desiredSize=2 \
    --instance-types t3.medium

# Point kubectl at it and go
$ aws eks update-kubeconfig --name demo
$ kubectl get nodes
NAME             STATUS   ROLES    AGE   VERSION
ip-172-31-0-11   Ready    <none>   48s   v1.32.0
ip-172-31-0-12   Ready    <none>   45s   v1.32.0

$ kubectl create deployment hello --image=nginxdemos/hello --replicas=2
deployment.apps/hello created
```

**No AWS account. No internet required.** That's a real VM, a real bucket, and a conformant Kubernetes cluster — all running on hardware in your own rack. Not a mock, not an emulator, not a recording.

<sub>Object storage answers on its own endpoint (<code>:8443</code>) — set it once in your AWS profile with <code>addressing_style = path</code> and drop the flag. The EKS steps assume the two IAM roles EKS expects (cluster + node) already exist. Full walkthrough at <a href="https://docs.mulgadc.com/docs/eks">docs.mulgadc.com/docs/eks</a>.</sub>

---

## What makes it different

Most "AWS alternatives" hand you a rewrite, or wrap an API and call it a cloud. We went and built the parts that are actually hard — the distributed object store, the block layer, the compute fabric — because that depth is the only reason your software runs **unchanged** instead of rewritten.

- **Real compute, not emulation.** QEMU instances with direct hardware access. Bare-metal performance, EC2 semantics.
- **Zero cloud dependency.** No phone-home. No external control plane. Pull the network cable and it keeps running.
- **One platform, three shapes.** Neocloud, on-premise, edge. Same surface on top of all of them.
- **Open core, no next lock-in.** AGPL-3.0 and auditable. The platform you bet on shouldn't need a vendor's permission to exist.

**Spinifex is open, released, and production-ready today.** Install it in one line:

```bash
curl -fsSL https://install.mulgadc.com | bash
```

Or skip the install and [create a sandbox account](https://mulgadc.com/signup) — credentials in under a minute, no card.

---

## The AWS surface

| Service | What it does | Status |
|---|---|---|
| **EC2** | Compute | Available |
| **EBS** | Block storage | Available |
| **S3** | Object storage | Available |
| **VPC** | Networking | Available |
| **IAM** | Identity & auth | Available |
| **ALB / NLB** | Load balancers | Available |
| **EKS** | Kubernetes | Available |
| **ECR** | Container registry | Available |
| **ECS** | Container service | Available |
| **RDS** | Databases | Available |
| **Bedrock** | Foundation models | Coming |

Everything you deploy on AWS deploys on Spinifex unchanged.

---

## The stack

Three services, one platform. All open source, all built by us.

| Repo | What it is |
|---|---|
| **[Spinifex](https://github.com/mulgadc/spinifex)** | EC2-compatible VM orchestration on QEMU. Cloud-init metadata, instance types, full lifecycle management, driven by the AWS CLI, SDKs, or Terraform. |
| **[Viperblock](https://github.com/mulgadc/viperblock)** | EBS-compatible block storage. WAL-backed volumes with replication, snapshots, NVMe caching, and in-memory read/write optimisation. Attach via NBD or virtio-blk. |
| **[Predastore](https://github.com/mulgadc/predastore)** | S3-compatible object storage. Signature V4 auth, multipart uploads, and Reed-Solomon erasure coding for fault tolerance across nodes. |

Also in the open: **[Goanna](https://github.com/mulgadc/goanna)** (tenant observability, CloudWatch-compatible API), **[Northstar](https://github.com/mulgadc/northstar)** (authoritative DNS), **[Bluebottle](https://github.com/mulgadc/bluebottle)** (shared utilities).

---

## Who runs it

One platform, a different problem solved for each of them. The long version lives at [mulgadc.com/use-cases](https://mulgadc.com/use-cases).

**[Enterprise](https://mulgadc.com/use-cases#enterprise) — take back your workloads, and your bill.**
AWS got you to market. Now the bill outruns usage, every AWS-specific service deepens the lock-in, and regulators keep asking harder questions about where the data actually sits. The case to leave gets stronger every quarter and the rewrite cost kills it every quarter. Spinifex takes the rewrite out of the equation: move to your own data centre, your private cloud, or a partner Neocloud by changing an endpoint.

**[AI companies](https://mulgadc.com/use-cases#ai) — break out of the hyperscalers.**
GPU on AWS is the most expensive, most queue-bound, most region-locked place in cloud. Neoclouds have the H100s, H200s and B200s sitting there, often 50%+ cheaper, without the egress traps. What they don't have is the AWS surface your training and serving stack expects. Spinifex is that surface, so your pipelines run unmodified on capacity you can actually get.

**[Defence](https://mulgadc.com/use-cases#defence) — cloud where the cloud can't reach.**
Mission software was built for AWS. Operations happen where AWS isn't: at sea, in the desert, on trucks, on ground stations, inside sovereign data centres. Spinifex runs the same EC2 / S3 / VPC / EBS on operator-owned hardware, air-gapped and hardened for disconnection, so the inference doesn't stop when the link does.

**[Neoclouds](https://mulgadc.com/deployments#neoclouds) — be where AWS workloads land.**
You have the iron and the prices. Spinifex gives you the AWS-compatible front door that lets enterprise workloads migrate onto it unchanged.

---

## Where it runs

Three [deployment shapes](https://mulgadc.com/deployments), one platform:

- **Neocloud** — lift and shift onto a partner's capacity, AWS tooling intact.
- **On-premise** — bare-metal, VM, or a multi-node HA cluster in your own racks. Your stack, your data, your jurisdiction.
- **Edge** — air-gapped sites, vehicles, vessels, factories, clinics. Compute sits next to the data and runs straight through disconnection.

---

## Why we're building it

The next decade of cloud belongs to whoever lets you keep both your software **and** your sovereignty. Cost, jurisdiction, latency, control — every one of them is pulling workloads off the hyperscalers, and that gravity isn't reversing.

The answer isn't another closed cloud. It's an open AWS-compatible surface that runs wherever you need it, owned by whoever runs it. Anyone can wrap an API. Almost nobody can rebuild the storage, the block layer, and the compute fabric cleanly enough that software written for AWS just works. That's the work, and we're doing it in the open.

---

## Who we are

A small, distributed team building operator-grade infrastructure in the open, with deep backgrounds in distributed systems, virtualisation, networking, and storage. We work with partners across industry, government, and defence on interoperability, security, and long-term sustainment.

Company HQ in Austin, Texas. Engineering HQ on the Sunshine Coast, Australia.

---

## Get started

- **[Try the sandbox](https://mulgadc.com/signup)** — point your AWS CLI or Terraform at a hosted Spinifex environment. Under 60 seconds, no card.
- **[Self-host it](https://github.com/mulgadc/spinifex)** — clone it, boot from USB or PXE, or `curl | bash` onto an existing Linux host.
- **[Read the docs](https://docs.mulgadc.com)** — install guides, cluster setup, EKS, and the full API surface.
- **[Follow along](https://mulgadc.com/blog)** — release notes and engineering write-ups.

## Contributing

Issues and pull requests are welcome on any of the repos above. Found a bug, want a service that isn't there yet, or hit an API that doesn't behave like AWS does? Open an issue — the API-fidelity ones are the most useful reports we get.

Security issues: please email <hello@mulgadc.com> rather than opening a public issue.

## Work with us

We're hiring senior engineers across the stack. If you've shipped serious distributed systems, built cloud control planes, or done deep work in storage, networking, or virtualisation, [we want to talk to you](https://mulgadc.com/company#work-with-us).

Partners — Neoclouds, OEMs, integrators, and ISVs who need their product to land off-cloud — and anyone with an AWS workload that needs to leave AWS: [get in touch](https://mulgadc.com/contact).

## License

Spinifex, Viperblock, and Predastore are released under the [GNU Affero General Public License v3](https://www.gnu.org/licenses/agpl-3.0.html). The source is open and freely available; a commercial license is available for organisations that need to deploy outside the terms of the AGPL.

---

<p align="center">
  <strong>Mulga Defense Corporation</strong> — a US company, with engineering in Australia.<br>
  <a href="https://mulgadc.com">mulgadc.com</a> · <a href="https://docs.mulgadc.com">docs</a> · <a href="https://www.linkedin.com/company/mulga-defense-corporation/">LinkedIn</a>
</p>
