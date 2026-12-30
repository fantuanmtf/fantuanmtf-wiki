# Tor from Zero to Operator

2026年12月19日 · @EV

## Introduction: Why Tor Still Matters

Tor is the most battle-tested anonymity network in existence, and it only works because ordinary people run it. Every relay you will read about in this guide is a computer owned by a volunteer, a hobbyist, a university, a nonprofit, or a hosting customer who decided the internet should have at least one layer where nobody has to trust anybody.

This guide is long on purpose. It is written for three kinds of readers at once: the person who has never opened Tor Browser, the person who uses it daily but treats it as a black box, and the person who wants to give something back by running infrastructure. If you are in the first group, read Part 1 and stop when you feel like it. If you are in the third, you will want everything, including the parts about legal exposure and abuse complaints that most tutorials quietly skip.

Here is what we will cover, in order:

1. **Using Tor**: Tor Browser, Tails, mobile, onion sites, and the habits that matter more than any tool.
2. **How Tor works**: circuits, layered encryption, the directory consensus, guards, and the onion service protocol.
3. **The ecosystem**: software, bridges, pluggable transports, the organizations and projects around the network.
4. **Hosting an onion service**: from a blank VPS to a hardened hidden service.
5. **Running a relay**: a middle or guard relay, configured and monitored properly.
6. **Running a bridge**: obfs4, WebTunnel, and the Snowflake proxy.
7. **Exit nodes**: how to run one, and what can honestly go wrong.
8. **Vanity onion addresses**: how mining works, why it is hard, and how to do it without wrecking your security.
9. **The limits of Tor**: what it does not protect you from.

A note on scope and honesty. Tor is a tool for *anonymity*, which is a different thing from privacy, encryption, or security. Tor hides who you are talking to from the network. It does not make a bad website good, it does not fix a leaky operating system, and it does not stop you from logging into your real Facebook account over an anonymous circuit. Most Tor failures in the real world are human failures, not cryptographic ones. We will come back to that theme repeatedly.

A note on law. Running a relay or a bridge is legal in the overwhelming majority of countries, and running an exit is legal in many but carries real practical risk. Nothing here is legal advice. If you plan to run an exit, talk to a lawyer who understands your jurisdiction, and read the Tor Project’s own legal resources before you plug anything in.

Let us start from the beginning.

## Part 1: Using Tor

### Tor Browser: the default answer

For most people, using Tor means using **Tor Browser**. It is a hardened Firefox ESR build that ships with Tor built in, routes every connection through the network, and is configured so that every user looks as similar as possible to every other user. That last point is the whole game. Anonymity is about being one of many identical faces, so Tor Browser deliberately removes the things that make you unique.

Download it only from the official site, torproject.org, or from a mirror the Tor Project itself points you to. If you are in a country where the site is blocked, the Tor Project has an email-based distribution service (GetTor) and mirrors. Verify the signature if you can. It takes two minutes and defeats an entire class of supply-chain trickery.

When you launch it, you get a connection screen. In an uncensored network, press Connect and you are done. In a censored network, use the built-in Connection Assist, which tries to detect your country and pick a working bridge, or configure a bridge by hand (Part 6 explains what bridges are and how to run one).

### Security levels

Tor Browser has three security levels, reached through the shield icon:

- **Standard**: everything works, including JavaScript on every site. Largest attack surface.
- **Safer**: disables risky features on non-HTTPS sites and blocks some media and fonts.
- **Safest**: disables JavaScript on all sites, plus more. Many sites break, but a large share of browser exploits become impossible.

If your threat model includes a capable adversary who might try to exploit your browser, use Safer or Safest. If you only want to avoid commercial tracking and ISP snooping, Standard is reasonable. Pick one and be consistent, because switching levels inside a session can itself become a fingerprint.

### The rules that actually matter

Tor Browser is strong, and the user is the weak point. These habits matter more than any setting:

1. **Do not install extra extensions.** Every add-on changes your fingerprint and may leak data. Tor Browser already ships NoScript and HTTPS-Only mode.
2. **Do not maximize the window.** Tor Browser uses letterboxing to round window sizes into standard buckets. Maximizing defeats it by exposing your real screen size.
3. **Do not log into accounts tied to your real identity** and expect anonymity. If you sign into your personal email over Tor, the email provider knows who you are. Tor protected the path, not the identity you volunteered.
4. **Do not torrent over Tor.** It is slow, it harms the network, and many BitTorrent clients leak your real IP through UDP or peer-exchange messages.
5. **Do not open downloaded documents while online.** A PDF or Word file can fetch external resources outside the browser and reveal your real address. Open such files offline, ideally in a disposable VM or Tails.
6. **Use HTTPS.** Tor encrypts traffic inside the network, but the last hop, the exit relay, sees plaintext unless the site uses TLS. Part 7 explains why this matters.
7. **Use “New Identity” to break a session** and “New Circuit for this Site” to change only the path. They do different things. New Identity closes all tabs, clears state, and starts fresh. New Circuit keeps your session and only reroutes.

### Tails and Whonix: when the browser is not enough

Tor Browser anonymizes one application. If you need the whole operating system to behave, there are two well-known options.

**Tails** is a live operating system that boots from a USB stick, forces all network traffic through Tor, and leaves no trace on the computer by default. It is amnesic: when you shut down, everything in RAM is wiped. An optional encrypted Persistent Storage lets you keep selected files. Tails is the standard choice for journalists and activists working on borrowed or hostile hardware.

**Whonix** takes the opposite approach: two virtual machines, a Gateway that runs Tor and a Workstation that can only talk to the Gateway. Even if malware compromises the Workstation, it cannot learn your real IP address because it never has it. Whonix runs well inside Qubes OS and under KVM or VirtualBox. It is the better choice for long-lived, persistent work.

The tradeoff is simple: Tails forgets, Whonix isolates. Many people use both.

### Mobile

On Android, **Tor Browser for Android** is official and maintained by the Tor Project. **Orbot** is the companion app that can route other apps through Tor via a local VPN-style interface. On iOS there is no official Tor Browser, because Apple requires all browsers to use WebKit, which cannot be hardened the same way. The community-approved option is **Onion Browser**, maintained by Mike Tigas and endorsed by the Tor Project, with Orbot available as a system-wide option. iOS gives you weaker guarantees, so treat it accordingly.

### Onion sites

A website ending in `.onion` is an *onion service*. You reach it entirely inside the Tor network. Neither you nor the server learns the other’s IP address, traffic never leaves the network, and the address itself is a cryptographic key, so you get end-to-end authentication and encryption with no certificate authority involved. Modern v3 onion addresses are 56 characters long followed by `.onion`.

You do not need a dark web directory to find them. Many mainstream services run onion mirrors: search engines, news outlets, email providers, and social networks. A site can advertise its onion address with an `Onion-Location` HTTP header, which makes Tor Browser show a purple “onion available” button. Part 4 shows you how to set that up for your own site.

### Using Tor from the command line

Tor is also a plain SOCKS5 proxy. If you install the `tor` daemon, it listens on `127.0.0.1:9050` (Tor Browser’s bundled copy uses 9150). You can point other tools at it, but be careful with DNS. Use the `socks5h` scheme so names are resolved inside Tor rather than by your local resolver:

```bash
curl --socks5-hostname 127.0.0.1:9050 https://check.torproject.org/api/ip
```

