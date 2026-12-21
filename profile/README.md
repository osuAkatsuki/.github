# Akatsuki

[Akatsuki](https://akatsuki.gg) is an [osu!](https://osu.ppy.sh) private server with separate rankings for vanilla, relax and autopilot play.

It runs as a set of services on one server. They share one MySQL database and talk to each other over HTTP, Redis pub/sub and RabbitMQ.

## Architecture

```mermaid
flowchart TB
    osu(["osu! client"])
    browser(["Web browser"])
    staff(["Staff"])

    subgraph Entry["Entry points"]
        bancho["bancho-service-rs<br/>c.akatsuki.gg"]
        score["score-service-rs<br/>osu.akatsuki.gg"]
        website["website<br/>akatsuki.gg"]
        admin["admin-panel<br/>old.akatsuki.gg"]
    end

    subgraph Shared["Shared services"]
        perf["performance-service"]
        beatmaps["beatmaps-service"]
        api["akatsuki-api"]
        history["profile-history-service"]
        users["users-service"]
        assets["assets-service"]
    end

    subgraph Messaging
        redis[("Redis pub/sub")]
        rmq[("RabbitMQ")]
    end

    osu --> bancho & score
    browser --> website
    staff --> admin

    score --> perf & beatmaps & bancho
    bancho --> perf & beatmaps
    website --> api & history & bancho
    admin --> bancho & users & assets
    perf --> beatmaps
    api --> beatmaps
    users --> assets

    score & admin & users -. "peppy:* events" .-> redis
    redis -. "peppy:* events" .-> bancho
    score -. "passed scores" .-> rmq

    classDef client fill:#e1f5fe,stroke:#01579b,color:#01579b
    classDef entry fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    classDef shared fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    classDef data fill:#fce4ec,stroke:#c2185b,color:#880e4f

    class osu,browser,staff client
    class bancho,score,website,admin entry
    class perf,beatmaps,api,history,users,assets shared
    class redis,rmq data
```

Solid arrows are HTTP calls and dotted arrows are messages. The diagram shows how the game and the website work. Everything else is in the tables below:

- **Other services:** the bots, payments-service and rework-frontend (see [Services](#services) and [HTTP calls](#http-calls)).
- **Shared data stores:** most services read and write the shared MySQL database and Redis (see [Data stores](#data-stores)).
- **The public request path:** Cloudflare and nginx sit in front of every public service (see [Request path](#request-path)).
- **Scheduled jobs.**
- **Anticheat:** those services are private.

## Services

Each service has its own repository and, except sql-backup-job, its own Docker image. Several images run in more than one role, chosen by the `APP_COMPONENT` environment variable (see [Components](#components)).

### Game

| Repository                                                            | Stack      | Serves                 | What it does                                                                                                                                            |
| --------------------------------------------------------------------- | ---------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [bancho-service-rs](https://github.com/osuAkatsuki/bancho-service-rs) | Rust, Axum | `c.akatsuki.gg`        | The osu! game server ("Bancho"): login, presence, chat, spectating, multiplayer and in-game bot commands. Applies moderation events it gets from Redis. |
| [score-service-rs](https://github.com/osuAkatsuki/score-service-rs)   | Rust, Axum | `osu.akatsuki.gg/web/` | The osu! client's web endpoints: score submission, beatmap leaderboards, replays, screenshots and osu!direct.                                           |

### Website and accounts

| Repository                                                                        | Stack                                                      | Serves                               | What it does                                                                                                                                                                                             |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [website](https://github.com/osuAkatsuki/website)                                 | TypeScript, React, TanStack Start, server-rendered on Node | `akatsuki.gg`                        | The website. It has no database and no secrets: it reads and changes everything through akatsuki-api, except rank history (profile-history-service) and online status (bancho-service-rs).               |
| [akatsuki-api](https://github.com/osuAkatsuki/akatsuki-api)                       | Go, fasthttp                                               | `akatsuki.gg/api/`                   | The public REST API (`/api/v1`, plus the osu! API v1–compatible `/api/get_*`). Also the website's backend: sign-in, registration, password recovery, settings, avatar and background uploads, and email. |
| [profile-history-service](https://github.com/osuAkatsuki/profile-history-service) | Python, FastAPI                                            | `akatsuki.gg/api/v1/profile-history` | Records every player's rank and pp once a day, and serves the history and peak rank shown on profiles.                                                                                                   |
| [assets-service](https://github.com/osuAkatsuki/assets-service)                   | Python, FastAPI                                            | `a.akatsuki.gg`                      | Serves avatars and profile backgrounds from object storage, and deletes them on request.                                                                                                                 |
| [admin-panel](https://github.com/osuAkatsuki/admin-panel)                         | PHP                                                        | `old.akatsuki.gg`                    | Staff tools for moderating players and managing beatmaps, badges and server settings.                                                                                                                    |
| [users-service](https://github.com/osuAkatsuki/users-service)                     | Python, FastAPI                                            | internal                             | Deletes and anonymises accounts when admin-panel asks it to.                                                                                                                                             |
| [payments-service](https://github.com/osuAkatsuki/payments-service)               | Python, FastAPI                                            | `payments.akatsuki.gg`               | Receives PayPal payment notifications and grants Akatsuki+ perks.                                                                                                                                        |

### pp and beatmaps

| Repository                                                                | Stack                   | Serves                    | What it does                                                                                                                                                        |
| ------------------------------------------------------------------------- | ----------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [performance-service](https://github.com/osuAkatsuki/performance-service) | Rust, Axum              | `performance.akatsuki.gg` | Calculates pp for every score. Also runs pp reworks: experimental pp versions with their own leaderboards.                                                          |
| [rework-frontend](https://github.com/osuAkatsuki/rework-frontend)         | Python, FastAPI, Jinja2 | `reworks.akatsuki.gg`     | The website for pp reworks: browse reworks and their leaderboards, and queue yourself for recalculation.                                                            |
| [beatmaps-service](https://github.com/osuAkatsuki/beatmaps-service)       | Python, FastAPI         | `beatmaps.akatsuki.gg`    | Keeps beatmap metadata and ranked status in sync with osu!, serves `.osu` files, and downloads `.osz` files through mirrors. Only its `/public` routes are exposed. |
| [akatsuki-pp-rs](https://github.com/osuAkatsuki/akatsuki-pp-rs)           | Rust library            | —                         | Akatsuki's fork of [rosu-pp](https://github.com/MaxOhn/rosu-pp), with its own relax and autopilot calculations. performance-service pins versions of it.            |

### Scheduled jobs

| Repository                                                      | Stack        | Runs                                       | What it does                                                                                                                                  |
| --------------------------------------------------------------- | ------------ | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| [new-cron](https://github.com/osuAkatsuki/new-cron)             | Python       | every 30 minutes                           | Rebuilds the Redis pp rankings and the homepage statistics, removes expired Akatsuki+ perks, and clears titles players no longer qualify for. |
| [sql-backup-job](https://github.com/osuAkatsuki/sql-backup-job) | Bash, Python | daily at 04:00 UTC, retention at 06:00 UTC | Backs up the MySQL database to object storage, encrypted, and deletes old backups.                                                            |

profile-history-service and bancho-service-rs also have scheduled components (see [Components](#components)).

### Bots

| Repository                                                                      | Stack              | What it does                                                                                                                                       |
| ------------------------------------------------------------------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| [management-discord-bot](https://github.com/osuAkatsuki/management-discord-bot) | Python, discord.py | Staff workflows in Discord: player reports and scorewatch requests and votes, plus the titles, descriptions and thumbnails for scorewatch uploads. |
| [ai-discord-bot](https://github.com/osuAkatsuki/ai-discord-bot)                 | Python, discord.py | Chat, file questions and image generation with OpenAI models, for an allow-list of Discord users.                                                  |
| [akatsuki-twitch-bot](https://github.com/osuAkatsuki/akatsuki-twitch-bot)       | Python             | Watches the Twitch chats of streamers who linked their account and forwards beatmap requests to them in-game.                                      |

### Data and infrastructure

| Repository                                                      | Stack                                   | What it does                                                                                                                                                                          |
| --------------------------------------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [mysql-database](https://github.com/osuAkatsuki/mysql-database) | SQL, golang-migrate                     | Schema migrations for the `akatsuki` MySQL database: numbered, forward-only files that CI applies on merge.                                                                           |
| [hetzner-infra](https://github.com/osuAkatsuki/hetzner-infra)   | Docker Compose, nginx, Terraform, shell | The production server: the Compose file for every service, nginx, host configuration, monitoring, Terraform and the bootstrap script. Also the guide to running the services locally. |
| [akatsuki-cli](https://github.com/osuAkatsuki/akatsuki-cli)     | Python                                  | `akatsuki vault get`, which service images run at start to write their secrets from Vault into a `.env` file.                                                                         |

### Components

| Image                   | `APP_COMPONENT`                    | Role                                                                                 |
| ----------------------- | ---------------------------------- | ------------------------------------------------------------------------------------ |
| bancho-service-rs       | `api`                              | The game server.                                                                     |
|                         | `pubsub-daemon`                    | Subscribes to the `peppy:*` Redis channels and applies each event to online players. |
|                         | `cleanup-cron`                     | Every 5 minutes: removes stale sessions and packet streams.                          |
| performance-service     | `api`                              | pp calculation and the rework API.                                                   |
|                         | `processor`                        | Consumes `rework_queue` and recalculates a player's scores under a rework.           |
|                         | `deploy`                           | Run by hand: recalculates pp for production scores and players after a pp change.    |
|                         | `mass_recalc`, `individual_recalc` | Run by hand: queue every player, or one player, for a rework recalculation.          |
| profile-history-service | `api`                              | Serves rank and pp history.                                                          |
|                         | `crawler-cronjob`                  | Daily at 00:00 UTC: records every player's rank and pp.                              |

## How the services communicate

### HTTP calls

| Caller                 | Target                                                                | Purpose                                                                           |
| ---------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| website                | akatsuki-api                                                          | Everything the site shows and changes, both server-side and from the browser.     |
| website                | profile-history-service                                               | Rank and pp history graphs.                                                       |
| website                | bancho-service-rs                                                     | Online player count and online status, through the public `c.akatsuki.gg/api/v1`. |
| akatsuki-api           | beatmaps-service                                                      | Beatmap set pages.                                                                |
| score-service-rs       | beatmaps-service                                                      | Beatmap lookups and osu!direct search.                                            |
| score-service-rs       | performance-service                                                   | pp for each passed score.                                                         |
| score-service-rs       | bancho-service-rs                                                     | Multiplayer match details, online checks, and announcing new #1 scores.           |
| bancho-service-rs      | beatmaps-service                                                      | Beatmap lookups for chat commands.                                                |
| bancho-service-rs      | performance-service                                                   | pp for `/np` and `!with`.                                                         |
| performance-service    | beatmaps-service                                                      | `.osu` files.                                                                     |
| rework-frontend        | performance-service                                                   | Reworks, their leaderboards, sign-in and the recalculation queue.                 |
| admin-panel            | bancho-service-rs                                                     | Online players and bot announcements.                                             |
| admin-panel            | users-service                                                         | Account deletion.                                                                 |
| admin-panel            | assets-service                                                        | Resetting avatars.                                                                |
| users-service          | assets-service                                                        | Deleting a deleted account's avatar and profile background.                       |
| management-discord-bot | akatsuki-api, performance-service, beatmaps-service, score-service-rs | Scores, players, pp, beatmaps and replays for reports and scorewatch.             |
| akatsuki-twitch-bot    | akatsuki-api                                                          | Beatmap details.                                                                  |
| akatsuki-twitch-bot    | bancho-service-rs                                                     | Online checks and in-game messages to the streamer.                               |

### Redis pub/sub

bancho-service-rs's `pubsub-daemon` is the subscriber for every channel.

| Channel                     | Published by                                                                                                                 | What bancho-service-rs does                                  |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `peppy:ban`                 | admin-panel, bancho-service-rs (staff commands), score-service-rs (automatic restrictions), users-service (account deletion) | Removes the player from the rankings and tells them in chat. |
| `peppy:unban`               | admin-panel, bancho-service-rs (staff commands)                                                                              | Puts the player back in the rankings and tells them in chat. |
| `peppy:silence`             | admin-panel                                                                                                                  | Sends the silence to the player's client.                    |
| `peppy:disconnect`          | admin-panel                                                                                                                  | Ends the player's session.                                   |
| `peppy:change_username`     | admin-panel, score-service-rs (applies a pending name change)                                                                | Renames the player's session.                                |
| `peppy:update_cached_stats` | score-service-rs, performance-service (`deploy`)                                                                             | Refreshes the stats and rank other players see.              |
| `peppy:wipe`                | admin-panel                                                                                                                  | Removes the player from one mode's rankings.                 |

### RabbitMQ

| Queue                                               | Publisher                                                                                   | Consumer                         | Purpose                                       |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------- | --------------------------------------------- |
| `rework_queue`                                      | performance-service: `api` (a player queues themselves), `mass_recalc`, `individual_recalc` | performance-service: `processor` | Recalculate a player's scores under a rework. |
| one queue per `SCORE_SUBMISSION_ROUTING_KEYS` entry | score-service-rs, after it stores a passed score                                            | anticheat                        | Every stored passed score, for analysis.      |

### Data stores

**MySQL** holds Akatsuki's data in one database, `akatsuki`, which most services read and write. It holds users, scores (`scores`, `scores_relax` and `scores_ap`), beatmaps, stats, clans, badges, multiplayer matches and more. [mysql-database](https://github.com/osuAkatsuki/mysql-database) owns its schema. Grafana keeps its own state in a separate `grafana` database on the same server.

**Redis** holds the rankings, bancho-service-rs's state, caches and rate limits, and carries the pub/sub channels above. These are the main key families:

| Keys                                                                                  | Contents                                         | Written by                                                                                                                                                                                                | Read by                                                                                         |
| ------------------------------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `ripple:{leaderboard,relaxboard,autoboard}:{mode}[:{country}]`                        | pp rankings (sorted sets)                        | score-service-rs, new-cron (full rebuild) and performance-service (`deploy`); also bancho-service-rs, admin-panel and users-service when a player is restricted, unrestricted, deleted or changes country | akatsuki-api, bancho-service-rs, score-service-rs, performance-service, profile-history-service |
| `akatsuki:bancho:*`                                                                   | Sessions, presences, packet streams, multiplayer | bancho-service-rs                                                                                                                                                                                         | bancho-service-rs                                                                               |
| `akatsuki:wrong_passwords:*`                                                          | Wrong-password counters                          | akatsuki-api, bancho-service-rs, score-service-rs, admin-panel                                                                                                                                            | the same                                                                                        |
| Homepage keys, such as `akatsuki:first_places:{mode}` and `akatsuki:top_plays:{mode}` | Homepage statistics and top plays                | new-cron                                                                                                                                                                                                  | akatsuki-api, admin-panel                                                                       |
| `rework:*`                                                                            | Rework leaderboards and sessions                 | performance-service                                                                                                                                                                                       | performance-service                                                                             |

**RabbitMQ** carries the queues above.

**PostgreSQL** holds the Discord bots' own data, in the `akatsuki_ai_bot` and `akatsuki_management_bot` databases.

**Object storage** is one S3-compatible bucket on [Wasabi](https://wasabi.com):

| Prefix                             | Written by             | Read by          |
| ---------------------------------- | ---------------------- | ---------------- |
| `replays/`                         | score-service-rs       | score-service-rs |
| `screenshots/`                     | score-service-rs       | score-service-rs |
| `beatmaps/` (`.osu` files)         | beatmaps-service       | beatmaps-service |
| `avatars/`, `profile-backgrounds/` | akatsuki-api           | assets-service   |
| `scorewatch/thumbnails/`           | management-discord-bot | —                |
| `db-backups/`                      | sql-backup-job         | restores         |

Vault's storage, Loki's logs and Thanos's metrics live in object storage too.

## How things work

### Score submission

score-service-rs handles `POST osu.akatsuki.gg/web/osu-submit-modular-selector.php`:

1. **Decrypt.** It decrypts the score with Rijndael (256-bit block, CBC).
2. **Authenticate and check.** It authenticates the player and checks the client and the score for tampering. Some failed checks restrict the player automatically.
3. **Look up the beatmap** in beatmaps-service. Scores with unrankable mods, or on maps without a leaderboard, are refused.
4. **Ignore duplicates.** A Redis lock on the score's checksum makes a retried request wait; a score whose checksum is already stored is answered as accepted and not stored again.
5. **Failed or quit scores** are stored and counted in the player's stats; nothing else happens.
6. **Get pp** for passed scores from performance-service.
7. **Store the score**, and mark the player's previous best on the map as superseded.
8. **In the background**, upload the replay to object storage, then publish the score to RabbitMQ.
9. **Automatic restriction.** If the pp is above the limit for the mode and mods (`pp_limits`), the player is restricted, unless they are whitelisted.
10. **New personal best on a ranked map:** recalculate the player's total pp and accuracy, and update their place in the Redis rankings.
11. **New #1:** record it in `scores_first` and announce it in `#announce` through bancho-service-rs.
12. **Update stats.** Update the player's stats in MySQL, then publish `peppy:update_cached_stats`, so that the game shows the new numbers.
13. **Achievements.** Unlock any achievements the score earned.
14. **Respond.** Answer the client with the beatmap and overall ranking charts.

A player's total pp is a weighted sum of their best 100 scores, plus a bonus for the number of ranked scores (n, counted up to 3,500):

```
total pp = Σ pp(i) × 0.95^i  (over the best 100 scores, i = 0 for the best one)
         + 416.6667 × (1 − 0.995^n)
```

### Website sign-in

1. The browser posts the credentials to `akatsuki.gg/api/v1/session`, which is akatsuki-api.
2. akatsuki-api checks the password and stores a session token in MySQL.
3. It sets the token in an HttpOnly cookie that expires 30 days after sign-in. In MySQL, the token stays valid as long as it has been used in the last 30 days.
4. When the website renders a page on the server, it forwards the visitor's cookie and IP address to akatsuki-api.

Registration, password recovery and email changes also live in akatsuki-api. It sends email through Mailgun and asks for reCAPTCHA at registration, for password recovery, and after too many wrong passwords.

admin-panel has its own sign-in, for staff.

### Beatmaps

beatmaps-service fills the `beatmaps` table from osu!. Other services change some columns directly: staff commands in bancho-service-rs and admin-panel set ranked status, and score-service-rs updates play counts and ratings.

- **Metadata and ranked status.** It gets metadata and ranked status from the osu! API (v1 for metadata and `.osu` files, v2 for search and set lookups), with a shared rate limit and back-off.
- **Refresh on lookup.** When a map is looked up, it is refreshed from osu! if its data is older than 5 minutes (qualified), 10 minutes (pending) or a day (ranked, approved and loved). Maps nobody looks up are not refreshed.
- **Frozen status.** Once Akatsuki sees a map ranked, approved or loved on osu!, at its first lookup or at a later refresh, the map is _frozen_: it keeps that status on Akatsuki even if osu! changes it later. Staff changes to ranked status in-game freeze the map too; admin-panel can also unrank and unfreeze it. Status changes and freezes are posted to Discord.
- **`.osu` files** are cached in object storage. The cache is refreshed when the beatmap's checksum changes.
- **`.osz` downloads** come from mirrors (currently [osu.direct](https://osu.direct) and [Nekoha](https://mirror.nekoha.moe)):
  - Mirrors are ordered by their recent latency.
  - For metadata and backgrounds, the two fastest are raced; for `.osz` files, only the fastest is tried first. The rest are tried in turn.
  - A mirror that fails 3 times in a row is skipped for 30 seconds.

### pp and reworks

performance-service calculates pp with [akatsuki-pp-rs](https://github.com/osuAkatsuki/akatsuki-pp-rs). score-service-rs calls it for every passed score, and bancho-service-rs calls it for `/np` and `!with`.

A _rework_ is an experimental pp version: a different pinned version of a pp calculation library.

1. Players open a rework on [reworks.akatsuki.gg](https://reworks.akatsuki.gg) and queue themselves.
2. performance-service's `processor` recalculates their scores into separate rework tables and a rework leaderboard.
3. Applying a pp change to production is a separate, manual step: the `deploy` component.

## Game modes

| Value | Mode                             |
| ----- | -------------------------------- |
| 0–3   | osu!, taiko, catch, mania        |
| 4–6   | osu!, taiko and catch with relax |
| 8     | osu! with autopilot              |

## Infrastructure

### Server

Production is one [Hetzner Cloud](https://www.hetzner.com/cloud) server: 8 vCPUs, 16 GB of memory, Ubuntu 24.04, in Nuremberg.

- **Installed directly on the host:** nginx, MySQL 8.0, Redis 7.0, RabbitMQ 3.12, PostgreSQL 16 and HashiCorp Vault.
- **In Docker containers:** every service except sql-backup-job, which runs from a checkout on the host. [hetzner-infra](https://github.com/osuAkatsuki/hetzner-infra)'s Compose file defines them.
- **Scheduled jobs:** the host's crontab starts them with `docker compose run`, except sql-backup-job, which it runs from the checkout.

### Request path

```
client ─▶ Cloudflare ─▶ nginx on the server (TLS, per-hostname routing, rate limits) ─▶ service port
```

- **Cloudflare** serves DNS and proxies every public hostname.
- **The firewall:** the Hetzner Cloud firewall and the host's iptables accept HTTP and HTTPS only from Cloudflare's address ranges.
- **nginx** routes each hostname and path to a service's port on the host. The hostnames are in [Services](#services).

### Secrets

Vault runs on the host. Every service container except the website fetches its secrets from it at start, with `akatsuki vault get <service> production`. mysql-database's migration image reads Vault's HTTP API directly.

After a reboot, Vault is sealed. It must be unsealed by hand before the containers can start.

### Monitoring

Grafana shows metrics and logs, and sends alerts to Discord.

- **Prometheus** keeps recent metrics.
- **Thanos** keeps older metrics in object storage: full resolution for 90 days, 5-minute averages for a year, and hourly averages for two years.
- **Loki** stores logs.
- **Grafana Alloy** collects the logs of containers, the system journal and cron jobs, and metrics for MySQL, Redis, containers and processes.

### Backups

sql-backup-job dumps every table of the `akatsuki` database each day at 04:00 UTC. Each dump is compressed and encrypted with [age](https://age-encryption.org), then uploaded to object storage.

At 06:00 UTC it prunes old backups:

| Backup age        | Kept          |
| ----------------- | ------------- |
| up to 10 days     | every backup  |
| 10 to 60 days     | one a week    |
| 60 days to a year | one a month   |
| over a year       | one a quarter |

### Deployment

- **Services.** A push to a service's default branch makes GitHub Actions do three things:
  1. Build the image.
  2. Push it to `ghcr.io/osuakatsuki/<service>`, tagged `latest` and with the commit SHA.
  3. SSH to the server and run `docker compose pull` for that service, then `docker compose up -d` for long-running services. Scheduled jobs only pull; cron starts the new image on its next run.
- **Database migrations.** mysql-database's CI runs its migrations image once on the server.
- **Backups.** sql-backup-job's CI updates its checkout on the server.
- **The server itself.** A push to hetzner-infra's `main` applies the host configuration and runs `docker compose up -d`.
- **Terraform** in hetzner-infra manages the server, its firewall and the Cloudflare DNS records. Pull requests get a plan, and merges apply it.

## Code checks

| Language   | Checks                                                                                                                                                                                                                                                                     |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TypeScript | website: Prettier, `tsc`, ESLint, knip, dependency-cruiser, Vitest, a bundle-size budget and Playwright browser tests, all through `pnpm check` and `pnpm check:browser`.                                                                                                  |
| Python     | Most repositories use pre-commit hooks: Black, isort or reorder-python-imports, add-trailing-comma and pyupgrade. beatmaps-service, users-service, profile-history-service, management-discord-bot and akatsuki-twitch-bot run mypy in CI, and assets-service runs pytest. |
| Rust       | score-service-rs and akatsuki-pp-rs run Clippy and their tests in CI.                                                                                                                                                                                                      |
| Go         | akatsuki-api runs `go build` and `go test` in CI.                                                                                                                                                                                                                          |
