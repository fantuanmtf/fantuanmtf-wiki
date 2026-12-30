# I2P, IRC and the Web: A First-Timer to Service-Provider Guide

2026年12月20日 · @EV

## 1. What I2P Is, and What It Is For

I2P (the Invisible Internet Project) is an anonymous overlay network that lives *inside* the internet: it is built to host services and talk to other people who are also on I2P, not to be a doorway to the ordinary web. If Tor is best understood as a way to visit the public internet without revealing who you are, I2P is best understood as a private internet of its own, with its own websites, chat servers, file sharing and mail, all addressed by cryptographic identities instead of IP addresses.

This guide is written for someone who has never touched I2P. It starts with the mental model, moves to choosing and installing a router, and then walks through the thing most guides skip: becoming a *service provider*, meaning hosting a static website, an IRC server and an XMPP server that other I2P users can reach. Every section assumes you can follow instructions but does not assume you already know why they work.

### The one-paragraph mental model

You run a piece of software called a **router**. The router connects to other routers, builds short-lived encrypted paths called **tunnels**, and gives your applications a local doorway into the network. When you open a website ending in `.i2p`, your browser does not talk to the internet at all. It talks to a proxy on your own machine (usually `127.0.0.1:4444`), the router resolves the site’s cryptographic identity, and the request travels through your outbound tunnel, across the network, and into the destination’s inbound tunnel. Neither side learns the other’s IP address.

### Routers, destinations and tunnels

Three words carry most of the vocabulary.

- **Router.** The program that participates in the network. Java I2P, I2P+ and i2pd (section 2) are three different implementations of the same router role. Every router also relays traffic for others, which is part of how the network stays anonymous.
- **Destination.** The address of a service or client: a public key plus some metadata. Your website, your IRC server and your XMPP server each have their own destination. The long form is a base64 blob; the practical form is a 52-character base32 hostname ending in `.b32.i2p`. A human-readable name such as `example.i2p` is only a local nickname that maps to a destination in an address book.
- **Tunnel.** A one-way chain of routers. Every router you use has **inbound** tunnels (traffic coming to you) and **outbound** tunnels (traffic leaving you), built separately and rotated roughly every ten minutes. A typical default is three hops per tunnel, and a complete round trip therefore crosses around six relays between the two endpoints, none of which sees both ends.

Because tunnels are unidirectional, a request and its reply travel on different paths. An observer who sees your outbound tunnel learns nothing about the inbound tunnel carrying the answer, and the two halves of a conversation are not linked by any shared circuit.

### Garlic routing in plain language

I2P’s design is often described as *garlic routing*, a variation of onion routing. In onion routing a message is wrapped in layers of encryption, one per hop, and each hop peels one layer. Garlic routing keeps that layering but lets a sender bundle several messages (“cloves”) into one encrypted package. The bundle can contain the actual payload, a delivery receipt, and sometimes the information a recipient needs to reply. Bundling makes traffic analysis harder because the number and size of messages on the wire no longer map neatly to what the application did.

Two more mechanisms matter for operators.

- **The network database (netDb).** Routers do not use a central directory. Instead, a subset of well-connected volunteers called **floodfill** routers hold a distributed database of router descriptors and of **LeaseSets**. A LeaseSet is a short-lived record that says “to reach destination X, send messages to these inbound tunnel gateways.” When your server starts, it publishes a LeaseSet; when a visitor looks you up, it fetches that LeaseSet.
- **Transports and encryption.** Router-to-router links use NTCP2 (TCP) and SSU2 (UDP). End-to-end encryption between destinations uses ECIES-X25519 with a ratchet. Recent releases have added post-quantum hybrid protection at the ratchet layer; section 2 gives exact versions.

You do not need to memorise any of this to use I2P, but it explains why a new router takes several minutes to become useful (it has to build tunnels and learn peers) and why a server that restarts often is slow to be found (its LeaseSet has to propagate).

### What you can and cannot do with I2P

I2P is built for *hidden services* and peer-to-peer traffic. Typical uses are:

- browsing and publishing websites (“eepsites”) on `.i2p` addresses;
- IRC and, with extra setup, XMPP, mail, forums and file transfer;
- BitTorrent through the bundled I2PSnark client;
- tunnelling arbitrary TCP services, such as SSH or a database, to someone else’s router.

It can reach the normal internet only through an **outproxy**, a volunteer-run exit. Outproxies are scarce, often slow, and put you in a Tor-exit-like trust position. If your main goal is to browse clearnet sites anonymously, Tor Browser is the better tool. If your goal is to talk, publish and host without any server ever learning an IP address, I2P is the better fit.

### I2P compared with Tor

The two networks are cousins, not rivals, and many privacy-minded users run both. The table lists the differences that matter in practice.

```text
DESIGN GOAL
  I2P: Anonymous services inside the network
  Tor: Anonymous access to the public internet

PATH MODEL
  I2P: Short-lived one-way tunnels; separate
       paths for request and reply
  Tor: Bidirectional circuits (guard, middle, exit)

DIRECTORY
  I2P: Distributed netDb held by floodfill routers
  Tor: Signed consensus from directory authorities

SERVICE ADDRESS
  I2P: Base32 hash of a destination (.b32.i2p),
       optional local nicknames
  Tor: Onion address (.onion)

EVERY USER RELAYS?
  I2P: Yes, by default
  Tor: No, only volunteer relays

CLEARNET EXIT
  I2P: Rare, via a few outproxies
  Tor: Core feature

MAIN PROTOCOLS
  I2P: TCP-like streams and datagrams
       (I2CP, SAM, tunnels)
  Tor: TCP streams over SOCKS

TYPICAL LATENCY
  I2P: Higher and more variable
  Tor: Lower and more predictable

BEST FOR
  I2P: Hosting, chat, file sharing, peer-to-peer
  Tor: Web browsing, one-way publication,
       drop boxes
```

A useful rule of thumb: Tor optimises for *getting out*, I2P for *staying in*.

### Threat model and honest limits

I2P gives you strong protection against a service operator, a website you visit and a passive observer on your ISP link who only sees encrypted traffic between you and a handful of peers. It does **not** make you invisible. Three limits are worth stating before any tutorial begins.

1. **Your ISP can see that you run an I2P router.** Traffic is encrypted and looks like random bytes, but a determined observer can often tell it is I2P. If that matters in your jurisdiction, treat I2P as private, not as deniable.
2. **Anonymity depends on behaviour.** A website that asks for your real name, a username you reuse from the clearnet, or a server that leaks its software banner undoes the network’s work. Section 7 lists the common mistakes.
3. **A server operator carries extra risk.** Running a service is the most exposed role in any anonymity network, because your uptime pattern, your configuration and your content are all visible to every visitor. Take the isolation advice in sections 4 to 7 seriously.

With that model in place, the next section asks the question most newcomers ask first: there are three programs called “I2P”, so which one should I run?

## 2. Three Routers Called “I2P”: Java I2P, I2P+ and i2pd

When people say “I install I2P,” they may mean any of three different programs. All three speak the same network protocols and can sit on the same network at the same time, so the choice is about *you* (your hardware, your habits, your role) and not about compatibility.

### The short version

- **Java I2P** is the reference implementation, written by the I2P project itself. It is the most complete and the best documented, and it ships with a web console and a set of bundled applications. It needs a Java runtime.
- **I2P+** (“I2P Plus”) is a community soft-fork of Java I2P. The network sees it as an ordinary I2P router; the differences are in the console, in defaults and in some performance behaviour.
- **i2pd** (the I2P Daemon) is an independent reimplementation in C++. It is small, fast and configured with text files, which makes it the natural choice for servers, VPSes, routers and old hardware.

A fourth name sometimes appears: **Kovri**, a C++ router forked from i2pd and sponsored for years by the Monero project. It is historical today, and new users should not start with it. Newer routers written in Rust (emissary) and Go (go-i2p) are emerging, but the I2P project’s own documentation describes them as experimental and not yet recommended for production use, so this guide does not cover them.

### Java I2P: the reference router

