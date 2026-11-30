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

## J24T Windows engineering installers (staged, BIMFlow excluded)

The [J24T Windows section](https://just24things.online/apps/#j24t-windows) is already live. Its download links are **automatically enabled only when actual EXE assets exist** in this public repository.

| App | Source release | Target public release | Release quality |
| --- | --- | --- | --- |
| HAP Tools | `v0.9.5-equipment-row-colors` | `hap-tools-v0.9.5` | Build verified; engineering validation required |
| ESP Calculator | `v0.3.2-branded-ui-preview-45762613879-1` | `esp-v0.3.2-preview` | Preview, not stable |
| Smoke Management | `v0.8.1-dev-build-45591853800-1` | `smoke-v0.8.1-dev-preview` | Development preview, not stable |

The binaries originate from private development repositories and cannot be copied by the ordinary public-repository `GITHUB_TOKEN`. The safe transfer action is [Publish J24T Engineering EXE Releases](https://github.com/jebinc324/J-Apps-Releases/actions/workflows/publish-j24t-engineering.yml).

To enable transfer securely:
1. Create a **fine-grained GitHub Personal Access Token** scoped only to private repositories `J24T-HAP-Tools`, `J24T-ESP-Calculator` and `J24T-Smoke-Management-Calculations`, with **Contents: Read-only**.
2. In **J-Apps-Releases → Settings → Secrets and variables → Actions**, add repository secret `J24T_PRIVATE_RELEASES_TOKEN` containing that token. **Never commit or share the token.**
3. Run the workflow once from **Actions → Publish J24T Engineering EXE Releases → Run workflow**.
4. The workflow downloads exact known source release EXEs, checks the Windows `MZ` signature, creates **EXE-only assets** in three separate public GitHub Releases, records SHA-256 in release notes, and verifies the uploaded filenames. The ESP and Smoke releases are explicitly marked preview.

If the secret has not been configured, the workflow exits without publishing anything; the website shows those products with the **public download unavailable** label instead of a broken link.

**Private application source code and build workflows are never transferred to public release assets.** GitHub's automatically generated source archives contain only this public repository's own contents (README and public release workflow files).

