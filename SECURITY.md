# Security

## Reporting a problem

Please don't open a public issue for a security problem. Write to **support@spirala99.dev** with "security" in the
subject, or use GitHub's private vulnerability reporting on this repository. We answer within a few days.

## How a community build server is protected

Builds run code from other people's repositories, so `spkg-builder` treats every build as hostile. Each layer below
is set up by the installer and checked by the selftest (`sudo spkg-builder-selftest`); a server whose selftest fails
takes no builds.

| Layer | What it stops |
| --- | --- |
| A dedicated user (`spkgbuild`) with its own rootless Docker | A build escaping its container lands as an unprivileged user, not root, and can't reach your main Docker. |
| gVisor (`runsc`) for every build | Builds talk to a user-space kernel, not yours. Required: a community builder refuses to build without it. |
| Container limits | Every capability dropped, `no-new-privileges`, memory without swap, process and open-file limits, `/tmp` size. |
| A build disk of its own | Builds can't fill your disk. Each build is also stopped past 10 GB written. |
| Caps on all builds together | Memory, CPU and process caps, with lower CPU and IO priority than your own programs. |
| Network per build, through an allowlist proxy | Builds reach only package and source hosts (GitHub, Debian, PyPI, npm, crates.io, Go), never private, loopback, link-local or metadata addresses. |
| Host firewall for `spkgbuild` | Behind the proxy: no LAN, Tailscale, cloud metadata or local services for anything the build user sends. |
| Signed releases | `install.sh` and the updater only install archives whose `SHA256SUMS` verifies against the built-in release key. The SPKG Portal can only name a version, never send code. |

## How SPKG is protected from a server

Anyone can host a server, so SPKG doesn't trust them either:

- **No private code.** A volunteer's server only ever builds public repositories.
- **Two builders must agree.** An untrusted server's output is signed only when a second server, owned by someone
  else, builds the same commit to byte-identical output. If they disagree, one of SPKG's own servers builds it, its
  output is the one signed, and the mismatch is flagged for review. SPKG admins can mark a server they trust so its
  builds skip the check.
- **No secrets on the server.** No signing key, no GitHub token. The source arrives through a short-lived link for
  one commit.
- **Its own key, never sent.** The installer makes an Ed25519 key on the machine; the server signs every request
  with it (with a timestamp, the build's lease and a hash of the body), and SPKG keeps only the public half. A
  server can only work on builds it claimed itself.
- **You approve it.** A server joins only when someone signed in to spkg.app approves the code it shows, and that
  person can remove it at any time.

## What a host can see

The source of the public repositories it builds (which is public anyway), the build logs, and the finished,
unsigned package. Nothing about the people using SPKG.
