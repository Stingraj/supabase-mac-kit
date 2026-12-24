# Supabase on your own Mac

This folder runs Supabase projects on your Mac with the official open-source Supabase Docker setup (release `self-hosted/v0.8.7`). One command, `./sb`, does everything: set up, start, stop, test, back up, restore.

Each project is a complete Supabase: Postgres, Auth, Storage, the data API, Realtime, Edge Functions and the dashboard.

## Read this first

- **A Supabase on your Mac can only be reached from your Mac.** Websites that run on the internet (on Vercel, for example) cannot use it unless the Mac is always on, always online, and reachable through a tunnel. That is a decision of its own; see [Connecting your websites](#connecting-your-websites).
- **Nothing here touches Supabase Cloud or your websites.** No command changes a cloud project or a website's settings. One command, `import-cloud`, reads a cloud database, and only when you run it and confirm.
- **Your keys never leave the project folder.** Passwords and keys are made on your Mac, stored in one file per project that only you can read, and are not printed unless you ask.

## What you need

- A Mac with Apple Silicon and macOS 13 or newer. An M2 is fine.
- Memory: each running project uses about 1.2 GB when idle. With 8 GB, run one project at a time. With 16 GB, two or three.
- Disk: about 10 GB for the programs, plus your data and backups.
- This folder in your home folder, for example `~/supabase-local`. **Not** in Desktop, Documents, iCloud Drive or Dropbox: a database must not be synced.

## Set up

1. Unpack the kit into your home folder and go there:

```bash
tar -xzf ~/Downloads/supabase-local-kit.tar.gz -C ~
```

```bash
cd ~/supabase-local
```

2. Look at your Mac. This changes nothing:

```bash
./sb doctor
```

3. Install what `doctor` reports as missing (Docker Desktop, the Supabase CLI, `psql`). It asks before it installs, and it needs [Homebrew](https://brew.sh):

```bash
./sb install
```

Open Docker Desktop once and accept its terms. In Docker Desktop, under Settings → Resources, give it at least 6 GB of memory.

4. Make your first project. The name is yours to choose:

```bash
./sb new main
```

5. Start it and test it:

```bash
./sb start main
```

```bash
./sb test main
```

The test creates a table, a user and a file, checks that each works, and removes them again. All lines should say `ok`.

6. Start at login, with a backup every day:

```bash
./sb autostart on
```

## Every day

| You want to | Command |
|---|---|
| Start a project | `./sb start main` |
| Stop it (data stays) | `./sb stop main` |
| See what is running | `./sb status` |
| Check that everything works | `./sb test main` |
| Get the address and keys for a website | `./sb keys main` |
| Also show the secret key and passwords | `./sb keys main --secrets` |
| Open a database prompt | `./sb psql main` |
| Read the log of one part | `./sb logs main auth` |
| Update Supabase to the newest release | `./sb update main` |
| See all commands | `./sb help` |

The dashboard (Supabase Studio) is at the project's address, `http://localhost:8000` for the first project. Its user name and password come from `./sb keys main --secrets`.

A second project gets its own ports, passwords and keys by itself:

```bash
./sb new shop
```

## Where your data is

| What | Where on your Mac |
|---|---|
| A project's settings, passwords and keys | `projects/<name>/.env` (only you can read it) |
| The Postgres database files | `projects/<name>/volumes/db/data` |
| Files uploaded to Storage | Docker volume `sb-<name>_storage-data` |
| The database's own encryption key | Docker volume `sb-<name>_db-config` |
| Backups | `backups/<name>/<date-time>/` |

Two things live in Docker volumes, not in a visible folder. Docker keeps volumes on your Mac's disk, and they survive restarts, updates and `./sb stop`. They are lost if you reset Docker Desktop ("Clean / Purge data") or uninstall it. Supabase's own guide requires a volume for Storage on macOS. **This is why backups matter: every backup copies both volumes into a normal folder.**

Nothing important lives only inside a container. Stopping or deleting containers never loses data.

The live database folder is excluded from Time Machine on purpose: a copy of a running database's files is not a usable backup. Time Machine does pick up the `backups` folder, and that is the right thing to keep.

## Backup

```bash
./sb backup main
```

A backup takes a few seconds and pauses nothing. It is a folder that holds everything the project needs to come back exactly:

- the whole Postgres database (every schema: your tables, users, Storage records, settings)
- every file in Storage
- the passwords and keys (without them the data could not be used)
- the database's own encryption key (for Vault secrets and encrypted columns)
- the project's Supabase files with the exact program versions

List your backups:

```bash
./sb backups
```

**Prove a backup.** This restores the backup as a separate, temporary project next to the real one, tests it, compares it, and removes it again. Your running project is not touched:

```bash
./sb check-backup main
```

Do this after the first backup, and once in a while.

**Automatic backups.** With `./sb autostart on`, every running project is backed up each day at 12:40, or when the Mac wakes up after that time. The newest 14 are kept. A backup that is interrupted (the lid is closed, the Mac shuts down) leaves nothing behind and is simply taken again the next time. If a backup fails, macOS shows a notification. The log is in `logs/`.

**A copy away from the Mac.** A backup on the same disk does not help when the Mac is lost. Make an encrypted copy and put it on an external drive or a cloud drive. You choose a passphrase; without it the copy cannot be opened:

```bash
./sb backup main --encrypt
```

The result is one file, `backups/main/<date-time>.tar.enc`. Plain backups contain your keys, so keep the `backups` folder on this Mac only, and turn on FileVault (`./sb doctor` checks it).

## Restore

**Undo a mistake** (a deleted table, a bad migration). This brings the project back to its newest backup:

```bash
./sb restore main
```

Or to a certain backup from the list:

```bash
./sb restore main 20261224-124000
```

It asks you to type the project's name. Before it replaces anything, it saves the present state as a safety backup, and it keeps the present project folder under another name. After the restore it runs the tests. When you are sure, delete what was kept:

```bash
./sb forget-old main
```

**A new Mac, or the project folder is gone.** Install this kit and Docker on the Mac (steps 1 to 3 above), copy the `backups` folder into it, then:

```bash
./sb restore main
```

The project comes back with the same data, passwords, keys and ports. For an encrypted backup, give its path: `./sb restore main ~/Downloads/20261224-124000.tar.enc`.

**What a restore cannot do:** bring back changes made after the backup was taken. With daily backups that is at most one day. Take a backup before anything risky.

## Database changes (migrations)

If a website has a `supabase/migrations` folder, apply it to a local project like this. First look, without changing anything:

```bash
./sb migrate main ~/Sites/my-website --dry-run
```

Then apply. The present state is saved first:

```bash
./sb migrate main ~/Sites/my-website
```

It always targets the local project. It cannot reach a cloud project by mistake.

A Supabase project keeps one history of migrations, so one project belongs to one migrations folder. If two websites share one database and each has its own SQL files, apply the files of the second one, one by one:

```bash
./sb sql main ~/Sites/other-website/supabase/migrations/20260101000000_example.sql
```

## Connecting your websites

### 1. See what you have

This lists which website folders use Supabase and which cloud project each one points to. It reads your `.env` files but prints only the names of settings and the project addresses, never a key or a password:

```bash
./sb inventory ~/Sites
```

Websites that point to the same cloud project share one database. They belong to the same local project. Websites with different cloud projects get one local project each.

### 2. Local development (safe, no approval needed)

To work on a website against the local project, put the address and the public key from `./sb keys main` into that website's **local** settings file (usually `.env.local`). Keep a copy of the cloud values; do not change the settings on Vercel or any other host.

```text
NEXT_PUBLIC_SUPABASE_URL=http://localhost:8000
NEXT_PUBLIC_SUPABASE_ANON_KEY=<the public key from ./sb keys main>
SUPABASE_SERVICE_ROLE_KEY=<the secret key from ./sb keys main --secrets>
```

Sign-up emails are not sent from a new project, because no email service is set. Add your email service under `SMTP_...` in `projects/main/.env`, then run `./sb stop main` and `./sb start main`. Sign-in providers such as Google are set in the same file and in `docker-compose.yml`, as the official guide describes.

### 3. Copy a cloud database into a local project (needs your decision)

This reads one Supabase Cloud database and writes it into a local project, the way Supabase's own guide describes. The cloud project is only read. Use a new, empty local project:

```bash
./sb import-cloud main
```

It asks for the cloud project's connection string (Supabase dashboard → Connect → Session pooler) and does not show it while you paste. If anything fails, the local project is left as it was.

Copied: your tables and data, users with their passwords, access rules, functions, triggers, Storage buckets and file records.

Not copied: the files in Storage themselves, Edge Functions, sign-in provider settings, email settings, cron jobs, Vault secrets, and rules or triggers you added to the `auth` and `storage` tables. Supabase's guide has a step for each: <https://supabase.com/docs/guides/self-hosting/restore-from-platform>.

### 4. Moving live websites off Supabase Cloud (needs your explicit approval, not done by this kit)

A website that runs on the internet needs a database that is on the internet all the time. A MacBook is not: it sleeps, travels and changes networks, and if it is closed, every connected website loses its database, sign-in and files at once.

If you want to leave Supabase Cloud for live websites, the safe choices are:

- **An always-on machine** (a small rented server, or a Mac mini at home) running this same setup, with a domain and HTTPS in front. Supabase's guide for that: <https://supabase.com/docs/guides/self-hosting/self-hosted-proxy-https>.
- **The MacBook plus a tunnel** (for example Cloudflare Tunnel). It works, but every website is down whenever the Mac is asleep or offline.

Either way, the order is: copy the data, test the website against the copy, and only then change the website's settings. Each website keeps its cloud project until you decide to switch it.

## Security

- Ports are open on your Mac only (`127.0.0.1`). The official setup opens them to the whole network; this kit changes that, and `./sb test` checks it.
- Every project has its own database password, keys and dashboard password, made with the official Supabase scripts. Nothing uses a default.
- `projects/<name>/.env` and the `backups` folder can be read by you only.
- The public key (`sb_publishable_...` or the long "anon" key) may be used in a browser. The secret key and the database password must never be in a website's browser code or in a repository.
- Turn on FileVault, so that databases and backups are encrypted if the Mac is lost.
- A variable in your terminal (such as `POSTGRES_PASSWORD`) can never replace a project's own value: the kit starts Docker with a clean environment.
- While a project is being created, Supabase's own scripts pass the new keys to other programs as arguments. For a moment, another user account on the same Mac could see them. On a Mac that only you use, this does not matter.

## Updating Supabase

Supabase publishes a new release of the self-hosted setup about once a month, often with security fixes. One command takes a backup, runs Supabase's own update script, downloads the new programs, restarts the project and tests it:

```bash
./sb update main
```

Supabase's script shows what will change and asks before a breaking change. It may list `COMPOSE_PROJECT_NAME`, `SB_DB_PORT` and `SB_POOLER_TX_PORT` as settings it does not know. They belong to this kit: keep them.

If the tests fail after an update, `./sb restore main` brings back the state from before, with the old program versions.

## If something goes wrong

| What you see | What to do |
|---|---|
| "Docker is not running" | Open Docker Desktop and wait until it says it is running |
| A project does not start | `./sb status main`, then `./sb logs main <service>` for the part that is not healthy |
| Postgres does not start on the Mac with the data folder | Make the project with its database in a Docker volume instead: `./sb new main2 --db-in-docker-volume` |
| A port is taken | New projects pick free ports by themselves. `./sb doctor` shows who uses which |
| The tests fail after a change | `./sb restore main` |
| You deleted a project by mistake | `./sb restore <name>`, as long as its backups are there |
| You want to remove a project | `./sb destroy <name>` (asks first, takes a last backup, keeps the backups) |

## What was tested, and what was not

Tested on a Linux machine (Intel) on 24 December 2026, with the same Docker images that a Mac uses:

- A new project: all 11 services start, and 23 checks pass: database, password sign-in through the pooler, data API with and without keys, Auth (create a user, sign in, wrong password), Storage (private upload and download), Realtime, dashboard password, Edge Functions, ports closed to the network.
- Backup of a running database while it was being written to, then the project destroyed completely and restored. Afterwards: the user signs in with the old password, private rows are still private, the Vault secret decrypts, the stored file is identical, and Postgres's own consistency check finds nothing.
- Restore over a running, deliberately damaged project; backup and restore of a stopped project; an encrypted backup (wrong passphrase refused, right one restored); a damaged backup is refused; only the newest backups are kept.
- Two and four projects side by side, each with its own ports, passwords and backups.
- Migrations from a website folder, and the copy between two projects that `import-cloud` uses.
- Interruptions: a backup and a backup check stopped half-way leave nothing behind; two backups at once are refused; an encrypted restore that is cancelled leaves no opened copy.
- The new-Mac case: an empty kit folder plus one encrypted backup file brings the project back.
- The script under the old bash 3.2 that macOS ships, with a non-GNU toolset.
- An independent review of the script found 12 faults, among them a restore that could remove the backup it was restoring from. Eleven are fixed, and the fixes are part of the tests above. The twelfth lies in Supabase's own scripts and is described under Security.

**Not tested, because it needs your Mac:**

- Anything on macOS itself: Docker Desktop, the database folder on the Mac's file system, `./sb install`, start at login and the daily backup (`./sb autostart`), the Time Machine exclusion, the notification after a failed backup.
- Apple Silicon. The images are published for it, but they were run here on Intel.
- `import-cloud` against a real Supabase Cloud project. It was run between two local projects.
- An update of a project that holds data from the older release. The update from v0.8.6 to v0.8.7 was run on a new project, which then started and passed its tests.
- Many gigabytes of data. The test database was small.

So the first run on your Mac is the real test. Run `./sb test main` and `./sb check-backup main` there before you rely on it.
