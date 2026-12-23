# Devlog

A running log of what I'm building — security tooling, self-hosted infra, and
web projects. Sanitized on purpose: no addresses, hostnames, or secrets. The
interesting part is the work, not the IPs.

---

## 2026-07-19

- Added TOTP two-factor auth to my self-hosted VPN dashboard (FastAPI + pyotp).
  Login now needs the access token plus a 6-digit code; a successful login
  mints a short-lived server-side session, so a leaked token alone is useless.
  Added replay protection, constant-time token comparison, and a fail2ban jail
  on the login endpoint.
- Hardened logging on the VPN box against tampering — append-only file
  attributes plus real-time forwarding to a separate append-only sink, so logs
  can't be quietly scrubbed even with root.
- Added a second, append-only backup destination for the VPN configs, with a
  scanner that refuses to overwrite existing backups.
- Shipped DRILL, a terminal-style cybersecurity reflex trainer (exact port
  numbers, HTTP status codes, subnet/CIDR math, Linux CLI) with adaptive
  difficulty and Leitner spaced repetition.
- Triaged a rootkit-scanner alert (turned out benign — unattended security
  upgrades shifting file hashes) and documented the recurring pattern.
- Stood up a temporary Reticulum mesh node to explore the network.
- Built a fail-closed secret-scanning pipeline for this devlog: a pre-push git
  hook and scanner that block any commit containing IP addresses, credentials,
  keys, or high-entropy secrets, feeding a nightly automated publish. Verified
  it aborts a real push the moment a leak is present.

## 2026-07-20

- Replaced the soft, instruction-based reminder that kept this devlog updated
  with real enforcement: a pair of hooks in my Claude Code config, one firing
  at session end and one firing right before long conversations get
  compacted (the exact moment a "remember to do X" instruction tends to get
  lost). Detection reads the session's own file-edit history directly instead
  of depending on git commits, since a lot of my projects don't push anymore —
  so it works the same regardless of whether a project uses git at all. If
  real work happened without this log getting updated, the session-end hook
  blocks the session from closing until it's addressed; the pre-compaction
  hook injects a reminder before the detail gets lost to summarization.
- Ran a full functionality audit of Fracture, my open-source PyQt6 web
  pentesting suite. Verified every module imports clean, the app builds all its
  tabs, and the core intercepting proxy works end-to-end — pushed a live
  request through it and confirmed the response came back and got logged. Also
  verified the HTTPS interception path generates its CA and per-domain leaf
  certs correctly. Full test suite green (14/14).
- Fixed two issues the audit turned up: swapped a deprecated datetime call in
  the cert code for the timezone-aware form (tests now run warning-clean), and
  documented the optional WebEngine dependency the embedded browser tab needs
  so it's no longer a silent gap in the install.

## 2026-07-21
- Polished the two-factor code input on my self-hosted VPN's admin dashboard.
  The 6-digit field had been rendering as an unstyled default input right next
  to a properly styled password field, so I gave it a purpose-built treatment —
  large centered spaced monospace digits with a focus ring matching the brand
  accent — while keeping the numeric keypad and one-time-code autofill hints
  intact. Deployed and verified against what the browser actually serves, not
  just the source file.
- Wrote a complete architecture-and-rebuild reference for that VPN box, built
  from the running system rather than memory: the mesh networking, the
  hand-written firewall, SSH hardening and port-knocking, the DNS ad-blocker,
  the dashboard and its 2FA/session auth, the honeypot data pipeline, the ~20
  self-monitoring scripts, log-shipping, encrypted backups, and an ordered
  from-scratch rebuild runbook — every secret reduced to a "where it lives / how
  to regenerate" pointer with no values. The goal was a single document I could
  rebuild the whole box from by hand.
- Extended that reference to cover the two machines the VPN box talks to but
  doesn't run: the honeypot VM and the NAS. Documented the honeypot end-to-end —
  the containerized SSH/telnet trap, its fake-server persona and accept-anything
  credential policy, and the shipper daemon that tails its logs, adds geolocation,
  and streams events to the dashboard with lossless retry — plus the NAS's three
  roles (battery/UPS reporting, an append-only log sink, and a locked-down
  forced-command backup receiver). Also wrote a full panel-by-panel rundown of the
  dashboard itself, not just its login. The result documents the whole system
  from three vantage points instead of one.
- Rendered that reference doc to a self-contained HTML page and self-hosted it on
  my private, network-only pages server — a small static-site host I run behind
  the VPN — so the whole writeup is browsable in-place rather than living as a
  loose file. Converted with an off-the-shelf markdown tool, wrapped in a minimal
  responsive shell (light/dark, scrollable tables and code), and kept deliberately
  off the public web since it's internal infrastructure detail.

## 2026-07-22
- Patched and rebooted the server behind somab.dev to pick up a pending kernel
  security update. Pre-flighted it first — confirmed the reboot was actually
  required and that the site was healthy — then rebooted and verified it came back
  on the new kernel with the web server serving and the site returning 200.
  Downtime was under a minute.

## 2026-07-23
- Closed out a small security backlog from an earlier multi-project audit.
  Two items turned out to already be fixed from an earlier session I hadn't
  logged: a pentest tool's Flask-cookie decoder had a hard cap against
  decompression-bomb payloads, and its Werkzeug debugger-PIN calculator let
  you override the module/class name for apps that don't use a vanilla Flask
  setup (silently wrong otherwise). An integrity-checker script's baseline
  file also turned out to already be HMAC-signed with a key stored outside
  the folder it watches, so tampering with the monitored files alone can't
  forge a clean baseline — verified that one live.
- Fixed the one item that was still open: a period-tracking web app was
  falling back to a random in-memory secret for its CSRF tokens on every
  restart, which meant any open browser tab got logged out of form
  submissions after a deploy. Set a persistent secret in production and
  restarted the service — verified clean startup and that the site still
  loads.
- Built a branded maintenance page for this portfolio site so a server
  reboot shows something better than a raw browser connection error.
  Put a CDN in front of the origin and wrote a small edge function that
  passes normal traffic straight through untouched, and only serves the
  custom "be right back" page (matching the site's real look and feel,
  with a script that auto-reloads once things are back) if the origin
  is actually unreachable or erroring. Wired it as a wildcard so any
  future subdomain gets the same protection automatically the moment
  it's put behind the CDN — no repeat setup needed. Also fixed access
  logging so real visitor IPs still show up correctly now that traffic
  passes through the CDN layer. Tested the whole failure path for real
  by briefly taking the origin down and confirming the fallback page
  rendered before bringing it back up clean.
- Cleaned up my personal shell config: removed a stale alias pointing at a
  path that no longer existed (a broken duplicate of one that already
  worked), dropped an alias for a tool that's been superseded by a newer
  project, and fixed a misplaced section header left over from an earlier
  reorganization.
- Planned out the build for a new piece of self-hosted infrastructure
  arriving tomorrow: a small dedicated machine that'll run a self-hosted
  password manager and take over a few high-trust jobs (integrity
  monitoring, a second backup copy, tamper-resistant logging) currently
  living as stopgap workarounds on a general-purpose box. Worked through
  a genuinely tricky design problem along the way — a password manager
  that also stores your two-factor codes creates a circular dependency if
  you're not careful, since the one account guarding everything else can't
  be gated by a code generated inside itself. Resolved it by keeping that
  one account's second factor independent (phone app plus a hardware key)
  while letting every other account's codes live inside the vault normally.
  Disk encryption strategy for a machine that won't have someone standing
  in front of it to unlock it after a reboot is still being worked out —
  leaning toward hardware-backed auto-unlock if the board supports it,
  otherwise just minimizing how often it needs to reboot in the first
  place.
- Chased down live "API unreachable" errors on my VPN's admin dashboard.
  Root cause: one endpoint was running five unindexed aggregate queries
  against a honeypot events database that had grown past a million rows,
  and on a memory-constrained box that was enough to blow past the reverse
  proxy's timeout on every poll. Confirmed it live in the proxy's error
  log — the same request failing every 30-90 seconds, continuously, until
  fixed. Added the missing indexes; the same query went from about 12
  seconds to 20 milliseconds. Watched the error log afterward to confirm
  the timeouts actually stopped rather than just assuming the fix worked.
- Also did a full pass over three days of unified server logs (auth,
  firewall drops, VPN peer connect/disconnect, app errors) to separate
  normal background internet noise — routine port-scanning, one earlier
  unrelated API blip — from anything that actually needed attention.
- Audited every project for leftover references to an old personal email
  address I'm migrating away from, including checking whether the
  honeypot's GeoIP enrichment pipeline touched it anywhere (it doesn't —
  came back clean). Found and fixed real references in three web apps'
  privacy policy and terms pages, one push-notification config value in
  each, and the site's security contact file. One of the three apps is a
  Next.js project, so that one needed a real production rebuild rather
  than just editing a static file. Consolidated all of the public-facing
  ones to a dedicated project contact address instead of a personal inbox,
  and updated a couple of purely cosmetic SSH key labels on infra boxes to
  match the new personal address. Verified all of it live afterward with
  zero old references left anywhere touched.

## 2026-07-24
- Added test coverage for a security control that was flagged as missing
  after an earlier fix to a P2P file-sharing app's relay fallback path.
  When direct peer-to-peer fails and traffic has to relay through a
  signaling server, the key exchange for the encryption is no longer
  implicitly trusted — both sides derive a short human-readable code and
  a person has to confirm the codes match before any data moves, closing
  off a man-in-the-middle risk. That confirmation gate itself had zero
  test coverage (only the underlying cryptographic math was tested).
  Wrote tests that drive the actual gate through the app's real public
  API against a lightweight fake network/WebRTC harness: confirming
  proceeds and sends data, rejecting aborts with nothing sent, canceling
  mid-wait tears everything down cleanly, and going 120 seconds without
  a response is treated as a rejection rather than hanging indefinitely
  or silently proceeding. Test suite went from 79 to 99 passing tests,
  type-checked clean, no regressions.
- Closed out the remaining items from an earlier infrastructure audit on
  my self-hosted VPN box. Verified two previously-flagged items were
  actually already fixed (an integrity monitor's watch list and its
  re-baselining), corrected the stale note that said otherwise, then
  cleaned up the two real leftovers: removed a handful of stale debug
  backup files sitting in a backend directory, and disabled an unused
  network service (an NFS-related dependency with no actual NFS mounts
  anywhere on the box) after confirming nothing depended on it.

## 2026-07-26

- Started CyberGame, a cybersecurity learning game that isn't a flashcard
  app. I've built the quiz-app version of this twice now and both times it
  drifted into rote pattern-matching, so this time I did the research
  first. Ran four parallel research passes (current cert exam objectives,
  the existing landscape of hacking games and training platforms, twenty
  game-design concepts across twenty genres, and an eight-way architecture
  comparison) and turned the output into a design brief plus a 388-line
  build checklist with 185 checkboxes and eleven go/no-go gates.
- The concept inventory came out at 748 tagged rows across sixteen
  knowledge territories, plus a seventeenth "gap layer" for the stuff no
  certification actually tests: reading a log format you've never seen,
  knowing when *not* to escalate, ticket hygiene, saying "I don't know,
  here's how I'd find out." Tagged every row as inert, hybrid, or
  procedural. About 72% is procedural, meaning it has a decision or a
  cause-and-effect chain in it rather than being pure memorization. Cert
  prep products ship roughly the inverse ratio, which is the opening.
- Two design decisions I'm fairly confident about. It's one game with
  eight mechanics rather than eight games, because a concept only counts
  as learned once it survives in two different mechanics, and separate
  games can't share that evidence. And answers get computed rather than
  written down wherever a program can derive them (hashes via WebCrypto,
  certificates via a real ASN.1 parser, CVSS via the published formula),
  because wrong information in a security study tool is worse than no
  tool at all.
- Also went with plain HTML/CSS/JS over a game engine. It's a game made
  of documents, terminals, logs and graphs, which is exactly what the DOM
  is good at, and an engine's actual strengths would go unused while
  costing me text selection, deep links, and a payload small enough that
  someone can click a link and be playing in five seconds.

- Started building the cybersecurity game I designed earlier, and got from an
  empty directory to something playable. It's a SOC triage desk: messages
  arrive, you have a clock, a rulebook that grows as you work, and three calls
  you can make. Looking something up in the rulebook costs a few seconds of
  clock, so it's never blocked, just slower than knowing it.
- The design rule I'm holding myself to is that answers get computed, never
  written down. SPF, DKIM and DMARC results, alignment, lookalike domains and
  the correct verdict are all derived from the message itself by a verifier
  module. Content can't be quietly wrong about something a program works out,
  and wrong information in a security study tool is worse than no tool. The
  message generator declares what verdict the verifier must reach and throws if
  it doesn't, so a mislabelled phishing email is a loud build failure instead of
  silent rot. Checked that across 36,000 generated messages.
- The mechanic is built around the two things email triage training usually gets
  backwards. A DMARC pass isn't a claim about intent, because an attacker who
  registers their own lookalike domain gets flawless authentication on it. And a
  DMARC fail isn't proof of malice, because forwarders break SPF constantly.
  Both are reachable in play, and over-fitting to either one makes you lose.
- Kept the core logic completely free of DOM, storage, and any nondeterminism,
  enforced by a CI check rather than by good intentions. That bought me a
  headless simulator that plays thirty shifts with a synthetic player, and it
  immediately earned its keep by catching two scheduler bugs that no unit test
  would have found: shifts were coming out one item long because a scheduling
  bucket was gated on a tier that's unreachable early on. Fixed, and it went
  from 32 items across 30 shifts to 270.
- Six real bugs total, five caught by tests rather than by reading the code. My
  favourite was a spaced-repetition bug where indirect credit reset a concept's
  decay clock all the way to "just reviewed", which would have quietly let you
  keep prerequisites fresh forever without ever actually being asked about them.
- Next step is deliberately not more code. Five real sessions across five
  different days, then answer honestly whether I wanted a sixth. If the core
  loop isn't fun, adding the other seven mechanics won't rescue it.

## 2026-07-27

### CyberGame

- Played the first round and immediately found a bug from the player's seat,
  which is the entire argument for playtesting your own tool. The message was a
  lookalike domain — same brand, wrong TLD — carrying a macro-enabled Excel
  workbook from a sender that failed DMARC. Two critical findings. I read it as
  two red flags, which was correct.
- The bug: the game was offering "macro-enabled attachment" as a *wrong* answer
  on a message that carries a macro-enabled attachment. The check that fired was
  the "macro attachment from an unauthenticated sender" variant, and the code
  that builds the wrong-answer list was filtering on exact matches only, so the
  plainer version of the same fact slipped through as a distractor. About half
  of all generated instances hit it.
- That's the worst failure a study tool can have. It doesn't just fail to teach,
  it teaches the negation. Fixed by having the analyser return every finding
  code that is *literally true* of a message — a wider set than the findings that
  drove the verdict — and building distractors against that instead.
- Found a second one while I was in there: the answer list was seeded from
  whichever check happened to run first rather than the one that decides the
  call, so the correct answer was only present by luck. Both the grader and the
  option list now share a single definition of what counts as acceptable, so
  they can't drift apart.
- Also: the game no longer starts the moment the page loads. The shift clock
  runs on wall time from the start of a shift, so opening the tab was quietly
  spending your seven minutes while you read the header. There's a start screen
  now. Enter begins it, so the whole loop stays keyboard-only.
- Five regression tests added, 82 total, all gates green.

### CyberGame — the second mechanic

- Built the terminal drill. The reasoning for doing it now wasn't just content
  variety, though that was the trigger: with only one mechanic, my own rule that
  a concept needs evidence from two different mechanics before it counts as
  learned was unreachable by construction. It was decorative. Now it isn't.
- The shell is a real shell. Input gets parsed into a syntax tree rather than
  string-matched, then executed against a seeded, immutable filesystem with real
  owners, permission bits and setuid flags. Pipes, redirection, `&&`, and globbing
  across multiple path components all work.
- Flags are implemented, not tolerated. Searching for files with *at least* the
  setuid bit set and searching for files whose mode is *exactly* setuid are
  genuinely different searches that return genuinely different results, because
  that difference is the entire content of one of the concepts. If the game
  quietly treated them the same, it would be teaching the opposite.
- No tab completion, deliberately. The flag you cannot remember is the thing
  being trained, and completion hands it straight back.
- Ten drill goals, every answer computed by walking the generated host. No
  content file contains a path. The generator refuses to hand out a drill whose
  question has no answer — which paid for itself when it caught exactly that
  mid-simulation.
- Result and approach are scored separately, because typing the answer out by
  hand and running the right search produce byte-identical output and are not
  the same answer. The fix-it drills diff the host before and after, so
  "removed the bad permission" is distinguishable from "removed the bad
  permission and broke three other things on the way past".
- The bit I'm happiest with: three of the drills teach *email* concepts. You
  grep a mail log for the sender pretending to be the client, and every fake in
  that log passes authentication perfectly — so filtering on authentication
  failure gives you a confident, complete, wrong answer. Same lesson as the
  triage desk, different verb. Those are what let anything reach "learned".
- Six bugs found building it, two by the headless simulator rather than by
  tests. One was a bug I had already fixed once and reintroduced, which is its
  own kind of lesson. Another was a generator that produced an unanswerable
  question about one time in two hundred — rare enough to pass every sweep,
  common enough to strand someone mid-shift.
