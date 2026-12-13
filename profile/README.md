<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Omynix: secure server monitoring and management" src="./assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://omynix.com"><img alt="Website" src="https://img.shields.io/badge/omynix.com-17A08F?style=flat-square&logoColor=white"></a>
  <img alt="Status: in development" src="https://img.shields.io/badge/status-in%20development-0F172A?style=flat-square">
  <a href="https://github.com/omynix/omynix/blob/main/LICENSE"><img alt="Agent license: Apache-2.0" src="https://img.shields.io/badge/agent-Apache--2.0-17A08F?style=flat-square"></a>
  <img alt="Made in the EU" src="https://img.shields.io/badge/made%20in-the%20EU-0F172A?style=flat-square">
</p>

<p align="center">
  <b>One place to watch and manage every Linux server you run.</b><br>
  A lightweight agent on each server, a managed hub, and one clear dashboard.
</p>

<br>

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Health and metrics</h3>
      CPU, memory, disk and network per server, with history and clear graphs.
    </td>
    <td width="33%" valign="top">
      <h3>Alerts that matter</h3>
      Get told when a server goes offline, fills up or misbehaves, before your users notice.
    </td>
    <td width="33%" valign="top">
      <h3>Docker and services</h3>
      See and control containers, services and processes from the dashboard.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Updates and packages</h3>
      Know what needs patching and roll out updates in a controlled way.
    </td>
    <td width="33%" valign="top">
      <h3>Domains and logs</h3>
      Domains, reverse proxy and logs, next to the server they belong to.
    </td>
    <td width="33%" valign="top">
      <h3>Secure access</h3>
      Every account signs in with a mandatory second factor.
    </td>
  </tr>
</table>

## Security first

Omynix runs on your servers, so it is built to never become the weak spot.

- **Signed commands.** Every instruction from the hub to an agent is signed and verified by the agent before it runs.
- **Mandatory 2FA.** Every account signs in with a second factor.
- **Verified updates.** The agent only installs an update after checking its release signature.
- **Privacy by design.** Built in the EU with GDPR in mind: we collect what monitoring needs, nothing more.

## Repositories

| Repository | What it is |
| --- | --- |
| [**omynix**](https://github.com/omynix/omynix) | The open-source Omynix server agent. Apache-2.0. |

## Report a vulnerability

Please report security issues privately through [GitHub private vulnerability reporting](https://github.com/omynix/omynix/security/advisories/new). Do not open public issues for security problems. See our [security policy](https://github.com/omynix/.github/blob/main/SECURITY.md).

<p align="center"><sub>Omynix is in active development and not yet generally available. Follow this organization for updates.</sub></p>
