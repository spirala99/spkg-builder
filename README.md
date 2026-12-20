# spkg-builder

Lend a Linux machine to [SPKG](https://spkg.app) and it builds other people's apps while it's idle.

SPKG builds apps for small Linux devices (starting with the CardputerZero) on build servers, so nobody needs a
toolchain on their own computer. `spkg-builder` is the program those servers run. Anyone can host one: you get a
sandboxed build server that updates itself, and SPKG gets more build capacity for everyone on the free plan.

This repository holds the signed releases, the installer and these instructions.

## Host a build server

You need:

- Debian 12+ or Ubuntu 22.04+ (amd64 or arm64), on a machine you're happy to leave running
- at least 4 GB of memory, 2 CPU cores and 30 GB of free disk
- an SPKG account (sign in with GitHub at [spkg.app](https://spkg.app))

Run one command:

```bash
curl -fsSL https://github.com/spirala99/spkg-builder/releases/latest/download/install.sh | sudo sh
```

At the end it prints a link and a code:

```
  To connect this server, open:

      https://spkg.app/builders/connect?code=BCDF-GHJK

  and check it shows the code  BCDF-GHJK
```

Open the link on any device, sign in, check the code matches and press **Connect this server**. That's it: the
server runs its sandbox selftest and starts taking builds a few minutes later. You'll see it, and how many builds it
has done, at [spkg.app/builders](https://spkg.app/builders).

There are no SSH keys, tokens or passwords to copy. The installer makes the server's own key on the machine, and the
private half never leaves it. The code you approve is how SPKG learns which key is yours.

### Options

Pass options after `sh -s --`, for example `... | sudo sh -s -- --name garage-pc --slots 1`:

| Option | What it does |
| --- | --- |
| `--name NAME` | What to call the server (default: its hostname). SPKG puts your GitHub login in front. |
| `--slots N` | Builds at once (default: what the machine can spare, from `spkg-builder snapshot`). |
| `--disk 60G` | Size of the build disk (default: 40 % of the free space on `/srv`, 20 to 100 GB). |

## What it does to your machine

Everything is in the open: `install.sh` here, and `setup/builder-setup.sh` inside each release archive. In short:

- Installs Docker from Docker's own apt repository if it's missing, and gVisor (`runsc`) from Google's.
- Adds a user, `spkgbuild`, with its own **rootless** Docker. Builds never touch your main Docker or root.
- Makes a build disk: a fixed-size file in `/srv/spkg/builder` mounted for that user, so builds can never fill your
  disk.
- Caps memory, CPU and processes for all builds together, with a lower CPU and disk priority than everything else
  you run. The machine stays usable.
- Adds a firewall rule that only touches packets from `spkgbuild`: no access to your LAN, Tailscale, cloud metadata
  or anything on the machine itself. Builds reach the internet only through an allowlist proxy (GitHub, Debian,
  PyPI, npm, crates.io, the Go module proxy and a few more).
- Installs `spkg-builder` with a systemd service and a timer that installs new **signed** releases every few hours,
  waiting for running builds to finish first.

## What your server builds

- **Apps from public GitHub repositories**, releases included. Private code always builds on SPKG's own servers.
- **Matched before it's signed.** A new server starts untrusted: another volunteer's server (or one of SPKG's)
  builds the same commit, and SPKG signs the package only when both made byte-identical output. A server that has
  proven itself can be marked trusted, and then its builds are signed as they are.
- Each build runs under **gVisor**, a user-space kernel between the build and your kernel, in a container with every
  capability dropped, no new privileges, its own memory, process and `/tmp` limits, and a network of its own.
- The server checks its own sandbox (`sudo spkg-builder-selftest`) when it starts and every day. While a check fails
  it takes no builds.
- It holds no SPKG secrets: no signing key, no GitHub token. Builds are signed on SPKG's own servers.

## Look after it

```bash
journalctl -u spkg-builder -f        # what it's doing
sudo spkg-builder-selftest           # check the sandbox now
sudo spkg-builder snapshot           # how many builds the machine can take
sudo spkg-builder update --now       # update now instead of waiting
sudo systemctl stop spkg-builder     # pause it (start to resume)
```

## Stop hosting

1. Remove the server at [spkg.app/builders](https://spkg.app/builders). It stops getting builds at once.
2. Clean up the machine:

   ```bash
   sudo spkg-builder-uninstall
   ```

   This removes the service, the `spkgbuild` user, the build disk, the firewall rule, the caps and the server's key.
   Docker and gVisor stay installed, since other things may use them.

## Verifying a release

Every release lists its archives in `SHA256SUMS`, signed with the release key (`SHA256SUMS.sig`; the public key is
`spkg-builder-release.pub` and is built into `install.sh` and every binary). `install.sh` and the updater refuse
anything that doesn't verify. To check by hand:

```bash
v=1.0.1   # the release
for f in SHA256SUMS SHA256SUMS.sig spkg-builder-release.pub "spkg-builder_${v}_linux_amd64.tar.gz"; do
  curl -fsSLO "https://github.com/spirala99/spkg-builder/releases/download/builder-v$v/$f"
done
{ printf '\060\052\060\005\006\003\053\145\160\003\041\000'; sed -n 2p spkg-builder-release.pub | base64 -d; } > key.der
openssl pkey -pubin -inform DER -in key.der -out key.pem
sed -n 2p SHA256SUMS.sig | base64 -d > sums.sig
openssl pkeyutl -verify -pubin -inkey key.pem -rawin -in SHA256SUMS -sigfile sums.sig && sha256sum -c --ignore-missing SHA256SUMS
```

## Questions

**Does it use my machine when I need it?** Builds get half the CPU and disk priority of everything else, and a
memory cap that leaves your own programs room. Stop the service any time to pause it.

**What does it cost me?** Electricity and some bandwidth: a build downloads the app's source and sometimes packages,
and uploads the finished package (usually a few MB).

**Can a build harm my machine or network?** Builds are treated as hostile. They run in gVisor inside rootless
Docker as an unprivileged user, behind a firewall that blocks your LAN. See [SECURITY.md](SECURITY.md) for the full
model and how to report a problem.

**Can I run it in a VM?** Yes, as long as the VM runs Debian or Ubuntu and gVisor works in it (the installer tests
that and stops if not).

**Raspberry Pi?** A Pi 5 with 8 GB works (arm64). Smaller boards don't have enough memory for a build.

## Reporting problems

Open an issue in this repository, or write to support@spirala99.dev. Please include the output of
`sudo spkg-builder-selftest` and `journalctl -u spkg-builder -n 100`.