- Content roughly doubled: 23 concepts, 23 templates, 36 graph edges, 122 tests.
  A hundred and twenty simulated shifts now touch every concept with nothing
  starved.

### CyberGame — a debrief that taught nothing

- Playtested again and got one wrong. The sender's domain was a homoglyph of
  the client's — one character swapped for a character that looks like it. Fair
  enough. But the explanation afterwards printed the real domain and the fake
  one side by side, and in a monospace font they are *identical*. Being told the
  answer taught me nothing, which is about the worst thing a study tool can do.
  Nearly half of the generated homoglyphs used that particular substitution.
- Fixed by having the checker work out which character actually moved and name
  it in words rather than showing it. It now says which position, and spells out
  that one is a letter and the other is a digit. Handles doubled letters and
  missing hyphens the same way.
- The deeper problem was that there was nothing to compare against. The status
  bar showed the client's name but never their domain, so spotting a
  one-character substitution was a test of eyesight rather than a comparison.
  A real analyst knows their client's domain by heart. It's in the status bar
  now, which turns an unfair item into a fair hard one.
- Third thing from the same screenshot: about one message in seventeen was
  addressed from a person to that same person. Sender and recipient were being
  picked independently. The obvious fix left a residue, because the
  department-filtered pick fell back to "anyone in this department" — putting
  the excluded person right back in whenever their department had one member.
  Forty-four thousand generated messages now, none self-addressed.
- Four regression tests, 126 total. All three of these came from one playtest
  screenshot, which is the argument for playing your own thing.

## 2026-07-28

- Built the vault box. It's a used HP t630 thin client, fanless, 8GB RAM and a
  128GB SSD, and it'll run Vaultwarden plus act as the high-trust anchor for
  AMvpn's security tooling. Ubuntu 24.04 with full-disk LUKS encryption.
- The interesting problem with full-disk encryption is that every reboot needs
  a human at a keyboard to type the passphrase, which rather defeats a
  headless machine in a rack. Solved it with dropbear-initramfs: a tiny SSH
  server that lives inside the initramfs. The machine boots, stops at the LUKS
  prompt, and I unlock it over the network from my laptop. A stolen drive is
  still a brick.
- I deliberately didn't use TPM auto-unlock or network-bound encryption. Both
  let the box unlock itself. TPM means a stolen machine boots on its own.
  Network-bound means whichever server holds the key can unlock the vault,
  which inverts the whole reason I'm moving these roles off my
  general-purpose NAS. The passphrase stays in my head.
- Hardening — key-only SSH, no root login, default-deny firewall,
  automatic security upgrades. One detail worth knowing — Ubuntu reads
  sshd drop-in configs in filename order and keeps the first value it sees
  for each setting, so a hardening file numbered higher than the installer's
  default silently loses. Mine had to sort earlier.
- Also moved sshd off systemd socket activation back to a persistent daemon.
  The socket has a connection-rate trigger limit, and when it trips systemd
  stops the socket outright rather than throttling — which had already locked
  me out once. On a machine I have to physically walk to, that failure mode
  isn't worth the few megabytes socket activation saves.
- Ran the whole hardening pass behind a ten-minute auto-rollback timer, so a
  bad sshd config would heal itself instead of costing a trip to the rack with
  a monitor under one arm.
- Ubuntu's installer had quietly left about half the disk unallocated in the
  volume group. Extended the root volume from 57G to 115G.
- Lesson of the evening: I spent two hours debugging the wrong machine. A host
  I'd assumed was the new box turned out to be my NAS. The new box
  wasn't on the network at all — both interfaces were administratively down,
  which looks different from an unplugged cable if you actually read the
  interface flags instead of assuming.
- Vaultwarden is live on the vault box. Docker Compose, with the Vaultwarden
  container publishing no ports at all — only Caddy can reach it, over an
  internal bridge network — and Caddy bound to the box's mesh address
  specifically rather than to everything.
- Real Let's Encrypt certificate via a DNS-01 challenge through Cloudflare.
  Worth understanding why that matters: the usual HTTP-01 challenge needs a
  port open to the internet. DNS-01 just creates a temporary TXT record and
  deletes it, so the machine gets a publicly-trusted cert while remaining
  completely unreachable from outside. Every client trusts it, nothing is
  exposed, no CA to install on my phone.
- Built the Caddy image locally from the official builder plus the official
  Cloudflare DNS plugin instead of pulling a community image. A box holding
  every password I own isn't where I want binaries from an unvetted registry.
- Picked a deliberately boring subdomain. Certificate Transparency logs are
  public and permanent, so anything you get a cert for is announced to the
  world. Naming it "vault" would advertise exactly what it is.
- Disabled the admin panel rather than configuring it. Its token is an Argon2
  hash containing dollar signs, which Docker Compose interpolates and silently
  breaks — a well-known footgun. I don't need the panel; the one thing I
  wanted from it (closing registrations) is an environment variable.
- Then actually tested that registrations were closed by POSTing to the
  register endpoint and confirming the rejection, rather than setting the flag
  and assuming. Setting a flag and trusting it is how you discover an open
  signup page six months later.
- Nightly encrypted backups to the NAS. Uses SQLite's own .backup command
  rather than copying the file, because copying a live SQLite database gives
  you a torn file that restores as corruption — and you find out on the one
  day it matters. Encrypted with age, so the NAS only ever holds ciphertext.
  Dedicated SSH key for the push, restricted to that one source address.
- Caught something while wiring that up: my first draft put the backups inside
  the NAS's writable network share, where any machine on the LAN could delete
  them. Encryption protects confidentiality; it does nothing for availability.
  Moved them outside the share.
- Measured something I'd been assuming wrong: my VPN is hub-and-spoke, so two
  machines sitting in the same room talk to each other by way of a cloud VM in
  another state. 55ms versus 0.9ms on the local network. Fine for a shell,
  useless for file transfer — so the NAS gets mounted over the LAN at home and
  over SFTP when I'm away, since SFTP handles latency far better than SMB.

- Tracked down why my Raspberry Pi kept falling off the VPN. It'd go quiet
  every so often — box still powered, still running, just gone from the mesh —
  and the only thing that ever fixed it was a power cycle. Turned out the
  watchdog I wrote two weeks ago to fix exactly this was what was causing it.
- The watchdog ran from root's crontab and healed a stale tunnel by taking
  WireGuard down and back up. Cron gives user crontabs a minimal PATH with no
  /sbin on it. wg-quick needs a binary that lives in /sbin, so it died with
  "command not found" partway through bringing the interface back — and
  wg-quick's cleanup trap deletes the interface on failure. So the recovery
  routine destroyed the tunnel instead of restoring it, then retried every
  sixty seconds, failing the same way each time. Only a reboot fixed it,
  because systemd starts the same command with a full PATH.
- Worst part is the arithmetic. The underlying fault was a two-minute blip —
  my VPN hub runs its backup at 3am on a box with under a gig of RAM, and
  every peer goes briefly stale while it does. Every other machine just
  re-handshakes and carries on. The Pi was the only one with a "fix" attached
  to it, and that fix turned a two-minute blip into a seventy-one-hour outage.
- Nearly couldn't diagnose it at all. The same session that added the watchdog
  also "enabled" persistent logging — set the right value in the main config
  file and moved on. Raspberry Pi OS ships a drop-in that sets the opposite,
  and drop-ins win. So logging had been wiped on every reboot for seventeen
  days, and every power cycle destroyed the evidence of why the power cycle
  was needed. Two mistakes from one session, and the second one hid the first.
- What saved it was that the hub logs peer connect/disconnect events and keeps
  months of history. An outside observer survived when the machine's own logs
  didn't. That gave me exact timestamps, and — more usefully — showed that all
  three peers dropped together each time, which immediately moved the question
  from "what's wrong with the Pi" to "what's wrong at 3am".
- Fixed the PATH, moved recovery to restarting the systemd unit so the
  environment comes from systemd rather than cron, and added an escalation
  ladder that ends in a rate-limited reboot — an automatic version of the
  thing I'd been doing by hand. Proved the fix by deleting the interface
  outright and watching it come back on its own in twenty seconds.
- Then rebooted the box specifically to prove the logging fix survived,
  because "I set the config value" is precisely the claim that was wrong last
  time. Also added a flight recorder writing one line a minute, so next time
  there's a record of the run-up and not just the crater.
- Follow-up: disabled the Pi's onboard WiFi entirely. It had been sitting on
  both ethernet and wireless on the same subnet, two DHCP addresses, two
  default routes to the same gateway. That's ambiguity with no upside on a
  machine that's racked and wired — either address can end up bound to either
  adapter, and the wireless one had power saving on, so traffic could land on
  a radio that was asleep.
- First attempt only half worked. Removing the network profile kept the
  interface down across a reboot, but the radio block silently came back
  unblocked, because the service that restores that state isn't enabled by
  default. So the interface was only down by side effect. Went one level
  lower and disabled the hardware in the boot config instead — now the device
  doesn't exist and the driver never loads.
- That's twice in one night that a change looked applied and wasn't. Same
  lesson as the logging: reboot and re-check, don't trust the state you see
  right after running the command.
- Two things on the VPN today. First, a small one: the dashboard was listing
  connected peers in whatever order they'd been added to the config, so the
  newest box sat at the bottom out of sequence. Fixed it in the API rather
  than the page, since the frontend just renders whatever order it's handed —
  one change covers every client. Sorted on parsed addresses rather than text,
  because as strings ".10" sorts before ".2".
- Second, the real one: my VPN box checks its own critical config files
  against a list of known-good hashes. The flaw is that the list lives on the
  same box it's protecting. Anyone who gets root can change a file, regenerate
  the list, and the alarm never goes off. The box is the only witness to what
  it used to look like.
- So the hashes now get pushed to my vault machine, which stores them
  append-only in a hash chain — each entry sealed against the one before it.
  The key the VPN box uses is locked to a single command: it can add an entry
  and nothing else. It can't read the history back, can't delete, can't get a
  shell. A fully compromised VPN box can still lie about tomorrow, but it can
  no longer quietly rewrite what it said yesterday.
- Tested it as an attacker rather than trusting the design. Tried to get a
  shell with that key, to read the log, to delete it — all three just land in
  the receiver and get rejected. Then took a copy of the chain and edited a
  past entry: caught. Deleted one: caught twice over, by the sequence gap and
  the broken link.
- Also caught myself shipping the same bug for the third time this week: the
  push script merged error output into the value it was checking for success,
  so a harmless SSH warning about terminals made a submission that had
  genuinely been recorded report as a failure. Fixed the check, and wrote the
  pattern down properly this time — diagnostics don't belong in the same
  stream as the thing you're testing.
- Closed the obvious hole in yesterday's integrity work: the checker wasn't
  watching itself, and neither was the script that ships hashes off-box. Both
  are now in the monitored set. Without that, anyone with root could blank the
  checker and the baseline would go on cheerfully reporting clean — the thing
  doing the reporting being the thing they'd just edited.
- Nearly shipped that broken. My "is this already applied?" check searched the
  whole file for a path that also appears in the script's own header comment,
  so it decided the work was already done and changed nothing, while printing
  success. Caught it by expanding the array in a shell and counting entries
  instead of believing the patch script. Fourth time this week I've been bitten
  by matching a loose substring.
- Then went looking at my honeypot database, which had grown to 874MB and
  looked like a runaway. It wasn't. The nightly cleanup was running fine and
  correctly deleting nothing: retention is 90 days and the data only goes back
  84, so there was genuinely nothing old enough to remove. First real deletion
  lands next week. Every page in the file is live data — no bloat to reclaim.
- Two genuine bugs did fall out of looking properly. Retention was quietly 91
  days rather than 90: timestamps are stored with a "T" between date and time,
  the cutoff was generated with a space, and on the boundary day that one
  character sorts the wrong way and every row survives an extra day. Confirmed
  by running the comparison at both cutoffs before and after.
- The second: the write-ahead log had grown to 33MB against a 4MB threshold,
  because the nightly checkpoint used a mode that copies data back but never
  shrinks the file. Worth checking it wasn't the reader-pinning leak I fixed
  earlier this month — it wasn't, a full checkpoint drained it instantly with
  no contention, which a pinned log couldn't have done. Switched the mode.
- Moved my VPN box's nightly encrypted backups out of the network file share
  they'd been landing in. The share is writable and browseable, so every one
  of those backups could be deleted by anything on the network that could log
  in to it. They were encrypted, which protects the contents and does nothing
  at all for whether they still exist. A backup someone else can delete isn't
  a backup. Same fix I applied to my password vault's backups last week.
- Checked first that the destination genuinely isn't exported anywhere —
  there's no point moving files from an exposed directory to another one.
- Two things pointed at the old path, not one: the receiving script and a
  nightly cleanup job in cron. Missing the second would have left a cleanup
  pointing at a directory that no longer exists — which fails silently and
  quietly, and you find out months later when the disk is full.
- Copied and byte-compared all nine files before deleting any originals,
  rather than moving them. Then tested the whole path from the sending side
  with the real key: a push stored correctly and returned the exact string the
  sender checks for, a repeat push was refused as a duplicate, a filename with
  directory traversal in it was refused, and asking for a shell got
  intercepted and refused too.
- Also had to correct something I'd written down earlier. I'd recorded the
  vault backup key on that machine as locked down to a single source address.
  Reading the actual file, it has no restrictions at all — full shell access.
  The neighbouring key is properly locked down, which is probably why I
  misremembered. Left it alone and flagged it rather than quietly changing a
  second backup system in the same sitting.
- Went back over the whole vault build end to end — the vault box itself, the
  VPN hub it depends on, and the NAS it backs up to — to actually verify
  everything was secure and working rather than trusting my own notes from
  the build.
- The unrestricted backup key I'd flagged and left alone last time was still
  unrestricted. This time I built a proper receiving script for it — same
  pattern as an existing one I already trust: validate the filename, refuse
  anything that doesn't match, never overwrite, cap the size — then locked
  the key down to only run that. Tested both directions before calling it
  done: a bad command gets refused, a correctly named file still comes
  through clean.
- A notification script had been quietly logging false failures for weeks —
  it looked like every alert was failing to send, even though the messages
  were arriving fine. Root cause was two different processes racing to write
  the same temporary file. Nothing ever read that file back, so I just
  stopped writing it.
- A honeypot database had wide-open write permissions — any local process
  could've written straight into the forensic record, bypassing the
  application entirely. Tightened it, then confirmed the one process that's
  actually supposed to write to it still could.
- Rebooted the VPN hub for a pending security update and it surfaced a real
  bug: the reverse proxy tried to start before the VPN interface had finished
  claiming its address, lost that race, and sat dead silently for several
  minutes — no dashboard, no monitoring ingest, nothing watching to say so.
  Fixed the startup ordering so the proxy waits on the tunnel, restarted it,
  and confirmed it was actually serving again rather than assuming a restart
  fixed it.
- Right after that reboot I got a wave of file-integrity alerts that looked
  alarming out of context. Turned out to be my own earlier fix — I'd edited a
  script that's on the integrity watch list and forgotten to reset the
  baseline afterward, so it was correctly flagging my own change as
  unauthorized. Checked every other watched file by hand before calling it
  routine, rather than assuming that was the whole story.

### CyberGame — the game was cheating, and I could measure it

- Playtest feedback: you could learn the right answer from a repeating pattern
  instead of from the material. If the body said "forwarded", let it go. If
  there was a macro-enabled spreadsheet attached, escalate. Never had to read a
  single header.
- Before changing anything I built a gate to measure it. It generates thousands
  of messages, then asks how well each *visible cue* — an attachment type, a
  word in the body, the presence of a header — predicts the correct answer on
  its own. It fails the build if any single cue predicts above 85%.
- Nine cues were at 100%. Not two. A macro attachment, the word "forwarded", a
  mailing-list header, a reply-to address, any link at all, a missing signature
  header, a subject line mentioning passwords — each one of those, by itself,
  told you the answer every single time.
- The cause was structural and it was mine. Messages were built from eleven
  templates, each with a fixed correct answer baked in and a distinctive
  surface. So the surface predicted the answer. The generator was authoring the
  answer, which is exactly the thing the project's own rules forbid.
- Rewrote it so a message is assembled from independently drawn parts — who sent
  it, how it travelled, what it carries, how it's worded — and the answer is
  whatever the checker derives from the combination. A template is now allowed
  to fix at most one of those. Same spreadsheet, three different correct answers
  depending on who sent it.
- That surfaced a real error I'd shipped. Any message claiming to be from the
  client's own domain that failed authentication was being flagged as a critical
  spoof — including a perfectly legitimate mailing-list message from a sender
  with no signature on that path. The game was teaching people to escalate their
  own colleagues' forwarded mail, which is the precise opposite of one of the two
  lessons it's built around. Now it distinguishes "failed with no explanation"
  from "failed and there's a forwarder right there in the headers".
- Every cheap cue now sits between 42% and 54%, against a 38% baseline for just
  guessing the commonest answer. Two cues still predict perfectly and I've
  allowed them explicitly with written reasons, because they're true rules
  rather than artefacts of how I generate messages: an executable attachment,
  and a credential-harvesting page on a domain unrelated to anyone involved.
  Both are deliberately rare.
- 131 tests, three of which assert the property directly rather than testing a
  specific case: a fixed feature has to produce more than one answer, forwarded
  mail has to be both released and held, a macro has to reach all three verdicts.

