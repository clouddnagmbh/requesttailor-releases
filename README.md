# RequestTailor releases

Downloads of [RequestTailor](https://requesttailor.com), the API client whose collections are
plain files in your Git repository. This repository holds release files only; the open-source
core is at [clouddnagmbh/requesttailor](https://github.com/clouddnagmbh/requesttailor).

**[Latest release →](https://github.com/clouddnagmbh/requesttailor-releases/releases/latest)**

| System | File |
| --- | --- |
| macOS (Apple silicon and Intel) | `RequestTailor_<version>_macos_universal.dmg` |
| Command line `rt`, macOS | `rt_<version>_macos_universal.zip` |
| Windows, Linux, any browser | the web app at [app.requesttailor.com](https://app.requesttailor.com) |

No account, no cloud, no telemetry: without a licence key the app never contacts a CloudDNA
server. Free is the full open-source core; Pro, Team and Enterprise are unlocked with a licence
key ([editions](https://requesttailor.com)). The app does not update itself; watch this
repository (Releases only) to hear about new versions.

## Check what you downloaded

Every release lists SHA-256 checksums in `SHA256SUMS`:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

The app and `rt` are signed with the Developer ID of team **YKSZ97KJ56** and notarized by
Apple. Check the signature before the first start:

```sh
spctl --assess --type execute -vv /Applications/RequestTailor.app
# accepted, source=Notarized Developer ID
# origin=Developer ID Application: Martin Koch (YKSZ97KJ56)
codesign -dv ./rt 2>&1 | grep TeamIdentifier   # TeamIdentifier=YKSZ97KJ56
```

Anything signed by a different team is not from us.

---

Copyright 2026 CloudDNA GmbH. The open-source core is Apache 2.0; the name and logo
"RequestTailor" are trademarks and not covered by that licence.
