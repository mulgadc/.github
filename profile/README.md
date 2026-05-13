# We make cloud-native software work in denied environments.

Mulga is a US defense technology company building sovereign cloud infrastructure for places the public cloud can't reach.

Our flagship platform is **[Spinifex](https://github.com/mulgadc/spinifex)**: an open-source, AWS-compatible platform for secure edge deployments. It runs EC2, VPC, S3, and EBS-compatible services on bare metal, with full local control.

---

## Spinifex: cloud-native software, no cloud required

[Spinifex](https://github.com/mulgadc/spinifex) replicates a hyperscale cloud environment on your own compute infrastructure, so cloud-native applications and AI workloads can operate anywhere, independent of centralised cloud providers.

It's built for environments where running in the cloud isn't an option: edge sites, private data-centres, low-connectivity sites, and highly contested environments.

- **AWS-compatible APIs.** Use the AWS CLI, SDKs, and Terraform you already know. No rewrites.
- **Zero cloud dependency.** Runs entirely on your hardware. No phone-home, no external control plane.
- **Bare-metal performance.** QEMU-based compute with direct hardware access.
- **Edge-first architecture.** Built for disconnected, contested, and resource-constrained sites from day one.
- **Open source.** AGPL-3.0, with a commercial license available.

Spinifex v1 is publicly available. Get started at [github.com/mulgadc/spinifex](https://github.com/mulgadc/spinifex) or [mulgadc.com/spinifex](https://mulgadc.com/spinifex).

---

## The platform

Three services, one stack.

### [Spinifex](https://github.com/mulgadc/spinifex) (Compute)
EC2-compatible VM orchestration built on QEMU. Launch instances with the AWS CLI, SDKs, or Terraform. Cloud-init metadata, instance types, and full lifecycle management.

### [Viperblock](https://github.com/mulgadc/viperblock) (Block storage)
EBS-compatible block storage with WAL backing, replication, snapshots, NVMe caching, and in-memory read/write optimisation. Attach volumes via NBD or virtio-blk.

### [Predastore](https://github.com/mulgadc/predastore) (Object storage)
S3-compatible object storage with Signature V4 auth, multipart uploads, and Reed-Solomon erasure coding for fault tolerance across nodes.

---

## Who we are

Mulga is a US defense company advancing sovereign capability for the United States and our allies.

Our team has deep experience in distributed systems, virtualization, networking, and storage. We work with partners across government, defense, and industry on interoperability, security, and long-term sustainment.

[Meet the team](https://www.linkedin.com/company/mulga-defense-corporation/)

---

## Why it matters

Modern defense and critical industries need more than cloud. They need persistence. When satellites jam, networks fail, or cloud regions go dark, operators still need to compute, store, and decide.

That's what Mulga is for. Sovereign software, AWS-compatible tooling, and a resilient edge architecture that doesn't depend on a single link home.

[Learn more](https://mulgadc.com/)

---

## Get started

- Try Spinifex: [github.com/mulgadc/spinifex](https://github.com/mulgadc/spinifex)
- Docs: [docs.mulgadc.com](https://docs.mulgadc.com)
- Website: [mulgadc.com](https://mulgadc.com)
- LinkedIn: [Mulga Defense Corporation](https://www.linkedin.com/company/mulga-defense-corporation/)

If you want to work on this, [join us](https://mulgadc.com/join).

---

**Mulga Defense Corporation**
A US company headquartered in the United States, with engineering offices in Australia.
