<h1 align="center">
  <a href="https://serveros.com"><img alt="ServerOS: stop fixing servers one by one" src="./banner.webp" width="100%"></a>
</h1>

<p align="center">
  <a href="https://serveros.com">Website</a> ·
  <a href="https://serveros.com/demo">Live demo</a> ·
  <a href="https://docs.serveros.com">Docs</a> ·
  <a href="https://serveros.com/roadmap">Roadmap</a> ·
  <a href="https://serveros.com/changelog">Changelog</a> ·
  <a href="https://discord.gg/serveros">Discord</a>
</p>

<p align="center">
  <a href="https://status.serveros.com"><img src="https://status.serveros.com/badge.svg" alt="Status"></a>
  <a href="https://github.com/serveroshq/panel"><img alt="Panel stars" src="https://img.shields.io/github/stars/serveroshq/panel?style=flat-square&labelColor=090915&color=4c5ee6&label=panel%20stars"></a>
  <a href="https://discord.gg/serveros"><img alt="Discord" src="https://img.shields.io/badge/Discord-join%20us-4c5ee6?style=flat-square&labelColor=090915&logo=discord&logoColor=white"></a>
</p>

ServerOS connects to the Linux servers you already rent, at any provider. It finds what's running on them and gives you updates, deploys, backups, monitoring and logs for all of it in one place. Your servers stay yours: your account, your bill, your provider.

<p align="center">
  <a href="https://serveros.com/demo">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="./dashboard-light.png">
      <img alt="The ServerOS dashboard: six machines with their load, services, updates and backups, and one critical update that needs attention" src="./dashboard.png" width="100%">
    </picture>
  </a>
</p>

## Try it

- **Hosted:** make an account on [serveros.com](https://serveros.com). Your first server is free.
- **On your own server:** run this, then follow the steps it prints. The [self-hosting guide](https://docs.serveros.com/guides/self-hosting) has the rest.

  ```sh
  curl -fsSL https://serveros.com/panel.sh | sudo bash
  ```

- **No server yet:** [ServerOS Cloud](https://serveros.com/vps) gets you one with ServerOS already set up, or your first VPS is free for a month on [Synteq](https://serveros.com/synteq/go?from=profile).

## It's open source

| Repo | What it is |
| --- | --- |
| [**panel**](https://github.com/serveroshq/panel) | The web app you and your team work in, the same one serveros.com runs. Free to self-host. |
| [**daemon**](https://github.com/serveroshq/daemon) | `serverosd`, the small program that runs on your servers. Read exactly what it does on your machines. |

Both are under the AGPL-3.0.

## Come and help

<a href="https://serveros.com/contributors"><img alt="Ten small pixel robots" src="./robots.svg" width="100%"></a>

Start with the repo's `CONTRIBUTING.md`, or say hi in [Discussions](https://github.com/serveroshq/panel/discussions) or on [Discord](https://discord.gg/serveros). Everyone who has sent us code has a card on our [contributors page](https://serveros.com/contributors).

Found a security problem? Tell us privately at [security@serveros.com](mailto:security@serveros.com). For anything else, it's [support@serveros.com](mailto:support@serveros.com).

<sub>ServerOS is made by <a href="https://serveros.cloud">ServerOS Cloud Ltd</a>, registered in England and Wales. Logos and screenshots are in our <a href="https://serveros.com/media-kit">media kit</a>.</sub>
