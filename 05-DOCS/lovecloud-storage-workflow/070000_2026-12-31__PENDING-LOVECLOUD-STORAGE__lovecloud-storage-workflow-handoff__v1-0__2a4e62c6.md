# LoveCloud storage workflow and ledger service

| Field | Value |
| --- | --- |
| Owner | Shannon J. Love |
| Date | 2026-12-31 |
| Version | v1-0 (plan only; nothing installed, copied or renamed) |
| DOCID | PENDING (permanent ID waits on the registry fixes below) |
| PARA | 070000_SYSTEM-AUTOMATION |
| Flowchart | [`070000_2026-12-31__PENDING-LOVECLOUD-STORAGE__lovecloud-storage-workflow-flowchart__v1-0__d37c0179.png`](070000_2026-12-31__PENDING-LOVECLOUD-STORAGE__lovecloud-storage-workflow-flowchart__v1-0__d37c0179.png) (PDF: [`070000_2026-12-31__PENDING-LOVECLOUD-STORAGE__lovecloud-storage-workflow-flowchart__v1-0__e12ac546.pdf`](070000_2026-12-31__PENDING-LOVECLOUD-STORAGE__lovecloud-storage-workflow-flowchart__v1-0__e12ac546.pdf)) |
| Live version | Claude Doc "LoveCloud storage workflow and ledger service" |

This handoff stands on its own: it holds the role map, the servers, how data moves, the ingest-to-naming steps, the ledger service, the rollout order, the open decisions and the repo sources. It holds no passwords, keys, tokens or server addresses.

## At a glance

Koofr stays the one working copy, and one ledger service on the Oracle server keeps a nightly, read-only record of every file in every cloud. The ledger flags duplicates and bad names and suggests moves. It never moves, renames or deletes anything by itself. Every recurring job runs on the servers, so nothing waits for the MacBook to be on.

- **Working copy:** Koofr, in the PARA tree, with the inbox at `010000_INBOX`.
- **Backup copies:** iDrive e2, one bucket per PARA folder in Dallas, with a second set in Virginia.
- **Sources to empty into Koofr:** Dropbox (about 3.66 TB), pCloud (2.20 TB, full) and Google Drive.
- **iPhone:** captures go straight into the Koofr inbox through the Koofr app, and review happens in Safari on a page Oracle serves over Tailscale.
- **Servers:** Oracle runs the ledger, the file-ID registry, the intake sorter and every copy. The new Hostinger VPS, live by Jan 2, runs the parts reached from outside: the agents’ read-only MCP server, Jellyfin and Stash.
- **MacBook:** optional. Maestral and Rclone UI work when it’s on, and nothing waits for it.

Nothing in this plan has been installed, copied, renamed or committed. Every step waits for Shannon’s OK.

## Role map

Each cloud has one job, and rclone is the only engine that moves data between them.

| Tool | Used for | How it connects, and where | Who reads it |
| --- | --- | --- | --- |
| rclone | Reads and copies between every cloud | One remote per cloud, in its own config on Oracle and the new VPS; a Mac copy is optional | Ledger, sorter, mounts, MCP server, review page |
| Rclone web GUI and Rclone UI | Browse and compare the clouds from anywhere | rclone’s built-in web GUI from `rclone rcd` on Oracle, Tailscale only, opened in Safari; the Rclone UI app on the Mac is optional | Shannon |
| Koofr | Working copy of the PARA tree, and the inbox | rclone remote `koofr`; read-only mounts with watchdog on the servers; Koofr app on the iPhone for captures | Shannon, Jellyfin, Stash, agents (never private media) |
| iDrive e2 Dallas | Backup copy, one bucket per PARA folder | rclone S3 remote, `s3.us-central-1.idrivee2.com`; only Oracle writes | Ledger |
| iDrive e2 Virginia | Second backup copy in another region | rclone S3 remote, `s3.us-east-1.idrivee2.com`; only Oracle writes | Ledger |
| Dropbox | Source to empty into Koofr (about 3.66 TB); its inbox folder is pulled into Koofr | rclone remote `dropbox` on Oracle | Ledger; agents’ Dropbox connectors |
| Maestral | Optional: offline copies of a few Dropbox folders | Mac only, selective sync; nothing waits for it | Shannon |
| pCloud | Source to empty (2.20 TB), then a cold second home for private media | rclone remote `pcloud` on Oracle | Ledger |
| Google Drive | Google Docs and client sharing; the rest moves to Koofr | rclone remote `gdrive` on Oracle; Docs copied as docx, xlsx, pptx | Shannon, clients, agents’ Drive connectors |
| iCloud | Apple apps only, outside the automatic path | Native on iPhone and Mac; phone captures go to the Koofr inbox instead | Shannon |