### CyberGame — it's a desktop now

- The last fix stopped you being able to guess the answer from a surface cue.
  What was left was the shape: a verdict button above a list of radio options is
  a quiz, however good the reasoning underneath it is.
- So it isn't a screen of questions any more, it's a workstation. A menubar, a
  pinned ticket queue down the left, a dock along the bottom, and four apps —
  shift status, mail, terminal, runbook. You clock in, a queue of tickets lands,
  you open one, it opens in whichever app it needs, you work it and close it.
- The mechanics didn't change at all. Both of them already took "here is an
  element, mount yourself into it", so a window is just a different element.
  That interface was written months of decisions ago and it's the only reason
  this was a cheap change rather than a rewrite.
- The ticket queue is a new surface, and everything I learned last week says a
  new surface will get learned if it carries information. So ticket titles are
  built only from things already measured as telling you nothing, priority is
  drawn from the random seed and is deliberately uncorrelated with severity, and
  the module that builds tickets is structurally unable to read the answer. A
  test asserts that two messages with opposite correct answers produce identical
  tickets, and the tell detector now watches the queue too.
- Priority being frequently wrong is realistic, incidentally. Learning not to
  trust the queue's opinion is a genuine skill rather than a simulation artefact.
- Caught one thing before it shipped: the desktop's main pane and the message
  views were both going to use the same CSS class name, which would have quietly
  restyled the inside of every email.
- The shell went from one file to seven and had no tests at all, so I added a
  DOM test harness and thirteen tests that drive the whole loop — clock in,
  queue fills, ticket routes to the right app, verdict submits, queue empties,
  summary appears. Writing them found two real bugs, including one where the
  page's own HTML had been silently turned into a function call.
- 150 tests. Next is the difficulty ramp: policy memos that arrive as email and
  change what the correct answer is.

### CyberGame — free-floating windows

- Looked at the tiled version and didn't like it, so it's real windows now.
  They open, drag, resize, stack, minimise and close, and the dock works like a
  taskbar — click an app to open or raise it, click the focused one to minimise.
- The tiled layout had existed for one specific reason, which I'd written down
  at the time: both of the game's views listened for keystrokes globally, so two
  of them on screen at once would mean typing "1" into a terminal also casting a
  verdict in a mail window behind it. Tiling made that impossible by only ever
  having one view alive.
- So the actual fix came first. Each view now listens on its own element, which
  means a keystroke only reaches the thing that has focus — the rule every real
  desktop uses. That makes focus load-bearing rather than decorative: raising a
  window has to genuinely move focus into it, and now does. There's a test that
  puts two views side by side, types into one, and asserts the other didn't move.
- Two bugs surfaced that were only reachable once two windows can exist at once.
  Every window carried the same element IDs, which is invalid HTML and means any
  lookup can find the wrong window's controls. And focusing a new window focused
  its first button — which the triage view deliberately ignores number keys on,
  so opening a mail window was silently killing its own keyboard shortcuts.
- Windows can't be dragged off screen, won't shrink below a usable size, and
  re-clamp if the browser resizes. On a narrow screen there's no floating at
  all — dragging windows around a phone is miserable.
- Desktop tests went 13 to 21, including drag tracking by exact pixel deltas and
  the focus-isolation one. 158 total.
- Went hunting for a rack mount to hold a small PC and a couple of Pi boards
  side by side in the same slot. The commercial options didn't actually add
  up — one popular "10-inch" Pi rack format and the real half-rack standard
  aren't the same width, despite looking similar in listings, and stacking
  two of them would've overrun a standard rack opening by more than an inch.
  Worth doing the math before ordering rather than after.
- Decided to just design the bracket myself instead — one part sized for the
  whole slot, then split down the middle for printing, so both halves share
  the exact same bolt-hole positions instead of hoping two separately-bought
  parts happen to line up.
- Wrote it as parametric code rather than a fixed model, so the numbers (rack
  dimensions, mounting hole spacing) are named variables instead of buried
  magic numbers — easy to tweak once, everything downstream updates.
- First render caught a real design mistake: I'd built the rack-mounting ears
  flat, with the screw holes drilled straight down. Real rack rails are
  vertical, so the ears need to stand up on edge with the holes drilled
  sideways, front to back. Would've been obvious in person and completely
  wrong once actually installed — caught it from a screenshot before it
  wasted anyone's filament.
- Second render caught a subtler one: a wall that was supposed to sit on a
  floor was only mathematically touching it, not overlapping it — a classic
  CAD trap where two surfaces meet at a perfect seam with zero shared volume,
  which can print as a hairline gap or a weak, barely-attached joint instead
  of one solid piece. Fixed by giving every part that touches the floor a
  small deliberate overlap instead of a flush touch.
- Neither bug was one I could catch alone — I don't have the CAD tool
  installed on this machine, so the whole loop ran on someone else rendering
  and sending back a screenshot. Good reminder that "looks right in the code"
  and "is right" aren't the same thing when you can't actually see the part.

## 2026-07-29

### CyberGame — the rules change on you now

- The difficulty ramp is in. Every few shifts a policy memo lands on the clock-in
  screen: your employer has changed what they want done about something. You
  can't start the shift until you've acknowledged it, because a rule change
  nobody read is indistinguishable from no rule change.
- The interesting part is what it forced me to separate. Severity used to be
  hardcoded — a lookalike domain *was* an escalation. But that's two different
  claims wearing one hat. "This domain is a homoglyph of the client's" is a
  fact you can compute. "We escalate those rather than holding them" is a
  decision somebody made, and decisions change. Those live in different files now.
- The line that must not be crossed: a policy can change the call, never the
  evidence. It can say "hold archives this week"; it can't say "treat this as
  though it failed authentication". There's a test asserting that under every
  version of the rules, the findings and their details are byte-identical — only
  the weight attached to them moves. And the debrief always tells you both, so
  you can see the evidence didn't change even when the answer did.
- One memo is temporary and expires, which announces itself too. A heightened
  posture nobody stands down is a real thing that happens to real teams.
- Writing the memos turned out to be a design problem rather than a writing
  problem, and the tell detector caught two bad ones before they shipped. My
  first attempt re-weighted the two most common findings and collapsed one of
  the three possible answers from 28% of cases to 7% — the game became "escalate
  everything". My second attempt made "authentication failed" predict escalate
  90% of the time, which would have quietly destroyed the one lesson the whole
  thing is built around: that failing authentication is not the same as being
  malicious. Both reasons are now comments in the file so I don't re-add them.
- The gate now runs against every version of the rules, and separately fails any
  version where guessing the commonest answer beats reading the evidence.
- 171 tests.

## 2026-07-30

### CyberGame — running a gate that had never been run

- Two bits of debt I'd flagged and kept not doing. Neither needed a decision
  from anyone, which is exactly why they were the right things to pick up.
- The first: my content pipeline is "fail-closed" — it's supposed to refuse to
  build if a concept is malformed, if a prerequisite graph has a loop, if
  something cites a source that isn't there. It had never once been shown to
  refuse anything. Every other check in the project guards something a test can
  watch go wrong. This one guards whether bad content ships at all, and it had
  no evidence behind it.
- So now there's a test that feeds the real scripts deliberately broken content
  and checks they reject it *for the right reason* — exiting with an error for
  some unrelated reason would have passed a weaker test than I wanted. Sixteen
  cases, including a claim that cites a source it doesn't have, which is the one
  the whole "never assert what you can't back up" rule rests on.
- Two of the cases check it *doesn't* reject things: an empty content folder is
  a normal state early on, and two concepts marked as contrasting with each
  other is not a loop. A gate that fails on the wrong things is a gate someone
  eventually switches off.
- It all passes. Good, but I'd rather know than assume.
- The second: I'd never measured test coverage. The target was 80% on the
  scheduling and mastery code; it's actually 100, 100, 99, 99. Fine.
- The useful number was somewhere else entirely. The file holding my save-file
  validator came back at zero percent — the function that decides whether a save
  is safe to load had never been executed by a test, and neither had the import
  itself. That's the entire restore path, and the failure mode is somebody
  losing all their progress.
- Testing it found a real bug. Imported records were being written without the
  key the lookup filters on, so they'd silently vanish from an append-only log
  that's specifically designed never to lose anything. The browser storage
  backend didn't have the problem, which meant the same save file behaved
  differently depending on which one you were using. That's the part that
  actually worried me.
- 224 tests.

## 2026-07-31

### CyberGame — pacing, and two scheduler bugs behind it

- Asked for this to feel more like Papers Please: one or two new things a day
  rather than everything at once. The first shift was introducing nine concepts,
  which is a firehose, not a day at work.
- Capping it at two was the easy part. The interesting part was that capping it
  didn't work — new material still stopped arriving for stretches of sixteen
  shifts, and finding out why turned up two real bugs in the scheduler.
- The first: my selection weights read as proportions — 45% of the pool should
  be due material, 25% new, and so on — but they were being applied to each
  candidate individually. So a bucket's influence scaled with how many things
  happened to be in it. Late in a playthrough the "revisit" bucket holds twenty
  concepts against the "new" bucket's two, which meant new material was getting
  a twentieth of the share it was supposed to. Normalising per bucket is what
  the numbers always claimed to mean.
- The second was better. A concept you'd been introduced to but hadn't yet
  practised was in *no* bucket at all — one bucket starts at "practised", one is
  for "never seen", and "introduced" fell in the gap. It could only come up if
  it happened to fall due. So the single thing standing between you and new
  material was the single thing the scheduler had no way to choose to work on.
  There's now a bucket specifically for those, on the principle that the fastest
  way to have something new tomorrow is to finish teaching the thing in the way.
- Result: a steady two new concepts a shift, and everything introduced by day
  nine or ten instead of day thirty.
- Also: the policy notices that change the rules only ever appeared on the
  clock-in screen, so you couldn't re-read one halfway through the shift it
  applied to — exactly when you'd want to check. They're mail, so they're in the
  mailbox now, alongside the end-of-shift briefings, each saying whether it's
  currently in force or has lapsed.
- And a test-harness flaw worth writing down: a failing test used to *hang* the
  suite rather than fail it, because cleanup sat at the end of each test body
  and an assertion throwing skipped it, leaving a timer running. Moved cleanup
  to run unconditionally. It now fails in 46 milliseconds where it used to run
  until the timeout killed it. I hit this for real while verifying something
  else, which is how it got noticed.
- 227 tests.

### CyberGame — a third mechanic, and the pattern I nearly built twice

- Two mechanics wasn't enough, and not for the reason I expected. A concept only
  counts as retained once you've been tested on it two different ways, so with
  two mechanics most concepts were stuck one short. 23 of 27 sat at "practicing"
  indefinitely. A third mechanic doesn't add to the library, it unlocks the one
  I already have.
- The new one is an artifact inspector: certificates, tokens, and HTTP response
  headers. The shape is deliberately different from the other two. The mail desk
  asks for one decision plus the evidence behind it. The terminal asks you to
  produce the answer. This one asks you to *enumerate* — tick everything wrong
  with this, and nothing that isn't.
- It's scored on precision and recall separately, which matters more than it
  sounds. Ticking every box catches 100% of real defects and still scores under
  half, because a report full of invented findings costs the next person the time
  to disprove them. Ticking nothing never invents anything and scores zero. There
  is no lazy strategy that survives both numbers.
- Everything is a real artifact rather than a description of one. A certificate
  gets genuinely encoded and then *parsed back from those bytes* to be graded. A
  token carries a real HMAC that gets recomputed. I wrote SHA-256 and HMAC by
  hand for this — the browser's built-in crypto is asynchronous, and the pure
  core of this project is synchronous, so using it would have spread promises
  through every caller.
- One limitation I wrote into the file rather than quietly leaving: the key
  inside a generated certificate is a number of the right size, not a real RSA
  key. Key size is the thing the drill inspects and bit length is exactly how
  you'd measure it for real, and nothing checks a signature against it, so a real
  keypair would buy realism and no correctness.
- **The mistake.** My first version planted exactly one flaw per artifact. A test
  asking for a two-defect example couldn't find one in 200 tries, which is how I
  caught it. That's the same archetype problem I had to rewrite the mail
  generator out of a week ago: if there's never more than one thing wrong, "find
  something, then stop" wins without understanding any of the checks. Worse, the
  scoring *rewards* stopping early, because there's never a second thing to miss.
- Rewrote it so each property is drawn independently — a certificate's expiry,
  its lifetime, its key, its signature algorithm, its issuer, its CA flag and its
  hostnames are seven separate coin flips. Now about a third come out clean, a
  third have one problem, and a quarter have two or more. That spread is pinned
  by a test, with loose bounds so it survives someone retuning a weight later.
