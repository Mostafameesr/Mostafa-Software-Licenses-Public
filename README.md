# Mostafa Software Licenses (MSL)

**Version 1.0 · Final Release**

Public release repository for the **Mostafa Software Licenses (MSL)** family, maintained by Mostafa Mohamed (`@mostafameesr`).

Library & verifier: [licenses.mostafameesr.cv](https://licenses.mostafameesr.cv/)

> The `LicenseRef-MSL-*-1.0` identifiers are custom identifiers and do not assert OSI approval or SPDX listing. Each license governs software only when expressly adopted by an authorized rights holder. Third-party components remain subject to their own terms.

## License family

| Profile | Name | Identifier | Documents |
| --- | --- | --- | --- |
| **MSL-O** | Open | `LicenseRef-MSL-O-1.0` | [Markdown](LICENSES/MSL-O/LICENSE.md) · [Plain text](LICENSES/MSL-O/LICENSE.txt) |
| **MSL-R** | Restricted Source Access | `LicenseRef-MSL-R-1.0` | [Markdown](LICENSES/MSL-R/LICENSE.md) · [Plain text](LICENSES/MSL-R/LICENSE.txt) |
| **MSL-P** | Proprietary | `LicenseRef-MSL-P-1.0` | [Markdown](LICENSES/MSL-P/LICENSE.md) · [Plain text](LICENSES/MSL-P/LICENSE.txt) |
| **MSL-C** | Commercial Agreement | `LicenseRef-MSL-C-1.0` | [Markdown](LICENSES/MSL-C/LICENSE.md) · [Plain text](LICENSES/MSL-C/LICENSE.txt) |
| **MSL-E** | Evaluation | `LicenseRef-MSL-E-1.0` | [Markdown](LICENSES/MSL-E/LICENSE.md) · [Plain text](LICENSES/MSL-E/LICENSE.txt) |

## Quick comparison

| Permission | MSL-O | MSL-R | MSL-P | MSL-C | MSL-E |
| --- | --- | --- | --- | --- | --- |
| Commercial use | Permitted | Express grant only | Per schedule | Per order | Not included |
| Source access & modification | Permitted | Scoped internal use | Express grant only | Negotiated | Express grant only |
| Redistribution | Permitted with notices | Express grant only | Express grant only | Per order | Not included |
| Term | Duration of rights (irrevocable) | Scheduled | Scheduled or perpetual | Per order | Fixed expiry |

## Verify checksums & signature

All published license files and the registry are listed in [SHA256SUMS](SHA256SUMS) and [RELEASE.json](RELEASE.json).

```sh
sha256sum -c SHA256SUMS
```

This release is signed with Ed25519:

- Public key: [public.pem](public.pem)
- Signed manifest: [release-provenance.json](release-provenance.json)
- Public key fingerprint (SHA-256 of raw 32-byte Ed25519 key):
  `e85722b3e68e151e7e3199144c3b7e972816a5ccc88e1c4c4ad764b7836e7571`

You can also verify any downloaded file locally in your browser at [licenses.mostafameesr.cv/verify/](https://licenses.mostafameesr.cv/verify/).

## Rights & sharing

- See [LICENSE](LICENSE) for repository rights.
- See [RIGHTS.md](RIGHTS.md) for verbatim document sharing terms.
- See [CHANGELOG.md](CHANGELOG.md) for release notes.
