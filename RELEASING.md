# Releasing the starter (committers)

Final releases and release candidates of the starter go to Maven Central under `io.github.djclarke`
([decision S30](https://github.com/djclarke/Persidom-MCP/blob/main/design/decisions.md#s30-finals-and-release-candidates-go-to-maven-central)).
There are no alphas or betas: a version on Maven Central can never be changed or removed. Versions are
`MAJOR.MINOR.PATCH` or `MAJOR.MINOR.PATCH-rc.N`, and `main` always keeps a `-SNAPSHOT` version, since the release sets
the version only in its own checkout.

## Before

- The Persidom MCP runtime it is built on is
  [on Maven Central](https://github.com/djclarke/Persidom-MCP/blob/main/RELEASING.md#maven-central), published and not
  only uploaded.
- `main` has the change and its CI passes.
- On `main`, `persidom-mcp.version` in `pom.xml` is that runtime, and the README's quick start names the starter's new
  version.
- This repository is public, because the published files link to it.
- The four `CENTRAL_*` secrets are set here, with the same values as in the Persidom-MCP repository
  ([setting it up](https://github.com/djclarke/Persidom-MCP/blob/main/RELEASING.md#setting-it-up-once)).
  The [central-check workflow](.github/workflows/central-check.yml) checks them without uploading anything.

## Release

1. Under **Actions → release → Run workflow**, pick `main` and enter the starter's version and the runtime's version.
   The [workflow](.github/workflows/release.yml) builds and tests the starter against that runtime, signs and uploads
   the parent, the auto-configuration and the starter, and drafts a GitHub Release. Each has its software bill of
   materials (SBOM) beside it, `<artifact>-<version>-cyclonedx.json`, and the draft has the starter's.
2. Open [Deployments](https://central.sonatype.com/publishing/deployments), check the files, SBOMs included, and
   choose **Publish**, or **Drop** to discard them.
3. Publish the draft under **Releases**. That creates the tag `v<version>`. If you dropped the upload, delete the draft.
4. Once Maven Central serves the version, move `persidom-spring-boot.version` in
   [`samples/orders-app/pom.xml`](samples/orders-app/pom.xml) to it in a pull request. The sample runs on the latest
   release by default.

To see what would be uploaded, without an account, run the script with any GPG key (its passphrase in
`MAVEN_GPG_PASSPHRASE`) and look at `target/central-publishing/central-bundle.zip`:

```sh
etc/release/central.sh 0.2.0-rc.1 0.2.0-rc.1 -DskipUpload=true
```