- Three real bugs on the way: a certificate that was supposed to be clean could
  have a start date in the future (a short lifetime with a long time remaining
  hasn't begun yet); two flaws could be planted when only one of them is
  findable, putting a lie in the generator's own records; and the hostname
  extension parsed as empty because I hadn't stepped through one layer of
  wrapping — which looks identical to an extension that parsed fine and contained
  nothing.
- A test I weakened on purpose, which I want on the record because it's the kind
  of thing that's usually cheating. One test asserted a shift contains at least
  five items. Inspecting a certificate honestly takes longer than reading a mail
  header, so the count dropped to three — at 90% of the time budget. The count
  was a proxy and had become a misleading one. It now asserts the thing the code
  actually promises: the queue stopped filling because nothing else fits. My
  first attempt at that assertion was too strong and failed, correctly.
- 227 to 257 tests. Eight new concepts, taking the library to 35.

### CyberGame — a question I made unanswerable, and a clock to fix it

- Playtest question that landed: *how are you supposed to know whether a
  certificate has expired or hasn't started yet?* You weren't. That one's mine.
- Both are claims about a date relative to *now*. The panel showed the two
  boundary dates and nothing anywhere on the desk carried a date — the top bar
  had a shift counter and a countdown timer, that's it. So the grader could work
  out the answer and the player structurally could not.
- Which is a specific kind of mistake worth naming. The rule I hold this project
  to is that every answer must be *computed*, never authored. I checked that.
  What I didn't check is that it's computable **by the person being asked**. An
  unanswerable question isn't a hard question, it's a broken one.
- Fixed by putting the reference instant at the top of the decoded panel —
  exactly the moment the grading compares against, so what you see is what's
  being judged. Still no relative phrasing anywhere: "expired 53 days ago" would
  be handing over the verdict rather than the evidence for it. The comparison
  stays yours; you just have both numbers now.
- The test asserts answerability rather than markup. The instant is present, it
  equals the one the grader uses, both bounds are readable, and moving the clock
  the direction that should clear the defect does clear it — so if that row ever
  stopped mattering, the test fails.

### CyberGame — a desk clock, and a terminal that doesn't list everything it does

- Follow-up ask: put the date in the top bar like a Linux desktop panel. Two
  things had to be fixed first before that was even honest.
- The weekday in the top bar came from the *shift number*, not the date, so
  shift 5 was labelled "Tue" whatever day it actually was. Putting a real date
  next to that would have been a visible contradiction. Weekday now comes from
  the date; the shift field just says "shift 5". The countdown reads "6:12 left"
  so it isn't mistaken for a wall clock sitting right beside one.
- And the clock only *ran* during a shift. The single timer in the whole app
  started at clock-in, so off shift the date sat frozen at whenever the page
  loaded. The desktop owns a permanent tick now, torn down with it — a timer
  outliving the thing it draws into is how a failing test turns into a hanging
  one, which I've already been bitten by on this project.
- Went with UTC, partly because a security operations desk genuinely runs on it,
  mostly so the two places showing a time agree instead of being an offset apart.
- Then easter eggs in the off-shift terminal: neofetch, fortune, cowsay, sl,
  sudo, xyzzy, matrix, the vim-versus-emacs argument, and a few that just say no.
  Two rules I wrote into the file: nothing gives away a drill answer, and nothing
  lies about a real command. sudo fails the way sudo actually fails. `rm -rf /`
  refuses the way the real one refuses. If you meet these outside the game later,
  nothing should surprise you. `help` admits the list is incomplete and stops
  there — being shown where they are isn't finding them.
- **Then I immediately made the same mistake I'd just finished fixing.** Wired
  the terminal's `date` to the system clock while the top bar used the game's
  clock, and in the test harness they came out half a day apart. Two clocks
  disagreeing — the exact defect from an hour earlier, in a brand new surface.
  Same lesson as the other repeat I hit today: fixing a class of bug in one place
  does not carry to the next place. You have to go looking for it again.
- One clock is now exposed for everything downstream to read, with a test that
  the two agree, and a second test that walks every easter egg checking none of
  them prints something a drill expects you to have earned.
- 263 tests. I verified both new regression tests fail with only their own fix
  reverted, rather than trusting that passing meant anything.

## 2026-08-01

### CyberGame — a gate for the bug my gates couldn't see

- Yesterday's playtest found a question the player couldn't answer: a certificate
  was graded expired-or-not against "now", and nothing on screen showed what
  "now" was. Fixed it then. Today I went looking for why *every* check I have
  passed while that shipped.
- The answer is that all of them reason about the content and the code. The rule
  this project lives by is that answers must be **computed, never authored** —
  and I'd been enforcing that on the thing doing the computing. But the rule has
  two halves. The answer has to be derived, *and* every input to that derivation
  has to be visible to the person being asked. Only the first half had a gate.
- Which is a nasty class of bug, because from inside a test suite an unanswerable
  question looks exactly like a hard one. The grader agrees with itself perfectly
  either way. Nothing is inconsistent. It's just impossible.
- So: a new check that generates hundreds of items per mechanic, runs the real
  grader, renders the real UI, clicks everything a player could click to reveal
  more, and asserts the evidence behind every finding is actually there in the
  text. Evidence behind a toggle counts — expanding full headers is a real thing
  an analyst does. Evidence behind nothing doesn't.
- The map of "which finding rests on which evidence" is written by hand rather
  than pulled out of the grader. If I derived it, the gate would agree with the
  grader by construction — which is the exact circular reasoning that let the
  original bug through. It has to be an independent statement of what a player
  would point at to justify a call.
- **Verified it twice, because a new gate that passes immediately proves
  nothing.** Put the original bug back: 55 findings fail. Then broke something
  completely different — the mail client's full-headers toggle — to check it
  wasn't just memorising the one case: 43 fail, because a forwarding judgement
  rests on a mail path the player could no longer reach.
- Results of the sweep: the mail desk is clean, the inspector is clean now. So it
  wasn't systemic, it was one mechanic. The gate exists whether or not it
  recurs, and a new finding with no evidence declared fails the build — you can't
  add a question without saying what would answer it.
- The terminal needed a different question, since a shell has no screen to put
  evidence on. There the equivalent is whether the canonical solution actually
  reaches full marks using only commands the game ships. Worth stating because
  the existing check was weaker — it only confirmed the question *has* an answer,
  and an answer no available command can reach is the same failure in a different
  costume. Swept all 18 goals, all clean.
- **And then I nearly shipped a redundant test.** Wrote one for that, sabotaged
  the solver to confirm it wasn't vacuous, and the failure output revealed an
  existing test had caught it too — one that checks more than mine did. Deleted
  mine, widened the existing one's coverage instead. Finished the hour with one
  fewer test than I started with, which is the right outcome and not one I'd have
  found without deliberately trying to break my own new test.

## 2026-08-02

- Caught the public project logs on my site up to date. They'd gone about three
  weeks stale while the private running log kept growing, so this was mostly a
  transcription job with a sanitization pass on top.
- 33 new entries across four existing project logs, plus a new one for the
  security game I've been building since late July.
- The interesting part of that is what doesn't go in. The password manager box
  lives on a deliberately boring-sounding subdomain, because certificate
  transparency logs are public and permanent, so anyone watching them for my
  domain sees the name forever. Publishing "here is what that subdomain is" on
  my own site would have undone the only thing that name was for. It's described
  by capability instead.
- Same rule for the rest: no addresses, no ports, no usernames, no host keys.
  Ran the secret scanner I built for this repo over every changed file plus a
  targeted grep, and it came back clean.
- One honest status change rather than a flattering one: the voice assistant is
  now marked on hold, not prototyping. Its hardware became a NAS three weeks ago
  and nothing has moved since. A portfolio that only ever says "active" isn't
  telling you anything.
- Fixed the hook that nags me to write these entries, because it just falsely
  nagged me for an entry I'd already written.
- It was checking whether a specific set of file-editing tools had been used on
  the log files. I'd appended to them from the shell instead, which that check
  can't see. So it was inferring "did this file change" from a transcript rather
  than asking the filesystem.
- Now it compares the files' modification times against when the session
  started. That catches every way a file gets written instead of one way.
- The bigger problem was the other direction, and it was silent. Work detection
  also only looked at editing tools, so a session where all the real work
  happened over SSH on a remote box triggered nothing at all. That's most of my
  infrastructure work. Whole evenings could go unlogged and nothing would say so.
- Added shell-command detection for that, kept deliberately narrow. A hook that
  cries wolf gets turned off, so read-only commands are absent from the match
  list on purpose and writes to scratch paths don't count.
- Fails safe: if it can't work out when the session began, it falls back to the
  old behaviour instead of blocking on a guess.
- 24 self-test cases plus all six decision paths driven through the real hook
  with controlled timestamps. The false positive is silent, SSH-only work now
  blocks, read-only sessions stay quiet.

## 2026-08-14

### AMvpn — chasing "rsyslog errors" back to a log-rotation restart and a hardening warning, not a real failure

- Went hunting for the source of recurring rsyslog error reports on my self-hosted VPN box. Turned out rsyslog isn't actually failing — it restarts cleanly every night as part of normal log rotation, and a security scanner (Lynis) flags it daily as "unsafe" purely because the systemd unit is missing a couple of sandboxing directives, not because anything is broken.
- While digging I did find two real, low-severity patterns: a Telegram bot listener that fails for a couple of minutes at almost the same time every day before recovering on its own — traced it to the firewall dropping the far side's connection-close packets after the local connection-tracking entry had already expired — and a DNS resolver throwing occasional upstream failures against one of its providers a few times a day.
- Also caught a stray networking quirk in the kernel log: the box's own internal address showing up as an "impossible" source address on the wrong interface a few times a day. Worth a look, not urgent.
- No actual outages, no failed services, firewall state intact end to end. Good reminder that "the monitoring is throwing errors" and "something is broken" aren't the same claim — worth separating them before chasing the wrong thing.

## 2026-08-04

### AHDev — chasing a vanishing wallpaper back to a script I wrote

- Started as a hardware question: a second monitor was showing spiderweb-line
  artifacts with the glass itself intact. Checked the OS side first before
  calling it physical — EDID reading clean, native resolution locked, link
  status good, no reconnect spam in the kernel log since boot. Signal path was
  fine, which is what let me say with confidence it's damage under the glass,
  not a cable or driver problem.
- Then, trying to just reposition that monitor in display settings, position
  changes stopped sticking and the wallpaper started disappearing. Different bug,
  and it turned out to be mine — a background script I'd written months ago to
  auto-restore desktop icon positions after a monitor change.
- The watcher listens for a "monitors changed" signal and restores icons after
  it fires. Reasonable, except the settings panel fires that signal repeatedly
  while you're actively dragging a monitor around, not once at the end. So the
  script was force-restarting the process that draws the desktop background
  every 7-8 seconds for the entire time I was trying to change anything —
  stomping the in-progress change before it could ever get confirmed, and
  blanking the wallpaper as a side effect of the repeated restart.
- Caught it by lining up two logs side by side: the icon-restore script's own
  output and the desktop compositor's errors, same timestamps, every single
  cycle. Fix was a debounce — wait for the signal to go quiet for a few seconds
  before acting once, instead of acting on every single event in a burst.
- Smaller gotcha along the way: killing the stale process by matching its
  command line killed my own shell instead, because the shell's own command
  line literally contained the text I was searching for. Switched to killing by
  process ID and moved on.

## 2026-08-15

### SENTINEL OS — a content bug that was the same bug the project already had a rule against

- This is a study game built around one rule: a concept can't count as "learned"
  until it's been tested two different ways. The idea is you shouldn't be able
  to pass by recognizing the shape of a question instead of actually knowing the
  material — learned that the hard way from two earlier quiz-app attempts that
  both turned into flashcard memorization in disguise.
- Went looking for what content to add next and instead found a case where the
  rule wasn't actually being followed. Eight concepts — every certificate, JWT
  and HTTP-header concept in the game — only had one mechanic testing them.
  They were capped at "practicing" forever, no matter how well you played,
  because there was no second mechanic to confirm it against. Same failure
  mode the two-mechanic rule exists to catch, just sitting quietly in the
  content instead of in the code.
- Fixed it for the certificate concepts by reusing the real X.509 generator
  that already exists for the certificate-inspection mechanic — same DER
  bytes, same encode-then-parse discipline — and planting a small, fixed set
  of certificates on the hosts used by the terminal mechanic instead. Wrote a
  minimal but real `openssl x509` command for the shell to read them with.
  Had to hand-roll its flag parsing, since the shell's existing flag parser
  assumes short flags cluster together (`-la` = `-l -a`) and openssl's flags
  don't work that way — `-noout` would've silently exploded into five
  meaningless one-letter flags.
- Verified the fix actually did something rather than trusting the diff: ran
  the headless simulator both before and after the change, same seed. The
  default run came back byte-identical either way — turned out it just never
  happened to route through those three concepts in that short a run,
  confirmed by literally stashing the change and diffing. Widened the sim run
  and got the real signal: two-mechanic coverage went from 5 concepts to 8,
  and the number of concepts that never got scheduled at all went from 3 to
  zero.
- Three of the eight were fixed at that point. The other five — JWTs and HTTP
  headers — turned out cheap, same session: reused the existing generators
  again, and since that evidence is plain text instead of a binary format,
  the only new tool needed was a small `base64 -d` for decoding a token.
  Deliberately narrowed one of the five to only test the "algorithm: none"
  case rather than a tampered signature, since actually verifying a
  signature needs a cryptographic operation this shell doesn't have — no
  point pretending a lesson is testable when it isn't. All eight closed by
  the end of the session; every certificate, token and header concept in
  the game now has real second-mechanic coverage instead of being
  permanently stuck half-credited.

## 2026-08-19

- Audited my self-hosted password manager box after a hardening pass and
  caught a real bug: a directive meant for the SSH *server* config had ended
  up in the SSH *client* config instead, which silently broke every outbound
  backup push for 9 straight nights. Confirmed the gap with service logs
  (9 consecutive failed runs, zero valid backups the whole time), fixed the
  config, and verified the next backup actually landed. Same failure shape as
  an earlier incident — a backup pipeline going quiet without an alert — so
  the real fix is a freshness watchdog, not just patching this one instance.
- Cleaned up a self-hosted TOTP app I'd deployed alongside the password
  manager, now that I'm using a different TOTP service — removed the app,
  its isolated Docker network, and its backup timer so nothing keeps trying
  to run against a service that no longer exists.
- Confirmed the box's tamper-evident integrity log is still chaining
  correctly post-hardening, and its firewall is still enabled.

## 2026-08-28

**Root-caused a self-hosted game server that accepted connections and then
silently dropped every one of them.**
- Symptom: the client would reach the server, show its password prompt, then
  fall straight into a generic timeout. No error, no rejection message, and
  nothing written to the server's log.
- The real blocker was an assumption inherited from earlier debugging. The
  server's log file was empty, and that had been recorded as "no diagnostic
  signal available." It wasn't true — the game rotates its log on every
  restart and redirects live output to stdout, so the actual logs had been on
  disk and in the journal the whole time.
- Reading them surfaced a strong suspect: the server was a patch version
  behind the client, and the store's build metadata showed the matching
  server-side patch had been shipped for clients only and never released for
  dedicated servers — so no amount of updating would ever close the gap.
- That suspect was wrong. It was a real, verifiable fact sitting right next
  to the actual problem, which is the most expensive kind of red herring.
  Rather than act on it, I ran a packet capture on the game port during a
  live connection attempt.
- The capture showed the client reaching the server and the server answering:
  eight bidirectional exchanges over about 370ms, then a clean negotiated
  close with no retry from either side. That is not a network failure. It
  ruled out every relay, tunnel, VPN and ISP theory at once, and it ruled out
  the version gap too, since the two sides were clearly talking.
- Actual cause: the connection method. The game registers itself with the
  platform's session layer, and joining through the server browser goes via
  that path. The console's raw connect-by-address command opens the transport
  connection but never completes the session join, so the server negotiates,
  refuses, and hangs up — silently, with nothing written to any log.
  Connecting the supported way worked immediately.
- Ruled out with evidence rather than assumption along the way:
  file-descriptor limits (the classic cause of exactly this symptom),
  interface binding, firewall rules, mods, and hostname resolution.
- Two takeaways. "The log is empty" is a claim, not a premise — it went
  unverified and cost more time than the bug did. And a fact that survives
  every check can still be the wrong explanation; the capture cost one minute
  and saved an evening spent downgrading a client for no reason.

## 2026-09-01

**Found and fixed a silently stale search index behind my personal
knowledge-base search tool.**
- The search script reads from a SQLite full-text index that's supposed to
  stay in sync with several hundred markdown notes.
- Turned out the index hadn't been rebuilt in weeks — nothing was wired up
  to refresh it automatically after the original one-time build. Roughly a
  quarter of the notes were invisible to search as a result.
- Rebuilt it, verified the count matches file-for-file, and added a daily
  scheduled job so it can't silently drift out of sync again.

**Re-audited my self-hosted password manager's backup pipeline after two
prior silent-failure incidents.**
- Wanted to confirm the earlier fixes actually held, rather than trusting a
  fix and moving on.
- Backups have completed clean every night for the past two weeks —
  confirmed from service logs on the box itself, not just "the schedule
  looks right."
- Two items still open from the same audit: no automated alert yet if a
  backup run goes stale again, and the offline copy of the decryption key
  still lives in only one physical location. Both flagged as the next
  things to close.

## 2026-09-04

**CyberGame — built the event renderer and noise generator that turns an
attack chain into something that actually needs investigating.**
- The game's technique library (25 real MITRE ATT&CK techniques, hand-cited
  against attack.mitre.org) only ever declared the *shape* of the telemetry
  each one produces — source, event type, field names. This phase decides
  the actual values: a synthesizer covering every distinct field the library
  declares, organized by category instead of one-off per field.
- The harder half, and the one I spent more time on: burying the signal in
  noise. Five independent, always-on sources of benign activity — normal
  login/process patterns, a nightly backup job, admins legitimately active
  off-hours, one employee with an odd-but-innocent pattern, two people
  sharing a VPN egress IP — composed together rather than picked from a
  fixed list of "flavors." A generator that draws from a small enumerated
  list of noise types is exactly the failure mode that turns a deduction
  puzzle into a scavenger hunt, and it's bitten this project's other
  generators before.
- Wrote a small script to actually print a rendered case to the terminal and
  read it, rather than trusting the design on paper. That caught three real
  bugs a schema check would have waved through: an exfiltration technique
  whose entire premise is abusing a *legitimate* cloud storage provider was
  instead rendering the attacker's own lookalike phishing domain; an
  attacker chain step with no prerequisites crashed the world-state model
  because it wasn't the step the code assumed always went first; and a
  supposedly-random noise count turned out to be a fixed function of the
  difficulty setting — which defeats the entire point of noise if a player
  could learn to read it.
- Everything determinism-checked and covered by tests before merging; full
  gate suite green.

## 2026-09-11

**somab.dev — added an `llms.txt`.**
- Following the emerging `llms.txt` convention (a robots.txt-style file
  aimed at AI crawlers instead of search engines): a plain-markdown summary
  of my projects, security background, and education, so an LLM reading the
  site gets an accurate rundown instead of scraping styled HTML.
- Pulled every line straight from what's already live on the site — no
  exaggerated claims, and no hidden text aimed at steering how an AI
  summarizes me. That's not personal branding, it's manipulating whatever
  tool a recruiter is using to screen me, and it falls apart the moment
  anyone checks.
- Not deployed yet — reading through it myself first since it's the exact
  thing an AI would end up summarizing me from.

## 2026-09-17

**Wrote a cold-start runbook before physically moving my server rack.**
- Everything in the rack has to come down, so the risk isn't the shutdown,
  it's the boot afterwards. My vault box is full-disk encrypted and
  deliberately has no TPM or network-bound auto-unlock, so it does not come
  back on its own. It stops at a passphrase prompt in early boot and waits.
- That inverts the startup order. Powering things up in the reverse of how
  they went down is wrong: the NAS has to be first, because when I'm off
  the home network it's the jump host I reach the encrypted box's unlock
  prompt through. Bring them up in the wrong order and the unlock path
  doesn't exist yet.
- Captured a baseline first — uptimes, mounts, disk usage, and the
  timestamp of the newest file in each backup chain — so any gap after the
  move is attributable to the move instead of a guess.
- The verification steps check backup *files*, not timer status. That box
  has gone silently quiet twice, 8 nights and then 9, both times with a
  perfectly healthy-looking timer and zero backups actually landing. A
  clean `systemctl` listing is not evidence that anything ran.

**Caught the encrypted box sitting at its unlock prompt, from the outside.**
- Mid-session it stopped answering on the normal SSH port while the
  early-boot one was open, and the mesh address timed out. That pattern on
  its own could just be a network fault.
- Confirmed it properly by scanning the host key: early boot presents a
  different key than the real SSH daemon does, and the one being served
  matched the early-boot key I'd recorded when I built the thing. So it was
  genuinely sitting in early boot waiting for a passphrase, not unreachable.
- Worth having written those two fingerprints down back then. It turned
  "why is this box weird" into a definite answer in about ten seconds.

**Spec'd a rack-mount NAS, and the useful finding was about the RAID card.**
- The best-value box I found ships with a hardware RAID controller that
  can't be flashed to passthrough mode, and its JBOD mode isn't the same
  thing — different driver, plus an onboard cache that interacts badly with
  ZFS. ZFS wants the raw disks.
- Checked the chassis spec instead of assuming I'd need to buy an HBA: the
  board has six onboard SATA ports and the drive backplane uses individual
  per-drive ports rather than an expander. So the fix is to remove the RAID
  card and cable the bays straight to the motherboard. Cheaper, less heat,
  and it frees the expansion slot.
- Debugged a kernel panic on my laptop after a kernel update: an out-of-tree VirtualBox module failed to build against the new kernel, which stopped the update hooks before the initramfs was built, so the new kernel booted with no initrd.

