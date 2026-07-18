<div align="center">

# phpdot

**Swoole-native PHP. No Apache. No FPM. No build step.**
*The kind of framework you can trust at 3AM.*

![PHP](https://img.shields.io/badge/PHP-%E2%89%A5%208.5-777bb4?logo=php&logoColor=white)
![Swoole](https://img.shields.io/badge/Swoole-6.x-brightgreen)
![PHPStan](https://img.shields.io/badge/PHPStan-level%20max-2a6?logo=php&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

[**phpdot.com**](https://phpdot.com) · [Source &amp; issues](https://github.com/phpdot/monorepo)

</div>

---

**phpdot** is a coroutine-native framework for **PHP 8.5+**, built for **Swoole** from the ground up — persistent workers, real concurrency, and every package coroutine-safe by construction. No Apache, no FPM, no build pipeline. Just fast, strict, modern PHP.

It ships as **37 focused packages** — developed together in one monorepo, published as independent read-only mirrors, and installable à la carte from Packagist.

## Install

```bash
composer require phpdot/<package>
```

Every package is standalone-installable, **PHPStan level-max** clean, and released in lockstep at a single synchronized version.

## The ecosystem

| | |
|---|---|
| **Foundation** | `contracts` · `container` · `container-swoole` · `config` · `env` · `package` · `path` · `attribute` |
| **HTTP &amp; routing** | `http` · `routing` · `routing-rt` · `http-middleware` · `server` · `session` |
| **Data** | `database` · `mongodb` · `redis` · `pool` |
| **Real-time &amp; events** | `realtime` · `rabbitmq` · `event` |
| **Observability** | `logs` · `tracelog` · `error` · `error-handler` · `psr3-bridge` |
| **Toolkit** | `console` · `validator` · `i18n` · `template` · `filesystem` · `mail` · `qrcode` · `totp` · `sheets` · `cache` · `bun` |

→ Full list with descriptions in the [monorepo README](https://github.com/phpdot/monorepo#packages).

## How it's built

All development happens in **[phpdot/monorepo](https://github.com/phpdot/monorepo)** — one vendor, one PHPStan pass, one test run for the whole tree. On every green push, CI splits each package's history into its public mirror at `github.com/phpdot/<name>`. Those mirrors are **write-only by CI** — tamper-proof reflections of the monorepo, never pushed to by hand. Pull requests and issues live in the monorepo.

<div align="center">

<br>

*All the code magic happens at 3AM.* ✨

[**phpdot.com**](https://phpdot.com)

</div>
