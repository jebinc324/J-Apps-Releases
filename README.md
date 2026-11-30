# J Apps — Official Public Downloads

This public repository hosts **J Apps release downloads** for [Just24Things by J&J](https://just24things.online/apps/).

- **Official website:** https://just24things.online/
- **J Apps catalogue:** https://just24things.online/apps/
- **Public downloads:** https://github.com/jebinc324/J-Apps-Releases/releases/tag/just24-public-v1
- **Contact:** https://just24things.online/contact/

The website's source repository is managed separately. Download files are published as GitHub Release assets rather than committed into this repository's source tree.

## Important download safety notes

Files are published for public access, but **publication and matching SHA-256 hashes do not establish malware-free status, installation safety, compatibility, functionality, or a signed/verified publisher identity**. Check the package's expected device and application version. Download files only from sources you trust. Review installation permissions before using an Android APK or engineering tool.

The initial migration preserved all 57 files from the previous public release, with each filename, size and SHA-256 digest checked against the original inventory. For future updates, independently review the asset being published and update the Just24Things catalogue metadata.

## J24T Windows engineering installers (BIMFlow excluded)

Three additional J24T engineering applications appear **inside the existing searchable [J Apps catalogue](https://just24things.online/apps/)**, including a Windows product filter. The application cards enable direct downloads only after matching EXE files are publicly present in this repository.

All three installer files are published as assets of the **existing [just24-public-v1](https://github.com/jebinc324/J-Apps-Releases/releases/tag/just24-public-v1) release**, without affecting existing APK, ZIP and DYN assets.

| App | Source tag (private) | Public EXE filename | Quality |
| --- | --- | --- | --- |
| HAP Tools | v0.9.5-equipment-row-colors | J24T-HAP-Tools-v0.9.5-Setup.exe | Build-verified; independently validate calculations |
| ESP Calculator | v0.3.2-branded-ui-preview-45762613879-1 | J24T-ESP-Calculator-v0.3.2-Preview-Setup.exe | Preview — not stable |
| Smoke Management | v0.8.1-dev-build-45591853800-1 | J24T-Smoke-Management-v0.8.1-Dev-Setup.exe | Development preview — not stable |

### Private release copy permissions

The [publishing workflow](https://github.com/jebinc324/J-Apps-Releases/actions/workflows/publish-j24t-engineering.yml) needs a repository Actions secret named `J24T_PRIVATE_RELEASES_TOKEN` that can read the three **private** source repositories (fine-grained PAT: Contents Read-only). If you already have a suitable token, reuse it; do not share the token in any chat or commit.

To set the secret, open `J-Apps-Releases → Settings → Secrets and variables → Actions`. Then run the publishing workflow manually or update its YAML to trigger it. The workflow copies only existing compiled Windows EXE installer assets. **No application source, private repositories or signing keys are published.** It checks a Windows EXE header and records SHA-256 in the job log, but that is not a malware/signature/engineering validation.

Until the assets are actually published, their normal app catalogue cards remain visible with downloads marked unavailable.