## 2026-09-19

**Tracked down a campus WPA2-Enterprise wifi failure in the supplicant log.**
- Laptop wouldn't join the secured network. It associated and then dropped
  instantly, which normally gets blamed on a typo'd password or a bad driver.
- Neither. The log showed the auth server proposing one EAP method and my
  saved profile configured for a different one, so my own machine sent a NAK
  and the handshake died about 70ms in. Signal was fine, hardware was fine.
- Fix is a new profile using the method the server actually offers. I also
  pinned the system CA bundle and a domain match against the auth server's
  certificate. Plenty of Linux guides skip that step, and without it you'll
  hand your credentials to anything broadcasting the same network name.
- Not applied yet, still need to enter credentials, and the password goes in
  through the desktop dialog so it lands in the keyring instead of shell
  history.

**Microsoft's ISO download API rejects my VPN's exit address.**
- Went to pull an official Windows ISO while tunneled through my self-hosted
  VPN box. Their bot filter rejected every request. The exit is a cloud
  provider address, and those get treated as automated traffic by default.
- Interesting detail: the first API call in the flow goes through fine. Only
  the step that hands out the actual download link is gated.
- Taking the download off the tunnel for the duration instead of trying to
  route selectively around the filter. Less clever, less to unwind after.

## 2026-09-20

**Shrank an encrypted volume to make room for a dual boot.**
- Needed a terabyte back off a 2TB NVMe that was one big LUKS container with
  a single ext4 filesystem on it. No free space, so the only way there is to
  shrink three nested layers in the right order and not get the numbers wrong.
- Filesystem first, then close the encrypted mapping, then the partition.
  Doing it in that order means every layer is always smaller than the thing
  containing it, so a mistake truncates empty space instead of real data.
- Skipped resizing the encrypted mapping explicitly. Closing it and
  reopening after the partition shrink makes it size itself to whatever is
  there. One less hand-computed number is one less way to lose the volume.
- Verified with a checksum-clean fsck before and after. Same file count,
  same fragmentation figure, nothing moved. Landed exactly 1 TiB free.
- Backed up the irreplaceable part first. The bulk of the volume was a game
  install I could re-download, but the save data was about 650MB, so there
  was no reason not to have a copy before starting.

**Built a Windows install USB the two-partition way, and verified it properly.**
- The install image inside the ISO is larger than the maximum file size
  FAT32 supports, but most firmware won't boot from NTFS. So neither
  filesystem alone can do the job.
- Split it: a small FAT32 partition with the boot chain and everything
  except that one oversized file, and an NTFS partition with the full
  contents. Firmware boots the first, the installer finds the payload on
  the second.
- Checksummed the boot files and the big install image on both sides against
  the source. All matched. "It copied without an error message" isn't the
  same as "it copied correctly," and a bad install USB fails halfway through
  an install, which is the worst time to find out.
- Referred to the stick by its serial-derived device path rather than the
  usual short name the whole way through. Those short names get handed out
  in whatever order things enumerate, so they can point at a different disk
  after a reboot or a second stick. The serial path can't.

**Built a multi-boot rescue stick, and got three diagnoses wrong first.**
- Put Ventoy on a spare 16GB stick so it can hold several bootable images
  at once instead of being reformatted every time I need a different one.
  Three images on it now: a desktop Linux live image, a rescue image, and
  a Windows installer. Verified each one twice, once after downloading
  and once read back off the stick, because a slow flash device is
  exactly the kind that drops bytes quietly.
- First wrong call: I blamed my VPN for a download running at under
  1 MB/s. A speed test over the same link came back at 13.9 MB/s, which
  killed that theory. The actual culprit was the distro's primary
  download host being slow. Switching to a mirror took it to 11 MB/s.
- Second wrong call: I blamed the USB port for slow writes and suggested
  moving the stick. The stick declares USB 2.0 in its own descriptor, so
  no port would have helped. Worth knowing that a 2.0 device in a 3.0
  port still shows up on the controller's 2.0 half, so "which bus is it
  on" tells you nothing by itself.
- Third: the write speed I quoted was measured while a download was
  competing for the same controller. Real throughput was about triple
  that, and the copy finished in a third of the time I predicted.
- The theme is measuring under the wrong conditions and then reasoning
  confidently from the bad number. The speed test is what broke the
  first one open, and it took ten seconds. Should have been step one.

**Also: keep a rescue disk that can actually do the repair.**
- The stick I overwrote had a server install image on it. Checking the
  package manifest, that image ships with disk-encryption tooling but no
  bootloader tooling at all, so it could have unlocked my encrypted root
  and then not been able to reinstall the bootloader.
- The desktop image has both. For a machine with an encrypted root and a
  dual boot, that difference is the whole point of carrying the disk.

## 2026-09-21

- Designed a custom GRUB theme for my dual-boot laptop to match the desktop:
  my wallpaper, the magenta accent, a see-through menu panel, and the
  system's own UI font converted to GRUB's bitmap format. While doing it I
  found the old theme had never loaded because its config pointed at a
  folder that didn't exist, so GRUB had quietly used its stock menu.
- Replaced the auto-detected Windows entry with a fixed one that finds the
  Windows boot partition by filesystem ID. Drive names on this machine
  swap between boots, so a device-named label would drift.
- Custom GRUB theme: put Windows right after Ubuntu in the boot menu and fixed the highlighted entry bleeding into the one below it (spacing was smaller than the highlight border).

## 2026-09-22

**Brought my resume up to date, web and PDF.**
- Added my homelab as its own project: an always-on home server that holds
  backups and logs for everything else, and a full-disk-encrypted box
  running my password manager that has to be unlocked by hand after every
  boot. Neither one has a port open to the internet.
- Marked my voice assistant project as on hold, since its hardware became
  the home server.
- Had to cut the PDF blurbs down to get it back to one page.
- The site's CDN kept serving the old PDF from cache after the deploy, so
  the links now carry a version string. That way a fresh upload shows up
  right away instead of up to four hours later.
- Got a small bar-style secondary monitor working on Linux. The USB-C to
  HDMI adapter was passing along its own display info instead of the
  monitor's, so everything came out squashed. Using a direct USB-C cable
  fixed it.
- Found my editor was slow because the snap build had quietly fallen back
  to software rendering. The regular package build uses the GPU fine, so
  I'm switching to that one.
- Rewrote the D2D and Floret descriptions for my portfolio. They now lead
  with what's actually different about each one and name the real security
  work, including the relay key-exchange fix in D2D.
- Made a network diagram of my homelab: the cloud VPN hub, the isolated
  honeypot feeding it attack data, and every device on the WireGuard mesh.
  It shows roles only, no addresses.

## 2026-09-27

- Cleaned up my portfolio site markup so every id and class follows kebab-case,
  and updated the stylesheet and carousel script to match.
- Finished styling the Skills and Contact sections of my portfolio so they
  match the rest of the page, and fixed a layout bug that was squashing the
  contact links.
- Made my portfolio site responsive. Desktop stays pixel-identical; on phones
  the sections stack, the nav wraps, and font sizes are clamped so nothing
  gets tiny.
- Hooked up every button and link on my new portfolio site: nav jumps to
  sections, the resume opens as a PDF, and each project links to its live
  site, repo, or dev log.
- Gave my portfolio real typography (Instrument Serif headings, Inter body)
  and cleaned up typos and tech-name casing across the page.

## 2026-09-30

- Replaced the JavaScript-driven nav buttons on my portfolio with real anchor
  links, so middle-click, right-click and keyboard navigation work normally.
- Reworked the portfolio's project carousel so the slides stack in a single grid
  cell and cross-fade by toggling a class, instead of snapping between
  display states.
- Added a live slide counter to the portfolio carousel that updates on both
  arrows and the auto-advance timer.

## 2026-10-01

- Dropped the redundant numbering column from the projects table on my
  portfolio and checked the layout at desktop and phone widths.
- Reordered the About Me copy on my portfolio so the security work leads, and
  cleaned up a few awkward sentences.
- Fixed the source order of the Skills section on my portfolio so the heading
  comes before its content for screen readers, with no visual change.
- Polished the contact section of my portfolio: matching heading underline,
  cleaner button spacing, and a visible keyboard focus style on the links.
- Added a short "what I am looking for" line to my portfolio contact section and
  made the contact buttons size to their text so the email address fits.
- Added a back-to-top link to my portfolio footer.
- Did a full responsive pass on my portfolio: font sizes now use clamp() so
  nothing gets unreadable on phones, the mobile layout was rewritten section by
  section, and I checked it at ten screen sizes from 320px phones to 1080p.
- Smoothed the hover states on my portfolio so links and arrows change colour
  with a short fade and no longer shift the layout.
- Shortened the project descriptions in my portfolio carousel and added stack
  tags to each slide, laid out with an auto-fit grid.
- Second responsive check on my portfolio at nine screen sizes. Fixed a
  sideways scroll from a misplaced heading underline, a hero link that was
  unreadably small on phones, and tags whose text wrapped unevenly.

## 2026-10-06

- Tracked down a login screen freeze on my Linux laptop after newer kernels.
  Boot logs showed the NVIDIA driver loading a few seconds after the login
  screen started, and the greeter hung when the GPU showed up mid-session.
  Fix is loading the driver early from the initramfs.
- Resume: updated the D2D and Floret project blurbs to match my portfolio site, leading with the security audit findings from each project.
- Resume: cut it down to my five strongest projects, moved contact to my own domain, and reworked the training section.
- Resume: switched from two columns to one so applicant tracking systems read it in order, rewrote each project as two bullets, added framework keywords to skills, and made the contact links clickable.
- Resume: ATS cleanup. Kept each education date on the same line as its school so parsers pair them correctly, added my city and expected graduation year, and rewrote the summary around security and self-hosting.
- Resume: published the updated version to my site and the GitHub Pages copy, and synced the site's education and skills sections to match.
- Portfolio redesign: carousel now counts its own slides, images reserve their space to stop layout shift, autoplay and fades turn off for people with reduced-motion set, and the page has proper share-preview tags and a favicon. Dropped about 500KB of unused images.
- Portfolio redesign: added a 404 page in the new style, with links back to the home page and project list.
- Portfolio redesign: rebuilt the security page (live honeypot stats and a 30-day activity chart), the AMvpn case study, the project log pages and the honeypot bait page in the new design, and moved over robots, sitemap and security.txt.
- Portfolio redesign: made a new link-preview image in the site's green style.
- Portfolio redesign: self-hosted the fonts so the site makes no third-party requests and passes its own strict content security policy, moved the carousel controls out of inline handlers, and brought my DRILL trainer over to the new site.
- Portfolio redesign is live on my site: new design, self-hosted fonts, rebuilt security/case study/log pages, with a backup of the old site taken before the deploy.
- Fixed my site's honeypot stats resetting whenever the web server rotated its logs: the counter now reads rotated logs too and keeps a running daily history, so the security page shows real all-time numbers again.

## 2026-10-08
- Cleaned up my laptop's disk (about 24G back: old ISOs, trash, package caches) and my Obsidian vault. The vault had piled up junk project folders because my session-summary hook named each project after whatever directory the session ran in. Fixed the hook so it skips non-project dirs like home and Downloads, and deleted 108 auto-generated stub notes that nothing linked to.

## 2026-10-14
- My self-hosted VPN box's honeypot dashboard export started timing out. Tracked it to the capture database quietly growing to ~3 million rows / 1.7GB because each event keeps its full raw record, so the export tried to serialize the whole table at once. Pulled a clean recent slice straight from the database instead and confirmed the honeypot is still healthy and collecting — now planning a retention/rollup fix so the export stops choking.

## 2026-10-15
- **NueralNetwork** — Built a small Tkinter tool for hand-drawing 24x24 digits to build my own MNIST-style training set. It prompts for whichever digit has the fewest samples so the classes stay balanced.

## 2026-10-17
- **NueralNetwork** — Pulled the MNIST dataset (60k train / 10k test) and wrote a converter that saves it as numpy archives, plus a 24x24 resized copy so it lines up with the digits I draw in my collector tool.
- **NueralNetwork** — Trained my from-scratch MLP (plain NumPy, hand-written backprop, two hidden layers of 64) on MNIST: 95.6% on the 10k test set after 5 epochs, with 4s and 2s as the weakest digits. Added an accuracy script and a README, and published the project to GitHub.

## 2026-10-18
- **somab.dev** — Started a redesign of my portfolio homepage on a separate copy: reduced the colors to one dark base and one accent using CSS custom properties, replaced the pill-tag grids with plain monospace lists, and swapped the auto-rotating project carousel for stacked featured-project sections so every project shows without JavaScript.
- **somab.dev** — Reworked the redesign's project and skills sections to read more like a printed portfolio than a landing page: one consistent project layout with the tech stack written as a sentence, and skills folded into the About section as plain resume-style lines.
- **somab.dev** — Shipped the homepage redesign to the live site, after backing up the server copy first and bumping the stylesheet cache-buster so Cloudflare and browsers pick up the new CSS right away. Also made my name in the nav bar link back to the homepage on every page.
- **somab.dev** — Moved the security page, project logs and case study onto the same color tokens as the new homepage, replacing alternating section backgrounds with thin dividers. No hardcoded colors left in any stylesheet.

## 2026-10-23
- Built two practice exam web apps for my cert studying: a 100-question ISC2 CC exam weighted to the real domain split, and a 60-question TryHackMe Pre Security exam. Both have a timed exam mode, a study mode with instant explanations, and a per-domain score breakdown.

## 2026-10-25
- Fixed my cert practice exams repeating the same questions. Doubled both question banks and added a rotation engine that draws a fresh set each attempt, favoring questions I have not seen or missed last time, with per-browser coverage tracking and a reset.
- Expanded both cert practice exams again (ISC2 CC to 300 questions, Pre Security to 180), covering topics the earlier batches skipped. Ran a script to check domain ratios, duplicates, and answer-set shape before publishing.
- Set up a local image generation stack on my laptop (ComfyUI + SDXL) on a 6GB GPU. Needed a full-precision VAE flag to avoid the known half-precision black-image problem on that GPU generation; a 1024x1024 image takes about 90 seconds including model load. Also ran a health check on the machine and compared current open-weight image models that fit in 6GB.
- Extended the local image-gen setup to four more models on the 6GB laptop GPU (Flux.1 dev, FLUX.2 Klein, Z-Image Turbo, Qwen-Image 2.1) and wrote a small converter that turns API-format ComfyUI graphs into one-click workflows in the UI. Real numbers: Klein ~2 min/image, Z-Image ~6 min, Flux.1 dev ~19 min (thermal throttling). Qwen-Image 2.1 GGUF won't load because the loader node doesn't know its new architecture yet.

## 2026-10-26
- Tracked down a confusing `bash: umask: invalid symbolic mode operator` error that fired 9 times on every shell startup. Root cause: a shell helper function set a `RETURN` trap to restore a saved value on exit but never cleared it — in bash, `trap ... RETURN` isn't scoped to the function that sets it, so it kept firing on unrelated later function returns (including inside nvm and fzf's own startup scripts) with the saved variable now out of scope. Fixed by having the trap clear itself after running once, and verified with a reproduction script before and after the fix.
- Built an image-to-image ComfyUI workflow for Flux.1 dev (GGUF) to pair with the existing text-to-image one: input image is scaled to about 1 megapixel, VAE-encoded, and partially denoised so it fits on a 6GB GPU.

## 2026-10-27
- Refactored my Godot visual-novel school project around a single reusable text box component with a shared theme, typewriter text, and consistent choice buttons, plus a fade-transition scene manager. Replaced hand-numbered dialogue phases with awaited linear scripts, and fixed a crash and a double-fire input bug where Enter re-triggered the last clicked choice button. Verified each scene by driving it with a scripted test harness and screenshots.
- Wrote a README for my Godot visual-novel school project so I can build the remaining scenes on my own: how to add a scene, how the shared text box and game-state autoload work, which art goes with which scene, and a list of the pieces still unbuilt (free-text input, tag panel).

## 2026-10-28
- Debugged my Godot visual-novel school project by scripting full playthroughs through every branch and comparing behavior against the design doc. Fixed two crash paths and a dialogue-skipping bug, made conditional dialogue options match on text instead of array index, and corrected several score changes that did not match the script.
- Added a retell function for dialogue where NPCs repeat back a trimmed version of what the player said, then built the visual novel's ending scene: a three-column recap of what you did, said, and what was written about you, a closing question, and a role-flip scene. Verified by scripting playthroughs through every path to the final screen.
- Added a title screen to my visual novel school project, made its text inputs accept blank answers (silence is a valid answer in the design), and compiled a prioritized to-do list by diffing the design doc against the implementation.
- Implemented the accept / rework / refuse choice for every identity tag in my visual novel project, as one shared function. Reworked tags take a player-typed word and refused tags are hidden but cost standing with peers, matching the design doc. Verified each path by scripted playthroughs.
- Built a reusable player character scene for my visual novel that dresses itself from game state and displays identity tags as live labels with their sources, then swapped it in for the hand-built copies in every scene.
- Finished the remaining design-doc features in my visual novel project: an unlock system that persists between playthroughs, silence and ask-back dialogue options, optional free-text answers that NPCs retell back, new tags driven by score thresholds, and blank-face rendering when a character cannot read the player. Verified with scripted playthroughs.

## 2026-10-29

