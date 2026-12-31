# openvpn-server – OpenVPN 2.7 in Docker with a web interface and 2FA

**openvpn-server** is a ready-to-run **OpenVPN 2.7 server in a Docker container**. It brings EasyRSA certificate management,
optional **two-factor authentication (2FA)** and a web interface ([openvpn-ui](https://github.com/dubey-omprakash/openvpn-ui)) for
creating, renewing and revoking user certificates. The images are published on GitHub Container Registry, so a new server needs only
`git`, Docker and a few edited settings. Good for a small company, a lab or a personal VPN.

[![latest release](https://img.shields.io/github/v/release/dubey-omprakash/openvpn-server?label=release&style=flat-square)](https://github.com/dubey-omprakash/openvpn-server/releases/latest)
[![licence: MIT](https://img.shields.io/badge/licence-MIT-green?style=flat-square)](LICENSE)
[![container image](https://img.shields.io/badge/image-ghcr.io-blue?style=flat-square&logo=docker&logoColor=white)](https://github.com/dubey-omprakash/openvpn-server/pkgs/container/openvpn-server)

**Quick links:** [What you need](#what-you-need) · [Decide your values](#1-decide-your-values-before-the-first-start) ·
[Install](#2-install) · [Upgrading](#upgrading) · [Backup](#backup) · [Troubleshooting](#troubleshooting) ·
[Changelog](CHANGELOG.md) · [Web interface (openvpn-ui)](https://github.com/dubey-omprakash/openvpn-ui)

Based on [d3vilh/openvpn-server](https://github.com/d3vilh/openvpn-server) (MIT licence). See `LICENSE` and `NOTICE` for the licence terms.

> This is a hobby project maintained in spare time, without warranty. Test every change on a non-production machine first.

## What you need

- A Linux server (a small cloud instance is enough) with **Docker and the Docker Compose plugin** installed.
- A public IP address or DNS name that VPN users can reach.
- In the firewall or cloud security group: **UDP 1194** open to the internet, and **TCP 8080** (web interface) open **only to your admin network**.

## 1. Decide your values (before the first start)

Fill in this list first. The images are published, so you change only these files.

**Organisation details. They go into the certificate authority the first time the server starts. The authority cannot be changed later without rebuilding the certificates (every user would need a new profile). The same values can be edited later under *Configuration → EasyRSA vars*, but that affects only certificates created after the change.**

| What | File | Setting | Example |
|---|---|---|---|
| Country (2 letters) | `config/easy-rsa.vars` | `EASYRSA_REQ_COUNTRY` | `IN` |
| State or province | `config/easy-rsa.vars` | `EASYRSA_REQ_PROVINCE` | `KA` |
| City | `config/easy-rsa.vars` | `EASYRSA_REQ_CITY` | `Bengaluru` |
| Organisation name | `config/easy-rsa.vars` | `EASYRSA_REQ_ORG` | `Your Company` |
| Department | `config/easy-rsa.vars` | `EASYRSA_REQ_OU` | `IT` |
| Contact e-mail | `config/easy-rsa.vars` | `EASYRSA_REQ_EMAIL` | `vpn-admin@example.com` |
| Server name | `config/easy-rsa.vars` | `EASYRSA_REQ_CN` | `server` |

The same file sets how long certificates stay valid: `EASYRSA_CA_EXPIRE` (days, default 3650), `EASYRSA_CERT_EXPIRE` (default 825) and `EASYRSA_CRL_DAYS` (default 180). The defaults are fine for most uses.

**Login and secrets (file `.env`, created from `.env.example`).**

| What | Setting | Notes |
|---|---|---|
| Web interface user | `OPENVPN_ADMIN_USERNAME` | default `admin` |
| Web interface password | `OPENVPN_ADMIN_PASSWORD` | **required, no default.** Use a long, unique password. |
| Encryption key for the SMTP password | `OPENVPN_UI_SECRET_KEY` | **required.** Create it with `openssl rand -base64 32` and keep a copy in a password manager. |
| Image versions | `SERVER_VERSION`, `UI_VERSION` | pin exact versions, as in `.env.example` |

**Network ranges.**

| What | Where | Notes |
|---|---|---|
| Range for trusted users | `.env` `TRUST_SUB` and `server.conf` line `server` | the two must match. Default `10.0.70.0/24` |
| Range for guest users (internet only) | `.env` `GUEST_SUB` and `server.conf` line `route` | the two must match. Default `10.0.71.0/24` |
| Your private network behind the server | `.env` `HOME_SUB` and `server.conf` `push "route ..."` | the network your VPN users must reach. Guests are blocked from it. |
| DNS servers for VPN clients | `server.conf` `push "dhcp-option DNS ..."` | default `8.8.8.8` and `1.0.0.1` |

Lines in `server.conf` that you should review are marked `# REVIEW`.

## 2. Install

```bash
git clone --branch v1.0.1 https://github.com/dubey-omprakash/openvpn-server.git /opt/openvpn-server
cd /opt/openvpn-server

nano config/easy-rsa.vars      # organisation details (table above)
cp .env.example .env
nano .env                      # password, key, versions, address ranges
nano server.conf               # review the lines marked "# REVIEW"

docker compose up -d
docker compose ps              # both containers should be "Up"
docker logs openvpn | tail     # the CA is created on the first start; this takes a minute
```

The first start builds the certificate authority, the server certificate, the Diffie-Hellman parameters and the TLS key. They are written into the `pki` folder, which is **your private key store: back it up and never publish it.**

## 3. First steps in the web interface

1. Open `http://<server-address>:8080` and log in with the user and password from `.env`.
2. **Set the public address of the server** under *Configuration → OpenVPN Client* (field "Server address"). The sample value is `127.0.0.1`, and profiles created with it will not connect. Set it **before** creating profiles.
3. Create a first profile under *Certificates → Create Certificate*, download the `.ovpn` file, import it in an OpenVPN client and connect.
4. Optional: turn on 2FA under *Configuration → OpenVPN Server*, and set up e-mail under *Configuration → OpenVPN UI*. See the [user guide](https://github.com/dubey-omprakash/openvpn-ui/blob/main/docs/USER-GUIDE.md) of the web interface.

## Upgrading

The configuration, certificates and users live in the folders next to `docker-compose.yml`. They are not part of the images, so upgrading replaces only the containers.

```bash
cd /opt/openvpn-server
tar czf ~/openvpn-server-backup-$(date +%F).tgz -C /opt openvpn-server   # backup first (contains private keys)
nano .env                       # set the new SERVER_VERSION and/or UI_VERSION
docker compose pull
docker compose up -d
```

Read the [release notes](https://github.com/dubey-omprakash/openvpn-server/releases) of the new version first. If they say that `docker-compose.yml` or another file in this repository changed, bring it up to date without losing your edits:

```bash
git stash && git fetch --tags && git checkout v<new-version> && git stash pop
```

To go back, restore the old versions in `.env` and run `docker compose up -d` again. VPN users reconnect on their own after a few seconds.

Check `docker logs openvpn` after a start: OpenVPN 2.7 prints a warning for each deprecated option in `server.conf`.

## Backup

Copy the whole folder (`pki`, `clients`, `config`, `staticclients`, `db`, `server.conf`, `.env`). The script `backup.sh` does the same:

```bash
sudo ./backup.sh -b /opt/openvpn-server /root/backup/openvpn-server-$(date +%F)
sudo ./backup.sh -r /opt/openvpn-server /root/backup/openvpn-server-<date>     # restore
```

## Folder layout

```
server.conf          OpenVPN server configuration
.env                 your settings and secrets (not in git)
config/              client.conf (template for profiles), easy-rsa.vars
pki/                 CA, certificates, private keys, revocation list (BACK UP, never publish)
clients/             generated .ovpn profiles
staticclients/       one file per user with a fixed IP address
db/                  web interface database
log/                 openvpn.log and openvpn-status.log
```

## Certificates: renew and revoke

- **Renew** (Certificates page) creates a new certificate with the same name. Both the old and the new certificate work until you confirm. After the user has received and tested the new profile, **revoke the old entry** to complete the renewal.
- **Revoking only the new entry cancels the renewal. It does not block that certificate.** To block a profile, revoke the old entry first, then the remaining one.
- A revoked certificate stays connected until the server is restarted (button on the Certificates page).
- **The certificate revocation list (CRL) expires after `EASYRSA_CRL_DAYS` (default 180) days. When it expires, every client is refused.** It is renewed each time a certificate is revoked. If you revoke rarely, put a reminder in your calendar and revoke and re-issue a test certificate before it runs out. Check the date with `openssl crl -in pki/crl.pem -noout -nextupdate`.
- Certificates expire after `EASYRSA_CERT_EXPIRE` days. The server certificate is not renewable from the web interface; plan its renewal ahead.

## Guest and trusted users

Trusted users (`TRUST_SUB`) can reach the private network behind the server. Guests (`GUEST_SUB`) get internet access only. To place a user in the guest range, give the profile a static IP in that range when creating it, or create a file in `staticclients/` named like the user:

```
ifconfig-push 10.0.71.2 255.255.255.0
```

Extra firewall rules for the container go into `fw-rules.sh`, which is applied at start.

## Command line

```bash
docker exec openvpn bash /opt/app/bin/genclient.sh <name> <static-IP> [password]   # create a profile
docker exec openvpn bash /opt/app/bin/revoke.sh <name>                             # revoke
docker exec openvpn bash /opt/app/bin/rmcert.sh <name>                             # delete
docker restart openvpn                                                             # restart the server
```

## Frequently asked questions

**How do I run an OpenVPN server in Docker with a web interface?**
Follow [Install](#2-install): clone this repository, set your values in `config/easy-rsa.vars` and `.env`, and run `docker compose up -d`.
The compose file starts the server and the web interface together.

**Which OpenVPN version does it run?**
OpenVPN 2.7, on Alpine Linux.

**Can users sign in with a password and a one-time code (2FA)?**
Yes. Turn on the 2FA mode in the web interface under *Configuration → OpenVPN Server*; each user then scans a QR code with an authenticator app.

**Where are the container images?**
`ghcr.io/dubey-omprakash/openvpn-server` and `ghcr.io/dubey-omprakash/openvpn-ui` on GitHub Container Registry. The version to run is set in `.env`.

**Can I run the server without the web interface?**
Yes, use `docker-compose-no-ui.yml`; certificates are then managed from the command line (see [Command line](#command-line)).

**How do I upgrade or back up?**
See [Upgrading](#upgrading) and [Backup](#backup).

## Troubleshooting

- **A client connects but has no internet or cannot reach the network.** Check `docker exec openvpn iptables -t nat -S POSTROUTING`: there must be a MASQUERADE rule for each range. Check that `server.conf` and `.env` use the same ranges.
- **The client cannot connect at all.** Check that UDP 1194 is open, that the server address in the profile is correct, and that the CRL has not expired.
- **I typed the wrong organisation name before the first start.** If nothing is in use yet: `docker compose down`, delete the `pki` folder contents (keep `.gitignore`), fix `config/easy-rsa.vars` and run `docker compose up -d`. If users already have profiles, the certificates must be reissued to all of them.
- **`docker compose` says a variable is not set.** A required value is missing in `.env`.

## Building the images yourself

```bash
./build-image.sh          # tags ghcr.io/dubey-omprakash/openvpn-server:<version> and local/openvpn-server:<version>
./validate-server.sh      # checks scripts, pins, versions and compose files
```

For the web interface image see the [openvpn-ui](https://github.com/dubey-omprakash/openvpn-ui) repository.

## Licence

MIT. See `LICENSE` and `NOTICE`.
