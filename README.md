<p align="center">
  <img src="docs/images/banner.svg" alt="ScriptPoblar" width="900"/>
</p>

<h1 align="center">ScriptPoblar</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/GeiserX/ScriptPoblar" alt="License"></a>
  <a href="https://owndata.club/projects/isp-software/"><img src="https://owndata.club/assets/badge/member.svg" alt="Member of OwnDataClub"></a>
</p>

<p align="center">Parallel CRM Control device provisioning</p>

---

An R script that makes CRM Control adopt a whole network of devices in parallel instead of one at a time.

## Quick start

You need R with `stringr`, the CRM Control install at `/usr/share/crmpoint`, and a `Dispositivos.csv` with a `Direcciones` column (one 10.x.x.x network per row). Set the four candidate passwords in [`script.R`](script.R) lines 38-41 and the working directory in line 1, then:

```bash
Rscript script.R
```

It expands every 10.x.x.x/24 range and runs `manage.pyo adopt` in parallel on all cores but four, so the host needs at least five cores. The script passes the CSV values to the shell unchecked: use a `Dispositivos.csv` you wrote yourself.

## Related projects

- [genieacs-container](https://github.com/GeiserX/genieacs-container): Helm chart and container for GenieACS TR-069
- [router-express](https://github.com/GeiserX/router-express): auto-configures client routers and syncs databases
- [services-isp](https://github.com/GeiserX/services-isp): automates common ISP operational tasks
- [statix](https://github.com/GeiserX/statix): ISP network statistics dashboard

## Support this project

**Disclosure.** The links in the list below are affiliate links: if you sign up through them, the maintainer earns a commission at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20% off your first plan with code `ZETQINFOOMAB`, for a VPS for the management tools of your network.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 of starter credit when you move to a paid plan, to run scripts and scheduled jobs with no server to look after.

See every offer and more ways to support GeiserX at [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that also support these projects.

A star on GitHub helps other people find the project. You can also back the work on [GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) or [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)