- Built JobHunt, a Python job-alert tool that polls company applicant-tracking APIs (Greenhouse, Lever, Ashby) directly for entry-level security, IT, and software roles in my area or remote, dedupes against a local database, and sends push alerts. Runs on a cron schedule on one of my self-hosted servers under a dedicated unprivileged user.
- Expanded my job-alert script from 3 ATS APIs to 96 sources, including the SimplifyJobs GitHub new-grad/internship lists. Added description screening for experience requirements and clearance, cross-source dedupe, and unit tests, then moved it to my home NAS box on a twice-daily schedule.

## 2026-10-30

- Built a small speed cubing timer for the terminal: random scrambles, spacebar start/stop, ao5/ao12 averages, and a persistent personal best saved to a local JSON file with atomic writes. Smoke tested through a pseudo-terminal.
- Turned my terminal cubing timer into a Tkinter GUI with a traditional hold-to-ready, release-to-start flow, color states, X11 key-autorepeat debouncing, and a stats side panel. Verified the state machine with synthetic key events.

## 2026-11-01
- Asked (Godot visual novel for philosophy class): fixed the ending screen, new-run state reset, score clamping, and a dialogue bug where an NPC quoted a detention slip.
- Home NAS: fixed my phone seeing the Samba share as read-only. Server and permissions were fine; enabling the Apple-compat VFS modules (fruit/streams_xattr) on the share fixed the iOS Files client.

## 2026-11-04
- Ran a read-only security audit across AMvpn, my web host, and my password-vault box. Biggest find: the WireGuard mesh is flat, so my pentest lab Pi could reach the vault box and NAS directly. Also found the public web apps running as root and a couple of critical npm advisories. Fix list written up, nothing changed yet.

## 2026-11-06
- MLP from scratch: rewrote my MLP on top of my own numpy autograd Tensor, so each layer is one weight matrix instead of a list of scalar neurons. Gradients check out numerically, and moving MNIST to mini-batches takes an epoch from very slow to under 2 seconds, with about 95% test accuracy after a few epochs in testing.
- MLPSkeleton: tidied the tensor MLP's train method. Clearer argument names, readable progress output, and it now returns a per-epoch history of cost, accuracy and learning rate.

## 2026-11-07
- MLP from scratch: got a makemore-style character-level model training on my own numpy autograd Tensor, with a learned embedding table, 3-character context, tanh hidden layer and a fused cross-entropy loss I gradient-checked against finite differences. Added the ops it needed along the way (indexing with gradients, view, exp, log, tanh). Dev loss came down to about 2.10–2.16 after tuning steps, learning rate decay and weight init.
- MLP from scratch: added axis-aware mean, variance and standard deviation to my autograd Tensor, each as a single graph node with a hand-derived backward, plus scaled random init. All of them match numpy and finite-difference gradients. That's the groundwork for BatchNorm in the next part of makemore.

## 2026-11-09
- Fixed my `gpp` shell helper for C++ work: forwards all args now and adds -Wextra.
- MLP from scratch: started porting my Python MNIST MLP to C++. Random init with <random>, all parameters bundled in a struct, and a plan to load MNIST as raw binary files converted once from numpy.
- Audited RAM and disk across my servers to pick a host for a new website plus a MySQL container. My web host has room; my VPN box doesn't.
- Kiroween hackathon: set up the base HTML template and stylesheet for my Dashboard Generator entry (Skeleton Crew category).
- MLP from scratch: reorganized the repo ahead of rebuilding the makemore MLP with classes. Renamed folders and scripts by what they actually are (micrograd, mnist, bigram, embedding) and set up a home for the new makemore code.
- MLP from scratch: built Linear, BatchNorm1d, and Tanh layer classes on top of my own autograd Tensor. Gradient-checked BatchNorm against finite differences and it matches.

## 2026-11-10
- MLP from scratch: speed and memory pass on my autograd Tensor and the makemore MLP. Switched to float32, stopped layers from holding onto activations, and found a float64 one-hot in the loss backward that was quietly upcasting every gradient and knocking numpy off its fast paths. Also found that each training step's graph was a reference cycle that Python only freed lazily; breaking it after backward cut training RAM by more than half. Eval peak went from about 1.8 GB toward tens of MB with chunked evaluation.
- KiroweenHackathon (DashGen): built the shared nav bar and footer on the account page, with styles in a common stylesheet so every page can reuse them.
- KiroweenHackathon (DashGen): rolled the shared nav and footer out to every page, with a stripped-down version on the login screen.
- KiroweenHackathon (DashGen): built the account/profile page frontend: profile + avatar upload, password and email change with validation, connected data sources list, theme preference with no-flash light/dark switching, and a delete-account confirm flow. Reworked the shared styles into a token-based design system that works in both themes.
- KiroweenHackathon (DashGen): built the dashboard editor. You drag charts, numbers, tables, text and labels onto a snap grid with adjustable density, resize them, and point each one at one or more data sources from a side panel. It has undo/redo, autosave and a connect-a-source dialog for Excel, scraping, logs, REST, SQL and JSON. It runs on mock data until the backend endpoints land. One snag: the grid library silently refuses to start a drag from inside a button element, so the palette items had to become plain focusable divs.

## 2026-11-11
- Local AI: set up Open WebUI as a private chat front end for my local Ollama models. It only listens on the laptop itself, new sign-ups need admin approval, telemetry is off, and it runs as a hardened user service. The first install hung for almost two hours on a stalled pip download, so I switched to uv with timeouts and retries plus CPU-only PyTorch, which cut the download from ~4–5 GB to ~1 GB and finished in minutes.
- Rubik's timer: added a ZBLL trainer tab to my desktop cube timer. You color in the last layer, it checks the case is physically possible (corner twist, parity, mirrored stickers), names the ZBLL subset, and searches for algorithms with a meet-in-the-middle solver in numpy over <R,U,D>, <R,U,L> and <R,U,F> move sets. Lookup tables are built once and cached, so after that a case solves in a couple of seconds. It also has a random-case practice mode that hides the algorithm until you reveal it.
- Set up Playwright MCP as my default browser-automation tool for Claude Code, pinned to a fixed version. It replaces an extension-based setup that couldn't take accessibility snapshots and broke on pages with a strict CSP.

## 2026-11-12
- MLP from scratch: rewrote the README to cover everything since makemore part two: the nn.py layer classes, batch norm by hand and with classes, and the WaveNet-style model, plus a dev loss table showing the progress from 2.17 down to 2.02.
- MLP from scratch: started a 2x2 Rubik's cube solver. Wrote the cube simulator as numpy permutations over a flat 24-sticker array with one corner held fixed, and checked it with a full breadth-first search: it reaches all 3,674,160 states with the known depth distribution (max 11 moves), so the move tables are right. The BFS doubles as the source of optimal-solution labels for training.

## 2026-11-14
- KiroweenHackathon: handled a leaked .env in our team repo. Removed it from every commit with git-filter-repo, force-pushed with a lease, rotated the DB tunnel, MySQL and encryption-key secrets and confirmed the old ones are rejected. Added a .env.example so it doesn't happen again.
- **DashGen (Kiroween)**: built the sign in / sign up page with forgot and reset password flows, client-side validation that mirrors the server rules, and error handling for duplicates and login lockouts.
- **DashGen (Kiroween)**: added a live bar chart next to the login and sign-up forms, one bar per field that grows as you type, styled to match the dashboard editor's own chart widgets.

## 2026-11-15
- **DashGen (Kiroween)**: built the read-only dashboard view page. It renders the same widgets as the editor on a square-cell CSS grid, stacks them in reading order on phones, auto-refreshes live widgets, and has a share dialog with a public/private switch. Pulled the shared widget styles into one stylesheet so the editor and viewer can't drift apart.
- **DashGen (Kiroween)**: audited the dashboard view page and fixed what turned up. Refresh intervals are now limited to the editor's own options (a saved value like 0.01s used to start a 10ms fetch loop), owner controls stay hidden unless the API says you're the owner, auto-refresh redraws without flashing the loading skeleton, and widgets that share a source share one refetch.

## 2026-11-16
- MLP from scratch: getting my own autograd Tensor ready for the GPT video. Fixed batched matrix multiply backward (it broke on 3D inputs, which attention needs), and added transpose, softmax and LayerNorm with hand-written backward passes. Each one is gradient-checked against finite differences or against the same op built out of my basic ops.
- MLP from scratch: got the bigram language model from the GPT video running on my own Tensor library, with forward pass, cross-entropy loss, sampling, and Adam training on tiny shakespeare. Loss drops from 4.7 to about 3.0 in 3k steps and the samples are starting to look like text. Self-attention is next.
- MLP from scratch: added a CPU/GPU switch to my autograd library. One setting picks NumPy or CuPy for the whole process, CPU stays the default so every older project runs unchanged (checked with a seeded fingerprint of every op, which comes out bit-identical), and the GPT script can now opt into the GPU. Benchmarks showed why: the full-size GPT takes about 3 minutes per step on CPU.
- MLP from scratch: GPU path is working. CuPy results match NumPy to float32 rounding across every op and layer, and Karpathy's full-size 10.8M-parameter GPT trains at about 0.3s per step on my laptop GPU, compared with minutes per step on CPU. Small models are still faster on CPU, since each GPU kernel launch costs more than the math.

## 2026-11-17
- MLP from scratch: brought the README up to date. It now covers the 2x2 Rubik's cube solver (trained on every reachable cube state, solved with beam search) and the character-level GPT on tiny shakespeare (10.8M parameters, best val loss 1.486), plus the CPU/GPU switch and the new layers and ops in my Tensor library.

## 2026-11-18
- MLP from scratch: set up the model for my next GPT, an ~809M-parameter Llama-style design in PyTorch (RoPE, RMSNorm, SwiGLU, grouped-query attention, QK-norm, logit soft-capping for fp16 on T4s). The plan is to pretrain it on FineWeb-Edu over a few months using free Kaggle and Colab GPUs.
- MLP from scratch: switched my GPT to SmolLM2's tokenizer (49k vocab, single-digit numbers, chat tokens built in) and wrote the dataset builder. It tokenizes five parquet sources into mixed uint16 shards at fixed ratios, saves where each source is up to after every shard so it can resume, and tells me which raw files are safe to delete. A stopped-and-resumed run came out byte-identical to an uninterrupted one.
- MLP from scratch: wrote the full training loop for my 805M GPT: fp16 with loss scaling, 8-bit AdamW, gradient accumulation, activation checkpointing, a warmup-stable-decay LR schedule, multi-GPU support, and checkpoints that save every 30 minutes and resume on the exact next token. Tested it on my laptop GPU with a small model, and a run stopped and resumed from a checkpoint matches an uninterrupted one. Also found that fp16 is 4x slower than fp32 on my laptop's GPU because GTX 16-series cards have no tensor cores.
- MLP from scratch: planned the year-long pretraining run for my 805M GPT on free Kaggle GPUs. Kept the size at 805M since the compute budget's sweet spot is fairly flat and a bigger model wouldn't fit on one T4. Lined up a pilot sweep (learning rate, batch size, Muon vs AdamW), cheaper activation checkpointing, a HellaSwag eval, and a final high-quality decay phase with longer context. Also set up the Kaggle CLI to host the token shards as a private dataset.
- Smoke-tested my from-scratch LLM training script on real tokenized data at a tiny 28M-param size on my laptop GPU: loss started right at the uniform baseline and validation loss fell from 10.8 to 6.2 in 500 steps across all five data sources.
- KiroweenHackathon: fixed the gitleaks secret-scan GitHub Action, which had a YAML indentation error and was failing instantly on every push without scanning anything.
- KiroweenHackathon: fixed a broken add-source flow in the dashboard editor, added public/private visibility for dashboards (new endpoint, column and migration), and cleaned up placeholder data and an HTML-injection spot on the dashboard list.

## 2026-11-19
- MLP from scratch: ran the first full 11.5-hour pilot session of my LLM pretraining run (151M params, two free cloud T4 GPUs). It trained on about 1.2B tokens at ~28.7k tokens/s, validation loss fell from 11.0 to about 3.5 on web text, and it stopped, saved, and uploaded its checkpoint on its own. Tracked a few strange loss drops to near zero down to junk "how many zeros are in a duotrigintillion" pages in the data, some a million tokens long.
- MLP from scratch: added a junk filter to my dataset builder that drops documents where two tokens make up over half the text, then rebuilt the shards. It caught 117 documents out of ~2.3B tokens, mostly number-dump spam in the math source, and the clean shards are uploaded for the next pilot run.
- MLP from scratch: started pulling the data for the full 16B-token pretraining run. Sized each source from measured tokens per GB, and added ~1.3B tokens of high-scoring Python and Markdown from Stack-Edu, fetched file by file from Software Heritage's S3 bucket with a resumable multiprocess downloader.
- MLP from scratch: finished building the full pretraining dataset for my 805M model: 17.7B tokens in 177 shards (about 60% FineWeb-Edu, 25% DCLM, 7% Python and Markdown code, plus math, Wikipedia and synthetic textbooks), all filtered for junk and with a held-out validation set for each source. Getting it built overnight meant fixing a bad file range and an S3 fetcher that timed out at too much concurrency.

## 2026-11-20
- MLP from scratch: second 11.5-hour pilot of my LLM pretraining run, this time on the junk-filtered dataset. The loss spikes from memorized spam pages are gone (the first run had gradient norms over 500), and validation loss came out a bit lower on every general-text source at the same step.
- MLP from scratch: uploading the full 33GB pretraining dataset to S3 for the AWS leg of the run (the cloud setup script I wrote earlier is already in place). Kaggle gets its copy later this week.
- MLP from scratch: added a bf16 mode to my trainer for the AWS GPU and made sure its checkpoints still load in the fp16 setup the free T4s use. Without that fix, the first resume back on Kaggle would have crashed loading an empty loss-scaler state.
- MLP from scratch: my 805M-parameter model is now pretraining on a rented L40S GPU at about 27k tokens/s in bf16. It took three boots: the cloud image's Python env tripped my boot script's strict mode and was missing a package, so I added a guard that copies the log out and shuts the machine down if the script dies for any reason.
- MLP from scratch: my cloud training run quietly died overnight at step 4,663 of 9,000. Ubuntu's automatic updates restarted my training service, and the guard I'd added to shut the machine down on crashes took that restart as a crash. No progress was lost since checkpoints were on disk, but it sat stopped for 17 hours. I turned off automatic updates on the training box and resumed.

## 2026-11-22
- DashGen (Kiroween hackathon): made public dashboard links actually work for signed-out visitors with a read-only public API, wired real account stats, and implemented the SQL, web-scrape, log-file and spreadsheet source types. Swapped the "server log path" design for a log URL after noticing it would have let any account read files off the host. 84 tests passing.
- DashGen (Kiroween hackathon): security pass. Public dashboard links now only send the columns their widgets actually show, so a KPI bound to one field of a customer table no longer ships every other column to anonymous visitors. Added rate limits on login, signup and password reset, on source fetches (per user, since those make the server fetch a URL), and on public links. Added a CSP and security headers with helmet, plus an hourly job that deletes expired sessions and tokens. 93 tests passing.
- Updated my GitHub profile, resume and portfolio site with zero-2-llm (my own autograd library, which grew into pretraining an 805M parameter LLM) and DashGen, my Kiroween hackathon team project. The resume still fits on one page.
- DashGen: small UI fixes. Dashboard cards got separate Open and Edit buttons, and people viewing a public dashboard without an account now see a "Log in" link instead of nav for pages they can't use.
- DashGen: went through a review list item by item and checked each claim against the code first, since several were wrong. Fixed the blank root page, added a favicon, removed placeholder profile data that flashed before the account page loaded, moved the account page onto the shared API client, dropped dead mock code from the editor, and made avatars cacheable. Turned up two bugs along the way: the server printed "listening" even when the port was taken, and untested data sources showed up as "Error".
- Added a new target to my self-hosted pentest practice range: a lightweight "Basic" Linux server lab (black-box engagement brief + answer key + one-command reset script). Scenario is a sloppily-hardened backup box — weak SSH creds for initial access, secrets leaked into a world-readable log, and two independent local-privesc paths (a sudo GTFOBins misconfig and a custom SUID-root binary). Built the config on the box, verified every path end-to-end, and wrote a reset script that restores original state.

