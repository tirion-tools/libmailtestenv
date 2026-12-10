# libmailtestenv

Local containerized IMAP and SMTP test servers on host loopback (`127.0.0.1`), built on Dovecot 2.4 and Postfix. Provides a TLS and OAuth failure matrix, a Gmail IMAP stand-in, and optional real-world corpora (Enron and Apache mailing lists) behind a single versioned JSON contract (`STATE/env.json`).

## Roles

| Role | Endpoints (`127.0.0.1`) | What it serves |
|---|---|---|
| `mail` | IMAP 11143, IMAPS 11993, submission 11587, submissions 11465 | Dovecot + Postfix, SNI TLS/OAuth negative matrix, users `alice`, `bob`, `bulk` |
| `gmail` | IMAP 12143 | Gmail IMAP stand-in (`X-GM-MSGID`, `X-GM-THRID`, `X-GM-LABELS`, 5,000 synthetic messages) |
| `enron` | IMAP 13143, IMAPS 13993, submission 13587, submissions 13465 | CMU Enron corpus (downloaded and SHA-256 verified on first run) |
| `apache` | IMAP 14143 | 28 Apache Software Foundation mailing lists (built from `datasets/apache/`) |

## Usage

```sh
./testenv.sh up              # start mail + gmail (default)
./testenv.sh env --json      # print endpoints, CA paths, and credentials
./testenv.sh status          # check containers, disk, and certificate/token lifetimes
./testenv.sh reset gmail     # restore the pristine snapshot
./testenv.sh down            # stop all containers
./testenv.sh purge           # stop containers and remove state
```

Every endpoint binds to `127.0.0.1` only and refuses to publish host ports `143` or `5232`. Every `mail` start generates throwaway certificates, keys, and passwords.

## Testing

```sh
./tools/gate.sh              # static checks, unit tests, Gmail proxy selftest, and live smoke test
```

## Reference

See [`docs/reference.md`](docs/reference.md) for environment variables, the full `env.json` schema and example, Gmail stand-in bounds, corpus download details, and data provenance rules.

## Security and licence

Report security issues privately as described in [`SECURITY.md`](SECURITY.md). This repository is not accepting pull requests or issues at this time.

MIT ([`LICENSE`](LICENSE)), except unmodified Thunderbird OpenPGP and S/MIME test fixtures under `fixtures/thunderbird-mpl/` (MPL-2.0). See [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
