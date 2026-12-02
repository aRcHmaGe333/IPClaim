# IPClaim

**Public and private authorship evidence for useful work.**

IPClaim makes authorship evidence cheap, immediate and independently verifiable, whether the work itself is public or private. It gives work a clear record from day one, excludes work already owned, claimed, or disclosed by others by default, reduces avoidable ownership disputes, and leaves more time, money, and trust for implementation.

The point is not to turn every idea into a fight. The point is to make proof ordinary enough that useful solutions, methods, parts, systems, and technologies can be shown, trusted, adopted, and improved with less friction.

## Why IPClaim exists

**The purpose of work is to make other people's lives better and easier. A system governing intellectual property should serve that purpose.**

IPClaim aims to replace the patent mechanism with an accessible, evidence-based system for recognizing and protecting original contributions. Publishing useful work should strengthen the originator's claim, not diminish the opportunity to protect and benefit from it.

This is an international problem. The [World Intellectual Property Organization (WIPO)](https://www.wipo.int/en/web/patents/protection) explains that disclosure before filing can destroy patent novelty. Where grace periods exist, they typically last six or twelve months.

Under the European Patent Convention, an inventor's own public disclosure before filing can defeat patent novelty, subject to narrow exceptions ([Article 54](https://www.epo.org/en/legal/epc/2020/a54.html), [Article 55](https://www.epo.org/en/legal/epc/2020/a55.html)).

The United States generally allows a one-year grace period for inventor-originated disclosures ([35 U.S.C. § 102](https://uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title35-section102&num=0&edition=prelim)). Canada, Australia, Japan and South Korea also provide twelve-month periods subject to their own conditions. China and India provide exceptions in specified circumstances rather than a generally unrestricted grace period.

The rules vary, but the problem is shared: keep useful knowledge confidential, or disclose it and risk losing access to patent protection unless formal steps are taken within the applicable time and conditions. A deadline postpones the problem rather than resolving the conflict.

We ask WIPO, national and regional patent authorities, and the legislators responsible for these rules to answer publicly:

**How does penalizing an inventor for sharing useful knowledge serve the public interest, encourage innovation or improve people's lives?**

What benefit justifies making access to patent protection conditional on withholding useful work until a formal application, or imposing a deadline for filing once it has been shared? How does that benefit compare with the progress delayed, the opportunities lost and the resources spent navigating the system?

IPClaim challenges that premise. Disclosure should be evidence of a contribution, not a surrender of the contributor's rights. The objective is a system in which useful work can be shared, verified, adopted and improved, and those who create it can benefit from their contribution.

This challenge remains open until it receives a substantive answer. IPClaim is a proposed alternative rights and evidence framework, not a claim that existing law already grants the protections it seeks.

## What It Does

IPClaim attaches four things to a body of work:

- an APC license
- a verification document
- a GitHub Actions timestamp workflow
- cryptographic proof files tied to repository contents

The normal proof target is the Git tree hash, which identifies the exact file contents of a repository state without relying on author dates, commit messages, or GitHub metadata.

## Public Claims, Private Evidence

IPClaim addresses the vulnerable period between creating something and being ready to disclose it. You can establish evidence immediately while deciding what to disclose, to whom and when.

You can make a public statement backed by confidential evidence that remains under your control. The public record contains a timestamped cryptographic commitment to the evidence; the private record contains the work and reciprocal cryptographic receipts. The two records can seal each other's signed and timestamped evidence in succession.

Your private record belongs wherever you can best preserve and control it: an encrypted local archive, self-hosted storage, a private repository or another suitable system. GitHub is one option, not a dependency. Retain your keys, original evidence and independent backups. Publish only what you choose to disclose.

This allows disclosure and non-disclosure to coexist throughout development, negotiation, demonstration, collaboration and eventual publication. New disclosures can be linked to earlier confidential evidence without exposing unrelated work. When an overlapping claim arises, relevant evidence can be shown selectively or confidentially to an independent verifier. Either party can then correct the overlap in good faith, preserving the original history without unnecessary conflict.

The public commitment establishes evidence that particular material was committed to by a certain time. Opening the commitment establishes whether the disclosed evidence matches. Legal ownership remains a separate question.

See [Intersecting Public and Private Proofs](docs/INTERSECTING_PROOFS.md) for the proposed reciprocal proof protocol and good-faith correction process. The extension is specified, not yet implemented or independently audited.

## Quick Start

Use IPClaim on an existing Git repository:

```bash
./stamp.sh <target-repo-path> [author-name] [apc|apc-vf]
```

Example:

```bash
./stamp.sh ~/projects/myrepo "Jane Doe" apc
```

For the full integration path, see [QUICKSTART.md](QUICKSTART.md).

## Default Exclusion Of Already-Owned Or Disclosed Work

The claim does not extend to intellectual property that was already owned, already claimed, or already publicly disclosed by another party.

The author is not required to identify in advance every protectable part of the work or to fully investigate every possible existing claim before publication. Some information may be unavailable, unclear, hard to access, or unreasonably costly to obtain.

The claim therefore applies by default only to the author's original contribution, to the extent that it is not already owned, claimed, or publicly disclosed by another party.

If already existing ownership, claim, or public disclosure is later found, those parts are excluded from the claim by default.

Plainly: this is not about normal dependency or license hygiene for libraries, open-source packages, copied assets, bundled third-party code, or similar material. That remains a separate compliance issue.

This is about the harder case: you genuinely created something, believed it was original, and disclosed it with timestamped proof, but later learn that someone else had already created the same protectable thing and made it publicly available. IPClaim still claims only the author's original contribution. If the same protectable work already belongs to someone else, it is excluded by default, whether or not the author knew at publication time.

That is the burden reduction: the author does not need to classify every possible IP element before publishing, pay for exhaustive discovery, or ask an external authority for permission to disclose useful work. Publish the work, prove what was published, claim what is actually yours to claim, and correct the boundary if new information later shows that part of the work already belongs to someone else.

## License Model

The canonical default is the APC license in [LICENSE](LICENSE).

APC-VF, the ValueFlow variant, is intentionally separated under [licenses/LICENSE-APC-VF.md](licenses/LICENSE-APC-VF.md). It is preserved for explicit evaluation only and should not be treated as the default IPClaim integration path.

For the decision rule and integration notes, see [LICENSE_CHOICES.md](LICENSE_CHOICES.md).

## Verification

Anyone can verify an IPClaim proof by recomputing the Git tree hash and checking the matching RFC 3161 timestamp token in `.timestamps/`.

See [VERIFY.md](VERIFY.md) for the exact OpenSSL commands and verification model.

## Core Claim

> **Universal, Evidence-Based IP Claim**
>
> I claim, as my intellectual property, whatever can be claimed and is not already owned, claimed, or publicly disclosed by another. I do not need to specify in advance which parts of my work qualify as IP, nor under which category they fall. The act of publication, tied to timestamped and independently verifiable evidence, is sufficient to establish my claim over the original work disclosed here.

## Repository Map

- [stamp.sh](stamp.sh) - helper script for adding APC/IPClaim materials to another Git repository
- [LICENSE](LICENSE) - canonical APC license
- [VERIFY.md](VERIFY.md) - independent verification instructions
- [QUICKSTART.md](QUICKSTART.md) - developer integration guide
- [LICENSE_CHOICES.md](LICENSE_CHOICES.md) - APC vs APC-VF decision notes
- [.github/workflows/timestamp.yml](.github/workflows/timestamp.yml) - timestamp automation
- [.timestamps/](.timestamps/) - committed timestamp proof files

## Support

If this project is useful to you, you can support ongoing independent development:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20this%20work-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/earthcraft)

## Better implementations

The purpose of this project matters more than its current design. Its architecture and methods are examples of how to achieve that purpose, not permanent limits. A better approach can replace any part or all of the implementation when it produces a better result. Document new methods as they are developed; preserve the original publication history.

[Principle shared by all projects](https://github.com/aRcHmaGe333/aRcHmaGe333/blob/main/UNIVERSAL_IMPLEMENTATION_PRINCIPLES.md)