The response should say `"IsTor":true`. Be aware that generic applications are not built with anonymity in mind. They leak identifiers, user agents, and timing in ways Tor Browser spends years preventing. Command-line Tor is fine for fetching things. It is not a substitute for a hardened browser.

### Should you combine Tor with a VPN?

The Tor Project’s default advice is that most users do not need to. A VPN in front of Tor (you connect to the VPN, then to Tor) hides Tor use from your ISP but adds a trusted party that sees your real IP. A VPN behind Tor (Tor, then VPN) makes you easy to fingerprint and requires paying a provider. If your problem is that Tor is blocked, bridges are the better tool. If your problem is that your ISP should not know you use Tor, bridges with obfs4 or Snowflake again solve it. Reach for a VPN only if you have thought through exactly which party you are trying to hide from.

## Part 2: How Tor Works

### The problem Tor solves

Encryption hides *what* you say. It does not hide *who* is talking to *whom*. Anyone on the path, your ISP, a Wi-Fi owner, a state-level observer, can still see that your IP address connected to a particular server at a particular time. That metadata is often more revealing than the content itself.

A VPN moves the problem rather than solving it. All your traffic goes through one provider that can see both ends of the conversation. You have simply replaced “trust your ISP” with “trust this company.” Tor’s core idea is to split that trust so no single party ever sees both ends.

### Onion routing and circuits

When your Tor client starts, it builds a **circuit**, a path through three volunteer relays:

- The **guard** (entry) relay knows your IP address but not where you are going.
- The **middle** relay knows only its neighbors. It sees neither you nor the destination.
- The **exit** relay knows the destination but not who you are.

```
You ──► Guard ──► Middle ──► Exit ──► example.com
     (knows you)  (knows    (knows the
                  nothing)   destination)
```

The circuit is built one hop at a time. Your client opens a TLS connection to the guard and performs a handshake (ntor, based on Curve25519) to agree on symmetric keys with it. Then, *through* that encrypted channel, it asks the guard to extend the circuit to the middle relay and does a second handshake with the middle relay that the guard cannot read. It repeats the trick for the exit. At the end, you share a separate set of keys with each of the three relays, and none of them knows the others’ keys.

When you send data, your client wraps it in three layers of encryption, like the layers of an onion, one for each relay. Each relay peels off exactly one layer and forwards the remainder. The exit relay removes the last layer and connects to the destination on your behalf. Replies travel back through the same circuit, with each relay adding a layer and you removing all three.

Some properties worth knowing:

- **Cells are fixed size.** Data moves in small fixed-size cells (514 bytes on modern link protocols), which makes it harder to infer content from packet sizes.
- **Circuits carry many streams.** Your browser’s many connections are multiplexed over a few circuits, and circuits are rotated periodically (roughly every ten minutes for new connections).
- **Relays do not keep long-term logs of your path.** Per-circuit state exists only while the circuit is alive.

### The encryption inside circuits is changing

For most of Tor’s life, onion layers used a scheme called *tor1*: AES in counter mode with a running SHA-1 digest. It has no per-hop authentication, which makes it malleable, and that enables *tagging attacks*. In a tagging attack, a malicious relay flips bits in a cell, and a second malicious relay later in the circuit sees the same flipped pattern, proving both are on the same circuit and linking client to destination.

The Tor Project’s answer is **Counter Galois Onion (CGO)**, a research-backed design that uses wide-block encryption, so any modification of a cell turns it into unrecoverable garbage and the circuit dies instead of leaking a signal. CGO also removes SHA-1 and adds forward secrecy to the relay layer. The Tor Project announced it in November 2025, and by mid-2026 the Rust implementation, Arti, announced it as stable. Expect it to spread through C Tor and the network as operators upgrade.

### How clients find relays: the directory

How does your client know which relays exist? Through the **consensus**, a signed document listing every relay currently on the network. A small set of trusted **directory authorities** (around nine, run by long-standing members of the community) each publish a vote on what they see. They then combine the votes into one consensus, signed by a majority, and publish it hourly.

The consensus gives every relay a set of **flags** that drive path selection:

| Flag | Meaning |
| --- | --- |
| Running / Valid | Reachable and acceptable |
| Fast | Meets a minimum bandwidth threshold |
| Stable | High uptime and good reachability |
| Guard | Trusted to be an entry relay (needs a long track record) |
| Exit | Allows exiting to a meaningful set of ports |
| HSDir | Stores onion service descriptors |
| BadExit | Caught misbehaving; clients avoid using it as an exit |

A separate set of **bandwidth authorities** measure each relay with test transfers and publish weights, so the network spreads load according to measured capacity, not a number the relay claims about itself.

### Path selection and guards

Clients choose relays at random, weighted by bandwidth, with some hard rules. No two relays in a circuit may share a /16 network, and no two may be in the same declared family (operators declare the relays they run with `MyFamily`). Exits must allow the destination port.

The entry relay deserves special attention. If you picked a random entry every time, then an adversary running a small fraction of relays would, sooner or later, land on your path at both ends. So Tor uses **entry guards**: your client picks a small set of long-lived guards and sticks with them for weeks to months. If you are unlucky and pick a bad one, you are exposed for a long time; if you are lucky, you are never exposed. It is a deliberate trade. Over any extended period, a persistent low-probability risk is better than repeated chances of an unlucky draw.

Onion services get further protection from **vanguards**, extra long-lived layers of relays in the middle of the path, which defend against attacks that try to discover a hidden service’s guard.

### Exit connections and exit policies

Traffic to ordinary websites leaves the network at an exit relay. Each exit publishes an **exit policy**, a list of ports and addresses it allows or denies. Clients only build circuits through exits whose policy matches the destination. DNS lookups for names happen at the exit too, which is why you should always use a proxy mode that passes hostnames, not resolved addresses.

### Onion services (hidden services)

Onion services let a server hide *its* location as well. This is a more elaborate protocol. Here is the version 3 flow in plain terms.

**The address is a key.** The service generates an Ed25519 keypair. The address is the base32 encoding of the public key, a two-byte checksum, and a version byte. That makes 35 bytes, which encode to 56 characters. Nobody needs to certify it. If you reach a service at that address, you reached whoever holds the private key.

**Introduction points.** The service picks a few relays as **introduction points**, builds circuits to them, and tells them it is reachable via those circuits.

**The descriptor.** The service publishes a signed, encrypted *descriptor* listing its introduction points to a set of **HSDir** relays chosen from a hash ring that rotates every period. The service derives a time-period-specific *blinded key* from its identity key, so HSDirs only see a short-lived pseudonym and cannot learn the real address. Only someone who already knows the address can compute the right blinded key and decrypt the descriptor.

**The rendezvous.** To connect, the client computes the blinded key, fetches the descriptor from the HSDirs, and picks an introduction point. It then builds a circuit to a randomly chosen **rendezvous point**, hands the rendezvous point a one-time secret, and sends an introduction message to the service via the introduction point. The service builds its own circuit to the rendezvous point and presents the secret. The rendezvous point glues the two circuits together.

```
Client ─► guard ─► mid ─► [Rendezvous Point] ◄─ mid ◄─ mid ◄─ guard ◄─ Service
                                                  ▲
                       (intro request travels via an Introduction Point)
```

Neither side learns the other’s IP address. The rendezvous point only sees ciphertext. There is no exit relay involved at all, so traffic to an onion service never touches the open internet and never meets the exit risk we discuss in Part 7.

