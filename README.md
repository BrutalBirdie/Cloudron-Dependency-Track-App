> [!IMPORTANT]
> Archived on 09.11.2026
>
> All development moved to the official Cloudron app store repository <https://git.cloudron.io/packages/dependency-track-app/>
>
> If you have this community app installed, update from the Cloudron app store with the [cloudron cli](https://docs.cloudron.io/packaging/cli/)
> ```bash
> cloudron update --app $APPID_OR_LOCATION --appstore-id org.dependencytrack.cloudronapp --force
> ```

<details>
  <summary>Old Readme</summary>

# Dependency-Track for Cloudron

[![release](https://github.com/BrutalBirdie/Cloudron-Dependency-Track-App/actions/workflows/release.yml/badge.svg)](https://github.com/BrutalBirdie/Cloudron-Dependency-Track-App/actions/workflows/release.yml)

[OWASP Dependency-Track](https://dependencytrack.org) packaged for Cloudron. Upload CycloneDX SBOMs and track known vulnerabilities, outdated components and licenses across all projects.

* Sign in with Cloudron, Cloudron groups map to Dependency-Track teams
* Email notifications are sent through the Cloudron mail server
* Data is stored in the Cloudron PostgreSQL addon and included in backups

![Audit Vulnerabilities](screenshots/1.png)

## Install

In Cloudron, open 'Add custom app' and enter `https://raw.githubusercontent.com/BrutalBirdie/Cloudron-Dependency-Track-App/main/CloudronVersions.json`.

Changes per version are in the [releases](https://github.com/BrutalBirdie/Cloudron-Dependency-Track-App/releases).

</details>