**iDrive e2, checked read-only on Dec 31:** Dallas has 12 buckets (`sjl-010000-inbox` to `sjl-090000-quarantine`, plus `sjl-060000-media-library`, `sjl-protected-copies` and `sjl-registry-backups`). Virginia has 10 (`lovecloud-idrivee2-…`). All are empty apart from folder markers. `sjl-protected-copies` keeps old versions and locks every new file for 30 days in compliance mode, so nobody can delete it in that time.

**iCloud stays out of the automatic path.** rclone can read it, but rclone marks that backend experimental, and its sign-in needs Shannon’s Apple ID password and a 2FA code every 30 days ([rclone docs](https://rclone.org/iclouddrive/)). A server job would stop each month until he signed in again. Phone captures go to the Koofr inbox through the Koofr app instead.

**Maestral** syncs only the folders you pick ([Maestral docs](https://maestral.app/docs/selective-sync)), so it’s a convenience for working offline on the Mac. Oracle pulls the Dropbox inbox into Koofr whether the Mac is on or not.

## Servers and connections

| Machine | Job in this plan | Always on? |
| --- | --- | --- |
| Oracle (sOs) | The only machine that writes: intake sorter, text and OCR extraction, AI tag suggestions (Ollama), name check, nightly ledger, review page, file-ID registry, rclone web GUI, every approved copy and the Dropbox inbox pull | Yes |
| New Hostinger VPS (live by Jan 2, 2027) | Serves files out only: read-only Koofr mounts, Jellyfin, Stash, the agents' read-only rclone-mcp server, Nginx Proxy Manager | Yes |
| Old Hostinger VPS (Nexus) | Kept until the new VPS is checked, then retired | Until the move |
| iPhone | Captures into the Koofr inbox through the Koofr app; review page in Safari over Tailscale | No |
| MacBook | Optional: Maestral and the Rclone UI app | No, and nothing waits for it |

Oracle, the VPS and the iPhone reach each other over Tailscale. Only the agents' MCP server is reached from the internet, through Nginx Proxy Manager with sign-in. Each server keeps its own rclone config, with keys from 1Password; none are in this file.

## How data moves

Every copy runs one way, from the old clouds into Koofr and from Koofr into iDrive, and none of them deletes at the far end.

![LoveCloud storage workflow flowchart](070000_2026-12-31__PENDING-LOVECLOUD-STORAGE__lovecloud-storage-workflow-flowchart__v1-0__d37c0179.png)

In words:

1. **Capture:** the iPhone shares files into `koofr:010000_INBOX` through the Koofr app. Oracle pulls the Dropbox inbox folder into the same inbox. The MacBook can add files when it's on; nothing waits for it. iCloud stays manual.
2. **Oracle works the inbox:** identify (hash and pending ID), extract facts (PDF text, OCR, photo data), suggest AI tags (Ollama, suggestions only), propose the PARA folder and v2-1 name, and record everything in the nightly ledger.
3. **Review:** Shannon approves or skips each proposal on the review page, in Safari over Tailscale.
4. **Apply:** Oracle renames and moves each approved file into its PARA folder on Koofr, with its `.sjl.json` and `.sha256` files.
5. **Backups:** Oracle copies Koofr to iDrive e2 Dallas each night, and Dallas to Virginia each week. Copies never delete at the far end.
6. **Sources:** Dropbox, Google Drive and pCloud are copied into Koofr once, folder by folder, after approval.
7. **Serving out:** the new Hostinger VPS mounts Koofr read-only for Jellyfin, Stash and the agents' rclone-mcp server. Agents never see private media.

Oracle and the VPS reach each other over Tailscale, and the iPhone reaches the review page the same way. Oracle is the only machine that writes, and only for copies Shannon has approved. Private media goes to Koofr and pCloud only: it’s bigger than the whole 2 TB iDrive plan, and it stays out of every folder the agents read.

## The LoveCloud ledger service

The ledger is one nightly job on Oracle that lists every cloud read-only, keeps one record of every file, and writes a short report. Oracle is the right home because it is always on, already holds the file-ID registry (port 8786) and rclone, and isn’t part of the Jan 2 move.

| Part | What it does | Built from |
| --- | --- | --- |
| Scanner | Lists each cloud with `rclone lsjson --recursive --hash` and stores path, size, date and hash per file | rclone, a systemd timer like the toolkit’s existing ones |
| Record of what lives where | One table, file by file, plus totals per PARA folder per cloud | SQLite on Oracle first; the registry’s PostgreSQL later |
| Duplicate check | Same file in two places that aren’t meant to hold it, and copies inside one cloud | Hash match inside a cloud; size and name across clouds |
| Name check | Flags records whose names break the approved convention v2-1 | The toolkit’s `lovecloud_governance` checker |
| Suggestions | Proposes moves, renames and deletions in a review file | The toolkit’s `cloud-sorter` rules, in dry-run mode only |
| Health | Pings Uptime Kuma after each run, so a missed night shows up | status.shannonjlove.cloud |

**What the ledger never does:** move, rename, delete or upload. Every suggestion waits in the review file until Shannon approves it, and then the copy runs as its own step.

**Review from the iPhone:** Oracle serves a small review page on the tailnet, opened in Safari with the Tailscale app on. Each suggestion shows the file, the proposed folder and name, and the reason, with Approve and Skip. Approved items run in the next copy job on Oracle. The page is still to be built; until it exists, Shannon can read the report in the Koofr app and reply here.

**Expected copies aren’t duplicates.** Koofr to iDrive e2 Dallas and Virginia, and private media on Koofr and pCloud, are planned copies. The ledger only flags a copy outside that list.

**Hashes differ between clouds.** Dropbox uses its own hash type, so a file in Dropbox and in Koofr can’t be matched by hash without downloading it. The ledger flags cross-cloud matches by size and name, and confirms one with a download only when Shannon asks.

**Private media stays separate.** The ledger lists 060000\_PRIVATE-MEDIA in a report of its own, kept outside every folder the agents can read.

**Where the report goes:** a dated report file in `koofr:Koofr/070000_SYSTEM-AUTOMATION/ledger/`, readable in the Koofr app on the iPhone, on the review page and by the agents. It shows counts and sizes per cloud and PARA folder, new duplicates, name problems and pending suggestions.

## Ingest to naming

Every new file enters through `010000_INBOX` and is checked, tagged and sorted on Oracle. It gets its final name in one step, when Shannon approves its move from the inbox into a PARA folder on Koofr. The Hostinger VPS takes no part in ingest; it only serves files out.

The steps follow the governed intake workflow already approved in the manual (page 45, v10.2) and the naming and tagging service standard (page 53), using tools the toolkit already has.

| Step | What happens | App | Runs on |
| --- | --- | --- | --- |
| 1. Capture | New files land in the Koofr inbox from the iPhone. Oracle pulls the Dropbox inbox folder into it. | Koofr app share sheet on the iPhone; rclone pull for Dropbox | iPhone and Oracle |
| 2. Identify | Waits until the file stops changing, takes its full SHA-256 and gives it a pending ID (`PENDING-<sha8>` today, `PENDING-INTAKE-` after the v2-1 update) | cloud-sorter | Oracle |
| 3. Extract facts | Reads embedded metadata, PDF text and OCR text, with the source of each fact kept | cloud-sorter (PDF text, then Tesseract OCR); ExifTool and FFprobe for photos and video still to add | Oracle |
| 4. AI tags | Suggests topic tags and a one-line description, marked as suggested until accepted | A local model on Oracle through Ollama | Oracle |
| 5. Sort and name | Proposes the PARA folder and the full v2-1 name | cloud-sorter rules, `lovecloud_governance` checker | Oracle |
| 6. Analyse | Nightly record of every cloud, duplicates and name problems | Ledger | Oracle |
| 7. Review | Shannon approves, edits or rejects each proposal | Review page on Oracle, opened in Safari over Tailscale | iPhone, or any browser on the tailnet |
| 8. Apply | Renames and moves the file into its PARA folder, writes the `.sjl.json` and `.sha256` files, then the nightly copy carries it to iDrive | rclone; the file-ID registry for the permanent ID | Oracle |

**When a name is applied:** at step 8, in the same move that takes a file out of the inbox. Not earlier, because SHA8 must come from the finished file and the PARA code isn’t settled yet. Not after the copy, because `rclone copy` never deletes: a rename on Koofr after the copy would leave the old name sitting in iDrive as a second copy.

**AI tagging:** the manual asks for a locally hosted model, and its AI tags stay suggestions until accepted (page 45, sections 6.8 and 10; page 53, section 6). So the plan uses Ollama on Oracle. Ollama runs on Hostinger today for the memory agent; Oracle’s free memory has to be checked before a model goes there. FileTagger fits later for searching across clouds, once its planned self-hosted mode exists. Today it is a hosted web app. Private media goes to no AI tool unless Shannon says so.

**Permanent IDs:** the registry on Oracle works but isn’t ready to issue real IDs. A Dec 29 handoff found four problems: its ID format, a false health warning, IDs already used in documents, and no backup job. Until those are fixed, approved files keep their `PENDING-` ID and get the permanent one later. That swap is the one rename v2-1 allows after naming.

**Where the repos disagree:**

- **ID format:** the registry issues `SJL-YYYYMMDD-NNNNNN`; convention v2-1 and the checker expect `SJL-CLOUD-NNNN`. The LoveCloud repo’s BookStack access guide also documents the registry’s format. The handoff recommends `SJL-CLOUD-` starting at 0100.
- **Pending IDs and sidecars:** cloud-sorter writes `PENDING-<sha8>` into a `.tags` file; v2-1 uses `PENDING-INTAKE-` plus 8 random characters in a `.sjl.json` file. cloud-sorter needs updating to v2-1.
- **Review folder:** cloud-sorter sends unmatched files to `010000_INBOX/Review`; the v12.0 guide and the draft folder tree use `010000_INBOX/review-required/`.
- **System folder names:** workspace notes use `070000_SYSTEM-REGISTRY` and `080000_AUTOMATIONS-AI`; the standard uses `070000_SYSTEM-AUTOMATION` and `080000_APPLICATION-DATA`. Shannon approved the rename once the tools are updated.
- **Where intake runs:** page 53 names a Hostinger pilot folder for intake. This plan runs intake on Oracle so the VPS only serves out.
- **Mac-only tagging:** the hybrid repo’s auto-tagging and file-routing pages (February 2026) describe Hazel rules and LaunchAgents on the Mac. Page 45 makes Hazel and Hookmark optional add-ons that intake must not depend on.

**Sources:** LoveCloud-Canonical-Manual `book-34/pages/page-45-…` and `page-53-…`; lovecloud-toolkit `handoffs/…lovecloud-naming-convention-handoff__v2-1__e8af5f51.md`, `handoffs/…lovecloud-naming-registry-session-handoff__v1-0__0d83b3a4.md`, `scripts/cloud-sorter/README.md` and `scripts/governance/`; Hybrid-Personal-Cloud-Server-Infrastructure `03-AUTOMATION/auto-tagging/README.md` and `03-AUTOMATION/file-routing/README.md`; LoveCloud `bookstack/access-workflow.md` and `filesystem-tree-hierarchy/README.md` (a placeholder, with no rules yet). Convention v2-1 is the newest naming version in the four repos.

## Rollout order

The dry run on Oracle comes first, because it measures Koofr’s free space and the real duplicate count before anything is built.

1. **Oracle, now:** Shannon adds the rclone remotes there with `rclone config`, keys from 1Password. Dropbox, Google Drive and pCloud each need one browser sign-in. On a server, rclone gives a command to finish it on any device that has rclone, such as the Mac, once. Then he runs dry run v2.3 (described below) on Oracle. It lists every cloud and every iDrive bucket, finds same-size, same-name files over 1 MB, and shows what would copy into Koofr. It copies nothing.
2. **New Hostinger VPS, by Jan 2:** join it to Tailscale, then carry over Nginx Proxy Manager, Jellyfin, Stash and the read-only rclone-mcp server. Add read-only Koofr mounts with the toolkit’s watchdog. Keep the old VPS until the new one is checked.
3. **Oracle, after the move:** install the ledger as a nightly timer in report-only mode, the Dropbox inbox pull, and rclone’s web GUI on the tailnet.
4. **iPhone:** add the Koofr app to the share sheet so captures go to `010000_INBOX`, and bookmark the review page once it exists.
5. **First week:** Shannon reads the nightly reports on the iPhone and marks which duplicates and name fixes to act on.
6. **Approved copies, folder by folder, all on Oracle:** Dropbox, Google Drive and pCloud into Koofr with `rclone copy`, which never deletes. Then Koofr to iDrive Dallas each night, and Dallas to Virginia each week.
7. **MacBook, optional:** Maestral for offline Dropbox folders and the Rclone UI app, when it’s on.

**Dry run v2.3:** the read-only test script for Oracle is kept in the project folder (`lovecloud-dryrun-test.sh`) and in the Claude Doc, not in this file, because it names private folders. It lists every cloud and iDrive bucket, finds likely duplicates, shows what would copy into Koofr, and copies nothing.

## Decisions for Shannon

Ten choices are Shannon’s; everything else in this plan follows from what he has already decided.

1. **Movies folder:** the draft PARA tree puts movies in `040000_RESOURCES/media-library`, but the iDrive bucket is `sjl-060000-media-library`. Convention v2-1 keeps 060000 for private media only. Which place should movies have?
2. **Private folder in Dropbox:** the agents’ Dropbox connectors can see it. Move it to Koofr and pCloud first, or disconnect those connectors until it’s moved?
3. **iCloud through rclone:** keep it out of the automatic path, with phone captures going to Koofr through the Koofr app, or add a read-only rclone iCloud remote on Oracle that stops every 30 days until he signs in again?
4. **Protected copies:** `sjl-protected-copies` locks every new file for 30 days, and nobody can lift that early. Keep 30 days, or pick another period before the first real copy?
5. **Jellyfin:** keep it public through Nginx Proxy Manager, or Tailscale only?
6. **Before the move:** add a read-only check of the current Hostinger rclone-mcp server?
7. **Rclone UI fork:** update it from 3.6.0 to 4.0.0 now, or after the dry run?
8. **AI tagging tool:** a local model on Oracle through Ollama now, with FileTagger later for search across clouds? Or FileTagger as the tagger, which today sends files to a hosted service?
9. **Capture names:** give new inbox files the v2-1 capture name (`010000`, a `PENDING-INTAKE-` ID, `v0-1`) automatically, or keep their original names until the approved move?
10. **Permanent ID format:** use `SJL-CLOUD-NNNN` starting at 0100, as the Dec 29 handoff recommends, and fix the registry’s four problems before it issues real IDs?

## Repo sources

Read on Dec 31, 2026, read-only:

- `shannonjlove/lovecloud-toolkit` at `eeab359`: naming convention v2-1 handoff, naming registry session handoff, `scripts/cloud-sorter/`, `scripts/governance/`
- `shannonjlove/LoveCloud-Canonical-Manual` at `702ed78`: book 34, page 45 (governed intake v10.2) and page 53 (naming and tagging service)
- `shannonjlove/LoveCloud` at `17371de`: `bookstack/access-workflow.md`, `filesystem-tree-hierarchy/`
- `shannonjlove/Hybrid-Personal-Cloud-Server-Infrastructure` at `cfe96f1`: `03-AUTOMATION/auto-tagging/`, `03-AUTOMATION/file-routing/`, node roles
