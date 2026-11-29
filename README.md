# bankferry

Pulls bank transactions from [Plaid](https://plaid.com), writes OFX 2.2 files, and rewrites
the payee names to match the ones already used in your GnuCash book.

It exists to remove about an hour of weekly toil: downloading statements, importing them,
and correcting the same payee names by hand every time. Pure Go, no cgo. It builds on
Windows, macOS and Linux, but for now it runs only on Windows: production needs a security
key, and the security-key path is Windows-only until it is ported (see
[Platform support](#platform-support)). Credentials live in the operating system's
credential store; the production API secret is sealed behind a security key.

```
Plaid /transactions/sync ──► one OFX file per account ──► GnuCash import
                                       ▲
GnuCash book ──► learn ──► payee rules ┘
```

It formerly used a prior aggregator's API, which was withdrawn in July 2026.

The same module builds a second program, **brokerferry**, which pulls brokerage holdings
and investment transactions under its own credentials, Items and vault — from the same
Plaid account — and writes the investments snapshot that [finance2](../finance2) imports.
See [brokerferry](#brokerferry).

## Status

Sandbox works end to end. Production is reachable only through a security key.

- **The production API secret is sealed behind a FIDO2 security key.** It cannot be read
  without a physical touch — not by an attacker with the disk, not by an AI agent running
  as the operator, not by the tool run by mistake. That is the whole point: the account's
  ten Plaid trial Items are irreplaceable, and an honest slip or a runaway agent could
  otherwise burn all ten. Enroll with `plaid-enroll-key`. See [Security model](#security-model)
  for why.
- The security-key cryptography now lives in
  [`github.com/jeffbstewart/touchvault`](https://github.com/jeffbstewart/touchvault),
  extracted from this repository and consumed as a dependency.
- The bank this was written for **works through Plaid**: it links over OAuth,
  and a fetch pulled its full history. Earlier aggregators never returned usable data for
  it — that was the open question the whole tool waited on, and Plaid resolved it.

This is a personal tool, published because the *notes* may be worth more than the code.
Most of what is written down below cost real debugging, and none of it was easy to find.

## Platform support

The code is pure Go and builds — and its tests pass — on Windows, macOS and Linux. But the
production API secret is sealed behind a FIDO2 security key, and that path reaches the key
through touchvault's `fido` provider, which today has a backend only for Windows
(`webauthn.dll`). On macOS and Linux the provider still compiles but returns
`ErrUnsupportedPlatform`, so any production command — `plaid-enroll-key`,
`plaid-link --env production`, `fetch --env production` — fails there.

Sandbox needs no security key (its secret comes from the OS keyring), so the sandbox flow
and the `learn`/`map` GnuCash pipeline work on all three platforms. But sandbox is only test
data, so **real use is effectively Windows-only for now.**

Nothing about the design is Windows-bound. Porting means adding a non-Windows backend to
touchvault's `fido` provider — the natural route is libfido2, which needs cgo and so is a
deliberate trade against the current pure-Go build. Until someone makes that call, this tool
targets Windows.

## What it assumes — this is niche

Sandbox works out of the box. **Production is not plug-and-play.** Linking a real bank
through Plaid's OAuth flow needs the browser to reach a callback URL Plaid has on file,
over trusted HTTPS, and this tool assumes:

- **A registered HTTPS redirect URI.** Plaid rejects an unregistered one, and OAuth
  institutions — the bank this was written for among them — will not complete without it.
  You give `plaid-link` only the host (`--redirect-host myfoo.mydomain.com`, or
  `PLAID_REDIRECT_HOST`); the URI is always `https://<host>/oauth-return`, and that exact
  string is what you register in the Dashboard.
- **A public HTTPS URL that reaches the local link server during the OAuth handshake**
  (any reverse proxy or tunnel will do). The browser must land on a trusted HTTPS origin
  that forwards to the loopback link server. Plaid never fetches the redirect URI — only
  your browser does (see [Security model](#security-model)) — so it need not face the
  internet, but it must be HTTPS and trusted.
- **A modern FIDO2 security key** with `hmac-secret` support, to hold the production API
  secret — and, for now, **Windows**, because the security-key path supports only Windows
  (see [Platform support](#platform-support)).

If that is more than you want to run, two walk-backs keep the rest useful:

- **Drop the security key.** Fork out the hardware path and serve the production secret from
  the keyring, the way sandbox already is. You lose the touch-to-read guarantee but keep the
  fetch → map → GnuCash pipeline intact.
- **Self-host TLS instead of a public cert.** Run your own CA, install its root in the
  browser, and issue a loopback certificate — no public URL or reverse proxy, at the cost of
  one browser trust-store edit.

## Build

```sh
go build ./...
go test ./...
go run ./cmd/bankferry help
```

`bankferry help` explains every command and what each one costs. The binary lives under
`cmd/bankferry`; the module builds a second program, `brokerferry`, from the same packages
with its own keyring namespace, Items and security-key vault (see `cli.App`).

## Configuration

```sh
cp example.env .env
```

| Variable | Required | Default | Description |
|---|---|---|---|
| `OFX_OUTPUT_DIR` | Yes | — | Directory holding `.ofx` files; `map` writes to `mapped/` beneath it |
| `DATABASE_PATH` | No | `bankferry.db` | Path to the SQLite database |
| `GNUCASH_FILE` | Yes (for `learn`) | — | Path to your GnuCash file |
| `DRY_RUN` | No | `true` | `fetch` reports what it would write, and writes nothing; `investments` ignores it |
| `INVESTMENTS_OUTPUT_DIR` | Yes (brokerferry) | — | Directory `brokerferry investments` writes snapshots into |

`.env` must **never** be committed. It is version-control-ignored.

## Use

```sh
bankferry plaid-init   --env sandbox                    # store API credentials
bankferry plaid-link   --env sandbox                    # link a bank, in a browser
bankferry plaid-export --env sandbox --out backup.tapb  # back up the access tokens
bankferry fetch        --env sandbox                    # sync → OFX files → cursor

bankferry learn                                         # read payees from GnuCash
bankferry map                                           # rewrite OFX payee names
```

### learn

Reads the GnuCash file — never writes to it — and extracts every distinct transaction
description into SQLite as a payee.

Each description becomes a case-insensitive substring rule at priority 0. Rules you create
by hand during `map` review land at priority 10, so they win. At equal priority, the longer
pattern wins. Re-run whenever the book has grown meaningfully; it is idempotent.

### map

Reads every `.ofx` in `OFX_OUTPUT_DIR` and, for each transaction, matches the raw
description against the learned rules, prompts you for anything unmatched and remembers the
answer, then rewrites the OFX `NAME` field. Transformed files land in
`OFX_OUTPUT_DIR/mapped/`. The originals are untouched.

### Importing into GnuCash

1. Run `map`.
2. **File → Import → Import OFX/QFX…**, and pick a file from `mapped/`.
3. Review the Generic Import Transaction Matcher dialog and click OK.

Assign destination accounts in GnuCash's import dialog, which already learns them with its
own Bayesian matcher. An earlier version predicted the account and wrote it into the OFX
`MEMO` field — GnuCash discards `MEMO` on import, so the prediction never reached the book.
Migration `006` drops it. Do not reintroduce account classification during capture.

## What this code knows that the documentation doesn't

### GnuCash deduplicates OFX imports on FITID alone, never on content

It decides whether it has seen a transaction by comparing `FITID` — not dates, amounts, or
descriptions. So an identifier that changes between fetches of the same transaction imports
a second time and leaves a duplicate in your book. Observed with a prior aggregator, whose
transaction IDs shifted whenever an enrollment was re-authorized.

Any fetch adapter must produce a `FITID` stable across fetches, synthesizing one from
transaction content if the provider's own identifier is not dependable.

### The sync cursor must never advance alone

Plaid never re-delivers a transaction once `/transactions/sync` moves past it. A cursor that
advances without its transactions being recorded loses them permanently. So `db.CommitSync`
writes the exported IDs and advances the cursor in one database transaction, and `fetch`
writes files *before* the cursor moves.

The opposite order is safe: crash after writing files and the next run receives the same
transactions, rewrites them, and GnuCash deduplicates on FITID. That only holds because the
FITID is stable.

The same reasoning bans overwriting an `.ofx` file. A filename carries the institution, the
account mask, and a timestamp good to one second, and two accounts can share all three — two
logins at one bank, most plausibly. Overwriting one would be silent: the replaced file's
transactions are still recorded as exported and the cursor still advances past them. So each
account's statement is written to a `.part` file whose name is the final name plus a
constant suffix, every one of them is renamed into place together, and only then does the
cursor move. The final name must be free before the write, and the `.part` file is created
exclusively — which catches two accounts that would collide, because deriving the pending
name from the final one means they collide there first. A collision is refused, never
resolved by guessing.

### An Item is one login, not one institution

`plaid-link` refuses by default to link an institution that already has an Item, before the
exchange — it is the exchange that creates the duplicate, and a duplicate spends one of the
ten forever. Re-linking a login you already have recovers nothing.

Two logins at one bank are a different thing: legitimately two Items, and worth two slots.
`--duplicate-of <item id>` names the existing Item the new one sits beside and permits that
one duplicate. Naming an Item rather than flipping an "allow duplicates" switch keeps the
guard alive for every other bank — pick a different already-linked institution in the browser
by mistake and it still refuses. The flag resolves before the security key is touched, so a
mistyped item ID costs a re-run rather than a gesture.

The limit is worth stating plainly: **nothing can tell a new login from a re-link of one you
already have.** A login's identity is not known until after the exchange, and the exchange is
what spends the slot. (Plaid's own duplicate detection compares account masks — post-exchange,
so it cannot help here.) `--duplicate-of` proves only that you know the institution is already
linked; with two Items at one bank, naming either permits a third. The real guard is your own
intent, declared before the browser opens.

### Plaid access tokens cannot be recovered

No endpoint returns an access token given an `item_id`. Lose the token and the Item can
never be removed and never be used — only abandoned. Re-linking creates a *duplicate* Item,
and a Trial account is allowed ten for the lifetime of the account — **across both
programs**, since bankferry and brokerferry link under the same Plaid account (see
[brokerferry](#brokerferry)). Removing one does not
return its slot.

Hence `plaid-export`, `plaid-verify-backup`, and a nag on every run while the keyring holds
Items no backup covers.

### Money is not a float

Plaid sends JSON *numbers* (`89.4`, `23631.9805`), and the official Go SDK decodes them into
`float64`. `2.675` becomes `2.67`. This project decodes with `json.Number` into a
fixed-point `money.Amount`.

### OFX signs from the account holder's perspective

`TRNAMT` is negative for money leaving the account on every statement type — a credit-card
charge exactly like a bank withdrawal. (An earlier version wrote charges positive, keyed on
statement type; GnuCash filed every charge as a payment.) Plaid's convention is the
opposite — money leaving is positive. The sign flip lives in the OFX writer and nowhere
else.

### `wincred` below v1.2.3 corrupts memory

`keyring v1.2.2` pulls `wincred v1.1.2`, which routes `CredReadW` through a Go interface
"to help testing". `syscall.Proc.Call` is annotated `//go:uintptrescapes`, and that
annotation applies only to *direct* calls. Through an interface the argument is neither kept
alive nor pinned, the goroutine stack can move mid-syscall, and `CredReadW` writes the
credential pointer to a stale address.

The symptom is a nil-pointer panic whose presence depends on goroutine stack depth:
deterministic in one test, absent under `go run`, gone once other tests have grown the
stack. Do not let dependency resolution drag it below v1.2.3.

### Windows overrides your user-verification request

A FIDO2 `hmac-secret` assertion requested with `uv: discouraged` is verified with a PIN
anyway if the key has one. This matters because a CTAP2 authenticator holds *two*
independent per-credential secrets — `CredRandomWithUV` and `CredRandomWithoutUV` — and
returns a different value for the same salt depending on which occurred.

Record what the authenticator *reported* in its signed flags, never what you asked for.
Otherwise a Windows update that begins honoring the request silently locks you out, and the
failure presents as corrupt ciphertext.

## Security model

### The link server is guarded four ways

`plaid-link` runs a short-lived HTTP server holding a `link_token` that can consume an
irreplaceable Item. Anything able to route to it could otherwise drive Link against its own
bank and have the browser POST to `/exchange`.

1. **Access key** — random per run, printed at startup, required by the entry page.
2. **Session cookie** — minted by that page, required by every other handler.
3. **OAuth window** — the callback is accepted only after the browser reports `OPEN_OAUTH`,
   and only for five minutes.
4. **Single use** — the exchange can complete exactly once.

It binds loopback unless told otherwise. The redirect URI is derived from `--redirect-host`
— always `https://<host>/oauth-return`, no other scheme or path — so the server always serves
the address Plaid was given. The OAuth callback resumes Link with a `receivedRedirectUri` the
*server* reconstructs, never one the caller supplies. `/healthz`
is the only unauthenticated endpoint. Plaid never fetches the redirect URI — only your
browser does — so it need not face the internet.

### Production requires a human, cryptographically

The stakes are the reason this machinery exists. A Plaid Trial account is allowed **ten
Production Items for the lifetime of the account** — removing one does not return its slot —
and linking a bank spends one. The ten are irreplaceable, and the ways to burn them are
mundane: an honest mistake at the keyboard, or an automated process doing what it was not
meant to. Much of this code was written by an AI coding agent; a hallucinating or looping
one, running with the operator's own permissions, could work through all ten before anyone
noticed. Because every production action — including `plaid-link`, which spends an Item —
must first read the production secret, gating that read behind a physical touch puts a
human in the loop for anything that can cost a slot.

Every Plaid API secret is obtained through one interface:

```go
type APIKeyDecrypter interface {
    DecryptAPIKey(env Environment) (string, error)
}
```

Sandbox is served from the keyring without ceremony: it is free, and its Items are
replaceable. Production is served only after a FIDO2 security key derives the key that
unwraps the secret — which requires a physical touch.

That distinction is the whole point. A TTY check, a typed confirmation, and an
environment-variable check are all defeatable by any process running as the operator —
including an AI coding agent editing this repository, which is how much of this code was
written. **None of them are the boundary. The touch is the boundary**, because no process
can perform it.

The lesser guards remain, because they stop accidents before those reach the boundary.
`RefuseUnderTest` keeps `go test ./...` from making the key blink, which would train the
operator to touch it without reading the prompt. `RefuseUnderAgent` refuses when
`CLAUDECODE`, `QWEN_CODE` or similar markers are present. Neither is the boundary; both can
be defeated by the same process they guard against. Only the touch cannot.

And a touch proves a human was *present*, not that they understood what they approved — the
OS prompt is generic. So irreversible operations additionally require typing a phrase that
names the act.

#### How the sealing works

The cryptography is [`touchvault`](https://github.com/jeffbstewart/touchvault), a library
extracted from this project. A random 256-bit data key encrypts the secret once. Each
enrolled key wraps a copy of that data key under a key derived from its `hmac-secret`
output:

```
secret   --AES-256-GCM(dataKey)-->   ciphertext
dataKey  --AES-256-GCM(kek_i)---->   wrapped[i]        for each enrolled key i
kek_i    = HKDF-SHA256(prf_i, salt)
prf_i    = hmac-secret(credential_i, salt)             <- requires a touch
```

Up to four key slots, a primary and backups, so losing one key is not a lockout. Every
enrolled key goes into one allow-list, so reading still costs one touch on whichever key you
present, however many are enrolled. Enrolling a backup never needs the secret again — it recovers the data key from a key already enrolled.
Every stored field is authenticated (AES-GCM AAD), so tampering fails closed. Only genuine
hardware can be enrolled: the key must attest to a trusted vendor root, so a software
authenticator — which could be copied — is refused. The sealed vault is ciphertext, inert
without a touch, and the secret it protects is re-readable from the Plaid Dashboard — so it
lives in the database beside the sync cursors, not in the keyring, which is reserved for the
irreplaceable access tokens.

```sh
bankferry plaid-init        --env production   # store the client ID (not the secret)
bankferry plaid-enroll-key  --env production   # prompt for the secret, seal it
bankferry plaid-enroll-key  --env production   # again: add a backup key
bankferry plaid-list-key-slots   --env production
bankferry fetch             --env production   # one touch to read
```

The slot is not yours to choose: the first key enrolled is the primary, each later one is a
backup in the lowest free slot, and a fifth is refused before it costs a touch. `plaid-delete-key-slot --key-slot <n>` retires one, and
costs a touch on a key that is *still* enrolled — so a key you have lost can still be
removed with the one you kept. Removing the last key is refused, because it would need a
touch from the key you are giving up; `--force` destroys the vault outright instead, with no
touch at all, which is what you want when every key is gone.

One caveat worth knowing: if the key has a PIN set, Windows verifies the operator with it
even when the code asks not to, and the derived secret then depends on that. Enrollment
records what the authenticator *did*, and every later read requests the same — so clearing
the key's PIN afterward changes the derived secret and is reported as a mismatch, not as
corrupt ciphertext.

#### What the touch does not protect, and future hardening

The touch gates *decryption*, not *use*. Once the secret is unwrapped it is plaintext in the
process for the rest of the run. So the design defends well against a lost laptop, an offline
attack on the stored blob (AES-256-GCM), and any process that never obtains a touch — but it
cannot defend against malicious code *in this repository*, because that code runs after the
touch and can copy or use the secret. Against that threat the key downgrades an offline
attack to an online one (the attacker must ride a single operator-initiated touched run); it
does not eliminate it. The honest backstop there is reviewing the diff, which is imperfect.

Inherent limits, not fixable by more hardware:

- **Ride the expected touch.** Compromised code can copy the secret during the weekly `fetch`
  touch you meant to give — no unexpected prompt appears.
- **The enroll input path.** `plaid-enroll-key` reads the secret in the clear from the
  prompt, before any wrapping; a compromised input path captures it with no touch at all.
- **Persistence.** A single touched run can re-wrap the secret under an attacker-controlled
  (software) authenticator, giving silent access afterward with no physical key and no
  plaintext ever written to disk.
- **The Dashboard.** The secret is re-readable from Plaid's web console, behind the
  operator's web auth, entirely outside this machinery.

Improvements worth making, in rough priority:

1. **Narrow the enroll window.** Nothing structural stops the code that reads the secret from
   keeping it, but running enrollment from a freshly reviewed, clean checkout shrinks the
   opportunity.

**Attestation on enrollment**, formerly the top of this list, is now enforced: enrollment
refuses any credential that cannot chain to a trusted hardware root, which closes the
virtual-authenticator enrollment and persistence vectors.

The security-key path previously ran through a v0.1.0 third-party wrapper on the most
sensitive code path; it now calls `webauthn.dll` directly, through the `fido` provider in
`touchvault` — which is where the only `unsafe` in the dependency tree lives, and where
enrollment, derivation, and the agent/test refusals now happen.

The value at risk is deliberately low — losing this secret costs a new email address and a
fresh Plaid account — so these are noted, not urgent.

## Layout

| package | role |
|---|---|
| `cli` | command dispatch; the composition root; the two program identities (`cli.App`) |
| `plaid` | API clients, Item storage, link server, backup, adapter, the production vault glue |
| `source` | provider-neutral account and transaction types |
| `money` | exact fixed-point currency |
| `ofx`, `ofxexport` | OFX 2.2 documents; fetch → filter → write |
| `gnucash`, `payee` | read the book; match payee names |
| `db` | SQLite: sync cursors, export tracking, payee rules |
| `secrets` | OS keyring |
| `civildate` | timezone-free calendar dates |
| `proto`, `snapshot` | the investments contract shared with finance2, and the builder/writer for it |
| `cmd/bankferry`, `cmd/brokerferry` | the two binaries |

The database is created automatically. Migrations are embedded SQL in `db/migrations/`,
applied in lexicographic order and tracked in `migrations_applied`.

A new data provider is added by writing an adapter that populates `source.Account` and
`source.Transaction`. Provider types never enter `ofxexport`, `db`, or `ofx`.

## brokerferry

`brokerferry` is a second binary built from the same packages. Its Items, security-key
vault, keyring entries and database are all its own, and nothing in either program can reach
the other's. Every `plaid-*` command works identically — `plaid-init`, `plaid-link`,
`plaid-enroll-key`, `plaid-export` and the rest — against brokerferry's own keyring service
and vault, and `plaid-link` requests the `investments` product instead of `transactions`, so
Link offers only institutions that serve it.

It was designed to allow a separate Plaid developer account, but Plaid does not make a
second account practical, so **both programs run under one Plaid account** with the same
client ID and secret stored twice — once per keyring service, and the production secret
sealed in two vaults, one per program, each enrolled separately. Two consequences:

- **The ten-Item lifetime cap is shared.** `plaid-items` in each program lists only its own
  Items; nothing shows the combined count. Add bankferry's Items and brokerferry's together
  before linking another.
- **Rotating the production secret means re-enrolling both vaults** (`plaid-enroll-key` in
  each program).

The `--duplicate-of` guard is per program: linking the same institution in both binaries is
two logins to Plaid and spends two slots.

```sh
go run ./cmd/brokerferry plaid-init --env sandbox
go run ./cmd/brokerferry plaid-link --env sandbox
go run ./cmd/brokerferry investments --env sandbox --json
```

`investments` reads each Item's holdings (as of now) and investment transactions (the last
720 days by default; `--days` narrows it) and writes one `investments_{date}_{time}.pb` into
`INVESTMENTS_OUTPUT_DIR` — the `InvestmentsSnapshot` of `proto/plaid_snapshot.proto`, which
you upload through finance2's Imports screen. `--json` writes a readable rendering beside
it. There is no cursor and no database bookkeeping: holdings are levels, each snapshot is
the full state, and a re-run writes another file. A snapshot is never written over an
existing one. `DRY_RUN` does not apply: `fetch`'s dry run protects a cursor Plaid never
rewinds, and `investments` has nothing irreversible to protect. Every number in it is the exact decimal string Plaid sent; nothing passes
through a float.

Production costs one security-key touch per run, exactly like `fetch`. An Item whose
institution cannot serve the product is reported and skipped, and the snapshot covers the
rest.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
