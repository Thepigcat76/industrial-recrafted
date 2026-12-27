# Industrial Recrafted

## Building

Transport Lib is downloaded from GitHub Packages, which needs a login even for public packages.
Create a [personal access token (classic)](https://github.com/settings/tokens) with the `read:packages` scope and add it to `~/.gradle/gradle.properties`:

```properties
gpr.user=<your GitHub username>
gpr.key=<your token>
```

## Publishing

1. Set `mod_version` in `gradle.properties` and add a section for that version to `changelog.txt`.
2. Commit, then push a tag with the same version, e.g. `git tag 1.2.0 && git push origin 1.2.0`.

This publishes to CurseForge, Modrinth, GitHub Releases and GitHub Packages (`com.portingdeadmods.indrec:industrial-recrafted`). The repository needs the secrets `CURSEFORGE_TOKEN` and `MODRINTH_TOKEN`.