Java I2P is developed in the open at the project’s repositories and distributed from [i2p.net](https://www.i2p.net) (the old geti2p.net addresses redirect there). As of this writing the current release is [2.14.1, published on 4 November 2026](https://www.i2p.net/ko/get-involved/roadmap), and the roadmap lists 2.15.0 for late January 2027. The project says it follows a single stable release path with a cycle of roughly 13 weeks.

Three recent changes matter to anyone choosing a router today.

1. **Java 17 or newer is required** since [release 2.11.0 (February 2026)](https://www.i2p.net/en/blog/2026/02/09/i2p-2.11.0-release/), which also moved to Jetty 12. Older distribution packages that pull in Java 8 or 11 will not run current releases.
2. **Post-quantum hybrid encryption is on by default at the ratchet layer** from the same release, using ML-KEM alongside the classical key exchange.
3. **Post-quantum work has continued into the transports**: the roadmap lists an SSU2-PQ transport in 2.13.0 (20 July 2026) and NTCP2-PQ handshake fixes in 2.14.1.

The bundle is the main reason people pick it. A fresh install gives you:

- the **router console** at `http://127.0.0.1:7657`, with bandwidth, peers, tunnels and logs;
- **I2PTunnel**, a web interface for creating client and server tunnels (this is how you will publish services in sections 4 to 6);
- **I2PSnark**, a BitTorrent client;
- **SusiMail** and **SusiDNS**, a mail client and an address book manager;
- a ready-to-edit sample website, plus a plugin system for extra software.

The cost is weight. Java I2P needs a JVM and typically uses several hundred megabytes of RAM, which is fine on a laptop and wasteful on a $3 VPS.

### I2P+: the soft-fork

I2P+ describes itself as [an enhanced version of Java I2P](https://i2pplus.github.io) that keeps full compatibility with the upstream network while offering a redesigned interface, easier configuration and diagnostics, and a larger feature set. Its stated changes concern the console and web applications and network performance; it says the underlying cryptography is left untouched. The project’s page currently shows version 2.14.0+, which tracks upstream with a “+” appended to the version number.

What that means in practice:

- **Same ports, same tunnels, same file layout as Java I2P.** Everything you read about the Java router console and I2PTunnel applies. You can switch between I2P and I2P+ by installing the other one’s update file and restarting, per its own instructions.
- **A different update path.** I2P+ releases are distributed as an `i2pupdate.zip`, available through its website, an I2P-only mirror and a torrent. Its developers recommend enabling an “unsigned updates” option on the router update page if you want their rolling development builds, which is a deliberately different trust model from the signed upstream releases.
- **A different licence and a different maintainer.** The README states the code is licensed under AGPL v3; upstream I2P uses a mixture of public-domain, BSD, GPL and MIT components. I2P+ is maintained by a small independent team, not by the I2P project.
- **Easy Install Bundle caveat.** If you installed upstream from the Easy Install Bundle, the I2P+ instructions say to uninstall it and rename or delete the old configuration directory first.

I2P+ is a sensible choice for a desktop user who finds the stock console dated. It is *not* a sensible choice if your threat model requires you to verify every signature on every update, or if you want maximum alignment with what the upstream developers test. Put plainly, a more convenient console is not automatically a more trustworthy router.

### i2pd: the C++ daemon

[i2pd](https://i2pd.website) is developed by the PurpleI2P community, independently of the Java code base. It is a single daemon with a small web console on port 7070 and no bundled applications. Everything is set in two text files, `i2pd.conf` (the router) and `tunnels.conf` (clients and hidden services). On Linux the system-wide files live in `/etc/i2pd/` and the data in `/var/lib/i2pd/`; a per-user run uses `~/.i2pd/`.

Version numbers need a careful note. The latest release visible on the project’s GitHub page at the time of research was [2.61.0 (20 July 2026)](https://github.com/PurpleI2P/i2pd/releases), which made ML-KEM-768 the default SSU2 crypto type where supported and added torsocks support to the SOCKS proxy. Other sources show a 3.0 series after that: a third-party summary lists 3.0.0 as released on 20 October 2026, and Debian’s package tracker lists upstream 3.0.0.1 as newer than its packaged 2.59.0. Check the project’s releases page before you install, and expect distribution packages to lag far behind upstream.

Why operators like it:

- **Resource use.** It runs comfortably on very small machines, often in tens of megabytes of RAM, with no JVM.
- **Configuration as code.** A tunnel is five lines in a file. That is easy to version, copy between servers and automate.
- **Packaged almost everywhere.** The project documents installs for Debian/Ubuntu (including a PPA and its own repository), Fedora/CentOS (COPR), Arch (`pacman -S i2pd`), Gentoo, FreeBSD and OpenBSD (ports), macOS (`brew install i2pd`), Windows, Docker and Flatpak.

What you give up: there is no bundled torrent client, mail client or sample site, and a few Java-only conveniences (such as the plugin system and the I2PTunnel web interface) do not exist. Most people pair i2pd with external applications that connect through its SAM interface or its HTTP and SOCKS proxies.

### Side-by-side

```text
JAVA I2P | I2P+ | i2pd

LANGUAGE / RUNTIME
  Java I2P: Java 17+
  I2P+:     Java (soft-fork of Java I2P)
  i2pd:     C++, no JVM

MAINTAINED BY
  Java I2P: I2P project
  I2P+:     Independent small team
  i2pd:     PurpleI2P community

LATEST SEEN (DEC 2026)
  Java I2P: 2.14.1
  I2P+:     2.14.0+
  i2pd:     2.61.0 on GitHub; 3.0 series reported

LICENCE
  Java I2P: Mixed (public domain, BSD, GPL, MIT)
  I2P+:     AGPL v3
  i2pd:     BSD-3-Clause

CONSOLE
  Java I2P: 127.0.0.1:7657
  I2P+:     127.0.0.1:7657, reworked UI
  i2pd:     127.0.0.1:7070, minimal

CONFIGURATION
  Java I2P: Web UI and files
  I2P+:     Web UI and files
  i2pd:     Text files only

BUNDLED APPS
  Java I2P: I2PSnark, SusiMail, SusiDNS,
            I2PTunnel UI, plugins
  I2P+:     Same set, enhanced
  i2pd:     None

MEMORY USE
  Java I2P: Hundreds of MB
  I2P+:     Hundreds of MB
  i2pd:     Tens of MB

UPDATES
  Java I2P: Signed releases, in-network
            and package managers
  I2P+:     i2pupdate.zip, optional unsigned
            rolling builds
  i2pd:     Distro packages, GitHub releases

BEST FOR
  Java I2P: First-time desktop users,
            reference behaviour
  I2P+:     Desktop users who want a nicer console
  i2pd:     Servers, VPSes, low-end hardware
```

### Which one should you run?

- **You are new to I2P and use a desktop or laptop.** Run Java I2P. It has the most documentation, the most community answers and the friendliest first-run experience.
- **You like Java I2P but find the console hard to read.** Try I2P+, with the update-trust trade-off in mind.
- **You are renting a VPS, using a Raspberry Pi, or running BSD.** Run i2pd. This guide uses it for the server examples in sections 4 to 6, and shows the Java I2PTunnel equivalent wherever the steps differ.
- **You want both a comfortable desktop and a lean server.** Run Java I2P at home and i2pd on the server. The two interoperate without any special setup.

One thing never changes: whichever router you choose, **run only one router per machine**, keep it updated, and do not expose its console to the internet. Section 3 now takes you from nothing to a working connection on each major operating system.

## 3. Installing a Router and Using I2P for the First Time

This section gets a router running on three families of systems: Linux and BSD (the main target, because servers live there), macOS, and Windows. Whatever the platform, the end state is the same: a router running in the background, a browser configured to use its HTTP proxy, and a first `.i2p` page on your screen.

### What to expect before you start

- **Patience.** A new router has no peers and no tunnels. The first few minutes feel broken. Ten to fifteen minutes is normal before browsing is smooth, and an hour or more before the router is well integrated.
- **Two web ports you should know.** Java I2P and I2P+ serve their console at `http://127.0.0.1:7657`. i2pd serves a smaller console at `http://127.0.0.1:7070`. Both bind to localhost by default and should stay that way.
- **A browser proxy.** I2P does not ship a browser. Every router listens for HTTP proxy connections on `127.0.0.1:4444`; Java I2P also opens an HTTPS proxy on port 4445. i2pd additionally offers a SOCKS proxy on `4447`.
- **A public port, optionally.** The router picks a random transport port (the Java router uses a number between 9000 and 31000, shown on `/confignet`). If you can forward that port as both UDP and TCP on your home router, you become reachable and the network works better for you. If you cannot, I2P still works.
- **Do not use your daily browser profile.** Create a dedicated Firefox profile (or a separate browser) for I2P so that your clearnet cookies, extensions and logins never touch an `.i2p` site.

### Linux and BSD: Java I2P

The project publishes its own packages for Debian, Ubuntu and derivatives. The steps below follow the [official Debian and Ubuntu guide](https://www.i2p.net/en/docs/guides/installing-i2p-on-debian-and-ubuntu).

**Ubuntu and derivatives (PPA):**

```bash
sudo apt-add-repository ppa:i2p-maintainers/i2p
sudo apt-get update
sudo apt-get install i2p
```

**Debian (Bullseye or newer):**

```bash
sudo apt-get update
sudo apt-get install apt-transport-https lsb-release curl
echo "deb [signed-by=/usr/share/keyrings/i2p-archive-keyring.gpg] https://deb.i2p.net/ $(lsb_release -sc) main" \
  | sudo tee /etc/apt/sources.list.d/i2p.list
curl -o i2p-archive-keyring.gpg https://i2p.net/i2p-archive-keyring.gpg
gpg --keyid-format long --import --import-options show-only --with-fingerprint i2p-archive-keyring.gpg
```

The fingerprint printed by that last command must read `7840 E761 0F28 B904 7535 49D7 67EC E560 5BCF 1346`. If it does not, stop. Then finish with:

```bash
sudo cp i2p-archive-keyring.gpg /usr/share/keyrings
sudo apt-get update
sudo apt-get install i2p i2p-keyring
```

**Starting it.** Run the router as your normal user, not as root:

```bash
i2prouter start
i2prouter stop
sudo dpkg-reconfigure i2p   # choose whether it starts at boot as a system service
```

If the bundled Java Service Wrapper does not work on your platform, `i2prouter-nowrapper` is the fallback. Remember that current releases need Java 17 or newer.

**Fedora, Arch, Gentoo, NixOS, BSD.** The official project does not publish a package repository for these, so you have two routes. The first is your distribution’s own package (look for a package named `i2p`; versions vary and can be old, so compare against the release number on [i2p.net](https://www.i2p.net)). The second is the cross-platform installer: download `i2pinstall_<version>.jar` from the project and run it with Java, using `java -jar i2pinstall_<version>.jar -console` for a text-mode install on a headless box. NixOS users are better served by i2pd, which has a dedicated module (below).

### Linux and BSD: i2pd

i2pd is the router this guide uses on servers, so this part goes deeper. The project’s [install page](https://docs.i2pd.website/en/latest/user-guide/install/) documents most distributions.

**Debian and Ubuntu.** Debian ships its own `i2pd` package, but it can lag the upstream release by a wide margin. For a current build, use the project’s PPA on Ubuntu:

```bash
sudo add-apt-repository ppa:purplei2p/i2pd
sudo apt-get update
sudo apt-get install i2pd
```

or the community repository maintained by R4SAS on Debian:

```bash
sudo apt-get install apt-transport-https
wget -q -O - https://repo.i2pd.xyz/.help/add_repo | sudo bash -s -
sudo apt-get update
sudo apt-get install i2pd
```

That second route pipes a script to a root shell. Download it, read it, and run it from the file if you are cautious; the same advice applies to every `curl | bash` in any tutorial.

**Fedora and CentOS (COPR):**

```bash
sudo dnf copr enable supervillain/i2pd
sudo dnf install i2pd -y
sudo systemctl enable --now i2pd
```

**Arch:** i2pd is in the `extra` repository.

```bash
sudo pacman -S i2pd
sudo systemctl enable --now i2pd
```

**Gentoo:**

```bash
sudo emerge --ask net-vpn/i2pd
```

To get the newest version on a stable system, add `net-vpn/i2pd ~amd64` to `/etc/portage/package.accept_keywords` (replace `~amd64` with your architecture’s keyword). Start it with the init system you use: `rc-update add i2pd default && rc-service i2pd start` on OpenRC, or `systemctl enable --now i2pd` on systemd.

**NixOS.** The `services.i2pd` module does everything declaratively. A minimal client router looks like this:

```nix
services.i2pd = {
  enable = true;
  proto.httpProxy.enable = true;   # 127.0.0.1:4444
  proto.socksProxy.enable = true;  # 127.0.0.1:4447
  bandwidth = 512;                 # KB/s
};
```

The module also exposes `inTunnels` and `outTunnels`, which is how you declare hidden services and client tunnels without touching `tunnels.conf`; section 4 shows an example. Option names are listed on [MyNixOS](https://mynixos.com/nixpkgs/options/services.i2pd) and may differ between channels, so check the version you use.

**FreeBSD and OpenBSD.** Install from ports: `security/i2pd` on FreeBSD and `net/i2pd` on OpenBSD. On OpenBSD, read `/usr/local/share/doc/pkg-readmes/i2pd` for open-file limits, then enable the service with `rcctl enable i2pd` and `rcctl start i2pd`, as shown in [this OpenBSD walkthrough](https://dataswamp.org/~solene/2021-06-20-i2p-intro.html).

**Where i2pd keeps things.** The system service reads `/etc/i2pd/i2pd.conf` and `/etc/i2pd/tunnels.conf` and stores state in `/var/lib/i2pd/`. A per-user run uses `~/.i2pd/`. The web console is controlled by `http.enabled`, `http.address` and `http.port` (default port 7070), and you can turn on basic authentication with `http.auth`, `http.user` and `http.pass`. Keep the console on localhost; if you must reach it remotely, use an SSH tunnel, not an open port.

### macOS

Two good routes exist.

1. **Java I2P Easy Install Bundle (DMG).** The project offers a DMG-based bundle that installs like a normal Mac application and does not need a separate Java runtime. Its getting-started guide describes a macOS bundle for Apple Silicon as beta. Drag it to Applications and start it from there. macOS will ask for explicit permission the first time because the software is not from the App Store.
2. **i2pd through Homebrew.** `brew install i2pd` installs the daemon, and the project also offers statically built binaries on its release page. Start it with `brew services start i2pd`, and run `brew info i2pd` to see where the configuration lives on your Mac (Intel and Apple Silicon use different Homebrew prefixes).

If you prefer the classic `.jar` installer, install a Java 17+ runtime first and run `java -jar i2pinstall_<version>.jar`. macOS is the easiest of the three platforms for a casual user, which is why this guide treats it as the main desktop platform alongside Linux.

### Windows

The Windows route that needs the least effort is the [Easy Install Bundle](https://www.i2p.net/en/docs/guides/installing-i2p-on-windows/). It includes the router and its dependencies, so Java is not needed, and it configures a separate I2P-only Firefox profile so that your normal browsing is untouched. You still need Firefox installed first. The project describes the bundle as beta and has released it unsigned, so verify the file hashes against the published values before you run the installer.

If you prefer more control, use the standard Java installer (needs Java installed beforehand), or run i2pd: the project offers `setup_i2pd_*.exe` plus zip archives for 32-bit and 64-bit systems, with the web console at `127.0.0.1:7070`.

### Pointing a browser at I2P

Use a dedicated browser profile. In Firefox, go to Settings, then Network Settings, choose **Manual proxy configuration**, and enter:

- HTTP Proxy `127.0.0.1`, port `4444`
- HTTPS Proxy `127.0.0.1`, port `4445` on Java I2P (on i2pd, use the same `4444` HTTP proxy)
- Leave the SOCKS fields empty, and make sure no host is exempted from the proxy

Then apply the usual hardening for an anonymity profile: disable WebRTC (`media.peerconnection.enabled` set to `false` in `about:config`), turn off geolocation and any telemetry, and do not install extra extensions you do not need. The project also recommends an “I2P in Private Browsing” extension that makes the profile handle `.i2p` addresses correctly. Do not use that same profile for clearnet sites.

### Your first ten minutes

1. Open the router console and watch the status. Java I2P shows a network status such as “OK” or “Firewalled” and the number of active peers; i2pd’s console shows router uptime, tunnel counts and transport status.
2. Wait until you have a few dozen peers and some exploratory tunnels. A “Firewalled” status is acceptable at first.
3. Open the browser and visit `http://i2p-projekt.i2p` or `http://stats.i2p`. The first lookup can fail or hang; refresh after a minute.
4. Try the community sites linked from the Java console homepage, including `notbob.i2p` and `ramble.i2p`.
5. When you reach a site whose name your router has never seen, the browser shows a “jump service” page. Choose a jump service, then add the result to your address book if you trust it.

**About address books.** Names such as `example.i2p` are local nicknames, not global DNS. Your router keeps a book of name-to-destination mappings and fills it by subscribing to host lists. On Java I2P you manage this in SusiDNS (and the console shows the book contents), on i2pd the address book is part of the daemon. If a name does not resolve, try the long `.b32.i2p` address; it always resolves, because it *is* the destination.

### Bandwidth, transit and being a good citizen

By default, a router shares part of its bandwidth to relay other people’s tunnels (“transit”). Do not turn transit off to feel safer: a router that relays for others is harder to distinguish from the crowd, and the network depends on those relays. On a metered or low-end machine, lower the bandwidth limit instead. In Java I2P that setting lives on the bandwidth page of the console; in i2pd it is the `bandwidth` option in `i2pd.conf`.

Avoid enabling floodfill mode on a machine that is not always on and well connected. A floodfill that disappears every night hurts more than it helps.

### If something does not work

- **Pages never load.** Check that the router has peers and tunnels. Confirm the browser proxy is `127.0.0.1:4444` and that no other software already uses that port.
- **“Host not found” for a name you know exists.** The address book has not learned it yet. Use the `.b32.i2p` address or a jump service.
- **High CPU on a small VPS with Java.** Switch to i2pd, or reduce the bandwidth limit.
- **A router that never gets past “Firewalled.”** Forward the transport port (UDP and TCP) from your home router, or accept the limitation.
- **Services reachable but very slow on first start.** Normal for a new destination; the LeaseSet needs time to propagate.

You now have a working router and browser. Section 4 uses it to publish something.

## 4. Hosting a Static Website (an Eepsite)

A website on I2P is called an **eepsite**. Technically it is nothing exotic: an ordinary web server listening on `127.0.0.1`, plus an I2P **server tunnel** that takes connections arriving from the network and hands them to that local port. Visitors never see your IP address, and your web server never sees theirs. A static site (plain HTML, CSS and images) is the right first service because it has almost no attack surface: no database, no login form, no scripting engine.

### The architecture in one picture

Traffic reaches your site along this path:

1. The visitor’s browser sends a request to its own router’s HTTP proxy on `127.0.0.1:4444`.
2. The visitor’s router sends it out through an outbound tunnel and into one of your inbound tunnels, found via your published LeaseSet.
3. Your router receives it and the **HTTP server tunnel** forwards it to `127.0.0.1:8080`.
4. Nginx or Caddy answers; the reply returns along a different path.

The key rule follows from this: **the web server must listen on localhost only.** If it also listens on your public interface, anyone can reach the same content over the clearnet, and the two addresses can be linked.

### Step 1: Prepare the content

Create a directory for the site and put a first page in it:

```bash
sudo mkdir -p /srv/eepsite
sudo tee /srv/eepsite/index.html >/dev/null <<'EOF'
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Hello from I2P</title>
</head>
<body>
  <h1>It works</h1>
  <p>This page is served through an I2P tunnel.</p>
</body>
</html>
EOF
```

Three habits matter before you add anything else.

- **Use relative links and self-hosted assets only.** A page that loads a font, script or image from a clearnet CDN makes every visitor’s browser contact that third party, which defeats the purpose and breaks for anyone browsing through the I2P proxy.
- **Strip metadata.** Photos carry EXIF data (camera, time, sometimes GPS). Remove it before publishing, for example with `exiftool -all= image.jpg`.
- **Keep it static.** If you generate pages with Hugo, Jekyll, Zola or similar, build them on your own machine and upload only the output directory.

### Step 2: Run a web server on localhost

Pick one of the two. Both bind to `127.0.0.1:8080`.

**Nginx:**

```nginx
# /etc/nginx/conf.d/eepsite.conf
server {
    listen 127.0.0.1:8080 default_server;
    server_name _;

    root /srv/eepsite;
    index index.html;

    server_tokens off;      # do not advertise the nginx version
    access_log off;         # or log without client details

    location / {
        try_files $uri $uri/ =404;
    }
}
```

The `default_server` and `server_name _` lines matter: I2P visitors arrive with a `Host` header equal to your `.b32.i2p` or `.i2p` name, and you want Nginx to answer regardless. Disable any default site that listens on public ports, then run `sudo nginx -t && sudo systemctl reload nginx`.

**Caddy:**

```caddy
{
    auto_https off
    admin off
}

http://127.0.0.1:8080 {
    bind 127.0.0.1
    root * /srv/eepsite
    file_server
    header -Server
}
```

Turning automatic HTTPS off is deliberate. TLS certificates from public authorities need a public domain name and would leak your identity into certificate transparency logs. You do not need TLS inside I2P, because traffic between destinations is already end-to-end encrypted.

Check that the server is bound correctly:

```bash
ss -ltnp | grep 8080
# expect 127.0.0.1:8080, never 0.0.0.0:8080
curl -s http://127.0.0.1:8080/ | head
```

### Step 3: Create the tunnel with i2pd

Open `/etc/i2pd/tunnels.conf` (or `~/.i2pd/tunnels.conf` for a per-user run) and add:

```ini
[mysite]
type = http
host = 127.0.0.1
port = 8080
keys = mysite.dat
inbound.length = 3
outbound.length = 3
gzip = true
```

What each line does, based on the [i2pd tunnel documentation](https://docs.i2pd.website/en/latest/user-guide/tunnels/):

- `type = http` is a server tunnel specialised for websites. It rewrites the `Host:` header, which is why the local web server sees a name it recognises.
- `host` and `port` are where i2pd forwards requests. They are mandatory, like `keys`.
- `keys` is the file holding your site’s private identity. If it does not exist, i2pd creates it on first start, in the data directory (`/var/lib/i2pd/` for the system service). **That file is your address.**
- `inbound.length` and `outbound.length` set the hop count. The default is 3 and the maximum is 8. Lower values are faster and weaker; for a public site, keep the default.
- `gzip` compresses responses at the I2P layer.

The documentation also lists an `i2pheaders` option for HTTP tunnels, which it describes as enabled by default; those headers carry information about the requesting destination. A public static site does not need them, so set `i2pheaders = false` unless you have a reason to log visitors. Check your installed version’s documentation for the current default.

Apply the change. A full restart always works; recent versions also reload tunnels on a hang-up signal:

```bash
sudo systemctl restart i2pd
# or, to reload tunnels only:
sudo systemctl reload i2pd
```

### Step 4: Find your address and test it

Open the i2pd console at `http://127.0.0.1:7070`, go to the tunnels page, and look under server tunnels. Your site is listed with a `.b32.i2p` address, a 52-character name ending in `.b32.i2p`. That is your public address.

Then test it the way a visitor would:

1. Wait about five to ten minutes for your LeaseSet to be published and to spread.
2. From a *different* router (your desktop running Java I2P, for example), browse to `http://<yourb32>.b32.i2p`.
3. If the page loads, you are live. If not, see the troubleshooting list at the end of this section.

Do not test from the same router that serves the site; many browsers and routers resolve local destinations in ways that hide real problems.

### The same thing with Java I2P or I2P+

If your router is Java I2P or I2P+, you manage tunnels through the web interface instead of a file.

1. Open `http://127.0.0.1:7657/i2ptunnel/` (the Hidden Services Manager).
2. Under *New hidden service*, choose **HTTP** and click Create.
3. Fill in: a name; *Target host* `127.0.0.1`; *Target port* `8080`; *Website name* (optional, for example `mysite.i2p`); *Private key file* (the default is fine).
4. Tick **Auto Start**, save, and start the tunnel.
5. The tunnel’s page shows your `.b32.i2p` address. Test it as above.

Java I2P also ships with a built-in sample eepsite (a small Jetty server, usually reachable on port 7658 and serving files from `eepsite/docroot` inside the I2P data directory). You can drop files there and be online in minutes. For anything beyond a test, use Nginx or Caddy as shown above so that you control what is exposed.

### The same thing on NixOS

With the `services.i2pd` module, the website tunnel is declared in your system configuration. The shape below follows a [published NixOS eepsite walkthrough](https://git.nixnet.services/curben/blog/raw/branch/bun/source/_posts/i2p-eepsite-nixos.md); confirm option names against your channel.

```nix
services.i2pd = {
  enable = true;
  inTunnels.mysite = {
    enable      = true;
    type        = "http";
    keys        = "mysite-keys.dat";
    inPort      = 80;            # port on the I2P side
    address     = "127.0.0.1";
    destination = "127.0.0.1";   # where requests are forwarded
    port        = 8080;
  };
};

services.nginx = {
  enable = true;
  virtualHosts."_" = {
    listen = [{ addr = "127.0.0.1"; port = 8080; }];
    root = "/srv/eepsite";
  };
};
```

### Step 5: Give it a readable name (optional)

A `.b32.i2p` address works immediately and needs no one’s permission. A friendly name such as `mysite.i2p` is a local nickname. To make other people’s routers resolve it, you register the name with a **registrar** and it then appears in published host lists that routers subscribe to. The registration is authenticated by a string signed with your site’s key, which Java I2P’s tunnel manager can generate for you.

Registrars come and go, and this guide does not endorse a specific one. Check the community forum and the Java console’s home page for the ones active today, and submit your signed authentication string to the registrar of your choice. Many small sites simply stay on their `.b32.i2p` address and share it directly.

### Step 6: Back up the keys, and treat them as the crown jewels

Your key file (`mysite.dat` in the example) *is* your address.

- **If you lose it,** you lose the address forever. There is no recovery.
- **If someone copies it,** they can run a site at your address and impersonate you.
- **Lock down permissions.** The file should be readable by the I2P service user only: `sudo chmod 600 /var/lib/i2pd/mysite.dat`.
- **Back it up offline,** encrypted, in at least one place that is not the server.
- **Do not run two routers with the same key unless you intend to.** Duplicates compete for the same LeaseSet and make the site flaky.

### Step 7: Server hygiene for a public eepsite

1. **Firewall.** Allow only SSH (ideally restricted) and the single I2P transport port in `i2pd.conf`. Open it for both TCP and UDP, since the router uses NTCP2 over TCP and SSU2 over UDP:

   ```ini
   # /etc/i2pd/i2pd.conf (excerpt)
   ipv4 = true
   ipv6 = false
   port = 31234        # choose your own; also open it in the firewall
   bandwidth = 1024    # KB/s
   
   [http]
   enabled = true
   address = 127.0.0.1
   port = 7070
   ```
2. **No clearnet web ports.** Nothing should answer on ports 80 or 443 of the public interface. Verify from outside with a port scanner.
3. **No identifying banners.** Turn off version strings (`server_tokens off`, `header -Server`), delete default error pages that show a hostname, and make sure your 404 page says nothing about your machine.
4. **Think about logs.** Every request reaches your web server from `127.0.0.1`, so access logs are of little use and are better disabled. Keep system logs free of anything that ties the box to you.
5. **Isolate the machine.** Use a server or VM that you do not use for anything else, paid for in a way you are comfortable with, and keep your real name out of the hostname, the SSH key comment and the content.
6. **Update the router regularly.** A router that falls behind loses peers and can miss security fixes.

### Private or members-only sites

If you do not want strangers to find your site, i2pd supports two optional layers on server and HTTP tunnels. An `accesslist` or `whitelist` option takes a comma-separated list of `.b32.i2p` addresses and restricts who may connect. For a stronger option, an **encrypted LeaseSet** (set `signaturetype = 11` and `i2cp.leaseSetType = 5`) hides the destination’s lease information from floodfill routers and can require authentication with a key or password. The documentation notes that this applies to server, HTTP and IRC tunnels only. These features are useful for a small team or a personal service and are not needed for a public page.

### Troubleshooting

- **“Website not found in address book” or a lookup failure.** You used a nickname the visitor’s router has never seen. Share the `.b32.i2p` address instead.
- **“Failed to reach destination” or LeaseSet not found.** Your tunnels may not be built yet. Check that the tunnel shows as ready in the console, and give a new site ten minutes.
- **“Bad gateway” or a blank page.** i2pd could not connect to `127.0.0.1:8080`. Verify with `curl` that the local web server answers, and check the `host` and `port` lines.
- **Works from your desktop but not for others.** Make sure your server’s router is reachable (transport port forwarded and open in the firewall) and has had time to build good tunnels.
- **Changes to files do not appear.** Static files are served from disk; clear your browser cache and confirm you edited the directory that `root` points to.

The same pattern, a local service plus a server tunnel, is all you need for IRC and XMPP. The next section starts with chat.

## 5. IRC on I2P: Joining a Network and Running Your Own Server

IRC is the oldest social space on I2P and still one of the best places to get help. It suits the network well: the protocol is plain text over a single TCP connection, it tolerates latency, and it needs almost no bandwidth. This section covers using IRC first, then building a server that other I2P users can reach.

### Part A: Using IRC over I2P

**The networks.** Per the project’s [IRC documentation](https://i2p.net/en/docs/applications/irc/), the main community network is **Irc2P**, a federation of servers at `irc.postman.i2p`, `irc.echelon.i2p` and `irc.dg.i2p` (all on port 6667), with channels such as `#i2p`, `#i2p-chat`, `#i2p-dev` and `#i2p-help`. A second network, **Ilita**, runs on `irc.ilita.i2p`, `irc.r4sas.i2p`, `irc.acetone.i2p` and `rusirc.ilita.i2p`, with Russian and English as its main languages.

**With Java I2P or I2P+.** A client tunnel named Irc2P is preconfigured and listens on `127.0.0.1:6668`. Open the Hidden Services Manager at `http://127.0.0.1:7657/i2ptunnel/`, confirm Irc2P is running, then point any IRC client at:

- server `127.0.0.1`
- port `6668`
- SSL/TLS **off**

Turn TLS off on purpose. Traffic through I2P is already encrypted end to end, and a self-signed TLS layer on top adds certificate warnings and nothing else.

**With i2pd.** Nothing is preconfigured, so you add client tunnels to `tunnels.conf`. This example follows the project’s published layout:

```ini
[IRC-IRC2P]
type = client
address = 127.0.0.1
port = 6668
destination = irc.postman.i2p
destinationport = 6667
keys = irc-keys.dat

[IRC-ILITA]
type = client
address = 127.0.0.1
port = 6669
destination = irc.ilita.i2p
destinationport = 6667
keys = irc-ilita-keys.dat
```

Reload i2pd, then connect your client to `127.0.0.1:6668` for Irc2P or `127.0.0.1:6669` for Ilita. The destination names must be in your address book; if one does not resolve, wait for the book to update or use a jump service once.

The `keys` line decides your client identity. With a file name, your client tunnel has a stable destination across restarts. With the line removed (or a value beginning with `transient`), i2pd generates fresh keys each time. The project recommends persistent keys for a stable identity; if you want each session to be unlinkable from the last, use transient keys and a fresh nickname.

**With a SOCKS proxy instead.** i2pd also offers a SOCKS5 proxy on `127.0.0.1:4447`. Clients that support SOCKS5, such as WeeChat, can use it to reach any `.i2p` server directly, with no per-server tunnel. In WeeChat the setup looks like this (option names vary slightly between versions, so check `/help server` and `/help proxy`):

```text
/proxy add i2p socks5 127.0.0.1 4447
/server add i2p irc.postman.i2p/6667
/set irc.server.i2p.proxy "i2p"
/set irc.server.i2p.tls off
/connect i2p
```

**Client hardening.** An IRC client can leak identity in ways the router cannot fix.

- Disable **CTCP replies** and **DCC** send and receive in the client. CTCP answers (VERSION, TIME, PING) tell strangers about your software and clock, and DCC is built around direct IP connections.
- Choose a nickname, username and real name that do not match anything you use on the clearnet.
- Do not run an identd service and do not tick “auto-reconnect via clearnet” fallbacks.
- Use a **separate I2P client tunnel for IRC** and do not share it with other applications, to reduce correlation between what you do where.
- Register your nick with services (NickServ) and authenticate with SASL where the network supports it; do not reuse a password from anywhere else.

### Part B: Running your own IRC server

The pattern is the same as for websites: an ordinary IRC daemon on localhost, a server tunnel in front of it. Two details make IRC different.

**The localhost problem.** Every connection from i2pd arrives from `127.0.0.1`. To the IRC daemon, all your users share a single address. A ban, a flood limit or a connection limit then applies to *everyone* at once, so one abusive visitor can lock the whole server. The solution is the `irc` tunnel type in i2pd, which sends a **WEBIRC** command so that the IRC daemon can see a per-user identifier, the visitor’s `.b32.i2p` address, in place of the loopback IP. (Java I2P has an equivalent IRC server tunnel, implemented as I2PTunnelIRCServer, which passes the destination hash as the hostname and supports WEBIRC through its own `ircserver.webircPassword` and `ircserver.fakeHostname` options.)

**The abuse problem.** Anonymous users cause more abuse. Plan for it before you open the doors: require registered accounts, keep channel creation under control and decide who your operators are.

You have three sensible server choices.

```text
ERGO
  Why: One Go binary with accounts, channel
       registration and history built in;
       easiest modern server
  I2P docs: Its manual has an I2P section

UNREALIRCD
  Why: Mature, scalable, suited to a public network
  I2P docs: Dedicated I2P guide on the project wiki

MINIIRCD
  Why: Tiny, for a private server among friends
  I2P docs: Suggested for small private servers
            in the i2pd tutorial
```

The next two subsections show Ergo (recommended for a first server) and UnrealIRCd with WEBIRC.

### Option 1: Ergo

Install Ergo from the project’s releases or your distribution, create a dedicated user, and start from the default configuration:

```bash
sudo useradd --system --create-home --shell /usr/sbin/nologin ergo
# as that user, in /home/ergo, with the extracted release:
cp default.yaml ircd.yaml
```

Ergo’s manual says to treat I2P like Tor: have i2pd forward to an Ergo listener marked `tor: true`. That flag tells Ergo that the connection arrives through an anonymising proxy and that individual client addresses are not available. Edit `ircd.yaml` so that **only** a loopback listener exists:

```yaml
server:
    name: chat.example.i2p      # any hostname-shaped name; it does not need to resolve
    listeners:
        # remove the default public listeners (such as :6697) so nothing
        # is reachable on the clearnet
        "127.0.0.2:6668":
            tor: true
```

This shows the shape and not a full file, because the manual gives no complete YAML example for this setup and the surrounding keys differ by version. Keep the rest of the defaults, run `ergo genpasswd` to create your operator password hash, and put it in the `opers` block.

Then add the i2pd tunnel:

```ini
[ergo-irc]
type = server
host = 127.0.0.2
port = 6668
inport = 6667
keys = ergo-irc.dat
```

Here `port` is where Ergo listens and `inport` is the port visitors use on the I2P side, so a client tunnel can use the ordinary 6667. Restart both services:

```bash
sudo systemctl restart i2pd
sudo systemctl restart ergo
```

Open the i2pd console (`127.0.0.1:7070`), look under *Server tunnels* for `ergo-irc`, and copy its `.b32.i2p` address.

**Exposing user b32 addresses (not recommended).** Ergo’s manual describes a procedure to reveal each visitor’s b32 address to the server (add `webircpassword` to the i2pd tunnel, remove `tor: true` from the listener, configure the `webirc` block with `ergo genpasswd` output and `accept-hostname: true`, and disable IP cloaking and hostname lookups), but advises against it and notes there is no support for cloaking ordinary IP traffic while showing b32 addresses for I2P traffic. For a hidden-only server, the default is the safer choice.

**Rules for a first public Ergo server.**

1. Turn account registration on, and decide whether to require SASL authentication to connect at all (see the `accounts` section of `default.yaml` for the exact switches in your version).
2. Disable email verification for accounts; an anonymous server has no business collecting email addresses.
3. Set the message of the day and `/ADMIN` information to pseudonymous, non-identifying text.
4. Review the channel-registration limits and any history or logging settings, because stored history is a liability on a privacy-focused server.

### Option 2: UnrealIRCd with WEBIRC

The i2pd documentation suggests UnrealIRCd for larger public servers. The minimal approach uses a TCP bridge port and a `webirc` block.

In `tunnels.conf`:

```ini
[anon-chatserver]
type = irc
host = 127.0.0.1
port = 5555
keys = chatserver-key.dat
webircpassword = your_password
```

In UnrealIRCd’s configuration:

```text
webirc {
    mask 127.*.*.*;
    password your_password;
};
```

The i2pd tutorial also tells you to change `modes-on-connect "+ixw";` to `"+iw";`, so that users do not get a host-masking mode that would hide the b32 identifier you now rely on. Use a long random string for the password, restart both services, and read the `.b32.i2p` address from the tunnels page.

The UnrealIRCd project’s own [I2P guide](https://www.unrealircd.org/docs/Running_I2P_service_with_UnrealIRCd) goes further, for administrators who want strict separation: it has i2pd talk to a Unix-socket listener with a spoofed address (`127.0.0.3`), bridges it to a TCP port with `socat`, and adds an `except ban` block so that one abusive I2P user cannot trigger bans that affect every I2P user. It also names the b32 address as the server name in the `me` block for a hidden-service-only setup. Two cautions from that page: its sample AppArmor line and its listen block spell the socket name differently (`ip2d_ircd.socket` and `i2pd_ircd.socket`), so correct one of them before you copy it, and it warns that UnrealIRCd 6.1.7 has a bug that stops the `require authentication` feature from working, suggesting a soft kline in simple cases.

### Making your server reachable

- **Share the b32 address.** Anyone can reach the server with a client tunnel pointing at it. In i2pd that is a `type = client` block with `destination = <yourb32>.b32.i2p` and `destinationport = 6667`.
- **A readable name is optional,** exactly as for websites (section 4).
- **Linking into an existing network** such as Irc2P is a human process with that network’s administrators and is outside the scope of this guide.
- **Tell people where to find you.** Community sites such as `ramble.i2p` and the IRC channels above are where I2P users learn about new services.

### Common problems

- **“Connection refused” or timeouts for visitors.** The tunnel’s LeaseSet is not published yet, or Ergo or UnrealIRCd is not listening where `host` and `port` say. Check with `ss -ltnp`.
- **Everyone is rejected at once.** The IRC daemon is banning or throttling `127.0.0.1`. Use the `irc` tunnel type with WEBIRC, or Ergo’s `tor: true` listener, so that per-user limits work.
- **“Closing link” immediately after connecting, with WEBIRC.** The passwords in `tunnels.conf` and in the IRC daemon’s `webirc` block do not match.
- **Users see a clearnet hostname or IP.** You left a public listener enabled or a reverse-DNS lookup on. Remove the public listener and turn hostname lookups off.

IRC is stateless enough that this takes about an hour the first time. XMPP is the same idea with a stricter federation model, and it needs more care.

## 6. XMPP on I2P: Running Your Own Server

XMPP is a federated chat protocol: you have an address like `alice@example.org`, your server talks to other servers, and no single company owns the network. That architecture maps well onto I2P, with one twist. On the clearnet the part after the `@` is a DNS name. On I2P there is no DNS, so the server’s domain is its **`.b32.i2p` address**, and accounts look like `alice@<52-characters>.b32.i2p`.

This is also the most demanding service in the guide, for two reasons: it has two ports to expose, and the federation piece depends on third-party code. Read the next subsection before you start.

### Know the federation status before you build

Two kinds of connection exist in XMPP:

- **Client-to-server (c2s)**, on Prosody’s default port 5222. Your phone or desktop client talks to your server.
- **Server-to-server (s2s)**, on port 5269. Your server talks to someone else’s server so that users on different servers can chat.

The c2s side is easy: a tunnel and a client setting. The s2s side is harder because a normal XMPP server resolves the remote domain through DNS and TLS certificates, neither of which exist on I2P. The i2pd project’s [XMPP tutorial](https://docs.i2pd.website/en/latest/tutorials/xmpp/) solves this with **Prosody** and a third-party module, `mod_darknet` (from the majestrate/mod\_darknet repository), which maps `.b32.i2p` domains onto connections made through the I2P SOCKS proxy.

That module is the fragile part. A report on Prosody’s issue tracker (from a user running Prosody 13.0.6 on two I2P servers) describes accounts on the same server working but messages between servers failing with a Lua error in `mod_s2s`. A Prosody developer replied that the fault lies in `mod_darknet`, which builds its own internal s2s connection data in a way that no longer works with current Prosody, called the approach fragile from the start, and noted that Prosody now offers APIs for overriding the connection process less invasively. The ticket was closed as invalid for Prosody and pointed the reporter at the module’s own tracker.

In practical terms, you have three honest options.

1. **A single-server chat (recommended for a first project).** Everyone you want to talk to creates an account on *your* server. Clients reach it through I2P. No s2s is involved, so the module issue does not apply.
2. **Federation with other I2P servers.** Follow the tutorial and test it against another operator’s server. If you see the `mod_s2s` error described above, you have hit the known incompatibility. Your options are to run a Prosody version that your module version works with (this guide does not name one, because none is documented), or to wait for the module to be updated to Prosody’s newer connection APIs.
3. **Bridging clearnet and I2P servers.** An advanced variant described below, where each clearnet admin maps domains to b32 addresses by hand.

The rest of the section builds option 1 and then adds the federation pieces, so you can decide how far to go.

### Architecture

```text
XMPP client ──(I2P)──> your b32 destination ──> i2pd server tunnel :5222 ──> Prosody 127.0.0.1:5222   (c2s)
other server ─(I2P)──> your b32 destination ──> i2pd server tunnel :5269 ──> Prosody 127.0.0.1:5269   (s2s)
```

Both tunnels use **the same key file**, so they share one I2P destination. That single address is your XMPP domain.

### Step 1: The tunnels

Add two server tunnels to `tunnels.conf`, as in the i2pd tutorial:

```ini
[prosody-s2s]
type = server
host = 127.0.0.1
port = 5269
inport = 5269
keys = prosody.dat

[prosody-c2s]
type = server
host = 127.0.0.1
port = 5222
inport = 5222
keys = prosody.dat
```

If you only want users on the same machine, you can leave out the c2s block. Restart i2pd, open `http://127.0.0.1:7070`, go to the tunnels page and copy the `.b32.i2p` address shown for these tunnels. From here on, this guide writes it as `xxx.b32.i2p`: **replace it everywhere, including in file names**, or the setup will break.

### Step 2: Install Prosody and the module

On Debian and Ubuntu:

```bash
sudo apt install prosody
# only if your Lua is older than 5.2:
sudo apt install lua-bit32
```

Other systems package Prosody under the same name or close to it: `pacman -S prosody` on Arch, `net-im/prosody` on Gentoo and in FreeBSD ports, `services.prosody` in NixOS, and a `prosody` package for Fedora. Check which version you get, because behaviour around s2s has changed across releases.

Download `mod_darknet.lua` into Prosody’s modules directory (usually `/usr/lib/prosody/modules`). Because this is third-party code that runs inside your chat server and decides where it connects, **read it before you install it** and pin the exact version you reviewed.

### Step 3: Configure Prosody

Start from the `prosody.cfg.lua` your distribution installed, and apply these changes. The settings follow the i2pd tutorial, with one improvement noted below. Module names differ slightly between Prosody versions, so keep the defaults your version ships and add what is missing.

```lua
-- /etc/prosody/prosody.cfg.lua

interfaces = { "127.0.0.1" }            -- listen on localhost only
admins = { "admin@xxx.b32.i2p" }

modules_enabled = {
    "roster"; "saslauth"; "tls"; "dialback"; "disco";
    "posix"; "private"; "vcard"; "register"; "admin_adhoc";
    "darknet";                           -- third-party module from Step 2
}

allow_registration = false              -- create accounts yourself
darknet_only = true                     -- talk only to I2P domains
c2s_require_encryption = true
s2s_secure_auth = false                 -- no certificate authority exists on I2P
authentication = "internal_hashed"

certificates = "certs"

VirtualHost "xxx.b32.i2p"
    ssl = {
        key = "/etc/prosody/certs/xxx.b32.i2p.key";
        certificate = "/etc/prosody/certs/xxx.b32.i2p.crt";
    }
```

Two notes. First, the tutorial lists `internal_plain` for authentication; `internal_hashed` is Prosody’s normal default and stores salted hashes instead of readable passwords, so keep it unless a module you rely on needs the plain mode. Second, delete the sample `VirtualHost "localhost"` and any component blocks that came with the default file, so that the only virtual host is your b32 domain.

Why is `s2s_secure_auth = false` acceptable? A `.b32.i2p` name is the hash of the destination’s public key. Reaching `xxx.b32.i2p` already proves you are talking to whoever holds that key, which is the job a certificate authority does on the clearnet.

### Step 4: Certificates

Prosody still wants TLS. Generate a self-signed certificate named after your domain, then restrict it:

```bash
sudo openssl genrsa -out /etc/prosody/certs/xxx.b32.i2p.key 2048
sudo openssl req -new -x509 -key /etc/prosody/certs/xxx.b32.i2p.key \
    -out /etc/prosody/certs/xxx.b32.i2p.crt -days 3650 -subj "/CN=xxx.b32.i2p"
sudo chown root:prosody /etc/prosody/certs/*.b32.i2p.{key,crt}
sudo chmod 640 /etc/prosody/certs/*.b32.i2p.{key,crt}
sudo systemctl restart prosody
```

Clients will warn that the certificate is not issued by a trusted authority. That is expected; accept it once, and compare its fingerprint with the one you publish so that users can verify it.

### Step 5: Accounts and clients

Registration is off, so create accounts from the terminal:

```bash
sudo prosodyctl adduser admin@xxx.b32.i2p
```

There are two ways to connect a client.

- **Through a client tunnel.** On the user’s machine, add to i2pd’s `tunnels.conf`:

  ```ini
  [xmpp-client]
  type = client
  address = 127.0.0.1
  port = 5222
  destination = xxx.b32.i2p
  destinationport = 5222
  ```

  Then set the XMPP client’s account domain to `xxx.b32.i2p` and its connect-server override to `127.0.0.1` port `5222`. This works with any client that lets you set a custom host and port.
- **Through the SOCKS proxy.** In clients that support SOCKS5, such as Pidgin, set the proxy to `127.0.0.1:4447`, i2pd’s SOCKS port, and connect to `xxx.b32.i2p` directly. For a client on the same machine as the server, use a custom server of `127.0.0.1` port `5222` instead.

Gajim and Pidgin are reported to work with Prosody servers that use `mod_darknet`, and a modified build of Conversations has also been used. Test your chosen client before you recommend it to others.

### Step 6 (optional): Federation

To test federation with another I2P server, add its address as a contact and send a message. The i2pd tutorial offers a public test account for this; check the current tutorial for the live address, because test accounts disappear.

To connect a *clearnet* XMPP server to I2P, the clearnet operator creates their own tunnel, and then every server that wants to reach them adds a `darknet_map` entry in its Prosody configuration, mapping their normal domain to their b32 address:

```lua
darknet_map = {
    ["chat.example.org"]     = "<theirb32>.b32.i2p";
    ["muc.chat.example.org"] = "<theirb32>.b32.i2p";
}
```

The tutorial stresses that nothing here is automatic: each peer adds its own mapping by hand, so it is practical only between operators who know each other.

### Privacy and security notes for XMPP

1. **The server sees everything unless you use end-to-end encryption.** I2P encrypts the path; Prosody still sees plaintext messages. Use clients that support OMEMO (Gajim, Conversations and others) and verify fingerprints for anything that matters.
2. **Think about message archives.** If you enable a message archive module, you are choosing to keep conversation history on a machine in a threat model that assumes it might be seized. Keep retention short or leave it off.
3. **Keep every listener on localhost.** `interfaces = { "127.0.0.1" }` also covers Prosody’s HTTP ports. Do not enable file-upload or proxy modules that open new public-facing paths.
4. **Watch for client leaks.** Disable features that make direct connections (Jingle file transfer, voice and video calls via STUN and TURN, link previews that fetch URLs) in the clients you recommend, and make sure the client sends *all* traffic through the I2P proxy.
5. **Protect `prosody.dat`.** It is your server’s identity, the same as in section 4. Back it up offline and keep it private.
6. **Mind the correlation risk.** Presence updates, typing indicators and roster contents all create patterns. Offer a client configuration with presence and typing notifications switched off.

### Troubleshooting

- **Clients cannot connect at all.** Run `ss -ltnp | grep -E '5222|5269'` and confirm Prosody listens on `127.0.0.1`. Then check that the i2pd tunnels page shows both tunnels as ready.
- **TLS handshake fails.** The certificate name must match the domain exactly. Regenerate it with the correct `xxx.b32.i2p`.
- **A local test works from the server but not through I2P.** Test the stream from a second router, and give a new destination ten minutes to propagate.
- **Same-server messages work, cross-server messages fail with an `s2s` Lua error.** That is the `mod_darknet` incompatibility described at the start of this section.
- **Test TLS locally** with `openssl s_client -connect 127.0.0.1:5222 -starttls xmpp`; if that fails, the fault is in Prosody and not in I2P.

### IRC or XMPP?

```text
SETUP EFFORT
  IRC:  Low (one tunnel, one daemon)
  XMPP: Higher (two ports, certificates,
        third-party module)

ACCOUNTS AND HISTORY
  IRC:  Optional services
  XMPP: Built in, per-user accounts

MOBILE USE
  IRC:  Possible, limited
  XMPP: Good with modern clients

FEDERATION OVER I2P
  IRC:  Network-based, human-managed
  XMPP: Technically possible, currently fragile

BEST FOR
  IRC:  Open public channels
  XMPP: Private group chat among known people
```

With web, IRC and XMPP in place, you are a service provider. The next section is about staying one safely.

## 7. Operations, Security and the Mistakes That Unmask People

Getting a service online takes an afternoon. Keeping it online, and keeping its operator unlinkable from it, takes habits. This section is the checklist for the second part. Most real-world deanonymisation of hidden services does not come from breaking the network’s cryptography; it comes from small, boring leaks around it.

### Decide what you are protecting

Before you harden anything, write down which of these you care about, because the answer changes your choices.

- **Your IP address and location.** Is the server tied to you by payment, account name or provider?
- **Your identity as an author.** Could your writing style, your schedule or your other accounts connect you to the content?
- **Your visitors.** Do you log anything that could expose who connected and when?
- **Availability.** Does the service have to stay up, or is occasional downtime acceptable?

An anonymity network protects the path between parties. It does nothing about the other three unless you do.

### Isolate each identity

1. **One identity, one machine or VM.** Do not host a public service on the computer you also use for email, social media or work. A compromised web application on a shared machine hands over everything.
2. **One service, one key file.** Give each tunnel its own `keys` file so that your website, your IRC server and anything else have separate destinations. The XMPP setup in section 6 deliberately shares one key between its two ports because they form a single service; do not generalise that.
3. **Separate routers for unlinkable identities.** Several destinations on a single router share an uptime pattern, a restart history and a network position. If you must keep two projects unlinkable, run them on different routers, ideally different servers.
4. **No dual-homing by accident.** Do not run the same key file on two machines at once unless you intend to. Duplicates compete and fail in confusing ways.
5. **Keep an administrator path that does not leak.** If you manage the server over SSH, think about how you reach it. Administering a hidden server from a home connection that is also tied to your name links the two. Some operators run SSH itself as an I2P service (the pattern from section 4 applies: a server tunnel pointing at `127.0.0.1:22`, and a client tunnel on your side).

### Harden the router and the host

- **Keep the router current.** Java I2P releases on a cycle of about 13 weeks, and i2pd ships frequently. Read release notes. The Java release announcements repeat the same line every time, that the best way to maintain security is to run the latest release, and it holds for every implementation.
- **Run unprivileged.** The distribution packages for i2pd and Java I2P create dedicated service users. Keep it that way, and do not run the router as root.
- **Bind every control port to localhost.** The Java console (7657), the i2pd console (7070), SAM (7656) and I2CP (7654) must never listen on a public interface. If you need remote administration, use an SSH tunnel.
- **Turn off what you do not use.** In i2pd, leave SAM, I2CP and any extra proxies disabled until a service needs them.
- **Firewall the host.** Allow SSH from known addresses and the single I2P transport port (TCP and UDP) to the router. Block everything else inbound.
- **Raise file-descriptor limits on busy machines.** On OpenBSD, i2pd’s package readme documents the limits to read before running a router.
- **Auto-restart on failure.** With systemd, add `Restart=on-failure` to the router’s unit so a crash does not silently take your service offline.
- **Use the web console’s access control.** In i2pd, enable authentication on the console (`http.auth`, `http.user`, `http.pass`) even on localhost if the machine has other users.

### The leaks that actually unmask people

```text
1. CLEARNET RESOURCES ON AN EEPSITE
   (CDN fonts, analytics, embedded images)
   Why: Every visitor's browser contacts a third party;
        the operator becomes visible in referrers/logs
   Fix: Self-host everything; use relative paths

2. SAME CONTENT OR USERNAME ON THE CLEARNET
   Why: Links your two identities by text
   Fix: Fresh pseudonym; keep content distinct

3. SERVER BANNERS, DEFAULT ERROR PAGES, Server: HEADERS
   Why: Fingerprints your software, sometimes hostname
   Fix: server_tokens off, custom 404, strip headers

4. PHOTOS AND DOCUMENTS WITH METADATA
   Why: EXIF, authors, paths, timestamps go public
   Fix: Strip metadata before publishing

5. PREDICTABLE UPTIME AND EDIT TIMES
   Why: Downtime or Last-Modified dates that match your
        clearnet activity correlate the two
   Fix: Separate hosting; avoid linked schedules

6. SAME SSH KEYS, HOSTING ACCOUNT, PAYMENT METHOD
   Why: Ties the server to your other infrastructure
   Fix: Fresh keys, accounts and payment channels

7. A MAIL ADDRESS OR CONTACT FORM TIED TO YOU
   Why: Direct link
   Fix: I2P-only contact method or a throwaway

8. RUNNING A CLEARNET MIRROR AT THE SAME TIME
   Why: Anyone can compare the two
   Fix: Choose one

9. REUSING A NICKNAME IN IRC OR XMPP
   Why: Connects your chat identity to other places
   Fix: Unique nick per network

10. LOGGING IPS AND VISITOR DETAILS
    Why: A log is a ready-made evidence file
    Fix: Disable access logs; keep none you don't need
```

If you accept donations, use a fresh receiving address per project, never one you have posted elsewhere. Monero is a natural fit for an anonymous service because its transactions hide sender, receiver and amount by default, but the habit that matters is address hygiene: do not reuse one address across identities.

### Keys and backups

Treat key files like a password database.

- **Inventory** every `.dat` file you use (`mysite.dat`, `ergo-irc.dat`, `prosody.dat`) and note which service each belongs to.
- **Encrypt backups** and store them away from the server, on at least two media.
- **Test a restore** on a spare machine before you need it: copy the key and the tunnel configuration, start the router, and confirm the same `.b32.i2p` address comes up. Then shut the test copy down so that two machines never serve one key together.
- **Rotate after compromise.** If you think a key leaked, retire the service, create a new key and announce the new address through a channel your users already trust. A leaked key cannot be revoked; the only remedy is a new address.

### Handling load, abuse and attacks

I2P has faced denial-of-service attacks against the network and against services; the project has issued point releases specifically to address them. For a small hidden service, three habits go a long way.

1. **Rate-limit at the application.** All visitors reach your web server from `127.0.0.1`, so per-client limits in Nginx cannot tell users apart. Use global limits (`limit_req`, `limit_conn`) sized to your server, and let the I2P tunnel’s own throttling do the rest. Java I2P’s tunnel manager offers per-client throttling for server tunnels; check the options when you create one.
2. **Prefer static content.** A static site has nothing for an attacker to exploit beyond exhausting your bandwidth.
3. **Decide your moderation rules in advance for chat services.** Anonymous users do cause more abuse. For IRC, require registered accounts or SASL; for XMPP, keep registration closed and create accounts by hand.

Remember also that content carries legal responsibility wherever the server is hosted and wherever you live. Rules differ widely, and this guide is not legal advice; if you are unsure what you may host or log, ask a qualified lawyer in your jurisdiction before you publish.

### Monitoring without self-exposure

- **Check from outside, regularly.** From a different router, load the site and connect to the IRC and XMPP addresses. A service that is up locally but unreachable over I2P is the most common failure.
- **Scan your own public IP** from a machine you do not control and confirm that only the I2P transport port and, if you need it, SSH are open. Port 80, 443, 6667, 5222 and 5269 must be closed.
- **Watch the router console** for tunnel build success, peer count and the status line. A falling peer count usually means a port or firewall change.
- **Do not send monitoring pings from your home connection** to the server’s public address.

### A short incident plan

Write this down now and keep a copy off the server.

1. If you suspect the host is compromised: stop the router, preserve nothing that links you, and rebuild on a fresh machine.
2. Restore only the key files you must keep, and consider whether those should be retired.
3. Announce any new address through your usual trusted channels.
4. Review which of the mistakes above applied, and fix them before going live again.

Section 8 collects the commands, ports and files from the whole guide on one page.

## 8. Cheat Sheet and Closing

Everything above on one page: ports, files, tunnel types, commands and a go-live checklist. Values are the defaults documented by the projects; your distribution may change them.

### Ports

```text
PORT           USED BY
7657           Java I2P / I2P+ router console
               (localhost only)
7070           i2pd web console
               (localhost only; enable auth if the
               host has other users)
4444           HTTP proxy (all routers) - browser
               proxy for .i2p sites
4445           HTTPS proxy (Java I2P) - set alongside
               4444 in Firefox
4447           SOCKS proxy (i2pd) - WeeChat, Pidgin
6668           Preconfigured Irc2P client tunnel
               (Java I2P), TLS off
7656           SAM - off in i2pd by default; localhost
7654           I2CP - off in i2pd by default; localhost
5222 / 5269    Prosody c2s / s2s - bind to 127.0.0.1
9000-31000     Router transport port (Java, random)
               Forward TCP + UDP if you can; shown
               on /confignet
```

### Files and tunnel types

```text
ITEM                     LOCATION / MEANING
i2pd main config         /etc/i2pd/i2pd.conf (system service)
                         or ~/.i2pd/i2pd.conf
i2pd tunnels             /etc/i2pd/tunnels.conf,
                         ~/.i2pd/tunnels.conf, or a
                         tunnels.d/ directory
i2pd data and keys       /var/lib/i2pd/ (system service)
                         or ~/.i2pd/
Java I2P tunnel manager  http://127.0.0.1:7657/i2ptunnel/

type = client            Local port forwarding to a remote
                         destination (IRC client tunnel)
type = server            Any TCP service on I2P
                         (XMPP, SSH, generic)
type = http              Website; rewrites the Host: header
type = irc               IRC server; sends WEBIRC so users
                         get b32 identifiers
keys = name.dat          Private identity of a destination;
                         your address
```

### Commands you will actually use

```bash
# i2pd
sudo systemctl enable --now i2pd
sudo systemctl restart i2pd          # apply tunnels.conf changes
sudo journalctl -u i2pd -f           # follow the log
ss -ltnp | grep -E '4444|4447|7070'  # confirm local listeners

# Java I2P (as your normal user)
i2prouter start
i2prouter stop

# Local service checks
ss -ltnp | grep -E '8080|6668|5222|5269'
curl -s http://127.0.0.1:8080/ | head
openssl s_client -connect 127.0.0.1:5222 -starttls xmpp
```

### Go-live checklist

1. The router is current and has run for at least an hour with a healthy peer count.
2. Every control port (console, SAM, I2CP) listens on `127.0.0.1` only.
3. The firewall allows only SSH and the I2P transport port on TCP and UDP.
4. Each service has its own key file, backed up and encrypted off the server.
5. The web server, IRC daemon and XMPP server bind to loopback, with no public listeners.
6. A scan of the server’s public IP shows nothing on ports 80, 443, 6667, 5222 or 5269.
7. Banners, default pages, metadata and clearnet resources have been removed from the content.
8. Every service loads and connects from a second router, not from the one that hosts it.
9. A restore from backup has been tested and the test copy shut down.
10. You have a written incident plan and a way to announce a new address.

### Closing

I2P rewards patience. A new router is slow for an hour, a new destination takes minutes to be found, and the first time a visitor loads your page through six relays that you do not control, it feels slightly miraculous. The technical steps in this guide are short; the discipline behind them is what separates a hobby site from a service you can operate for years.

Three pieces of advice, in order. Start with a static site, because it is the lowest-risk way to learn how tunnels, keys and LeaseSets behave. Add IRC next, because it teaches you about abuse handling and WEBIRC with very little infrastructure. Treat XMPP as an experiment until the federation module situation settles. And whichever router you run, keep it updated and keep your identities separate.

The configurations here follow the projects’ own documentation as of 20 December 2026. Software in this space moves quickly, so re-check version numbers, option names and the state of `mod_darknet` against the sources below before you rely on any of it in production.

### Sources

Sources for this guide; figures and version numbers are as of 20 December 2026.

**I2P and I2P+**

- [I2P roadmap and release history](https://www.i2p.net/ko/get-involved/roadmap): releases 2.11.0 to 2.14.1 and the 2.15.0 target
- [I2P 2.11.0 release notes](https://www.i2p.net/en/blog/2026/02/09/i2p-2.11.0-release/): Java 17 requirement and post-quantum ratchet
- [Installing I2P on Debian and Ubuntu](https://www.i2p.net/en/docs/guides/installing-i2p-on-debian-and-ubuntu)
- [Installing I2P on Windows](https://www.i2p.net/en/docs/guides/installing-i2p-on-windows/) and [Getting started with I2P](https://i2p.net/en/docs/guides/gettingstarted/)
- [IRC over I2P (project documentation)](https://i2p.net/en/docs/applications/irc/)
- [I2P+ project site](https://i2pplus.github.io) and [I2P+ source repository](https://github.com/I2PPlus/i2pplus)

**i2pd**

- [i2pd releases on GitHub](https://github.com/PurpleI2P/i2pd/releases) and [Debian package tracker for i2pd](https://tracker.debian.org/pkg/i2pd)
- [i2pd install guide](https://docs.i2pd.website/en/latest/user-guide/install/), [configuration guide](https://docs.i2pd.website/en/latest/user-guide/configuration/) and [tunnels guide](https://docs.i2pd.website/en/latest/user-guide/tunnels/)
- [i2pd IRC tutorial](https://docs.i2pd.website/en/latest/tutorials/irc/) and [XMPP tutorial](https://docs.i2pd.website/en/latest/tutorials/xmpp/)
- [Third-party summary of I2P implementations](https://safeguard.sh/resources/blog/i2p-explained-garlic-routing-tunnels-the-network-database-floodfills-and-how-it-differs-from-tor): reports i2pd 3.0.0

**IRC and XMPP software**

- [Ergo manual](https://github.com/oragono/oragono/blob/master/docs/MANUAL.md), Tor and I2P sections
- [Running an I2P service with UnrealIRCd](https://www.unrealircd.org/docs/Running_I2P_service_with_UnrealIRCd)
- [Prosody issue 2009: s2s over I2P with mod\_darknet](https://issues.prosody.im/2009)

**Platform notes**

- [NixOS services.i2pd options](https://mynixos.com/nixpkgs/options/services.i2pd) and an [eepsite on NixOS walkthrough](https://git.nixnet.services/curben/blog/raw/branch/bun/source/_posts/i2p-eepsite-nixos.md)
- [OpenBSD i2pd walkthrough](https://dataswamp.org/~solene/2021-06-20-i2p-intro.html)