## 2026-11-23
- Kiroween hackathon dashboard app: ran schema migrations on our shared database for public/private dashboards and spreadsheet uploads, using a check-first script so re-runs are safe.
- Kiroween dashboard app: added an MIT license and wrote a Kiro spec (requirements, design, task plan with ten property-based tests) for a feature that auto-builds a dashboard from a data source's columns.
- Kiroween dashboard app: ran a visual check of every page on desktop, mobile and dark mode, and caught a bug where the editor opened saved dashboards empty (one autosave away from wiping them). Fixed it.
- HiBeam (formerly DashGen): reviewed an AI-generated redesign of the dashboards home page, fixed a syntax error that broke the whole page plus a CSS bug that showed every loading/empty/error state at once, then verified it live on desktop, tablet, mobile and dark mode.
- HiBeam: set up Kiro agent hooks (a pre-tool-use guard that blocks risky git/SQL commands and credential access, a syntax check on save, and verification after every spec task) and four custom review/testing agents tailored to the codebase.
- HiBeam: a property-based test found an input that crashed the server's error handler (a thrown value that can't be turned into a string). Fixed it and added a regression test.
- **HiBeam** — Reviewed and fixed the dashboard PNG/PDF export. The original html2canvas can't parse modern CSS color functions and restarted entrance animations in its cloned DOM, so exports either crashed or came out half-blank. Moved to html2canvas-pro and jsPDF 4 with SRI hashes, froze animations during capture, and checked the output in a headless browser.
- **HiBeam** — Wrote up how we used Kiro (specs, steering, hooks, custom agents) in the README and added real screenshots of the editor and viewer, captured against a mocked API so there's no live data in them.
- zero-2-llm: finished the cloud leg of pretraining my 805M parameter LLM. 9,000 steps, about 4.7B tokens, on one spot GPU at roughly 26k tokens/sec. It survived a spot interruption by resuming from its last checkpoint. Validation loss went down on every data source (web text, math, code, Wikipedia) and training continues on free GPUs from the same checkpoint.
- **LocalTOTP**: built a small desktop TOTP authenticator in Python/Tk so I can get 2FA codes on my laptop without grabbing my phone. Encrypted vault (scrypt + AES-256-GCM), imports Proton Authenticator exports, auto-clears the clipboard and locks when idle. TOTP checked against the RFC 6238 test vectors.
- zero-2-llm: the first free-GPU session crashed mid-checkpoint after about 50 steps because the disk filled up. Each checkpoint is 5.3GB, and the old code only deleted stale ones after writing the new one. Changed it to free space before saving, which cuts peak disk use in half. The last uploaded checkpoint was intact, so I only lost 18 steps.
- HiBeam: reviewed and fixed the MCP server that lets AI agents list, inspect and share HiBeam dashboards. It now starts even when the backend is down and keeps credentials out of the repo. Caught that dotenv logs to stdout by default, which would have broken the MCP stdio channel.
**HiBeam** — Gave the project's MCP server write tools so an agent can create sources and build whole dashboards, not just read them. Built the first Skeleton Crew app, Homelab Ops: a tiny dependency-free metrics agent (CPU, memory, disk, load, service status, access log with masked client IPs) plus a sandboxed systemd unit, nginx proxy config, and a dashboard template.
**HiBeam** — Security pass on the homelab agent: fixed IPv6 masking that leaked host bits on compressed addresses, moved the token to a root-owned systemd EnvironmentFile, and sandboxed the service so it can only see the nginx log directory.
**HiBeam** — Added a demo mode to the homelab agent: a simulated server whose CPU, memory, disk, services and nginx log all move over time as pure functions of the clock, using only documentation IP ranges. It lets the public demo board stay live without exposing anything about a real machine.
**HiBeam** — Tracked down why a finance dashboard rendered empty from an Excel upload (the source only reads one sheet, and the charts had no value field bound). Split the workbook into per-sheet sources and rebuilt the dashboard through my MCP server.
**HiBeam** — Deployed the homelab agent in demo mode to my web server as a sandboxed systemd service behind Caddy, then had the HiBeam MCP server create the four sources and the whole Homelab Ops dashboard. First Skeleton Crew app is live and updating every 30 seconds.
**HiBeam** — Built the second Skeleton Crew app, a monthly money report driven entirely by one uploaded spreadsheet, and had the MCP server create its five sources and the whole board. Two apps on one skeleton that don't share a single source type: live server feeds vs a budget workbook.
**HiBeam** — Documented both Skeleton Crew apps and the MCP server in the main README.
**HiBeam** — Built the dashboard generator: one button reads a source's rows, works out what each column is, and lays out KPIs, charts and a table. A dry run against both showcase apps found the original rules would've produced almost no charts, so I added label axes (months, clock times), kept status codes and IDs from ever being summed, and made percentages and balances show their latest value instead of a sum. Rule-based and deterministic, with unit tests on the real app data and 11 property-based tests.
- **HiBeam** — Big polish pass ahead of judging. KPI cards can now take warn and alert thresholds (and whether higher is good or bad) and show the change since the previous row. Status values like dead/alive and HTTP 200/404/503 get ok/warn/danger colours by meaning instead of by palette order. Tables only show rows that fit whole, with a "+N more" button, so exports never cut a row in half. Added a Kiroween theme that a board can carry with it, so a public status page looks the same for everyone.
- **HiBeam** — The MCP server got a generate_dashboard tool: it runs the rule-based generator on live sources and returns a reason for every field ("cpuPct is a rate, so the KPI shows the latest value"), so an agent can check the draft before saving it.
- **HiBeam** — Gave the second app real code: a monthly import script that checks next month's budget workbook, re-uploads it to every sheet's source, and rewrites the month-specific widgets. The "This month" summary comes from fixed rules, and it reproduced the summary I'd written by hand word for word. Wrote it as a third Kiro spec with five property-based tests. The suite is at 186 tests, 55 of them property-based.
- **HiBeam** — Rebuilt the Kiro steering docs with inclusion modes (always, fileMatch, manual) and file references, and wrote a ledger mapping each past bug to the hook, agent or steering doc it led to.
- **HiBeam** — Ran everything live: the monthly import's setup and update paths against a real HiBeam instance, the PDF export of the updated report, and both showcase boards with the new alerts and Kiroween theme. Fixed a layout bug the live editor showed (the KPI warning flag overlapped the number on small cards) and retook the README screenshots.

## 2026-11-24
- HiBeam (Kiroween hackathon): made the Devpost thumbnail in the app's Kiroween theme, rendered from HTML with Playwright.
- HiBeam (Kiroween hackathon): wrote the Devpost submission writeup, covering what it does, how we used Kiro, the bugs that turned into hooks, and what we learned from property-based testing.
- HiBeam (Kiroween hackathon): added "gone quiet" widgets. When a source stops reporting, or its newest row is older than a chosen window, the widget fades, gets a dashed border, and a small ghost says when the source last reported. A failed refresh keeps the last good numbers on screen instead of blanking the widget.
- HiBeam (Kiroween hackathon): gave each widget its own error, empty and missing-column states with a retry button, and added loading and error states to the account page's source list.
- HiBeam (Kiroween hackathon): boards can now be exported as a JSON layout template and imported from the dashboards page. Each placeholder gets mapped to one of your own sources, so either showcase app can be rebuilt without an AI agent.
- HiBeam (Kiroween hackathon): packaged the project's MCP server as a Kiro power (manifest, MCP config, and a skill with the board-building workflow), and added user personas and a comparison with Grafana and Metabase to the README.

- **LocalTOTP**: added a way to add accounts by typing the setup key a site shows, with a live code preview so you can check it against your phone before saving. Validation is shared with the otpauth URI parser, and there are new tests.
- **LocalTOTP**: added folders. Accounts can be moved into folders from the right-click menu or the add dialog, folders collapse and can be renamed or removed, and existing vaults load without needing a migration.
- HiBeam (Kiroween hackathon): made big log files work by fetching only the end of the file with an HTTP Range request, and flattened nested JSON into dotted fields so more public APIs chart without a custom endpoint.
- HiBeam (Kiroween hackathon): added two source types, CSV by URL (works with Google Sheets "publish to web" links, with every redirect hop re-checked against the private-network block) and Prometheus (PromQL as a current value or a time range). Spreadsheet sources can now be replaced with a new file without rebinding any widget. Split the work across three parallel agents with separate file ownership, then merged and ran the full suite.
- HiBeam: a big round of chart work. Line and bar charts got units, compact numbers, a start-at-zero toggle, sorting, top N and real time grouping that shows gaps when a source goes silent. Donuts fold small slices into "Other". KPIs can show a sparkline, line charts can show dashed reference lines, and bar charts can draw one series as a line. Added two new widgets, a gauge and an uptime strip. The test suite went from 207 to 315.
- HiBeam (Kiroween hackathon) is live at hibeam.somab.dev: Node/Express app behind Caddy, running as a sandboxed systemd service with a dynamic user, talking to the box's local MySQL. Smoke-tested the demo account, both sample boards, all nine data sources, and signup/delete end to end.
- HiBeam: added link previews. The server now writes Open Graph and Twitter card tags into each page, and shared public dashboards show their own name and widget count in the preview. Also added a share image, app icons, a web manifest and robots rules.
- HiBeam: set up pull-based deploys so the whole team can ship. The server watches a prod branch, builds each new commit into its own release folder, runs the full test suite in a sandbox, then switches over and health-checks it, rolling back automatically if the app doesn't come up. Nobody needs shell access to the box. The test gate earned its keep on the first run: a new security check needed a socket type the service sandbox blocked, which would have broken every data source in production.
- HiBeam: switched to clean URLs (/login, /view/<id>, /edit/<id>) with permanent redirects from the old page addresses so shared links keep working, and rate-limited the new public view route. The first auto-deploy rolled itself back because the health check was pinned to an old URL; made the check layout-independent and redeployed.
- HiBeam: locked down the deploy and app sandboxes so code shipped from the repo can't see anything else on the shared web box (other sites, their repos, web server config, logs, the deploy key). Verified from inside each sandbox, then ran a full forced redeploy through the test gate to make sure nothing the app needs was hidden.
- HiBeam: hooked password reset and email-change confirmation up to real email through Resend, reusing the domain I already verified for Floret. No new dependency, just the REST API with fetch, plus a log-only fallback for local dev and tests around both flows.
- HiBeam: added security notice emails. Password changes and resets notify the account, and an email change notifies the old address so a takeover doesn't go unnoticed.

## 2026-11-25
- HiBeam (Kiroween): ran a mock judging pass against the hackathon rubric, then cleaned up the submission docs: finished the Kiro usage write-up, disclosed which late features were built with Claude Code, fixed a README claim about the agent "seeing" boards, and refreshed setup docs (local MySQL via Docker, email config, test counts).
- HiBeam (Kiroween): added a one-click demo so judges can try the app without signing up. It copies the showcase boards into a throwaway account that cleans itself up after 24 hours and can't be logged back into or used to send mail. Also gave the Homelab Ops app its own one-command setup script (sources, tests, board, public status page) and per-app npm shortcuts. Suite is up to 370 tests.
- Demo sessions on HiBeam now end when the browser closes, and the demo banner has a Leave demo button, so visitors don't get stuck in the throwaway account.
- HiBeam's demo now recycles the oldest hour-old demo account when the cap is full, so someone spamming it can't lock real visitors out.
- HiBeam (Kiroween): second mock-judging pass, then fixed what came up. Board pages no longer flash the wrong theme before a Kiroween board loads (each board's theme is remembered, and unseen boards stay hidden until it's known). Table cells now show ISO timestamps as a short local time, with the raw value on hover. README got an explicit "The skeleton" section listing the extension points, and the Devpost write-up now answers every Kiro prompt. Suite is at 377 tests.
- **HiBeam (Kiroween)** — added a screenshot_dashboard MCP tool: headless Chromium renders a board's view page with the real client code and hands the PNG to the agent, so Kiro can check and fix its own boards without a human taking screenshots.

## 2026-11-26
- **HiBeam** — Added a pitch section to the login page (headline, short explainer, board screenshot) so first-time visitors see what the product does before they see a login form. Kept the demo button above the fold on desktop.

## 2026-11-28
- **HiBeam** — Generated widgets now get readable titles ("CPU %", "Memory used (MB)") instead of raw column names, and the Generate dialog pre-ticks the sources most likely to have history (logs and sheets first) when there are more than three.
- **HiBeam** — Empty boards in the editor now show a "Generate a draft" prompt. Dashboard cards on the home page show a small layout map of each board, drawn from a type-and-position summary the list API now returns (no widget config leaves the server).
- **HiBeam** — Added a two-minute "try it" walkthrough to the top of the README for judges.

## 2026-11-29
- **HiBeam** — Got the Kiro power ready for the public registry. The MCP server is now bundled with esbuild into one self-contained file, so the power installs straight from a GitHub folder URL with no clone or npm install. With no account configured it starts a 24-hour demo account, so the tools work right after install. A test copies the power folder somewhere empty and checks all 18 tools still load.
- **HiBeam** — Wrote a privacy policy covering what the hosted site and the power store and send, and added support links.
- **HiBeam** — Added push sources. An agent behind a firewall can now POST its readings out to HiBeam over HTTPS, so nothing has to be opened inbound. Tokens are stored only as hashes, every auth failure gets the same response, and the endpoint has separate rate limits for failed auth and for each source. Ran the schema migration on the live database ahead of the deploy.
- **HiBeam** — Push mode is running on my server: three agent instances (metrics, history, services) push their readings out every minute under a sandboxed systemd template unit, feeding a push version of the homelab board. The agent opens no port.
- **HiBeam** — Ran a mock judging pass on our Kiroween submission against the Skeleton Crew rules, and fixed a couple of copy mismatches between the landing page, README and writeup. Planned the last week of work around what a judge would push on: making the two apps feel like separate products, not two boards in one tool.
- **HiBeam** — Shipped three features in a day, each built from a spec: number formats for table columns, a branded public view so a status board can look like its own site instead of HiBeam, and a one-command monthly report that turns a budget spreadsheet into a PDF. Closed an abuse gap before it went live: anonymous demo accounts can't put a custom brand on a public page, so the demo can't be used to imitate another site. Also blocked agents from running git stash after one stashed uncommitted work mid-task.
- **HiBeam** — Got the Kiro CLI running headless so it can be scripted. Found that headless runs default to an older engine that skips the repo's agent hooks, so a guarded command went through unblocked. On the newer engine the same hook files block it, so every scripted run now pins that engine.
- **HiBeam** — Used the Kiro CLI headless to run four parallel review passes over our hackathon entry, then had it work through the findings in batches: a disclosure of third-party code, tightening docs claims to what the code actually does, a test that enforces the skeleton/app boundary, a fork guide for the skeleton, and a README rewrite for judges. Reviewed every batch before keeping it and caught two claims that crept back in.
- **HiBeam** — Refactored source types into a small registry, so adding a new data source on the backend is one connector file plus one register line. Outbound fetches still all go through one guarded path. Added a test that fails if a new type is missing from the editor, the generator or the agent tooling.
- **HiBeam** — Merged two copied API clients into one shared client, taught the dashboard generator to spot currencies beyond dollars, and added agent hooks that enforce the skeleton/app boundary on every save. Wired the repo's review agents into a headless command, and let the agent tooling auto-approve only read-only calls.
- **HiBeam** — Added a one-command local setup with Docker Compose: a database loaded with the schema, the app, a seed step that builds both example boards, and simulated agents that push live readings. The encryption key is generated on first start, never written into the repo, and the app only listens on localhost.
- **HiBeam** — Polished the first thing a judge sees: the login page now says when the demo is unavailable instead of showing nothing, puts the demo first on phones, and the board view no longer scrolls sideways on small screens.
- **HiBeam** — Closed the round with a docs pass so every claim matches the code: hook count, source-type steps, what the agent tools auto-approve, and fresh test counts (617 passing). Saved a captured run of the guard hook blocking a risky command as evidence in the repo.
- **HiBeam** — Second polish round from four agent-run judge reviews: a sign-in page with the form above the fold, a branded 404 page, human-written KPI captions instead of raw column names, and a new agent tool that lints a dashboard against the "correct numbers" rules (no summing rates or IDs, no overlapping widgets).
- **HiBeam** — Ran a mutation experiment on our own tests: 29 deliberate bugs, property-based tests caught 19 and example tests 12, and only the property tests caught the auth lockout and limit bugs. Six slipped past both, so those are getting tests next. Also found that the agent CLI matches shell allow-rules with output redirects stripped, so an allowed read command could still write a file; added a hook that blocks it.
- **HiBeam** — Tested our agent hooks for real in the headless CLI by planting bugs. The agent-reviewed hooks caught theirs; the two that only ran a shell command failed silently, and path matchers missed absolute paths. Both are being fixed. Also ran a small ablation to see if steering docs change behaviour; two rounds came back null and are written up as null.
- **HiBeam** — Wrapped the second round: 680 tests passing, a lint tool for agent-built dashboards, shell-safe review agents, two hooks rebuilt after the experiment showed they failed silently, and every experiment (including the null ones) written up with its raw evidence in the repo.
- **HiBeam** — The one-command Docker setup ran clean on its first real try: database, app, seed and simulated agents all came up and both example boards rendered with live data. Updated the docs from "untested" to what was actually checked.
- **HiBeam** — Shipped both improvement rounds to the live site and updated the showcase boards in place through the agent tooling, then checked them with a rendered screenshot. Wrote up how Kiro is used across the project for the submission form.
- **HiBeam** — Went back over the features I'd built earlier without a spec and had the Kiro CLI write specs for them after the fact, turn each spec's properties into property-based tests, and measure the tests with deliberate bugs before and after. The new properties found real bugs the old tests missed: impossible dates like Feb 31 being read as real ones, layout templates giving two sources the same placeholder, crafted import files crashing the importer, and two light-theme colours failing contrast checks.
- **HiBeam** — Finished bringing the early features under specs. One property that looked flaky was actually a real bug on a rare random input (a crafted object crashing number parsing), so I had the agent fix that whole class of bug across the editor and pin the failing seed. 892 tests, green fifteen runs in a row.

## 2026-11-30