### Recent network upgrades worth knowing

- **Congestion control** (stable since 0.4.7) replaced old fixed-window flow control and improved performance substantially.
- **Conflux** splits a single stream across two circuits to improve throughput and latency.
- **Proof-of-work for onion services** (0.4.8) lets a service under a denial-of-service attack ask clients to solve a small puzzle, with priority going to clients who do more work.
- **Vanguards-lite** is now on by default, hardening onion service paths against guard-discovery.
- **Arti**, a Rust rewrite of Tor’s client, is under active development and has been adding relay and directory authority code.

None of this changes how Tor *feels* as a user, but it explains why running a current Tor version matters. Older releases are dropped from the network, and the Tor Project has publicly asked operators to move off 0.4.8.

## Part 3: The Tor Ecosystem

Tor is not one program. It is a network, a nonprofit, several codebases, a family of anti-censorship tools, and a loose federation of volunteers and organizations. Understanding the pieces helps you decide where you can contribute.

### The network at a glance

The public network consists of thousands of volunteer-run relays serving millions of users every day. Nobody owns it. The exact numbers change constantly, so check [Tor Metrics](https://metrics.torproject.org/) for the live count of relays, bridges, bandwidth, and users by country.

Relays come in several roles:

| Role | Visible in consensus? | Sees user IPs? | Sees destination? | Typical risk to operator |
| --- | --- | --- | --- | --- |
| Guard | Yes | Yes (clients’ IPs) | No | Low |
| Middle | Yes | No | No | Lowest |
| Exit | Yes | No | Yes (plaintext destinations) | High, abuse complaints |
| Bridge | No (unlisted) | Yes | No | Low |
| Onion service | Not a relay | n/a | n/a | Depends on content |

A relay that is not an exit is called a *non-exit* or *middle/guard* relay. The Tor Project has long said that the network most needs more of these and more *capacity*, and that exits are the scarcest and most valuable resource.

### The software

- **C Tor** is the original implementation, used by relays, directory authorities, bridges, and the Tor Browser bundle. It is mature and still where most relay deployments run.
- **Arti** is the Rust rewrite, aimed at being safer in memory and easier to embed in other applications. It started as a client and has been growing relay and directory authority code. Watch this space.
- **Tor Browser** is the hardened browser described in Part 1. At the time of writing, it is on the 16.x series for desktop.
- **Tails** and **Whonix** are the operating-system-level options.
- **Orbot** (Android and iOS) and **Onion Browser** (iOS) bring Tor to phones.
- **Nyx** is a terminal dashboard for monitoring a running relay. **OnionPerf** and **sbws** measure network performance and relay bandwidth.

### Onion-native applications

The richest part of the ecosystem is things that are *built on* onion services.

- **OnionShare** lets you share files, host a temporary website, or run a chat room directly from your laptop through an ephemeral onion address. No cloud, no account.
- **SecureDrop** is the whistleblower submission system used by many newsrooms. Sources upload through Tor Browser to the news organization’s onion service.
- **Ricochet Refresh** and **Cwtch** are metadata-resistant messengers that use onion services as the transport, so there is no central server to subpoena. **Briar** can sync over Tor as well.
- **Onion mirrors of mainstream sites.** Search engines, major news outlets, social networks, and email providers offer them, as do some software projects for their package repositories.
- **Cryptocurrency software** often supports Tor. Monero’s daemon, for example, can relay your transactions through a SOCKS proxy such as Tor using its `--tx-proxy` option, and many wallets can connect to remote nodes over onion addresses. Note that Tor hides your network identity, while Monero’s own privacy features hide the transaction itself, and the two address different layers of the problem.

### Fighting censorship: bridges and pluggable transports

Relay IP addresses are public, so a censor can download the consensus and block them all. **Bridges** are relays that are *not* listed in the public consensus. Users get bridge addresses privately, through bridges.torproject.org, a Telegram bot, email, or a trusted friend.

But a censor may also use deep packet inspection to recognize Tor’s traffic pattern. **Pluggable transports** disguise the connection between the user and the bridge:

| Transport | How it hides | Notes |
| --- | --- | --- |
| **obfs4** | Makes traffic look like random bytes | The long-time workhorse; needs a private bridge address |
| **Snowflake** | Uses WebRTC through short-lived volunteer proxies | Anyone can run a proxy from a browser extension; hard to block by IP |
| **WebTunnel** | Looks like ordinary HTTPS/WebSocket traffic to a real website | Operators run it behind a web server on a real domain |
| **meek** | Domain fronting through a large CDN | Older; effectiveness depends on CDN cooperation |

Part 6 shows how to run an obfs4 bridge, a WebTunnel bridge, and a Snowflake proxy.

### Operators, organizations, and community

A surprising share of the network is run by organizations, not individuals. Examples include nonprofit associations in Germany, France, and Sweden, university groups, and US-based operators like Emerald Onion and the Calyx Institute. The **Tor Relay Association**, **Torservers**, **DFRI**, and others also let people donate to fund relays without running one themselves. If you are not ready to host, donating to one of these is a valid way to contribute.

Useful community resources:

- The **tor-relays** mailing list and the **Tor Forum** for operator support.
- The Tor Project’s **Relay Operator Meetups**, which are held at events like FOSDEM and are the best place to meet other operators.
- The Tor Project’s **Community portal**, with relay guides, a legal FAQ, and abuse templates.
- The **EFF’s Tor legal FAQ**, written specifically for operators.
- **Relay Search**, a web tool on Tor Metrics for looking up any relay by name or fingerprint.
- **ExoneraTor**, which tells you whether a given IP address was a Tor relay at a given time. Exit operators use it to answer abuse complaints.

### The trust model and the bad relays problem

The network is open, and open networks attract bad actors. The Tor Project runs a **bad-relays team** that watches for malicious relays, Sybil attacks (one operator pretending to be many), and misbehaving exits. They can flag a relay as `BadExit`, which clients avoid, or remove a relay from the consensus entirely. Researchers have documented cases where a single actor ran a large fraction of exit capacity and tampered with traffic, for example rewriting cryptocurrency addresses on non-TLS pages. The community found and removed them, but the lesson stands. Use HTTPS, prefer onion services where available, and keep an eye on the news from the bad-relays team if you run infrastructure.

This is also why the **MyFamily** setting matters. Declaring your relays as a family tells the network they are run by the same person and should never appear in the same circuit. Operators who run many relays and do not declare it risk being mistaken for attackers.

There is one more ecosystem fact that is easy to miss: **the network depends on diversity.** If too many relays sit in a handful of hosting providers or countries, a single legal order or data center outage degrades everyone. If you run a relay, choosing a lesser-used provider or country directly improves the network.

## Part 4: Hosting Your Own Onion Service

An onion service is the best entry point into running Tor infrastructure. It is cheap, it carries little legal risk compared with an exit, and it teaches you how Tor config works. You can run one on a home server, a Raspberry Pi, or a small VPS.

### Step 1: Install a current Tor

Distribution packages are often old, and old Tor versions get dropped from the network. Use the Tor Project’s own repository. On Debian or Ubuntu, the steps are, in outline:

```bash
sudo apt install apt-transport-https gpg wget
wget -qO- https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc \
  | gpg --dearmor | sudo tee /usr/share/keyrings/tor-archive-keyring.gpg >/dev/null
# then add to /etc/apt/sources.list.d/tor.list (replace <DISTRO> with your release codename):
# deb [signed-by=/usr/share/keyrings/tor-archive-keyring.gpg] https://deb.torproject.org/torproject.org <DISTRO> main
sudo apt update
sudo apt install tor deb.torproject.org-keyring
```

Always cross-check these commands against the current instructions on the Tor Project’s support site before you run them, since repository details and supported releases change.

### Step 2: Set up a local web server

Install a web server such as nginx and, critically, **bind it only to the loopback interface**. If it listens on your public IP too, anyone can find the server by scanning the internet and link it to your onion address.

```nginx
server {
    listen 127.0.0.1:8080 default_server;
    server_name _;
    server_tokens off;
    access_log off;          # do not log visitors
    error_log /var/log/nginx/error.log crit;
    root /var/www/onion;
    index index.html;
}
```

Two details matter here. First, `default_server` ensures that a request with an unknown `Host` header never accidentally shows a different site on the same machine. Second, turn off access logging. You do not need your visitors’ behavior in a file, and there is no IP address to log anyway because everything comes from the local Tor process.

### Step 3: Tell Tor about the service

Edit `/etc/tor/torrc`:

```
HiddenServiceDir /var/lib/tor/my_site/
HiddenServiceVersion 3
HiddenServicePort 80 127.0.0.1:8080
```

This says: create a service whose keys live in that directory, and forward its virtual port 80 to the local web server on 8080. Restart Tor:

```bash
sudo systemctl restart tor@default
sudo cat /var/lib/tor/my_site/hostname
```

The second command prints your new 56-character `.onion` address. Open it in Tor Browser. It may take a few seconds for the descriptor to propagate on first publication.

The directory now contains three files you must understand:

- `hs_ed25519_secret_key` is your identity. **Whoever holds this file *is* your site.** Back it up offline and never share it.
- `hs_ed25519_public_key` is the matching public key.
- `hostname` is the address derived from the public key.

If you lose the secret key, you lose the address permanently. If it leaks, someone else can impersonate you. Treat it like an SSH host key plus a domain name in one file.

### Step 4: Harden it

Most real onion service deanonymizations happen because of mistakes in the application layer, not breaks in Tor. Go through this list:

1. **Bind everything private to localhost.** Databases, admin panels, SSH. Ideally, SSH to the box only through another onion service or a restricted address.
2. **Prevent outbound leaks.** If your app sends email, fetches URLs, or calls webhooks, it may reveal the server’s real IP. Block outbound traffic by default with a firewall and allow only what you need, or force it through Tor.
3. **Audit your headers and error pages.** Stack traces, default Apache pages, and `Server` banners reveal software and sometimes hostnames.
4. **Never load third-party resources.** Fonts, analytics, CDNs, and embeds make your visitors’ browsers connect outside Tor and betray them.
5. **Keep the clock correct.** Onion service descriptors depend on time periods. A badly skewed clock breaks reachability.
6. **Separate concerns.** Run Tor and the web app in separate containers or VMs where possible, so a compromised app cannot read your service keys.
7. **Match the content to the risk.** A static site has a tiny attack surface. A forum with file uploads and a database is a much larger one. Think carefully about which you are building.

The optional **vanguards** add-on provides extra protection against guard-discovery attacks beyond what vanguards-lite does by default, and is worth installing for long-lived, higher-risk services.

### Step 5: Restrict access with client authorization

By default anyone who knows your address can connect. If the service is private, for yourself, your team, or an admin panel, use **client authorization**. Without the right key, a client cannot even *decrypt* the descriptor, so the service is invisible to everyone else.

On the client machine, generate an x25519 keypair:

```bash
openssl genpkey -algorithm x25519 -out /tmp/alice.prv.pem
grep -v " PRIVATE KEY" /tmp/alice.prv.pem | base64 -d | tail -c 32 | base32 | tr -d = > /tmp/alice.prv.key
openssl pkey -in /tmp/alice.prv.pem -pubout | grep -v " PUBLIC KEY" | base64 -d | tail -c 32 | base32 | tr -d = > /tmp/alice.pub.key
```

On the server, create `/var/lib/tor/my_site/authorized_clients/alice.auth` containing one line:

```
descriptor:x25519:<contents of alice.pub.key>
```

On the client, give Tor the private half. In Tor Browser, paste it when it prompts for an onion authorization key. For the standalone daemon, set `ClientOnionAuthDir` in `torrc` and put a file ending in `.auth_private` there:

```
<56-char-onion-address-without-.onion>:descriptor:x25519:<contents of alice.prv.key>
```

Reload Tor on the server. From then on, only holders of a private key can reach the service. Delete the temporary files once you have placed the keys.

### Step 6: Advertise it with Onion-Location

If you also run a normal HTTPS website, you can let Tor Browser users discover your onion mirror automatically. Add this header on the clearnet site:

```nginx
add_header Onion-Location http://YOURADDRESS.onion$request_uri;
```

Tor Browser honors this header only over HTTPS, and shows a purple “.onion available” button in the address bar, with an option to always prefer the onion version. It is the simplest, most discoverable way to publish an onion mirror.

### Step 7: Survive attacks and scale

Onion services are targets for denial-of-service attacks, because they cannot rely on a CDN’s IP filtering. Two mechanisms help:

- **Proof-of-work defense.** If your Tor build supports it, enable `HiddenServicePoWDefensesEnabled 1` in the service block. Under load, Tor asks clients to solve a small puzzle and serves higher-effort requests first, so attackers pay a computational cost while normal users, whose browsers solve the puzzle automatically, get through.
- **OnionBalance** lets you run several backend Tor instances behind one onion address, publishing a combined descriptor. It gives you redundancy and horizontal scale.

### A note on TLS for onion services

You do not need TLS for confidentiality or authentication on a v3 onion service. The onion address *is* the public key, and the connection is end-to-end encrypted. Certificate authorities can issue certificates for onion addresses, but only some do, and it is optional. Tor Browser treats `http://` onion sites as secure contexts. A TLS certificate on an onion is mostly useful for compatibility with software that insists on HTTPS.

## Part 5: Running a Relay

A guard or middle relay (a *non-exit* relay) is the most valuable low-risk contribution you can make. It carries encrypted traffic between other Tor nodes. It never sends traffic to the open internet, so destination websites never see your IP, and the Tor Project notes that guard and middle relays usually do not receive abuse complaints.

### Before you start: choose wisely

**Bandwidth.** The Tor Project recommends at least 16 Mbit/s of upload and 16 Mbit/s of download for a relay, with 10 Mbit/s as the minimum. To earn the Guard flag, a relay must be both stable and fast, which the project defines as at least 2 MByte/s. More is better.

**Traffic volume.** A relay is symmetric: it receives and sends roughly equal amounts. A fully used 10 Mbit/s link moves about 3.2 TB per month in each direction, so check your provider’s quota against *both directions combined*. Many cheap VPS plans count both and will cut you off.

**Memory and CPU.** A small non-exit relay runs on modest hardware. A Raspberry Pi 4 with 4 GB of RAM is reported to be fine for a middle relay, and exit relays are recommended to have at least 1.5 GB of RAM. Tor is mostly single-threaded per relay process, so fast single-core performance matters more than core count.

**Uptime.** Ideal is 24/7. The Tor Project says relays should be up for more than two hours a day to be useful, but the Stable and Guard flags depend on sustained reliability.

**Network.** You need a reachable IPv4 address with an open TCP port (the ORPort). IPv6 is welcome but optional. A maximum of two relays per IPv4 address is allowed. If you run from home, be warned that consumer routers can choke on the thousands of concurrent connections a relay maintains, and your ISP’s terms may forbid it.

**Diversity.** The network benefits when relays are spread across many hosting providers, countries, and operating systems. Before choosing a host, check which autonomous systems already carry heavy shares of Tor and pick a less-used one. Some cloud providers forbid or throttle Tor, so read their terms.

### Install

Use the Tor Project’s repository as in Part 4, plus the GeoIP database and Nyx:

```bash
sudo apt update
sudo apt install tor tor-geoipdb nyx deb.torproject.org-keyring
tor --version
```

### Configure

Edit `/etc/tor/torrc` and replace whatever is there with a minimal relay configuration:

```
Nickname MyRelay01
ContactInfo tor-operator AT example DOT com
ORPort 9001
# ORPort [2001:db8::1]:9001   # add your IPv6 if you have one
ExitRelay 0
SocksPort 0
ControlSocket 0
Log notice syslog

# Optional bandwidth shaping (bytes or with units):
RelayBandwidthRate 20 MBytes
RelayBandwidthBurst 25 MBytes
```

The important lines:

- `Nickname` is a public label (1 to 19 letters and digits).
- `ContactInfo` is how the community and the Tor Project can reach you if something is wrong. Use a mailbox you actually read, and obfuscate it lightly so scrapers do not harvest it. The Tor Project also defines a structured contact format that makes it easy to prove ownership of a relay.
- `ORPort` is the port clients and other relays connect to. Port 443 or 80 can help users behind restrictive firewalls, but any open port works.
- `ExitRelay 0` makes it explicit that you are *not* an exit.
- `SocksPort 0` disables the local proxy you do not need, and `ControlSocket 0` disables an unused control interface.
- `RelayBandwidthRate` and `RelayBandwidthBurst` cap your throughput. Prefer these to monthly accounting limits if you can. Accounting (`AccountingMax`) makes Tor hibernate when the quota is hit, and a relay that keeps disappearing loses weight in the consensus.

Open the port in your firewall (the example uses `ufw`) and restart:

```bash
sudo ufw allow 9001/tcp
sudo systemctl restart tor@default
sudo journalctl -u tor@default -f
```

The log line you are waiting for says that self-testing indicates your ORPort is reachable from the outside, and that Tor is publishing its server descriptor. If you do not see it within a few minutes, the usual cause is a firewall, NAT, or cloud security group.

### What happens next: the relay lifecycle

Your relay becomes visible on [Relay Search](https://metrics.torproject.org/rs.html) within a few hours, but it does not instantly carry load. Bandwidth authorities need to measure it, and Tor sends traffic to new relays gradually. Expect weeks to months before it reaches its steady-state share. The Guard flag takes about a week at the earliest and depends on uptime and speed. This ramp-up is normal. Do not restart repeatedly trying to speed it up. Every restart resets your stability.

### Keep it healthy

1. **Turn on automatic updates.** Unattended upgrades for the Tor package and the OS. The Tor Project removes outdated versions from the network, and it has publicly asked operators to move off the 0.4.8 series.
2. **Back up your identity keys.** The files in `/var/lib/tor/keys/` define your relay’s identity. Copy them offline. If you migrate to a new server and bring the keys with you, you keep your reputation and flags.
3. **Declare your family.** If you run more than one relay, list them all in `MyFamily` using their fingerprints. Newer Tor releases are also adding cryptographic family support, so check the current manual.
4. **Monitor it.** `nyx` gives you a live terminal dashboard. Subscribe to Tor Weather for email alerts if your relay goes down. Tor also exposes a `MetricsPort` in Prometheus format, which you should restrict tightly with `MetricsPortPolicy`.
5. **Tune for load.** Relays are favorite targets of denial-of-service floods. Check that your file descriptor limit is high (the systemd unit sets this for you), consider `MaxMemInQueues` on small machines, and watch connection-tracking tables if you use a stateful firewall. If you are on a small VPS, an out-of-memory kill during a flood is the most common failure.
6. **Secure the host.** Key-only SSH, a minimal firewall, no extra services. A compromised relay can be used to attack users, and you will be blamed.
7. **Join the community.** Subscribe to the tor-relays mailing list and announcements for security releases.

### Legal and practical notes

Running a non-exit relay is legal in the overwhelming majority of jurisdictions, and traffic passing through it is encrypted and not attributable to you in any meaningful way. Even so, tell your hosting provider what you plan to do before you do it, because a surprised provider with no context is the most likely source of trouble. The Tor Project’s community portal has a template for talking to ISPs, and the EFF’s legal FAQ covers the questions operators actually get.

## Part 6: Running a Bridge

A bridge is a relay that is not listed in the public consensus. Its job is to give people in censored networks an entry point that a blocklist built from the public relay list does not contain. The bar to entry is low. The Tor Project’s own requirements for a bridge are roughly 1 Mbit/s of upstream and downstream bandwidth, 24/7 connectivity, and the ability to expose TCP ports to the internet without NAT getting in the way.

There are three ways to help, in increasing order of effort: run a **Snowflake proxy**, run an **obfs4 bridge**, or run a **WebTunnel bridge**.

### Option A: Snowflake proxy (the easiest)

Snowflake is a pluggable transport where censored users connect to *volunteer proxies* over WebRTC, and those proxies forward the traffic to Tor. Because proxies are short-lived and numerous, blocking them by IP address is very hard. You can run a proxy in three ways:

- **A browser extension** for Firefox or Chrome. Install it, leave it enabled, and your browser acts as a proxy while it is open.
- **The standalone `snowflake-proxy` program**, available as a package on Debian-based systems and as a Docker image from the Tor Project’s container registry.
- **A small always-on box**, such as a Raspberry Pi, running the standalone proxy.

A Snowflake proxy needs no open inbound ports and no domain name. It works behind home NAT, though connections work best when your NAT is permissive. It is also the recommended contribution if you cannot meet the requirements for a relay or an obfs4 bridge. The traffic the proxy carries is encrypted end to end between the user and Tor, so you do not see what users do.

### Option B: An obfs4 bridge

obfs4 scrambles traffic so it looks like random bytes. It is simple to deploy and is the transport most Tor Browser bridge users reach for.

Install Tor (from the Tor Project repository, as before) and the obfs4 transport. On current Debian and Ubuntu releases, the transport is packaged as `lyrebird` (the successor to `obfs4proxy`, which older releases still ship):

```bash
sudo apt install tor lyrebird      # or: sudo apt install tor obfs4proxy
```

Then set up `/etc/tor/torrc`:

```
BridgeRelay 1
ORPort auto
ExtORPort auto
ServerTransportPlugin obfs4 exec /usr/bin/lyrebird
ServerTransportListenAddr obfs4 0.0.0.0:443
ContactInfo tor-operator AT example DOT com
Nickname MyBridge01
```

A few important points:

- **Pick the obfs4 port deliberately.** Ports like 443 or 8443 are common choices. It must be reachable from the outside.
- **Both ports must be reachable.** Tor needs to be able to test your ORPort, and users connect to the obfs4 port. Open both in your firewall. The Tor Project runs a scan service on the bridges website that tests whether your obfs4 port is reachable.
- **Install the transport from the system package.** On Debian, a stricter AppArmor profile for Tor can block pluggable transports placed in unusual paths such as `/usr/local/bin`. Using the packaged binary in `/usr/bin` avoids that class of problem.
- **Restart and read the logs.** When it works, the log confirms that your bridge is running and reachable.

```bash
sudo systemctl restart tor@default
sudo journalctl -u tor@default -n 100
sudo cat /var/lib/tor/pt_state/obfs4_bridge_line.txt
```

The last file contains your *bridge line*, which is the address, fingerprint, and key material a user pastes into Tor Browser. **Treat it as semi-secret.** By default, your bridge is handed out automatically through the Tor Project’s distribution channels (the web page, a Telegram bot, and email). That is how censored users find it. If you instead want a **private bridge** for specific people you know, set `BridgeDistribution none` in your `torrc` and share the bridge line yourself. A censor that learns a bridge line will block it, which is called being “burned.”

### Option C: A WebTunnel bridge

WebTunnel makes the connection look like ordinary HTTPS traffic to a real website, using a WebSocket-style upgrade inside TLS. It was designed for places where censors are good at identifying obfs4’s random-looking traffic and where a connection that looks like normal web browsing is safer. The Tor Project says it can be used as an alternative to obfs4 for most Tor Browser users.

What it requires:

- A **VPS or server** with a public IPv4 address, ports 80 and 443 open.
- A **domain name** pointing at that server.
- A **valid TLS certificate**, for example from Let’s Encrypt.
- A **web server** (such as nginx) that serves a real, plausible site, and reverse-proxies one secret path to the local WebTunnel process.
- The WebTunnel server binary and Tor, installed via the Tor Project’s Docker image, a package, or compiled from source.

The shape of the setup, which you should follow from the official guide for exact options, is:

```
Tor client ── HTTPS (real cert, real domain) ──► nginx ── /SECRET-PATH ──► webtunnel server ──► Tor
                                           └── every other path serves a normal website
```

The secret path is the key trick. Anyone who visits your domain sees an ordinary site. Only a client that knows the path performs the upgrade. If you run a WebTunnel bridge, make the cover website look real. An empty default nginx page is a fingerprint. Operators report that bridges can be burned quickly in heavily censored regions, so expect to rotate or replace them over time.

A bridge can run obfs4 and WebTunnel at the same time, which is worth doing because they fail in different ways and different censors block different things.

### Bridge etiquette and risk

- **Do not publish your bridge line** unless you want to give it away. Posting it in a public forum is the fastest way to get it blocked.
- **Bridges see client IP addresses**, just as guards do. Tor does not log them by default, and neither should you. Keep your logging at `notice` level.
- **Check your local law.** In nearly all countries running a bridge is as lawful as running a relay. If you live in a country that restricts or criminalizes Tor use, do not host a bridge there. Help from abroad instead.
- **Plan for blocking.** A bridge that is useless because a censor blocked it is not a failure of yours. Watch your metrics on the Tor Project’s relay search page, and if the user count drops to zero for good, consider changing IP or transport.

## Part 7: Exit Nodes and Their Risks

The exit relay is the part of Tor that touches the open internet. When a user visits a website, the website sees the exit relay’s IP address, not the user’s. That makes exits the most useful and the most scarce relays on the network, and also the ones that generate the most friction for their operators.

This section is deliberately blunt about the risks. If you decide to run an exit, you should do it with open eyes, a lawyer’s phone number, and a hosting provider who knows what you are doing.

### What an exit operator actually risks

**1. Abuse complaints.** Every bad thing someone does through your exit appears to originate from your IP. Typical complaints include copyright notices, spam and phishing reports, automated brute-force and port-scan alerts, fraud and carding reports, harassment, and the occasional report about something much more serious. Most are automated and arrive in your provider’s abuse inbox first. A new exit often gets a flood within days.

**2. Provider action.** The most common real-world consequence is not a court. It is your hosting provider suspending or terminating your server after complaints. Some providers ban Tor outright. Some tolerate non-exit relays and not exits. Some are explicitly friendly. Choosing the right one is the single most important decision you will make.

**3. Law enforcement attention.** Police and prosecutors sometimes follow an IP address to the machine and the person who rents it. There are documented cases of exit operators having hardware seized, being questioned, and in some jurisdictions facing legal proceedings. Most such cases end without a conviction, but even a case that ends well costs money, time, and equipment. Legal exposure varies enormously by country, and this is not an area where internet advice replaces a local lawyer.

**4. IP reputation damage.** Many sites and services, including major CDNs and email providers, treat Tor exit IPs with suspicion or block them. If you run your exit on an IP that you also use for anything else, you may find that you cannot send email or log into services from it. Never share an IP with anything you care about.

**5. Attacks routed through you.** Because Tor is anonymous, attackers also use it, including to launch denial-of-service floods, and your exit may take blowback in the form of retaliatory attacks.

**6. A position of trust.** An exit sees traffic in plaintext if the user is not using TLS. That gives you the technical ability to read and alter traffic. Using it is an ethical and legal violation. There are documented cases of malicious exits tampering with traffic, and the community actively hunts them. Do not be one, and do not give anyone a reason to suspect you.

### Legal framing (not legal advice)

Many legal systems have a “mere conduit” or common-carrier principle that protects those who merely transmit data without selecting or modifying it. In the EU, this exists in the E-Commerce Directive. In the US, the DMCA contains a safe harbor for transitory communications, and other statutes shield intermediaries. These doctrines are why many operators feel comfortable running exits, and why organizations such as the EFF help them. But the details vary by country and by how a case is framed, and a safe harbor does not stop a police officer from knocking on your door. Talk to a lawyer who knows your jurisdiction **before** you launch. The Tor Project’s community portal and the EFF’s Tor legal FAQ are the starting points.

### Rules the community has learned the hard way

- **Never run an exit at home.** Your residential IP, your family, and your devices become the target of whatever lands on your IP. Use a datacenter or an organization.
- **Dedicate the machine and the IP.** Do not mix your own traffic or other services with your exit. Ideally, use a separate IP range or a provider that places you in a clearly labeled block.
- **Talk to the provider first.** Tell them in writing that you intend to run an exit, ask whether it is allowed, and keep their reply. The Tor community maintains lists of providers and their stances.
- **Start small.** Run a non-exit relay first, then a reduced exit, and only then consider a full one. The Tor Project’s own guidance is to start with a reduced exit policy to reduce the amount of abuse email, and to open it up as you gain experience.
- **Consider an organization.** Operating under a nonprofit or via an association such as a Torservers partner shares legal burden and gives you institutional credibility with police and providers.
- **Encrypt the disk.** If a server is ever seized, you do not want it to hand over more than the law requires.

### Setting up an exit

The base install is the same as Part 5. The differences are in the policy, the DNS resolver, and the public signage.

**Torrc:**

```
Nickname MyExit01
ContactInfo abuse AT example DOT com
ORPort 443
ExitRelay 1
ReducedExitPolicy 1
# IPv6Exit 1                # only if you have working IPv6
SocksPort 0
ControlSocket 0
Log notice syslog
```

`ReducedExitPolicy 1` switches Tor to the community-maintained reduced policy, which permits many popular services (web, mail submission, messaging, and so on) while blocking the majority of TCP ports, including most of those associated with file sharing and abuse. The default exit policy already blocks several abuse-prone ports, including SMTP on port 25. You can open the policy further as you gain experience and confidence.

**A local DNS resolver.** Exits do all the DNS lookups for their users. Do not rely on your provider’s resolver, which may rate-limit or log you, and avoid sending your users’ lookups to a single large public resolver. Run a local caching, validating resolver:

```bash
sudo apt install unbound
```

A minimal `/etc/unbound/unbound.conf.d/tor-exit.conf`:

```
server:
    interface: 127.0.0.1
    access-control: 127.0.0.0/8 allow
    hide-identity: yes
    hide-version: yes
    cache-min-ttl: 300
    prefetch: yes
```

Then set `/etc/resolv.conf` to `nameserver 127.0.0.1`, and watch your logs for DNS timeouts, which are the most common cause of a poor exit.

**Signage.** Make it obvious to anyone investigating that this is a Tor exit and what that means:

1. **Reverse DNS** (PTR record) should point to a hostname on a domain you own, such as `tor-exit.yourdomain.example`. The Tor Project explicitly says not to use `torproject.org` for this.
2. **WHOIS.** If your provider allows it, make sure the network record clearly says this is a Tor exit and lists your abuse contact.
3. **Exit notice page.** Serve a short HTML page on port 80 of the exit’s IP explaining that this machine is a Tor exit and linking to resources. A template ships with the Tor package, usually under `/usr/share/doc/tor/tor-exit-notice.html`. Edit the contact details and serve it with a tiny web server bound to that IP.
4. **A real abuse mailbox** in `ContactInfo` and in WHOIS, one you check daily.

### Handling complaints

Your policy should be: respond promptly, politely, and factually.

- Use the **Tor Project’s abuse response templates** for copyright notices, spam, and scanning complaints. They explain what Tor is, that the traffic is relayed and that you do not log it, and that you cannot identify the user.
- **ExoneraTor** can be used to show that an IP was a Tor relay at a given time. It is a good reference to include in a reply.
- **Do not keep logs of user activity** to try to answer complaints. Your inability to identify users is a protection, not a weakness.
- **Keep a file of every complaint and your response.** If a provider or a court asks what you did, you will want a paper trail.
- **Escalate real legal papers.** A court order or police inquiry is not a template situation. Stop, preserve what you have, and contact a lawyer or an organization that supports operators. Do not improvise.
- **Warn your provider** if you expect a surge of complaints, and ask how they want them to be forwarded.

### The honest cost-benefit

Exits are the most impactful way to support Tor and the one with the highest personal cost. If you have a lawyer, an organization, a friendly provider, and some tolerance for email, they are worth doing and the network needs more of them. If not, a fast guard or middle relay, a bridge, or a donation to an exit-running organization does almost as much good for far less risk. There is no shame in choosing that route. A relay that survives for years is worth more than an exit that lasts three weeks.

## Part 8: Mining Vanity Onion Addresses

A v3 onion address is 56 random-looking characters. A *vanity* address starts with a prefix you chose, for example `mysite` followed by 50 characters of noise. Vanity addresses do not make a service more secure. They make it easier to recognize and remember, a partial workaround for the fact that nobody can memorize 56 characters. The Tor Project documents this and points to the most popular tool, `mkp224o`.

### Why mining is the only way

You cannot choose an address. It is derived from the public key of an Ed25519 keypair, so the only way to get a specific prefix is to generate keypairs at random until one happens to produce an address that starts the way you want. This is pure brute force.

The address uses base32, an alphabet of 32 characters: the letters `a` to `z` and the digits `2` to `7`. Digits `0`, `1`, `8` and `9` never appear. Each character carries 5 bits, so each additional prefix character multiplies the expected work by 32. A prefix of *n* characters takes about 32 to the power *n* attempts on average.

The last character of every v3 address is always `d`, because the final byte encodes the version number. You can ignore that fact for mining, but it is a good way to spot a typo.

### How long will it take?

Here is the expected time at an assumed rate of 10 million candidate keys per second, which is plausible for a fast multi-core desktop. Measure your own rate and scale accordingly.

| Prefix length | Expected attempts | Expected time at 10M/s |
| --- | --- | --- |
| 5 | 33.5 million | about 3 seconds |
| 6 | 1.07 billion | about 2 minutes |
| 7 | 34.4 billion | about 1 hour |
| 8 | 1.1 trillion | about 30 hours |
| 9 | 35 trillion | about 41 days |
| 10 | 1.1 quadrillion | about 3.6 years |

The cost grows exponentially, so each extra character buys you a large increase in work. Seven or eight characters is a realistic target for a hobbyist. Beyond ten, you need serious hardware or a long time. Note that a *list* of prefixes costs almost nothing extra, because every candidate is checked against all of them at once. If you would be happy with any of five names, give all five.

### Using mkp224o

Install the build dependencies, clone the project from its GitHub repository, and compile. On Debian-like systems the dependencies are:

```bash
sudo apt install gcc libc6-dev libsodium-dev make autoconf git
git clone https://github.com/cathugger/mkp224o.git
cd mkp224o
./autogen.sh
./configure
make
```

The `configure` script has options that enable faster key-generation backends for your CPU. Run `./configure --help` and read the project’s optimisation notes. Using the right backend can change your speed by a large factor.

Then run it with one or more filters, which are prefixes:

```bash
./mkp224o -d ~/onions -t 8 -n 3 -v mysite myblog
```

- `-d` is the output directory.
- `-t` is the number of CPU threads.
- `-n` stops after that many results.
- `-v` prints progress.
- You can also load many filters from a file with `-f filters.txt`, one per line.

For every match, mkp224o creates a directory named after the full address. Inside are the files Tor expects: `hs_ed25519_secret_key`, `hs_ed25519_public_key`, and `hostname`. Run `./mkp224o -h` for the full option list, since flags evolve between versions.

### Deploying the result

Stop Tor, place the three files in your service’s directory, set strict ownership and permissions, and start Tor again:

```bash
sudo systemctl stop tor@default
sudo mkdir -p /var/lib/tor/my_site
sudo cp ~/onions/mysite*.onion/hs_ed25519_* ~/onions/mysite*.onion/hostname /var/lib/tor/my_site/
sudo chown -R debian-tor:debian-tor /var/lib/tor/my_site
sudo chmod 700 /var/lib/tor/my_site
sudo chmod 600 /var/lib/tor/my_site/hs_ed25519_secret_key
sudo systemctl start tor@default
sudo cat /var/lib/tor/my_site/hostname
```

The `HiddenServiceDir` line in your `torrc` must point to that same directory. Afterwards, **securely delete every other copy** of the secret key except your offline backup, since mining leaves keys behind on a general-purpose disk.

### The big security rule: never let someone else hold your key

The secret key *is* the service. Anyone who sees it can run an identical service at the same address, impersonate you, and intercept your visitors. Three consequences follow:

1. **Do not use a website, paste service, or “vanity address as a service” to generate your address.** If someone else generated it, they have the key.
2. **Do not buy a pre-mined address** unless you accept that the seller also owns it.
3. **Do not mine on a machine you do not trust.** Malware on that machine can steal the key the moment it is found.

### Mining safely on hardware you do not control

mkp224o has a feature that solves this for rented or shared machines. You generate a **base keypair** locally, and send only the *public* half to the miner. The miner searches for matches and produces partial results that are useless without your private base. Only when you combine them on your own trusted machine do you get the real secret key. In outline:

```bash
# on your trusted machine
./mkp224o --genbase base.priv base.pub

# on the untrusted/rented machine (only base.pub is copied there)
./mkp224o --basekey base.pub -d keys -n 1 mysite

# back on your trusted machine, combine the partial key with your private base
./mkp224o --combine keys/mysite....onion/halfkey base.priv
```

Check `./mkp224o -h` and the project’s README for the exact current syntax before relying on it. The principle is what matters: the machine doing the work never sees anything that lets it take over your address. The Tor Project also maintains a tool called Onionmine that automates mining pools and this kind of remote mining.

### Vanity addresses and the phishing problem

There is a real downside. If your address starts with `mysite`, an attacker can mine another address that *also* begins with `mysite` and share the same first 8 or 10 characters, then differs after that. Many people only check the beginning of an address. This is a long-standing phishing technique against onion services, including well-known ones, and mirrored copies of popular sites have been used to steal credentials and cryptocurrency.

So vanity prefixes help recognition but weaken the habit of checking the whole address. Protect your users:

- **Make the prefix long enough to be expensive to copy.** Every extra character multiplies the attacker’s work by 32.
- **Tell people to bookmark the address** the first time they get it from a trustworthy channel, and never to follow links from search results or forums.
- **Publish your address over HTTPS on your clearnet site** and use the `Onion-Location` header from Part 4, so Tor Browser vouches for the link.
- **Sign the address** with a PGP key or another identity you already have, and publish the signature in several independent places.

One last note on tools. GPU-accelerated forks exist and are much faster, but they handle your secret key, so read their code or avoid them. The safest approach is mkp224o with the base-key method on hardware you can rent and then discard.

## Part 9: The Limits of Tor and Threat Modeling

A guide that only praises Tor would be doing you a disservice. Here is what Tor does not protect you from.

**Traffic correlation.** Tor is designed to resist an adversary who watches parts of the network, not one who watches all of it. If an observer can see traffic entering the network at your end *and* leaving it at the destination’s end, statistical correlation of timing and volume can link the two. Entry guards, padding, and a large, diverse network reduce this risk. They do not eliminate it. An adversary that controls or monitors large pieces of internet infrastructure is the hardest case for any low-latency anonymity network.

**Website fingerprinting.** Even without seeing inside the encrypted stream, a guard operator or a local network observer can see the pattern of cells, and research shows that patterns can sometimes identify which site you are loading. Defenses exist and are improving, but this is an active area of research.

**Browser and endpoint compromise.** Tor protects the network path, not your computer. Law enforcement and others have used browser exploits against Tor Browser users in the past. Keep Tor Browser updated, raise the security level when your risk is high, and consider Tails or Whonix so that a compromised browser cannot see your real IP or files. If malware is on your machine, Tor cannot help you.

**Malicious relays.** The network is open, so bad relays exist. Tagging attacks are being closed by Counter Galois Onion. Exits that tamper with plaintext traffic are caught by the bad-relays team, but only after the fact. Always use HTTPS or onion services.

**You.** Most real-world deanonymization comes from human mistakes: logging into an account that is tied to you, reusing a username or PGP key across identities, uploading documents with embedded metadata, writing in a recognizable style, being online at times that correlate with your life, or leaving a misconfigured server that reveals its real IP. Operators of onion services have been caught by application-layer leaks far more often than by breaks in Tor itself.

**Visibility of Tor use.** Your ISP can see that you connected to a Tor relay unless you use a bridge with a pluggable transport. In some places, that alone is a risk, and some websites block or challenge Tor exit traffic.

### A simple threat model

Before choosing tools, write down answers to four questions:

1. **What are you protecting?** Your identity, your location, the content of your messages, the existence of a relationship, or a service’s location?
2. **Who are you protecting it from?** A tracker, an employer, an abusive person, a company, or a state?
3. **What can they do?** Watch your ISP link, run relays, compromise your device, compel a hosting provider?
4. **What happens if you fail?** Annoyance, lost account, legal trouble, physical danger?

The answers set your tools:

| If your adversary is... | A reasonable setup |
| --- | --- |
| Trackers and advertisers | Tor Browser, Standard level |
| Your ISP or local network | Tor Browser with a bridge (Snowflake, obfs4, or WebTunnel) |
| A capable attacker with exploits | Tor Browser on Safest, or Tails on dedicated hardware |
| A powerful state with network visibility | Tails or Whonix, strict compartmentalization, and expert advice. Tor alone may not be enough |

The more severe the consequence of failure, the more you should depend on isolation and discipline, and the less you should depend on any single tool. Tor is one very good layer in a defense, not the whole defense.

## Closing: Start Small, Stay Current

Tor is a commons. It exists because enough ordinary people decided to carry other people’s traffic. You do not need to run an exit to matter. Here is a path that scales with your comfort level:

1. **Today:** use Tor Browser for something routine, and learn what the security levels do.
2. **This week:** run a Snowflake proxy. It takes minutes and needs no open ports.
3. **This month:** stand up a middle relay on a small VPS from a lesser-used hosting provider, with a real `ContactInfo`.
4. **Next:** publish an onion mirror of a site you already run, with an `Onion-Location` header.
5. **If you have the support:** run a bridge, and eventually, with a lawyer and a friendly provider, a reduced exit.

Whatever you run, keep it updated. The Tor software, the network, and the censors all move quickly. Versions mentioned here, including the Tor Browser 16.x series and the stable Tor 0.4.9.x line, were current when this guide was written in December 2026, and the Tor Project has said it wants operators off the 0.4.8 series. Always check the official documentation before you paste a command into a root shell.

This guide is educational, not legal advice, and its commands are starting points to verify against current official instructions.

### Sources

- [Tor relay requirements](https://community.torproject.org/relay/relays-requirements), Tor Project community portal
- [Types of relays](https://community.torproject.org/relay/types-of-relays), Tor Project community portal
- [Exit relay setup guide](https://community.torproject.org/relay/setup/exit/), Tor Project community portal
- [obfs4 bridge setup guide](https://community.torproject.org/relay/setup/bridge/), Tor Project community portal
- [Introducing WebTunnel](https://forum.torproject.org/t/hiding-in-plain-sight-introducing-webtunnel/), Tor Project
- [Counter Galois Onion: improved encryption for Tor circuit traffic](https://blog.torproject.org/introducing-cgo/), Tor Project blog, November 24, 2025
- [Tor Project news and release announcements](https://forum.torproject.org/c/news/11), including Arti 2.5.0 and the Tor 0.4.8 sunset notice
- [Tor Project blog](https://blog.torproject.org/), release listings for Tor Browser 16.x and Tails
- [Understanding complaints and best practices for operating an exit relay](https://support.torproject.org/abuse/exit-relay-expectations/), Tor support portal
- [Vanity addresses](https://community.torproject.org/onion-services/advanced/vanity-addresses), Tor Project onion services documentation
- [mkp224o](https://github.com/cathugger/mkp224o), vanity address generator for v3 onion services
- [Tor Metrics](https://metrics.torproject.org/), live network statistics

Source pages were read through search results as of December 19, 2026.
