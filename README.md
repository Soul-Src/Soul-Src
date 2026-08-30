## Aephestus

An independent software ecosystem focused on operating systems, systems programming, compilers, filesystems, security, and human-oriented computing.

### AephOS

AephOS is an operating system designed around sovereignty, security, trust, and intent-oriented computing.

At its core is **AEIntention** — the architecture responsible for connecting human intent with capabilities, policies, trust, applications, the filesystem, recovery, and the kernel.

### AEIntention

AEIntention is the intent-oriented architecture of AephOS.

It connects:

- Human intent and goals
- Capability management
- Trust relationships
- Security policies
- Hardware attestation
- System realms
- Applications
- Filesystem state
- Recovery
- Kernel capabilities

Its architecture includes:

- **Capability Engine** — evaluates and manages what an intention is permitted to use.
- **Trust Tree** — establishes and evaluates chains of trust between system components.
- **Policy Engine** — applies security and authorization policies.
- **TPM Integration** — anchors system trust in hardware-backed security.
- **Device Attestation** — validates the state and identity of participating hardware.
- **Realm Validation** — verifies the integrity and authority of system realms.
- **AephWeb Isolation** — isolates web-originated execution and resources.
- **AEPFS Snapshots** — provides trusted filesystem state and recovery points.
- **Master Key** — anchors cryptographic authority within the system.

### Core Components

| Component | Purpose |
|---|---|
| **AephOS** | Operating system |
| **AEIntention** | Intent, capability, trust, and policy architecture |
| **ABoot** | UEFI bootloader |
| **AKS** | Aephestus Kernel System |
| **AEPFS** | Aephestus filesystem |
| **AEC** | Aephestus Compiler |
| **Aephestus** | Programming language and system development ecosystem |