- **HiBeam (Kiroween)**: ran a second round of retroactive Kiro specs: KPI sparklines and reference lines, the Kiro power packaging, an audit of the monthly finance import, and a drift check that tests every claim in the project's steering files against the code. Property tests found 14 more bugs, all fixed, and 8 out-of-date steering claims.
- **HiBeam (Kiroween)**: ran four of the project's own read-only Kiro agents in parallel as a pre-deadline review: rules compliance, a judge-style scoring pass, a security sweep of the live demo, and a cold-open frontend check. Main gaps: hardening the public demo against abuse, graceful fallbacks if the chart library fails to load, and tightening a couple of writeup claims.

## 2026-12-01
- Re-ran a security audit on AMvpn and my Vaultwarden box (read-only). The VPN hub's monitoring, integrity baseline and off-box hash chain all checked out. Main open items: the vault's Vaultwarden is five patch releases behind with security fixes, the vault box has a pending reboot with security updates queued, and the VPN mesh still allows every peer to reach every other peer.
- **HiBeam (Kiroween)**: refreshed the README screenshots from the live demo so they show the current boards and editor (budget line over actual bars, gauge and uptime-strip components, the Generate button).
- **HiBeam (Kiroween)**: did a final pre-submission check: the full test suite on a fresh clone, the hackathon's repo requirements, every documentation link, the live demo flows end to end, and the numbers in the writeup against the code.
- Updated my portfolio site: my from-scratch 805M-parameter GPT is now the first featured project, with a validation-loss chart as its image, and HiBeam replaced Floret in the featured list, crediting my hackathon teammates Alex and Aesop.

## 2026-12-02
- **LocalTOTP**: packaged my desktop authenticator for Windows, with a one-step installer script that sets up the dependency and moves the encrypted vault into place, plus a double-click launcher. The code ran on Windows without changes.

## 2026-12-03
- Set up a fully local coding agent on my laptop: a 27B Qwen model quantized to 4-bit, served by llama.cpp with CUDA and split between a 6 GB laptop GPU and system RAM, with native tool calling wired into OpenCode. It works end to end but runs at about 2 tokens/sec, so I benchmarked a couple of speedups (MTP speculative decoding, bigger prompt batches). Neither helped on this hardware.
- Started my first open source contribution, to Nextcloud Talk: a fix for custom conversation tags that couldn't be deleted after they were removed from their last conversation. Now they get cleaned up automatically, and the sidebar refreshes its tag list. Added frontend unit tests and an integration scenario. Not submitted yet.
- Worked on a fix for Storybook: the React code snippet printer didn't treat `$`-prefixed props (styled-components transient props) as valid JSX attributes, so they showed up as an object spread in the Code panel. Wrote failing tests first, then fixed the name check. Not submitted yet.
- Opened my first open source PR, to Storybook: https://github.com/storybookjs/storybook/pull/38024 . It fixes React code snippets printing `$`-prefixed props as an object spread instead of JSX attributes.
- Started a second open source fix, for unslop-anything (a linter that flags AI-looking UI code): its default-font rule missed Inter when it's set in a Tailwind v3 config's `fontFamily` object. Taught the rule to read the first family of each key, ignoring nested settings objects, and added tests for pairings and near misses. Not submitted yet.
- Built Carnet d'écoute, a French listening trainer for my own A2–B1 practice: dictation with word-level red-pen corrections, a casual-spoken-French drill (chais pas → je ne sais pas), and two-voice dialogues with comprehension questions. Audio is synthesised offline with Piper TTS; review scheduling is a simple Leitner system.

## 2026-12-04
- Fixed a scheduling bug in my French listening trainer where short review timers kept looping the first four phrases; new phrases now alternate with reviews and recent ones don't repeat.
- LocalTOTP: moved my local authenticator app over to my Windows install for both user accounts, carrying the encrypted vault across without it touching the network.
- **Open source:** Picked up wg-easy (self-hosted WireGuard admin UI) as a new OSS project. Wrote a fix so its SQLite database, which holds the WireGuard private keys, gets created owner-only (0600) like the config file, with tests. Verified SQLite's WAL/SHM sidecar files inherit the same mode.

## 2026-12-05
- **Open source:** Back to Storybook for a second fix. With the React component manifest, story code snippets only used the `@import` JSDoc tag of the documented component, so any other component a story rendered got an import from the package root that doesn't compile. Now every rendered component's tag is read. I also fixed a core bug that turned a namespace member's override into `import { Check as Icons }`. Tests first, checked in a sandbox, and opened it as my second Storybook PR: https://github.com/storybookjs/storybook/pull/38060

## 2026-12-06
- Somab: split my voice assistant's code out of a raw device backup into its own clean dev repo, with an env template, dependency list and a gitignore that keeps credentials, voice/face data and runtime state out of version control.
- Somab: got it running on my dev laptop. Moved every hardcoded device path into one config module with a data dir override, added setup/run scripts, a windowed face mode and a stock wake word fallback. Found and fixed two bugs along the way: importing the face module opened a second blank fullscreen window, and the boot animation swallowed quit events so the face couldn't be stopped while booting. Also stopped an API key from being written to the log.

## 2026-12-07
- Somab: the custom "hey so mab" wake word model was lost when I wiped the old device, so I retrained it on my laptop GPU with openWakeWord: synthetic speech for the phrase plus near-miss phrases, mixed with reverb and background noise, trained against about 2,000 hours of negative audio features. Had to patch around upstream rot (moved datasets, a dead model host, package pins). On clean held-out clips it catches 98% of wake phrases with no false triggers on near-misses or background audio.
- Somab: voice "shutdown" and "restart" now stop or relaunch the assistant itself instead of powering off the machine.
- Somab: added a switch between the Claude API and a model running locally on my laptop (llama.cpp), by voice or a launch flag. Every model call goes through one backend layer that translates between the two message formats, so I can switch mid-conversation without losing context, tool calls included. The local model works but is slow on my 6 GB GPU, about 35 seconds per reply versus 2 on the API.
- Somab: fixed startup and shutdown crashes I hit while testing: a helper name that clashed with a local variable, two threads initializing the audio library at once, and native threads aborting during interpreter teardown. Five clean start/stop cycles in a row afterwards.
- Somab: speech-to-text broke on a newer audio decoding library, so I now read the WAVs myself and hand Whisper raw arrays. Did a full scan for anything else broken by the move to a new machine: a weather call with no timeout, calendar crashing on a revoked token, and dev mode only half-exiting.
- Somab: replaced the old remote file server with local file and Obsidian vault tools. Reads and writes are limited to a few folders, paths are resolved so they can't escape them, and anything that looks like a secrets file is refused.
- Somab: dropped Google Calendar for Proton Calendar. Proton has no calendar API, so Somab reads the private share-link feed instead: read-only, recurring events expanded, and the link is treated as a secret that never shows up in logs or error messages.
- Somab: cut the cost per spoken reply by roughly 6x. The tool definitions and fixed instructions are now prompt-cached (per-turn context moved after the cache point), and I moved to the newer Claude Sonnet and Haiku models with thinking off on the voice path so the first word still comes in under a second.
- Somab: swapped the 27B local model for a 4B one so local mode is actually usable (replies start in a few seconds instead of ~35) and it leaves room on my 6 GB GPU for speech-to-text. Whisper now runs on the GPU too, about 5x faster than on the CPU, and drops back to the CPU on its own if the GPU runs out of memory.
- Somab: new voice. I generated samples of every male Kokoro voice, picked one, and moved Somab's speech to Kokoro running on the GPU next to speech-to-text and the local model. About 0.3 seconds per sentence. If the GPU is full it drops to the CPU, and if Kokoro can't load at all it falls back to the old Piper voice, so he never goes mute.
- Somab: cleanup. Deleted ~18 GB of wake word training data (the trained model itself is small, so it's in git now), merged duplicate face profiles, and removed settings left over from integrations I've dropped.
- Somab: fixed him occasionally reading his own "keep listening / done" control tags out loud. The streamed speech path never stripped them.
- Somab's local launcher now hands the GPU back and forth: it pauses my big local model while Somab runs on a small one, then restores the big one when Somab exits.
- Redesigned the homepage and security page of my portfolio site (still local, not shipped yet). Kept the dark green + serif look, added project status markers, a live honeypot stats band pulled from the same aggregate data the security page uses, and a cleaner all-projects index. Checked it at desktop and 375px mobile.
- Portfolio site: drafted a case study on a key-exchange flaw I fixed in D2D (my relay server could have swapped keys during the fallback path, fixed with a 6-digit safety code), and turned one of my pentest lab writeups into a proper report page that's upfront about what I missed on the first pass. Also brought the project log pages into the new design.
- Brought my portfolio site fully up to date: live-ish training progress for my 805M LLM (about 6B of 17.7B tokens now), new log entries for Somab being back in development, a VPN monitoring bug I fixed and a re-audit, and my latest pentest lab. Also refreshed my resume (renamed hackathon project, updated training setup).
- Shipped the portfolio redesign to somab.dev, including a D2D case study on the key-exchange flaw I fixed and a full pentest lab report that's upfront about what I missed on the first pass.
- Built a sandbox for my local abliterated Qwen agent: it runs as its own locked-down user with no credentials, a firewall that only lets it reach the local model and Tor, and a launcher that refuses to start if a direct connection gets through.
- Moved my Open WebUI setup into the same sandbox and gave it a self-hosted SearXNG instance whose engine queries all route over Tor, so the model's web searches aren't tied to me.
- Threw together a one-page review sheet for my Calc + Trig final: limits, derivatives and their applications, curve sketching, the unit circle, identities, and oblique triangles.

## 2026-12-08
- Wrote a small GNOME Shell extension that shows a coffee-cup badge in the top bar while my keep-awake/lid-close inhibitor is active, and turns it off on click.
- Built a small browser-based French pronunciation coach: type a phrase and hear it at normal or slow speed, word by word, or on a shadowing loop with pauses to repeat, plus a phrasebook of tricky sounds (nasals, u vs ou, liaisons) with IPA and an optional speech-recognition check.
- Started a local French audiobook generator: feed it French text written at my level and it renders chapter MP3s, an m4b with chapter markers, and sentence-timed subtitles for reading along, using XTTS-v2 on my GPU with a slowed-down learner speed.
- Wrote the design script for chapter two of my philosophy-class game, built on Ahmed, Yancy and Jeong on race and perception: the default dialogue choice is pre-selected as a habit mechanic, and the ending reveals that the art style itself was doing the racializing.
- Built chapter two of my philosophy-class Godot game: six new scenes, a shader that changes how each character is drawn, a dialogue system where the habitual choice is pre-selected under your cursor, and a headless test runner that plays the whole chapter with different choice strategies.
- Philosophy game (ch. 2): fixed the ending card. The player sprite was layered above the black end screen and covered the closing quote; the stage now clears before the card fades in.
- Philosophy game: full debug pass across both chapters. Fixed an overflowing summary panel in the ch. 2 ending and chapter-one tags covering NPC faces in ch. 2 (they now stack above the player's head).
- Philosophy game: restored Godot 4.7.2 export templates (checksum-verified), set up a single-file Windows export, and put together the final turn-in folder.

## 2026-12-09
- French audiobook pipeline: added an English audio track and English subtitles to every episode. Both languages share one timeline (each sentence slot is as long as the longer reading), so either subtitle track stays in sync with either audio track. I wrote the translation sentence by sentence to match the French.
- French audiobook pipeline: English translation is now automatic. update.sh hands any new French sentences to Claude through its CLI (no tools, strict JSON output), checks it got exactly one line back per sentence, and never touches lines that are already translated or hand-edited.

## 2026-12-12
- AMvpn: cleaned up the rootkit scanner alerts on my self-hosted VPN box. Package updates kept showing up as suspicious file changes, so the weekly check now compares each changed file with the checksum its package ships and only alerts on the ones that don't match. Confirmed the existing warnings were false alarms against fresh packages from Ubuntu's archive.
- AMvpn: removed a needless sudo call from the peer monitor. It was running every 30 seconds and made up about 85% of the log.

## 2026-12-13
- Bumper the Band: redesigned my band's website as one page, and it's live at bumpertheband.com. Song previews play in the tracklist with a progress line that draws itself like the marker scribbles on our single cover. Photos are resized for the web now, and the contact form tells you when a message fails to send.

## 2026-12-15
- Bumper the Band: moved the domain's DNS to Cloudflare. That fixed the certificate error on the www address.
- WTFlag: added `wtflag water`, which estimates the water footprint of my Claude Code usage from transcript token counts (current session plus all-time total), with configurable energy/water factors and tests.
- WTFlag: hardened the secret scanner. Pushes with no upstream branch no longer skip the scan silently, it catches unquoted .env-style keys and a few new token types, and it has integration tests against real git repos.
- **wtflag**: `wtflag water` now keeps a saved per-response ledger, so the all-time water total survives Claude Code pruning old session transcripts. It dedupes by message ID, so forked or resumed sessions still count once.
- **wtflag**: wired the water ledger into a Claude Code SessionEnd hook so every session gets recorded automatically.
- Re-audited my homelab and web server security posture (read-only). Hub firewall and SSH hardening hold up; still carrying a backlog of sudo scope, mesh segmentation and app-privilege fixes.
- Hardened my VPN hub and web server: segmented the WireGuard mesh so lab and game boxes can't reach the rest of the network, moved three Node apps off root onto a dedicated service user, cleared all npm advisories, and scoped the dashboard's sudo down to the exact commands it runs.

## 2026-12-16
- D2D File Sharing: ran a full audit and test pass. Found and fixed a bug where one malformed Socket.IO message could crash the whole server, a pairing flaw that let someone who knew a device's ID get themselves trusted, a timer that killed any receive still running after 60 seconds, and an Accept/Decline prompt that didn't actually stop the sender. Tests went from 99 to 295, including a real Socket.IO integration suite and a two-peer transfer loopback that covers relay fallback and mid-transfer recovery.
- D2D File Sharing: reworked the security protocol. Each browser now has its own signing key, so a device can't be impersonated just by knowing its ID. Pairing verifies both devices' keys once: scanning the QR code does it automatically with a secret that never touches the server, and typed codes fall back to comparing a 20-digit safety number. After that, every transfer's key exchange is signed, which closes the man-in-the-middle gap on both the direct WebRTC path and the relay. Received files now stream to disk (OPFS) instead of sitting in RAM, and the server only trusts forwarded client IPs from its own proxy.
- D2D File Sharing: a real two-browser test against the production build caught a bug that had been there all along: the sender hung up the WebRTC connection the moment it sent its last message, so the tail of a file could get dropped and the receiver would sit at 87%. Fixed it with an explicit receipt from the receiver before either side closes. Tests are at 362.
- D2D File Sharing: chased down why laptop-to-phone transfers failed so often. Phones drop their connection every time they lock or switch between Wi-Fi and mobile data, and the server treated each drop as the device leaving: it cancelled its transfers, gave it a new session ID when it came back, and in one case announced it offline right after it reconnected. Devices now keep their session across reconnects, direct transfers get 20 seconds to ride out a drop, offers to a frozen tab fail fast with a clear message instead of hanging for 75 seconds, and the screen stays awake during a transfer. Also fixed a race where the two sides could each wait on the other after falling back to the relay. Tests are at 384.

## 2026-12-17
- D2D File Sharing: shipped the audit fixes, the signed-identity protocol, and the phone reliability work to the live site. My old push-to-deploy hook broke when I locked the server down to a dedicated app user, so this went out through a deploy script that backs up the current build, builds, restarts, health-checks, and rolls itself back if the app doesn't come up.
- D2D File Sharing: set up my own TURN server (coturn) on the VPS, so phones on mobile data can actually get a direct WebRTC path instead of always falling back to the slower Socket.IO relay. It only accepts short-lived credentials the app mints per request, and it's blocked from relaying into the server itself or private networks. Tested it from outside with a relay-only connection and a message went through.

## 2026-12-18
- chess-trainer: built a terminal chess trainer on top of Stockfish and python-chess. It plays me at a set Elo, grades every move by win-percentage drop and explains the bad ones (hung piece, missed tactic, allowed mate), drills my opening repertoire with Leitner-box spaced repetition, and pulls my Lichess / Chess.com games to show which openings and game phases cost me points. 45 tests, 91% coverage, using a fake engine so the suite runs without Stockfish.
- chess-trainer: added a local web UI on top of the same Python core, served by a standard-library HTTP server bound to localhost. Hand-built board with click and drag moves, promotion picker and arrows; a review screen with a win-chance graph and a graded scoresheet; the openings drill; and a weaknesses report from imported games. Also made the engine actually play weak below Stockfish's 1320 Elo floor by sometimes choosing its 2nd-5th best move. 58 tests.

## 2026-12-22
- AMvpn: fixed alert spam from the NAS battery watchdog during a power outage. Its dedup state files had the wrong owner, so the job could never record that it had already alerted. Fixed ownership; it now alerts once and once more on recovery.
- Wrote a small bash wifi test tool: signal strength, router latency/loss, speed tests, stress mode. Local checks still run and log when the internet is down.
- Wifi test tool v2: plain-English verdicts on every result, % of plan, time-of-day reports, a hand-over summary, wired and device-limit detection, and a full rewritten guide.
- Wifi test tool: added all-day logging mode and a readable per-day log of everything the tool prints, plus VPN detection so tunnelled results get flagged.
- Set up a local French tutor LLM: Mistral Nemo 12B running in Ollama with a custom system prompt that answers in simple French and then corrects my grammar with short English explanations. Runs fully offline on a 6GB laptop GPU.
