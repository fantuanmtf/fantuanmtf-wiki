# OpSec for Targets: Identity Isolation, Qubes, GrapheneOS, and Surviving Harassment

Dec 18, 2026 · @EV

## Read This First: What This Guide Is (and Is Not)

This is a practical guide to operational security for people who have a real reason to worry about being identified, tracked, harassed, or pressured: journalists, activists, researchers, whistleblowers, abuse survivors, creators with stalkers, and ordinary people who woke up one day to find a crowd aimed at them.

It is not a guide to hiding crimes. Everything here is about reducing the harm that other people can do to you by knowing too much about you. If your plan only works because you intend to hurt someone else, this guide is not for you, and most of it will not work for you anyway.

The guide has nine parts:

1. **Threat modeling**: deciding what you are actually defending against.
2. **Identity isolation**: how to keep separate lives actually separate.
3. **Anonymous networks**: Tor, VPNs, Tails, Whonix, and what each one really does.
4. **Qubes OS**: dom0 (the AdminVM), qubes, and a multi-VM workflow.
5. **GrapheneOS**: duress PIN, USB-C port control, profiles, and hardening.
6. **Physical security**: charging, borders, seizure, and coercion.
7. **Accounts, communications, money, and metadata**.
8. **Harassment and bullying**: how to get hurt less when a crowd comes for you.
9. **Mistakes, checklists, and a sane way to start**.

### Three ground rules

**Rule 1: Security is a trade, not a product.** Every control you add costs time, convenience, and attention. Attention is the scarcest resource you have. A setup you abandon in week two protects you less than a simple setup you keep for years.

**Rule 2: Most people are not caught by a zero-day.** They are caught by a reused username, a photo with a window reflection in it, a friend who tagged them, a phone number tied to a recovery email, or a moment of tiredness at 2 a.m. This guide spends more time on habits than on exotic tools, because habits are where the failures actually happen.

**Rule 3: Verify everything yourself.** Software changes fast. GrapheneOS, Qubes, Tor, and every messenger mentioned here ship updates that can change recommended settings. Treat this article as a map drawn on a specific date, and check the official documentation before you rely on a specific setting. Where I am describing behavior that may have changed, I will say so.

### A note on law

Laws on encryption, compelled passwords, data destruction, VPNs, and anonymity differ sharply between countries, and sometimes between regions of the same country. Something that is a smart precaution in one place can be a crime in another. Wiping a device after a lawful order to hand it over can be charged as obstruction or destruction of evidence in some jurisdictions. Before you build a plan around any technique in this guide, especially the coercion-related ones in Part 5 and Part 6, learn what applies where you live and, if the stakes are high, talk to a lawyer who handles digital rights.

### A note on mental health

OpSec has a dark side. Done badly, it turns into constant fear, isolation from friends, and the feeling that everyone is a threat. That is a harm too, and it is exactly what a harasser wants. Part 8 spends real time on this. The goal is a life with fewer surprises, not a life in a bunker.

Let’s begin where every good security plan begins: by deciding who and what you are defending against.

## Part 1: Threat Modeling, or Who Are You Hiding From?

The single most common OpSec mistake is buying tools before defining the problem. A person worried about an ex-partner needs very different defenses from a person worried about a national intelligence service. Mixing them up wastes effort in one direction and leaves a fatal gap in the other.

A threat model is just five honest answers:

1. **What am I protecting?** (My home address, my real name, my sources, my location, my money, my photos, my mental health.)
2. **Who do I want to protect it from?** (A specific adversary, not “hackers”.)
3. **How likely is it that they try?**
4. **How bad is it if they succeed?**
5. **What will I realistically pay, in time and inconvenience, to prevent it?**

Write the answers down. Seriously. A threat model that lives only in your head drifts toward whatever you are most afraid of this week.

### Common adversaries, and what they can actually do

| Adversary | Typical capability | What usually defeats you |
| --- | --- | --- |
| Random online mob or harasser | Search engines, public records, people-search sites, social graph, patience | Reused usernames, public photos, data brokers, friends’ posts |
| Obsessed individual or abusive ex | Intimate knowledge of your habits, passwords, devices, and contacts | Shared accounts, location sharing, old devices, mutual friends |
| Employer or school | Account access, device management, network logs | Using managed devices or networks for anything private |
| Commercial trackers and data brokers | Ad IDs, cookies, fingerprinting, purchased location data | Phone defaults, logged-in browsing, loyalty cards |
| Local police or a legal adversary | Warrants, subpoenas, device seizure, forensic tools, compelled disclosure | Unencrypted data, cloud backups, weak lock-screen setups |
| Well-resourced state actor | Mass surveillance, ISP-level access, targeted malware, supply-chain attacks | Almost everything unless the whole life is built around it |

Most readers of an article like this belong in the first three rows. That is good news, because the first three rows are defeated mostly by discipline, not by exotic technology.

### Capabilities versus intent

A useful habit: for each adversary, separate what they *could* do from what they *would bother to do*. A harassment mob has almost no technical capability but infinite free time and moral certainty. They will find the Instagram account you forgot you made in 2016. They will not burn a Chrome zero-day on you. Defend against what they will actually try.

A state agency has the opposite profile. It rarely cares about your forgotten Instagram, but it can compel your phone company, your cloud provider, and sometimes your employer. For that adversary the key question is: what data about me exists on systems I do not control?

### The four layers of exposure

When you map what an adversary can learn, think in four layers. Each layer needs different defenses.

**1. Identity layer.** Your name, face, voice, writing style, birthday, relatives, and employer. This is the information that links accounts to a real person.

**2. Network layer.** Your IP address, ISP, Wi-Fi networks, mobile carrier, SIM, and the metadata of who you talk to and when.

**3. Device layer.** The hardware and software you use: browser fingerprint, device identifiers, malware exposure, what is stored on disk, what is backed up to the cloud.

**4. Physical layer.** Where you live, work, sleep, and travel; who can touch your devices; what happens if a device is taken from you or you are pressured to unlock it.

Most compromises are a chain across layers. A harasser sees a photo (identity), recognizes a landmark (physical), matches it against a tagged post by a friend (identity again), and then finds a property record (physical). The defense is to cut the chain at its weakest link, not to make every link unbreakable.

### Decide your “red lines”

Before you start, write down two short lists.

**Things that must never be linked.** For example: my real name and my pseudonymous account. My home address and my public handle. My work account and my activism account. My family and my online presence.

**Things that are acceptable to be linked.** Your private friends can know your real name and your pseudonym if you trust them. Your bank knows your address. That is fine, as long as you have decided it on purpose.

The first list is your real security perimeter. Every tool in the rest of this guide exists to enforce it.

### A realistic ladder

A threat model is not all-or-nothing. Think of a ladder and pick a rung you can actually stand on.

- **Baseline (everyone):** password manager, hardware or app-based two-factor on important accounts, automatic updates, full-disk encryption, a locked-down social media presence, removal from data brokers.
- **Elevated (online harassment, stalking risk):** separate pseudonymous identities, a hardened phone, no location sharing, a mail drop or PO box, a separate email for every context, careful photo hygiene.
- **High (journalists, activists in hostile environments, legal risk):** compartmentalized operating systems like Qubes or Tails, Tor for sensitive activity, a GrapheneOS phone with strict settings, coercion planning, a trusted contact protocol.
- **Extreme (targeted by a state):** everything above, plus professional help, plus accepting that some tradeoffs cannot be fully solved by software.

Move up the ladder only as far as your honest threat model requires. Everything past the baseline has a cost in convenience and a risk of misconfiguration. A badly configured high-security setup can be worse than a well-configured baseline.

### A short exercise

Before reading Part 2, spend ten minutes doing this:

1. Open a private browser window and search your full name, your usernames, your phone number, and your home address. Note what appears.
2. List every account you can think of that uses your real name or primary email.
3. List every account that shares a username or profile photo.
4. Ask yourself: if a hostile stranger spent one evening on this, what is the worst thing they could find? That answer is your first priority.

This exercise alone often reveals more actionable risk than any amount of tool research.

## Part 2: Identity Isolation and Compartmentalization

Identity isolation means that one persona being exposed does not expose the others. The idea comes from an old intelligence principle: compartments. If every compartment shares a wall, one breach floods them all.

The hard part is not the technology. It is that humans are consistent in ways they do not notice. You use the same phrases, post at the same hours, follow the same interests, and make the same typos. Identity isolation is mostly the discipline of breaking those consistencies on purpose.

### What a “persona” is

A persona is a self-contained identity with its own:

- name or handle, and profile imagery
- email address and phone number (if any)
- passwords and recovery methods
- device or virtual machine environment
- network path
- payment method (if any)
- writing style, interests, and social graph
- schedule and time zone behavior

If two personas share *any* item on that list, you have a link. Links are how people get connected. The goal is zero shared items between personas that must never be connected.

### A typical persona map

Most people who need this end up with three to five personas.

| Persona | Purpose | Link to real name? |
| --- | --- | --- |
| **Civil** | Banking, government, medical, family, employer | Yes, fully real |
| **Public-pseudonymous** | Your public online voice: posts, work product, community | Deliberately none |
| **Private-social** | Trusted friends who know both of your names | Known to a small circle |
| **Sensitive** | Research, sources, support groups, whistleblowing | None, and no link to any other persona |
| **Throwaway** | One-time signups and untrusted services | None |

The civil persona is not a secret. It is the one the world already has. Its job is to be boring, consistent, and unattached to anything you need to protect.

### The seven links that burn people

These are, in rough order of how often they cause exposure.

**1. Reused usernames.** The same handle on a gaming site and a political forum lets a stranger connect them in seconds. Use a different, unrelated handle for each persona, and generate them randomly if you struggle to avoid patterns.

**2. Reused emails and phone numbers.** Recovery emails and SMS codes quietly chain accounts together. Each persona needs its own email, ideally from a privacy-respecting provider, and its own recovery path. A phone number is one of the strongest identifiers you have, so give pseudonymous accounts none, or a number that is itself not tied to your name.

**3. Photos and their metadata.** Images can carry GPS coordinates, device models, and timestamps in EXIF data. Even stripped images leak through backgrounds: a street sign, a view from a window, a distinctive floor, a reflection in glasses. Before posting any photo from a sensitive persona, assume a stranger will zoom in on every pixel.

**4. Writing style.** Stylometry, the analysis of writing patterns, can link anonymous text to known text. You cannot fully avoid it, but you can reduce it by varying vocabulary, avoiding signature phrases, not mirroring your civil writing quirks, and keeping personas thematically separate.

**5. Timing.** If a pseudonymous account posts only during your real work hours and goes silent during your real vacations, a patient observer can infer a lot. Batch and schedule posts, vary your hours, and be careful about reacting live to events you also appear in publicly.

**6. Social graph.** Following the same ten people from two accounts is a fingerprint. Mutual contacts are the easiest bridge of all. Keep personas’ contact lists disjoint.

**7. Your own mouth.** The most reliable leak is a friend, colleague, or family member who knows both identities. Tell as few people as possible, and tell them the cost of a slip in plain words.

### Environment isolation

Logical separation of accounts is not enough if they all run in the same browser on the same device on the same network. Cookies, fingerprints, cached logins, and clipboard contents can bridge them.

There is a spectrum of environment isolation, from cheap to strong:

1. **Separate browser profiles.** Weak. Shared OS, shared fingerprint traits, easy to mix up.
2. **Separate browsers per persona.** Slightly better, still one OS and one network identity.
3. **Separate OS user accounts.** Reasonable against casual mistakes, but a compromised browser can still reach into the OS in some cases.
4. **Separate virtual machines.** Strong separation of files and processes. Network identity still needs to be handled.
5. **Separate devices.** The simplest strong separation. A cheap dedicated phone or laptop for a sensitive persona is often more reliable than a clever software setup.
6. **A compartmentalizing OS such as Qubes.** Strong separation with a good workflow. This is Part 4.

None of these is “best” in isolation. The right choice depends on how bad a link would be and how disciplined you can be.

### Network isolation

Your IP address is a persistent identifier. If your civil and sensitive personas connect from the same home IP, anyone with access to logs at a service you use can link them.

For personas that must stay separate, route them through different network paths. That can mean different Tor circuits, different VPN providers, or different physical locations. Part 3 covers the tools. The principle is simple: **one persona, one network path**, and never log into two personas through the same path in the same session.

### Rules of thumb that hold up

- **Never cross the streams.** No logging into a sensitive account “just once” from your normal browser, no matter how tired you are.
- **Do not edit personas into each other.** Do not copy text from one into another, and never paste your civil email into a sensitive account “for convenience”.
- **Treat a slip as a burn.** If you realize you have linked two personas even once, assume the link is permanent and rotate. Do not hope nobody noticed.
- **Keep persona notes offline.** A password manager vault per persona, stored encrypted, is far better than a spreadsheet of identities.
- **Plan for retirement.** Decide in advance how a persona ends: how you wipe it, and how you stop its trail from pointing to the others.

### Cover story discipline

A persona is also a story. If it is supposed to be a night-shift nurse in Ohio, it should not casually reveal knowledge of your real city’s weather. Small inconsistencies undermine anonymity more than technical leaks do. Keep personas simple and close to the truth where it is safe, because complicated fictions are the first thing you forget.

A better approach for most people is *not* to invent a fake person, but to create a pseudonym that reveals nothing, rather than a pseudonym that claims things. Say less. Details are liabilities.

### Real-world example of a chain

Here is a plausible, entirely ordinary failure. A person runs an anonymous account critical of a local company. The account:

- uses a profile photo cropped from a vacation picture,
- was created with an email that is a variation of a real username,
- once replied to a friend’s post from a phone that was still logged into the real account,
- and tweets mostly between 8 and 10 in the evening in one specific time zone.

None of these is a hack. All of them are discoverable by a motivated person with a search engine. Remove any one link and the chain gets harder. Remove all four and you are in a very different position. That is what isolation is for.

## Part 3: Anonymous Networks, Without the Myths

People talk about “going anonymous” as if it were a switch. It is not. Anonymity is a property of a *whole system*: your network path, your software, your behavior, and the other people in the crowd with you. A strong tool used carelessly is weaker than a modest tool used well.

This part covers what the main tools actually do, what they do not do, and how to choose between them.

### First, what is the network leaking?

When you visit a website, at least three parties can see something:

- **The website** sees your IP address, your browser’s fingerprint, and anything you type or log into.
- **Your ISP or network owner** sees that you connected to that website’s IP address (and often the domain name), when, and how much data moved. With HTTPS they do not see the page contents.
- **Anyone in between**, such as a government with access to backbone links, can potentially observe both ends and correlate timing and volume.

A privacy tool changes who sees what. It never makes the set of observers empty. The honest question is always: *whom am I choosing to trust instead?*

### VPNs: a trust transfer, not an invisibility cloak

A VPN encrypts traffic between your device and the VPN server and makes websites see the VPN’s IP address instead of yours. That is useful for hiding your home IP from the sites you visit, for protecting you on hostile Wi-Fi, and for hiding your destinations from your ISP.

What a VPN does **not** do:

- It does not hide you from the VPN provider. They see your real IP and, unless traffic is end-to-end encrypted, your destinations. You moved trust from your ISP to them.
- It does not stop browser fingerprinting, cookies, or account logins from identifying you.
- It does not make you anonymous. At best it makes you *pseudonymous* at the network layer.

When choosing a VPN, look for a clear no-logs claim backed by independent audits or court-tested behavior, anonymous payment options, open-source clients, and a history of transparent handling of legal requests. Avoid free VPNs of unknown ownership: if the product is free, you are usually the product.

For the threat models in this guide, a VPN is a modest layer, useful for specific jobs. It is rarely the strongest answer to a serious anonymity need.

### Tor: the workhorse

Tor routes your traffic through three volunteer-run relays: a **guard** (entry), a **middle** relay, and an **exit**. Each layer is encrypted separately, so the guard knows who you are but not where you are going, the exit knows where you are going but not who you are, and no single relay knows both.

This gives you something a VPN cannot: no single operator holds your identity and your destination together.

What Tor is good for:

- Hiding your IP address from the sites you visit.
- Hiding your destinations from your ISP (though your ISP can see you are using Tor, unless you use bridges).
- Reaching **onion services** (`.onion` addresses), where both sides are hidden and the traffic never leaves the Tor network.
- Circumventing censorship, using bridges.

What Tor does not protect you from:

- **Your own behavior.** Logging into your real Gmail over Tor links that identity to that circuit.
- **Malicious exits.** An exit relay can see and modify unencrypted traffic. Always use HTTPS, or onion services where available.
- **Global adversaries.** An observer who can watch both your entry and the destination’s exit may correlate traffic by timing and volume. This is rare and expensive, but it is real, and it is the reason Tor is not a guarantee against a state-level opponent.
- **Browser exploits and fingerprinting.** Tor Browser is built to make all users look alike. Anything you change, such as installing extensions or resizing the window, makes you look different.

### Using Tor Browser well

- Use the official Tor Browser from the Tor Project. Verify the download signature where you can.
- Do not install extensions. Do not change fingerprint-related settings.
- Use the **Safest** security level for sensitive sessions. It disables a lot of the web, which is the point.
- Keep the window at its default size. Maximizing it is a fingerprint.
- Do not log into accounts tied to your real identity.
- Do not torrent over Tor. It does not work well and can leak your IP.
- Prefer onion services when a site offers one. They avoid exit relays entirely.
- Use “New Identity” between unrelated sessions to separate circuits.

### Bridges, and when you need them

If your ISP or government blocks Tor, or if you simply do not want your ISP to know you use it, use a **bridge**: a relay that is not listed publicly. Common transports include obfs4, Snowflake (which routes through volunteer browser proxies), and WebTunnel. Tor Browser’s connection settings let you request bridges. Which bridge type works best varies by country and changes over time, so check the Tor Project’s support documentation instead of relying on a static recommendation.

Bridges hide the *fact* that you use Tor from casual observers. They do not make you anonymous by themselves.

### Tor and VPN together: usually not worth it

Two patterns get discussed constantly:

- **VPN, then Tor** (you connect to a VPN first). Your ISP sees a VPN, not Tor. The VPN provider can see that you use Tor. This can help where Tor is blocked, but adds a party who knows your real IP.
- **Tor, then VPN** (traffic exits Tor into a VPN). This is rarely supported or useful, and can reduce the benefits of Tor’s design.

For most people, plain Tor (with a bridge if needed) is the better default. Adding a VPN is justified only for a specific reason you can explain, not because it “feels safer”.

### Tails: the amnesic live system

Tails is an operating system you boot from a USB stick. It forces all traffic through Tor and, by default, leaves no trace on the computer: everything lives in RAM and is erased at shutdown. You can optionally create an encrypted persistent storage for files and settings.

Tails is a strong choice when:

- you are on a computer you do not own or cannot trust to keep records,
- you need a quick, clean session with minimal setup,
- your main risk is forensic traces left on a device.

Its limits are equally important:

- It does not protect you from malware already in the computer’s firmware.
- It does not hide that you booted something unusual if someone is watching the network or physically observing you.
- It is a *session*, not a place to keep a long-running identity. Persistence trades away some of its amnesia.
- Your behavior still matters: Tails will not stop you from logging into your real accounts.

### Whonix: Tor by architecture

Whonix is built from two virtual machines. The **Gateway** connects to Tor. The **Workstation** has no direct network access at all: it can only talk through the Gateway. This design means even malware on the Workstation cannot learn your real IP address, because the Workstation does not know it.

That is a real structural advantage over “run a Tor client on the same machine”. Whonix is the natural partner for Qubes OS, where it ships as templates and is integrated into the system. We will use it in Part 4.

### Other anonymity networks, briefly

- **I2P**: a garlic-routing network designed for services inside the network. Good for hidden services and peer-to-peer apps, not a general browser to the clearnet.
- **Mixnets** such as Nym: add delays and mixing to resist traffic analysis. Promising, but less mature and less widely deployed. Evaluate the current state before relying on them.
- **Lokinet and similar**: onion-routing variants with different trust models.

For most readers, Tor is the one to learn first and best.

### Choosing, in a table

| Tool | Hides your IP from sites | Hides destinations from ISP | Protects against local forensics | Good for |
| --- | --- | --- | --- | --- |
| VPN | Yes, but the VPN sees it | Yes | No | Hostile Wi-Fi, basic IP masking |
| Tor Browser | Yes | Yes | Partly | Sensitive browsing, onion services |
| Tails | Yes | Yes | Strongly | Clean sessions on untrusted machines |
| Whonix | Yes | Yes | Moderate | Long-lived anonymous identities |
| Qubes + Whonix | Yes | Yes | Moderate | Multiple compartmentalized personas |

### The mistakes that actually defeat Tor users

These are far more common than cryptographic attacks:

1. Logging into a personal account over Tor.
2. Opening a downloaded document outside the protected environment, letting it phone home over the clearnet.
3. Using the same Tor session for unrelated personas.
4. Revealing identifying details in the content you post.
5. Using Tor for a sensitive action only once, at a distinctive time, which makes traffic easy to correlate.
6. Mixing identities on a phone, where apps have access to device identifiers.

None of these is a flaw in the network. All of them are habits. Fix the habits first.

## Part 4: Qubes OS, dom0 (the AdminVM), and a Multi-Qube Workflow

Qubes OS is built on a simple, uncomfortable assumption: **your software will be compromised eventually**. A PDF reader will have a bug. A browser will be exploited. A package will be tampered with. Instead of trying to prevent every failure, Qubes limits what any single failure can reach.

It does this by running everything in separate virtual machines, called **qubes**, on top of the Xen hypervisor. Your banking, your email, your sensitive research, and that sketchy PDF from a stranger each live in a different qube, with a different color on their window borders so you always know where you are.

### Is Qubes right for you?

Qubes is excellent for compartmentalization. It is also demanding.

**Good fit if:** you manage several identities or risk levels, you handle untrusted files often, you can dedicate a laptop to it, and you are willing to learn a new workflow.

**Poor fit if:** you need graphics-heavy work, gaming, or heavy video calls; your hardware lacks the required virtualization support; or you want something that “just works” with no learning curve.

Hardware matters. You need a CPU with hardware virtualization and IOMMU support (Intel VT-x and VT-d, or AMD-V and AMD-Vi), enough RAM (16 GB is a practical floor for a multi-qube workflow, 32 GB is comfortable), and an SSD. Check the Qubes Hardware Compatibility List before buying, and consider machines from vendors that ship Qubes-certified laptops if you want fewer surprises. Qubes does not magically fix a compromised firmware or a malicious hardware component, so a trustworthy supply chain still matters.

### The architecture in one page

Three ideas explain most of Qubes.

**1. The hypervisor.** Xen runs underneath everything and enforces isolation between qubes using hardware features. Its attack surface is much smaller than a full OS kernel.

**2. dom0, the AdminVM.** This is the most privileged domain, and the heart of the system. Think of it as the control room.

**3. Everything else is a qube.** Each qube is a lightweight VM with its own filesystem, and you decide what it can talk to.

### What dom0 is, and why it is special

In Qubes terminology, “AdminVM” is the class of qubes that can administer others, and **dom0 is the AdminVM**. It runs the window manager and the desktop, holds the management tools (`qvm-*` commands and the Qubes Manager), and orchestrates the creation, starting, and stopping of every other qube. If an attacker gets control of dom0, they control the whole machine.

Because of that, Qubes protects it aggressively:

- **dom0 has no network access.** It cannot connect to the internet at all.
- **dom0 does not run your applications.** No browser, no chat client, no office suite.
- **dom0 exposes a tiny interface to other qubes.** Qubes talk to it through a narrow, audited mechanism (qrexec and the Admin API), not through arbitrary network sockets.

Updates reach dom0 through a designated update qube, via the `qubes-dom0-update` tool, with package signatures verified. The update qube downloads; dom0 verifies and installs.

### The dom0 rules you should treat as law

1. **Never browse or open untrusted files in dom0.** Ever.
2. **Do not copy files from other qubes into dom0**, with very narrow, understood exceptions. Copying data into dom0 is exactly how it gets attacked.
3. **Do not install third-party software in dom0** unless it is from the Qubes project and you have verified it.
4. **Do not grant a qube administrative power over others** unless you have a clear reason and understand the consequence.
5. **Keep dom0 and all templates updated.** Check for Xen Security Advisories (XSAs) and Qubes Security Bulletins.

The Admin API deserves a short mention. In recent versions, administrative actions are not hardwired to dom0 alone. They flow through an API that can, in principle, be delegated to a separate management qube. The Salt-based configuration system uses this: a dedicated management qube applies configuration to others without running arbitrary code inside dom0. Advanced users can also move the graphical environment out of dom0 into a dedicated GUI domain, which further shrinks what dom0 itself has to trust. These setups are powerful, still maturing in places, and the right place to read the official documentation closely before enabling anything.

### The kinds of qube you will use

- **Template qubes** hold the operating system and installed software (for example Fedora, Debian, or Whonix templates). Many AppVMs share one template’s read-only root filesystem.
- **App qubes (AppVMs)** are where you work. Their root filesystem comes from the template, but their home directory is private and persistent.
- **Disposable qubes** are created fresh, used, and destroyed. Anything that happens in one disappears when it closes. They are ideal for untrusted files and risky links.
- **Standalone qubes** are full copies with their own root filesystem. Use sparingly, for special software that cannot live in a template.
- **Service qubes** run infrastructure: `sys-net` (network hardware), `sys-firewall` (network filtering), `sys-usb` (USB controller), `sys-whonix` (Tor gateway), and others you create such as a VPN qube.

Templates have a subtle but important property: a compromise in a template affects every qube that uses it. That is why you install software only from trusted sources and keep the number of templates small and deliberate.

### Network topology as a security tool

By default, qubes connect to the internet through a chain: your AppVM connects to `sys-firewall`, which connects to `sys-net`, which holds the real network card. You can rearrange that chain to create very different network identities.

For example:

- A **civil** qube connects through `sys-firewall` and your normal connection.
- A **sensitive** qube connects only through a dedicated Whonix gateway, so its traffic can only leave via Tor.
- A **work** qube connects through a VPN qube that routes through your employer’s gateway.
- A **vault** qube has **no network at all**. It holds passwords, keys, and documents, and cannot leak them over the network even if compromised.

This is the real power of Qubes for identity isolation. Different personas can have different network paths enforced by the system, not by your memory.

### A sample layout for three personas

Here is a concrete design that many people adapt.

**Infrastructure**

- `sys-net`: handles the Wi-Fi or Ethernet hardware. Treat it as untrusted.
- `sys-firewall`: sits behind `sys-net` and applies rules.
- `sys-usb`: holds the USB controllers so malicious USB devices are confined.
- `sys-whonix-a` and `sys-whonix-b`: two separate Whonix gateways, cloned from the original, so each persona gets its own Tor instance and circuits.

**Persona A (civil)**

- `civil-web` (AppVM, trusted color): normal browsing and banking, through `sys-firewall`.
- `civil-mail`: email client only.

**Persona B (public pseudonym)**

- `pseud-web`: Tor Browser or a Whonix workstation, network through `sys-whonix-a`.
- `pseud-write`: offline drafting qube with no network, for text and images before they are published.

**Persona C (sensitive)**

- `sens-web`: a Whonix workstation behind `sys-whonix-b`, bridges if needed.
- `sens-vault`: no network, holds sensitive documents and keys.

**Shared**

- `vault`: password manager and GPG keys, no network, per-persona vaults if the personas must never share a vault.
- `untrusted-dvm`: a disposable template for opening unknown files and links.

The rules are simple. No qube of persona B or C ever has `sys-firewall` or `sys-net` as its network parent. No qube shares a clipboard with another persona by default. Nothing connects personas except what you consciously allow.

### Moving data safely

Qubes does not let qubes read each other’s files. Data moves only when *you* initiate it, through controlled channels.

- **Copy and move files:** use “Copy to other qube” or `qvm-copy` and `qvm-move`. The destination receives a copy in a special folder, and you are prompted to confirm.
- **Clipboard:** copy with Ctrl+C, then press Ctrl+Shift+C to send it to the global Qubes clipboard, switch to the target qube and press Ctrl+Shift+V, then paste normally. The two-step design prevents silent clipboard snooping.
- **Opening untrusted files:** use “Open in disposable qube” (`qvm-open-in-dvm`). If the file is malicious, it exploits a throwaway qube that disappears.
- **Converting documents:** Qubes can convert PDFs and images into safe, flattened versions inside a disposable before you handle them.

Treat the inter-qube clipboard and file transfers as channels to be used sparingly. Every one of them is a small bridge between two worlds.

### Policy: the qrexec rules

Qubes controls cross-qube actions through qrexec policy files in dom0, under `/etc/qubes/policy.d/`. Each rule says which qube may call which service on which other qube, and whether the answer is *allow*, *ask*, or *deny*.

Useful habits:

- Make the default for sensitive qubes **deny**, and allow only what you need.
- Use **ask** for rare, important actions so you see a prompt each time.
- Review the policy after every major change. Policy is the actual security boundary between your personas.
- Edit policy files only in dom0, with the official tools, and keep a record of your changes.

### Handling USB, the classic hole

USB devices can attack the machine they are plugged into. Qubes handles this by placing USB controllers in `sys-usb`, so a malicious device first hits a throwaway-quality qube instead of dom0.

To use a USB drive, you attach it to the qube that needs it using the device widget or `qvm-usb` and `qvm-block`. Do not attach unknown drives to your most trusted qubes. When possible, open files from untrusted drives in a disposable. Be especially careful with USB keyboards and mice on machines where `sys-usb` is configured to allow input devices to dom0, because that setting trades some safety for convenience.

### Updating and reproducibility

- Update templates regularly, then **restart the qubes that use them**. Updates apply to a template, but running qubes keep the old version until restarted.
- Updates reach templates through the update proxy, so templates do not need full network access.
- Use Salt (`qubesctl`) to describe your setup as code. A reproducible configuration lets you rebuild after a loss or compromise without relying on memory.
- **Back up** with Qubes’ built-in encrypted backup tool, to an external drive stored separately from the laptop. Practice a restore once. An untested backup is a hope, not a backup.

### Whonix inside Qubes

Qubes ships integration for Whonix. In practice you will use:

- `sys-whonix`: the Tor gateway qube. Clone it to create separate gateways per persona.
- `anon-whonix`: a workstation qube whose only network route is through `sys-whonix`.
- `whonix-workstation-dvm`: a disposable template for one-off Tor sessions with Tor Browser.

Two things matter most. First, **a separate gateway per persona** gives separate Tor circuits, so activity from different personas is not multiplexed through one Tor instance. Second, never assign a Whonix-protected qube’s network to anything but its gateway. A single mistaken setting can expose your real network.

### A VPN qube, when you need one

Some tasks need a VPN, for example reaching a work network or a service that blocks Tor. Create a dedicated VPN qube, configure WireGuard or OpenVPN inside it, and place the qubes that need it behind it. Use firewall rules so that if the tunnel drops, traffic from those qubes is blocked instead of leaking through `sys-net`. Test this on purpose by disconnecting the tunnel and confirming the qube loses connectivity.

### Realistic limits of Qubes

Qubes is not magic, and honest users know where it stops.

- **Hypervisor bugs exist.** Xen has had serious vulnerabilities. Isolation is strong, not absolute. Keep systems patched.
- **Hardware attacks and side channels** are not fully eliminated. Firmware compromise is outside what Qubes can solve alone.
- **Behavior still breaks it.** If you paste a password from the wrong qube, or log into two personas in the same browser inside one qube, Qubes cannot help you.
- **Convenience pressures you.** The more you loosen policies to get work done, the less you have.
- **It is one machine.** If the device is seized while unlocked, or you are coerced into unlocking it, full-disk encryption does not help. Part 6 discusses coercion planning.
- **Browser fingerprinting still applies** within each qube. Qubes separates your personas on the machine; it does not make your browser look like everyone else’s.

### Physical protection for Qubes laptops

- Use a strong full-disk-encryption passphrase, long and random, stored only in your head or a safe place.
- Consider tamper-evidence measures: tamper-evident bags or stickers, photographed screws, and the optional Anti Evil Maid or coreboot-based verified boot setups for supported hardware.
- Disable unused hardware such as webcams and microphones where possible, and prefer hardware kill switches if your machine has them.
- Do not leave the laptop unattended in a place where a determined person can open it.

### A day in the life

Here is what a disciplined day looks like with this setup.

1. Boot the laptop and unlock the disk. Dom0 comes up with no network.
2. Start `sys-net`, `sys-firewall`, and your gateways. Open the civil qubes for banking and email.
3. For sensitive work, open `sens-web` behind its own gateway. Copy a document from `sens-vault` into it, using `qvm-copy`, confirm the prompt, and work.
4. Receive an unknown PDF. Right-click, open in a disposable. Close it. Nothing remains.
5. Update templates once a week, then restart the qubes that use them.
6. Shut down all persona qubes at the end of the session. Lock or power off the machine.

The habits, not the software, are what protect you. Qubes makes the habits enforceable, which is why it is the closest thing to a serious personal compartmentalization system that ordinary people can actually run.

## Part 5: GrapheneOS, Duress PIN, USB-C Control, and a Phone That Fights Back

Your phone is the most dangerous device you own. It knows where you sleep, who you talk to, what you photograph, and where you were last Tuesday. It is also the device most likely to be lost, stolen, borrowed, or taken from you.

GrapheneOS is a hardened, open-source Android-based operating system for Google Pixel phones. It is the most widely recommended mobile OS for people with a serious threat model, and it is built around a very specific idea: **the phone should resist attack even when the attacker physically holds it.**

A warning on versions: GrapheneOS moves quickly, and features such as the duress PIN, USB-C controls, and auto-reboot have been added or refined across releases. Where I describe a specific setting, confirm its current name and behavior in the official GrapheneOS documentation and release notes.

### Why Pixel, and why GrapheneOS

GrapheneOS runs only on certain Pixel devices. That is a feature, not a limitation. Pixels provide what hardened operating systems need:

- A **Titan M-series security chip** that guards disk encryption keys and enforces rate-limiting of unlock attempts.
- **Verified boot** that lets a third-party OS install its own signing key and still be verified, with the bootloader relocked afterward.
- **Hardware-backed attestation**, so you can later verify the device has not been tampered with.
- **Long support windows** for security updates on recent models.

Buy a recent supported Pixel from a reputable retailer and check the official supported-devices list before you buy, since the list changes. Carrier-locked units can complicate installation. Install using the official web installer, follow the instructions closely, and **relock the bootloader** at the end. An unlocked bootloader undermines the entire model.

### Before first unlock versus after first unlock

This single concept explains most of what matters physically.

When a phone has been powered on but never unlocked since boot, it is in the **Before First Unlock (BFU)** state. Most of the data is encrypted and the keys are not available in memory. Forensic extraction tools have a very hard time against a modern device in this state.

Once you unlock it, the phone enters **After First Unlock (AFU)**. Many keys now sit in memory so apps can work. A phone that is merely *locked* in this state is far more vulnerable than one that has rebooted.

The practical rule: **a reboot is a security feature.** If you sense danger, such as a border queue, a police stop, or a hostile search, restarting the device puts it back into the strongest state. GrapheneOS reinforces this with an **auto-reboot** setting that restarts the device after a chosen period of inactivity. Set it to a short time that you can live with.

### Your lock screen is the front door

Use a **long passphrase**, not a short numeric PIN, as your primary unlock method. The Titan chip rate-limits guessing, but a strong secret is still your best defense.

A few related choices:

- **Biometrics are a tradeoff.** Fingerprint is convenient, and for casual theft it is fine. In many places an authority can compel you to place a finger on a sensor more easily than it can compel you to reveal a passphrase. If you may face that situation, turn biometrics off, or learn how to disable them quickly with lockdown mode before it happens.
- **Use lockdown mode** (available from the power menu) when you need to disable biometrics and notifications on the lock screen until the next full unlock.
- **Scramble the PIN layout** if you must use a PIN, to defeat shoulder-surfing and smudge attacks.
- **Keep notifications off the lock screen.** Previews leak content.

### The duress PIN or password

A **duress PIN or password** is a second secret that, when entered instead of your real one, does not unlock the phone. Instead, it triggers a rapid, irreversible wipe of the device’s data. The idea is simple: if you are being forced to unlock the phone, you can give the wrong secret and make the data unrecoverable.

Three important points, to prevent misunderstanding.

**1. It is a wipe, not a decoy.** It does not open a fake, innocent-looking phone. It destroys the data and makes the device unusable until it is set up again. If an adversary can tell the difference between “wrong password” and “device wiped”, they will know what happened.

**2. It is destructive and irreversible.** Test it only on a spare device, never your daily phone. Keep real, tested, encrypted backups of what matters so that a deliberate or accidental wipe does not destroy your life. Make sure no one else, such as a child, can trigger it by accident, and choose a duress secret that you will not type by habit.

**3. It carries legal and practical risk.** Destroying data in response to a lawful order can be treated as obstruction or tampering with evidence in some jurisdictions. A wipe also tells a hostile party that you had something to hide, which may escalate a situation instead of ending it. The feature is most defensible in situations such as an extortion attempt, a violent theft, or an abusive partner, and much more complicated when a court or police are involved. Understand your local law, and decide your policy *in advance* with a clear head, not in the moment.

Treat the duress feature as one tool among several. For many people, the more important protections are having a strong passphrase, rebooting into BFU, and keeping little sensitive data on the device at all.

### Plausible deniability: what GrapheneOS does and does not offer

GrapheneOS has **no hidden volume**. An adversary examining the phone can see the user profiles that exist. You cannot hide an entire sensitive profile so that nobody knows it is there. Do not rely on a plan whose success depends on your adversary not noticing. Rely on encryption, minimal data, and the wipe option.

### The USB-C port: where physical attacks come in

Plugging a phone into an unknown computer, charger, or cable is a real attack surface. Forensic tools that extract data from seized phones typically rely on the USB port. A malicious public charging station, sometimes called “juice jacking”, can also try to talk to the phone’s data lines.

GrapheneOS gives you a **USB-C port control** setting, found in the security settings. The exact labels may vary by version, but the pattern is a ladder:

- **Fully off:** the port is disabled, so nothing happens when you plug something in.
- **Charging only:** power flows, data does not.
- **Charging only when locked:** the port will not enable data connections while the screen is locked, and new connections are refused until you unlock.
- **Fully on:** normal behavior.

On supported hardware, the restriction is enforced at a low level, which is much stronger than an app-level toggle that malware could flip back.

Recommended habit: keep the port in the **most restrictive mode you can tolerate**, and use “charging only when locked” at minimum. If you often move files by cable, consider “charging only” as the default and switch to full data mode only when you need it. In very high-risk situations, turn the port fully off.

Some supporting habits:

- **Carry your own charger and cable.** Do not plug into charging kiosks, rental-car USB ports, or a stranger’s laptop.
- **Use a USB data blocker** (a small adapter that passes only power) as a cheap second layer when you must use someone else’s port.
- **Be aware that wireless charging exists** as an alternative to cable charging on supported models.
- **Keep your phone updated.** Many known extraction methods are fixed in updates.

### Profiles: separate lives on one phone

GrapheneOS supports multiple **user profiles**. Each profile has its own apps, data, accounts, and encryption, so what happens in one is not visible to another. You can start and stop profiles, and each can have its own lock secret.

A sensible layout:

- **Owner profile:** administration only. Keep it nearly empty. This is the profile that controls the device.
- **Daily profile:** the apps you use every day.
- **Sensitive profile:** research, sources, or a pseudonymous persona. Install a minimal set of apps, and give it a different network setup, such as a Tor client.

Profiles can be fully ended, which clears the profile’s keys from memory and makes its data inaccessible until its secret is entered again. That is a great habit: **end the sensitive profile’s session when you are done**, not just lock the screen.

A profile is not a separate device. Profiles share hardware, so a firmware-level attack or a bug in the isolation could in theory cross them. For the very highest-risk persona, a separate phone is stronger.

### Permissions that matter

GrapheneOS adds controls that stock Android does not offer. The important ones:

- **Network permission toggle:** deny an app internet access entirely. A notes app or a calculator has no reason to touch the network.
- **Sensors permission toggle:** block access to motion sensors, which apps can use for fingerprinting and side channels.
- **Storage Scopes:** let an app see only the folders or files you choose, not your whole storage.
- **Contact Scopes:** give an app access to only certain contacts, or none, instead of the whole address book.
- **Per-app Bluetooth and Wi-Fi behavior,** and timers that switch radios off automatically.

Use them aggressively. Every permission you do not grant cannot be abused later.

### Apps and Google services

- Install apps from reputable sources. GrapheneOS has its own app store for core components and supports installing from F-Droid and others. Prefer open-source apps for sensitive functions.
- GrapheneOS allows an optional **sandboxed Google Play** layer that runs Play services as a regular app with no special privileges. If you need an app that depends on Play, this is far safer than stock Android. Install it in the profile where you need it, not everywhere.
- Avoid giving any profile that matters your real Google account unless you have to.
- **Do not root** the device. Rooting breaks the security model.

### Network and radio hygiene

- Your **SIM and carrier** know your approximate location at all times through cell towers. That cannot be fixed by software. For a persona that must not be located, use a Wi-Fi-only device with no SIM, or accept that the carrier link exists.
- **Wi-Fi MAC addresses are randomized** per network by default. Keep that on.
- **Turn off Bluetooth** when not in use. Use the auto-off timers GrapheneOS provides.
- **Prefer Wi-Fi you trust.** On unknown public networks, use Tor or a VPN for sensitive activity.
- **Airplane mode is not an alibi.** It stops radios, but past location history may already exist.
- Be cautious with **eSIM**: its profile is tied to your carrier account and identity.

### Accounts, messaging, and recovery on a phone

- Use messengers that support **username-based contact** rather than phone-number-based, for personas that must not be linked to a number.
- Set **disappearing messages** where appropriate, knowing that the recipient still has their own copy.
- Use the **Auditor** feature or app to verify your device’s integrity using hardware attestation, ideally with a second device, so you can detect if someone tampered with the phone while you were away.
- Make **encrypted backups** you can restore. Store them away from the phone.

### A setup checklist

1. Buy a supported Pixel from a reputable seller. Verify the bootloader state.
2. Install GrapheneOS using the official installer. Relock the bootloader.
3. Set a long passphrase. Decide on biometrics deliberately.
4. Set auto-reboot to a short interval.
5. Set the USB-C port to charging-only when locked, or stricter.
6. Create profiles: Owner (empty), Daily, Sensitive.
7. Disable network and sensors for apps that do not need them.
8. Configure a duress PIN or password only after reading current documentation, testing on a spare, and confirming your backups work.
9. Set up encrypted backups and test a restore.
10. Update promptly. Every time.

### Common mistakes

- Installing GrapheneOS and then adding the same trackers back through Google Play and a pile of apps.
- Treating a locked phone as safe, when a rebooted one is much safer.
- Leaving the USB port in full data mode out of habit.
- Activating a duress wipe without a tested backup.
- Assuming profiles make a sensitive persona invisible. They separate data, they do not hide existence.
- Carrying the sensitive phone *and* the daily phone together, so cell and Wi-Fi history links them by location and time.

A hardened phone does not make you invisible. It makes you expensive to attack, and it makes the attacks that matter most to ordinary people, such as theft, casual extraction, and cheap forensic tools, a lot less likely to work.

## Part 6: Physical Security, Charging, Borders, Seizure, and Coercion

Software security assumes that the attacker is somewhere else. Physical security deals with the moment they are standing next to you, holding your device, or asking you to unlock it. This is the part of OpSec that most people skip, and it is where many real-world failures happen.

The goal here is not to make you paranoid. It is to make sure that the worst moment of your week does not also become the moment you lose everything.

### The four physical situations

Most physical risks fall into four categories. Each needs a different plan.

1. **Loss or theft.** Someone gets the device by chance. The main defense is strong encryption, a strong lock secret, and remote-independent protections.
2. **Opportunistic access.** A partner, roommate, coworker, or relative touches the device while you are away. The defenses are lock settings, no shared accounts, and no saved logins.
3. **Search or seizure.** An authority or a hostile party takes the device and tries to extract data. The defenses are the BFU state, USB restrictions, and minimal data.
4. **Coercion.** You are pressured, legally or illegally, to unlock or reveal secrets. The defenses are planning, minimal data, and knowing your rights.

### Reduce what can be taken

The most reliable physical defense is also the most boring one: **carry less.**

- Do not keep sensitive data on a device you carry daily if you can avoid it.
- Delete old chats, old photos, and old downloads. Data you do not have cannot be taken or extracted.
- Keep sensitive documents on an offline, encrypted drive at home, not on the phone in your pocket.
- Use disappearing messages for sensitive conversations, and make sure the other person does too.
- Do not sync everything to the cloud. A cloud backup is a second copy that can be requested from a company without ever touching your phone.

Every category of risk gets easier when there is less to lose.

### Charging, cables, and the USB problem

Charging is one of the most underrated attack surfaces, because everyone does it everywhere.

A USB-C port carries both power and data. When you plug into an unknown source, you are trusting it not to attempt a data connection. The risks:

- **Malicious or compromised public chargers**, in airports, cafes, hotels, and cars, that try to pair with your phone.
- **Booby-trapped cables** that look ordinary but include hidden hardware that can inject keystrokes or exfiltrate data.
- **Gifted devices and freebies** such as promotional cables, USB drives, or chargers from an unknown source.
- **Forensic extraction boxes** used on seized phones, which connect through the USB port.

Solid habits:

- **Use your own charger, your own cable, and a wall outlet.** This is the number one rule.
- **Use a power bank** when you need to charge away from home. It does not talk data to anything.
- **Use a USB data blocker** if you must use an unknown port.
- **Set the phone’s USB-C port to charging only when locked, or stricter.** On GrapheneOS you can go further and disable the port entirely when needed.
- **Never plug in a USB stick you found or were given.** This is an old trick and it still works.
- **Buy cables from reputable sources.** Treat a cable like a device, not an accessory.
- **Check what your computer does on USB insertion.** On Qubes, `sys-usb` confines that risk.

### Device hygiene while traveling

- Travel with a **clean device**: a spare laptop or phone with little data, restored from backup at the destination if needed.
- Disable biometrics, power off or reboot the device before crossings and checkpoints.
- Use full-disk encryption on every device, with a strong passphrase.
- Back up what you need and leave the backup somewhere safe, so that losing the device is an inconvenience.
- Avoid public Wi-Fi for sensitive work. If you must, use Tor or a trusted VPN.
- Use a privacy screen filter on a laptop in public.
- Never leave a device in a hotel room or a vehicle without protection. Use tamper-evident methods if the situation warrants.

### Borders and checkpoints

Border rules vary dramatically. In some countries, officials can search devices without suspicion, and refusing to provide a passcode can lead to refusal of entry, detention, or worse. In others, stronger protections exist. Know the rules of every country you will pass through, and talk to a lawyer or a digital rights organization before travel if the stakes are high.

General principles that reduce risk without requiring heroics:

- **Minimize what is on the device you carry.** A device with little on it gives little away.
- **Do not lie to officials.** Lying can be a crime and can turn a bad day into a disaster. It is usually better to decline politely, or to state that you will not unlock, and accept the consequences you have already thought through.
- **Know your citizenship, residency, and status,** because your rights and risks differ for citizens, residents, and visitors.
- **Have a plan for accounts too.** If you are asked to log in to an account, think about whether the data lives in the cloud and whether logging in would expose more than the device.
- **Do not rely on a trick.** Hidden partitions, fake apps, and clever deletions often fail, or can make the situation worse if discovered.

### When someone demands your passcode

There are three very different cases, and they should not be confused.

**Lawful demand from authorities.** Your obligations depend on your jurisdiction. In some places you can be legally compelled to unlock a device. In others, you cannot be compelled to reveal a passphrase, but you may be compelled to provide a biometric. Get legal advice in advance if this is a realistic risk. Do not destroy data after a lawful order without understanding the legal consequences. If you are detained, ask for a lawyer and say as little as possible.

**Criminal coercion.** A mugger, kidnapper, or extortionist demanding access. Your personal safety comes first. A duress wipe or a decoy setup may be a rational choice here, but it should be planned in advance and weighed against the danger of provoking the attacker.

**Abuse and intimate control.** A partner or family member demanding to see your phone. This is a safety issue, not just a technical one. Technical measures help, but they do not replace a plan for getting safe, involving trusted people, and contacting a domestic-violence advocate or hotline in your country. Beware that hidden stalkerware, shared accounts, and location-sharing features can be used against you, and that removing monitoring tools may alert an abuser. If you are in danger, prioritize a safety plan and professional support.

### A coercion plan, written in advance

Do this on a quiet day, not under pressure.

1. **Decide your policy** for each of the three cases above. Write it down.
2. **Decide what you will give up and what you will not.** The answer is allowed to be “I will give up the lock secret to protect my safety.”
3. **Reduce the stakes** so the decision is easier: less data, offline storage, separated personas, a tested backup.
4. **Tell someone.** A trusted person should know your emergency plan, and what to do if you are unreachable. Set up a check-in routine.
5. **Practice.** Test your duress features on a spare device. Test your backup restore. A plan you have never tried is not a plan.
6. **Know the people to call:** a lawyer, a digital security helpline, a local advocate.

Organizations such as Access Now’s Digital Security Helpline and the Electronic Frontier Foundation publish guidance for travelers and for people facing seizure. They are good places to start and to verify what is current.

### Home and workplace

Physical OpSec is also about ordinary spaces.

- **Lock your screens.** Set short auto-lock times, and lock manually when you stand up.
- **Separate devices by trust.** Do not leave your sensitive laptop in a shared space.
- **Be careful with shared computers and shared accounts** at work, school, or home.
- **Check for hidden monitoring** if you have reason to think someone has physical access. Look for unfamiliar apps, unexpected device admin permissions, odd battery drain, and unknown devices on your Wi-Fi.
- **Secure your router.** Change the default admin password, keep firmware updated, and disable remote administration.
- **Cover cameras and mute microphones** on devices you do not trust. A physical cover costs almost nothing.
- **Shred or securely dispose of documents and old devices.** For old drives and phones, encrypt them first and wipe them properly before disposal.

### Tamper evidence

If someone might access your device while you are away, detecting that is valuable.

- Photograph how your laptop looks, including screws and ports, and compare later.
- Use tamper-evident stickers or bags with unique patterns, and store photos of them.
- On GrapheneOS, use the hardware-based attestation feature to verify that your phone’s software has not been altered.
- On supported laptops, use verified-boot or anti-evil-maid tooling.

Tamper evidence cannot stop an attack, but it tells you when to stop trusting a device.

### What to do after a device is taken or lost

If the device is gone, move quickly and calmly.

1. **Assume the device is compromised.** Do not try to be optimistic.
2. **Change passwords** for accounts that were logged in on it, starting with email, because email controls password resets everywhere else.
3. **Revoke sessions and tokens,** including messaging linked devices and app-specific passwords.
4. **Contact your mobile carrier** to lock the SIM, and consider a new number if it was tied to accounts.
5. **Tell the people at risk,** such as contacts who might receive phishing from your account.
6. **Rotate keys,** including any encryption or signing keys that were on the device.
7. **Document what happened** in case you need to report it.

The better your earlier preparation, the shorter this list becomes. That is the purpose of everything in this part: not to prevent every bad day, but to make sure a bad day stays a bad day, and does not become a catastrophe.

## Part 7: Accounts, Communications, Money, Metadata, and Data Brokers

You can own the best laptop and the best phone in the world and still be identified through a recovery email, a delivery address, or a people-search website. This part covers the “paper trail” side of OpSec: the accounts, messages, payments, and public records that describe you whether or not you ever touch a privacy tool.

### Your accounts: the foundation

Most account takeovers and most identity links come through a few weak points. Fix these first.

**Use a password manager.** Every account gets a unique, random password. Reuse is the root cause of most breaches that hurt ordinary people. For compartmentalized personas, keep a separate vault per persona, so that unlocking one does not reveal the others.

**Turn on strong two-factor authentication.** In order of preference: hardware security keys (FIDO2/WebAuthn), then app-based one-time codes, then SMS. SMS is the weakest because phone numbers can be hijacked through SIM swapping. Register at least two hardware keys per important account, and keep one stored safely in a separate place.

**Protect your email above all.** Email is the master key: it receives the reset links for nearly everything else. Give your primary email the strongest password and the strongest second factor you have. Use different email addresses for different contexts, and consider email aliasing services that forward to a real inbox without exposing it.

**Lock down your phone number.** A phone number tied to your accounts is a strong identifier and a SIM-swap target. Contact your carrier and set a port-out PIN or account lock. Where possible, remove your phone number as a recovery option from important accounts, replacing it with a hardware key.

**Review recovery options.** Old recovery emails, old phone numbers, and security questions are often the real weak point. Replace security-question answers with random strings stored in your password manager. Never answer them truthfully.

**Audit connected apps and sessions.** Revoke OAuth permissions you no longer use. Sign out of old devices.

### Email and aliases

An alias is a secondary address that forwards mail to your real inbox. If it leaks or starts getting spam, you disable it without touching your main address.

A practical pattern:

- **Civil email:** your real, stable address for banks, government, and family.
- **One alias per service** for ordinary signups, so you can identify who leaked or sold your address.
- **Separate mailbox per sensitive persona,** with no forwarding to or from your civil inbox.
- **A throwaway address** for one-time sign-ups.

Pick providers that respect privacy, support strong authentication, and fit your jurisdiction. Remember that any email provider can read unencrypted mail. For truly sensitive conversations, email is the wrong tool even with encryption, because the metadata (who, when, subject lines) remains visible.

### Messaging: what encryption does and does not hide

End-to-end encryption protects the *content* of messages from the service and anyone in between. It does not automatically protect:

- **Metadata:** who talked to whom, when, how often, from which IP address.
- **The other end:** the recipient’s device, backups, or screenshots.
- **Your identity,** if the account is tied to your phone number.

When choosing a messenger, ask these questions:

1. Is it end-to-end encrypted by default, for all chats?
2. Is the protocol open and independently reviewed?
3. How much metadata does the service collect?
4. Does it require a phone number, or does it support usernames?
5. Does it support disappearing messages and safe backups?
6. Can the contact list be kept private?

Signal is the most widely recommended option for most people, because its protocol is well reviewed and its metadata collection is minimal. It also supports usernames, so a contact does not need to see your phone number. Other messengers make different tradeoffs, including some that need no phone number or email at all and some that run over Tor. None of them is perfect. Evaluate them against *your* adversary, and verify their current features, since these change.

Good habits for any messenger:

- **Verify safety numbers or keys** with important contacts, in person or by a second channel.
- **Set disappearing messages** for sensitive chats.
- **Lock the app** with a separate PIN or screen lock if the device may be handled by others.
- **Disable cloud backups** of chats, or make sure the backup is itself encrypted with a key only you hold.
- **Do not move sensitive conversations to a less secure channel** because someone asks you to.
- **Do not forward screenshots** of private chats without thinking about what they contain: names, timestamps, and avatars.
- **Assume group chats leak.** The security of a group is the security of its weakest member.

### Metadata: the quiet leak

Content is what you say. Metadata is everything around it, and often tells more.

- **Phone records** show who you call and for how long.
- **Location data** from apps, ad networks, and carriers reveals your home, workplace, and routines. Commercial datasets of precise location history are sold to buyers who then re-identify individuals.
- **Photo EXIF data** can include GPS, device, and time.
- **Document properties** in files, such as author names, software versions, and editing history, can identify you. Documents often carry hidden comments or tracked changes.
- **Web request metadata** such as IP address and time can be logged at many points.

Habits that reduce metadata:

- **Strip metadata** from images and documents before sharing. Many phones and tools can remove location data on export, and dedicated tools can scrub documents.
- **Share screenshots instead of originals** when appropriate, and check them for background details.
- **Turn off precise location** for apps that do not need it, and prefer “only while using”.
- **Reset or disable your advertising ID** on your phone.
- **Think before you post in real time.** A photo posted while you are still at the location reveals where you are now.

### Money and payments

Payments are some of the most durable identity records. Banks, card networks, and payment apps keep detailed records, and these can be subpoenaed or leaked.

For reducing what a stranger could learn about you:

- **Use virtual or single-use card numbers** where your bank or a service supports them. A leak of one number does not expose your real card.
- **Do not use your real name and address** for services that do not require it, when that is legal and permitted by the service.
- **Keep persona finances separate.** A pseudonymous persona should not be paid into the same account that holds your civil identity, unless you have decided that link is acceptable.
- **Be careful with delivery.** Packages carry names and addresses. Use a mail-receiving service or a PO box for deliveries that must not point to your home, and understand local rules about what identification they require.
- **Understand the law about anonymity in payments** in your jurisdiction. Some payment tools offer more privacy than others; some carry legal or compliance burdens of their own. Do not assume that a privacy-focused payment method is risk-free or legal everywhere.

Never do anything illegal in the name of privacy. The point is to avoid exposing yourself to people who would harm you, not to evade legitimate obligations like taxes.

### Data brokers and people-search sites

This is the part that surprises most people. Hundreds of companies collect public records, purchase histories, and online data, assemble profiles, and sell them. In some countries, a stranger can pay a few dollars to get your home address, relatives, phone numbers, and previous addresses.

For anyone facing harassment or stalking, **removing yourself from these sources is one of the highest-return actions available.**

How to approach it:

1. **Search yourself** with your name, city, and phone number on search engines and on major people-search sites. List where you appear.
2. **Submit opt-out requests** to each site. Each has its own process; some require a form, some an email, some ID. Keep records of each request.
3. **Repeat periodically.** Profiles reappear because brokers refresh from other sources. Put a recurring reminder in your calendar.
4. **Consider a removal service** if time is short. These services submit requests on your behalf for a fee. Check their reputation, and understand that they receive your personal data in order to act.
5. **Use search engine tools** that let you request removal of results showing personal contact information or other sensitive data.
6. **Use privacy protections in the law where you live.** Some places give you the right to request deletion or to opt out of the sale of your data. Learn what applies.

Other public sources worth checking:

- **Property and court records,** which may be searchable online. Some jurisdictions allow address confidentiality programs for people at risk.
- **Domain registrations (WHOIS).** Use privacy protection, or register through a proxy, so your home address is not public.
- **Business registrations,** professional licenses, and corporate filings, which often list a personal address.
- **Voter rolls,** which in some places are public.
- **Old accounts,** forum posts, and photos you forgot about.

### Your social media footprint

Social media is the main stage for harassment, and also the largest source of material for it. Review it with the eyes of someone hostile.

- **Audit your profiles.** Search for your own accounts. Delete or lock down the ones you do not use.
- **Review old posts, photos, and bios,** looking for workplaces, schools, neighborhoods, routines, and children’s names.
- **Check tags and mentions.** Others can expose you. Adjust settings so that tags require your approval.
- **Remove location data** from posts and from your profile.
- **Ask friends and family** to avoid posting identifying details about you, and explain why.
- **Lock your friend or follower lists** where the platform permits it, since a list of connections is a map to the people near you.
- **Think about reverse image search.** A profile photo used elsewhere can link accounts instantly. Use unique images for pseudonymous accounts.

### Public speaking and real-name exposure

If you write, speak, or work publicly, some exposure is part of the job. The goal then is **controlled exposure**: the world knows what you decided to share, and nothing else.

- Keep your home address, family details, and daily routines out of public view.
- Use a business address or a mail service for public-facing contact.
- Separate your public professional presence from your private personal accounts, and keep the private accounts locked and under a different name.
- Decide in advance what you will never share, and apply that rule consistently, even when it would be flattering or helpful to do otherwise.

### A small monthly routine

Security decays. A short recurring checklist prevents most of the decay.

- Update devices, apps, and templates.
- Check each persona’s accounts for unfamiliar logins.
- Review app permissions and connected services.
- Search for yourself again, and file removals.
- Test one backup restore.
- Rotate anything that may have leaked.

Fifteen minutes a month is far more effective than a weekend of panic after something goes wrong.

## Part 8: When the Crowd Comes for You: Minimizing Harm from Harassment and Bullying

Everything so far has been preparation. This part is for the moment when preparation meets reality: you are being targeted, mocked, dogpiled, stalked, impersonated, or doxxed, and you need to get through it with as little damage as possible.

A few honest truths first.

- **It is not your fault.** Harassers choose targets for their own reasons. Being visible, being wrong, being right, or simply being nearby is enough.
- **You cannot control what they do. You can control what they can reach, how much it costs you, and how you recover.**
- **Most harassment campaigns burn out.** The crowd’s attention is short. Your job is often to survive the peak with your safety, health, income, and relationships intact.
- **Your wellbeing is part of the security plan,** not a luxury that comes after it.

If you are in immediate physical danger, contact local emergency services first. Everything below assumes you have a safe place to think.

### The harm model: what actually hurts

Harassment causes harm along several separate channels. Knowing which ones are active helps you spend effort where it matters.

| Channel | What it looks like | Primary defense |
| --- | --- | --- |
| **Safety** | Doxxing, stalking, swatting, threats, showing up in person | Remove address and routine data, involve authorities and advocates, tell people nearby |
| **Accounts** | Takeover attempts, SIM swaps, password-reset floods | Hardware keys, carrier locks, unique emails, session review |
| **Reputation** | Smears, impersonation, edited screenshots, false stories | Documentation, calm correction, trusted allies, platform reports |
| **Livelihood** | Contacting employers, clients, schools, or landlords | Warn them early, prepare a short factual statement |
| **Relationships** | Targeting family, friends, partners, children | Lock down their exposure, ask them to stay silent, keep them informed |
| **Mental health** | Constant notifications, fear, rumination, isolation | Reduce exposure, delegate monitoring, sleep, support |

Notice that only some of these are technical. The most damaging ones often are not.

### The first hour: stabilize

When it starts, the temptation is to respond, fight, explain, and check the feed every thirty seconds. Resist it. Do this instead.

1. **Breathe and do not post.** Nothing you write in the first hour will improve your situation, and most of it will be used against you.
2. **Do not delete evidence.** Not your posts, not their messages. Deleting feels good and costs you later.
3. **Tell one trusted person.** Isolation is the harasser’s friend. Choose someone calm and loyal, and ask them to help.
4. **Secure the accounts that matter most:** email first, then phone carrier, then social media, then banking. Change passwords, enable hardware-key or app-based two-factor authentication, and review active sessions.
5. **Lock down privacy settings** on your social accounts: private or protected mode, restricted replies, restricted tagging, hidden follower lists. You can reopen them later.
6. **Tell your phone carrier** to add a port-out PIN and a note not to change the account without in-person verification, to defeat SIM swapping.
7. **Freeze or monitor your credit** where that is possible in your country, if financial identity is at risk.

These steps take about an hour and cover the most common serious harms.

### Document everything, safely

Evidence is your most valuable asset. It supports platform reports, employer conversations, legal action, and police reports.

- **Capture screenshots** that include the full page, the username, the URL, and the date and time. A cropped image is easier to dismiss.
- **Save the original links and, if possible, archive the pages** using a trusted archiving method.
- **Download messages and emails in their original form,** including headers where possible.
- **Keep a log:** a simple dated list of what happened, who, where, and what you did. Write it in a calm, factual tone. A log is much stronger than a memory.
- **Store the evidence in a place the harasser cannot reach:** an encrypted folder, an offline drive, a trusted friend’s secure storage. Not only in a social media account they might take over.
- **Back it up** in two places.

An important practice: **delegate the viewing.** Looking at hateful content again and again damages you. If you can, ask a trusted friend to read, screenshot, and log the abusive material, so you only see a sanitized summary. Many support organizations describe this as having a “monitor” or “ally”.

### Do not feed it

Most harassers want a reaction. The usual advice, “do not feed the trolls”, is not about passivity. It is about denying them the attention that fuels the campaign.

- **Do not reply in anger,** and do not argue with the crowd. Every reply creates a new screenshot, a new quote-post, a new angle.
- **Do not threaten, doxx, or retaliate,** even if it is tempting and even if they started it. It converts you from victim to participant, and it can create legal trouble for you.
- **Do not try to unmask the harasser using hacking, deception, or illegal methods.** It can backfire badly and is often a crime. If identification matters, let a lawyer or the police pursue it through proper channels.
- **Consider a single, short, calm statement** only if staying silent is causing real harm, such as to correct a false claim that affects your job. Then stop. Do not keep updating it in the middle of the storm.
- **Use the “grey rock” approach** with individuals you must interact with: dull, brief, unemotional replies that give nothing to feed on.

Sometimes engaging helps, especially in small communities where a clear statement can end rumors. Use judgment, and prefer silence in doubt.

### Platform tools: use them early

Platforms are imperfect, but their tools are far better used early than late.

- **Block and mute liberally.** Blocking is not weakness. It is housekeeping.
- **Limit who can reply, tag, message, or find you.**
- **Use shared block lists or moderation filters** where available, and keyword filters for slurs, your name, and your address.
- **Report systematically.** Use the specific category (doxxing, impersonation, threats, non-consensual imagery) and attach your evidence. A short factual report is more effective than an emotional one.
- **Ask allies to report too,** each filing a clean report instead of piling on with commentary.
- **Use the platform’s escalation routes** for threats, impersonation, and private information. Some have dedicated forms, and some have trusted-partner channels for organizations that support victims.
- **Consider deactivating or going dark temporarily.** It is not surrender. It is a tactical retreat that reduces your exposure while the peak passes. Check what “deactivate” and “delete” actually do on each platform, and whether doing so destroys evidence you want.

### If you have been doxxed

Doxxing means your private information, such as your address, phone number, workplace, or family details, has been published to harm you. It is one of the most serious forms of harassment, because it turns online hostility into physical risk.

1. **Assess your safety.** If you are at risk of harm, contact emergency services, and consider staying with a trusted person.
2. **Report the posts** to every platform where the information appears, using the doxxing or private-information category. Ask allies to do the same.
3. **Contact search engines** to request removal of results containing your personal information.
4. **Contact data brokers** and people-search sites to remove your listings. See Part 7.
5. **Notify the people at risk:** family, housemates, and close neighbors, so nobody is surprised by a stranger at the door.
6. **Notify your employer, school, or landlord** before the harassers do, with a short, factual explanation.
7. **Talk to the police** and give them your evidence log. A police report number can also support platform requests and later legal action.
8. **Consider your housing.** If the address is widely published and the threat is serious, temporary relocation, even for a few days, can be the most effective security measure. Some places offer address confidentiality programs.
9. **Change what can be changed:** phone number, email addresses, delivery habits, routes and routines.
10. **Seek legal advice** about the laws in your jurisdiction. Some places have specific criminal and civil remedies for doxxing and for malicious publication of private information.

### Swatting and false reports

Swatting is the act of making a false emergency report to send armed police to someone’s home. It is dangerous and sometimes deadly.

A reasonable precaution if you are a likely target: contact your local police department’s non-emergency line in advance, explain that you are being harassed and may be targeted with false reports, and ask whether they can note your address. Policies vary, and a note is not a guarantee. Inform housemates and neighbors, and know what to do if officers arrive: stay calm, keep your hands visible, follow instructions, and have a lawyer’s contact ready.

### Impersonation and fake accounts

- **Report fake accounts** to the platform using the impersonation category, and provide proof of identity if requested.
- **Warn your audience** in a short pinned message that the account is fake, with the real handle clearly stated.
- **Search for variations** of your name and photos to find copies.
- **Register your real handle and name** on major platforms, even if you do not use them, to prevent squatting.
- **Verify through a channel the harasser cannot fake,** such as your own website or a trusted organization.

### Intimate image abuse and deepfakes

If someone shares, or threatens to share, intimate images of you, or creates fake images of you, the harm can be severe. It is also a crime in a growing number of jurisdictions.

- **You are not at fault,** whether or not you originally shared an image.
- **Do not engage with threats or pay extortion demands.** Payment often leads to more demands. Preserve the messages as evidence.
- **Use removal services built for this.** StopNCII.org lets adults create a hash of an image so participating platforms can block matching uploads without the image leaving your device. For people under 18, NCMEC’s Take It Down service offers a similar mechanism. The Cyber Civil Rights Initiative runs a helpline for victims.
- **Report to the platforms** using their non-consensual imagery categories, and ask search engines to remove the results.
- **Seek legal advice and consider a police report,** especially if the person is known to you.

### Protect your people

Harassers often go after families, partners, friends, and employers because they are easier targets and because it hurts.

- **Warn them early,** with a short, calm explanation and specific asks: lock down social accounts, do not engage, do not respond to strangers, report unusual contact.
- **Ask them to tighten their privacy settings,** and to avoid posting about you for a while.
- **Help them document** anything directed at them.
- **Give your employer or school a short brief:** what is happening, what you are doing about it, who to direct questions to, and what not to say. Provide a single point of contact, so staff do not improvise under pressure.
- **Do not make them manage your feelings.** Have a separate support structure for that, such as a friend, counselor, or support group.

### Reputation: act calmly, build slowly

Harassment campaigns often aim to define you in the public eye. Your counter-strategy is to be boringly credible.

- **Prepare a short factual statement** you can send to the few people who need to hear it: employer, clients, key colleagues. State what is true, avoid attacking the other side, and offer to answer questions privately.
- **Do not try to win the whole internet.** Focus on the people whose opinion materially affects your life.
- **Lean on allies,** but ask them to stay calm and factual, and not to escalate on your behalf.
- **Keep producing your ordinary work** when you can. Consistent, normal behavior is the best long-term rebuttal.
- **Expect a long tail.** Old content resurfaces. A plan for how you will respond to a question from a future employer, calmly and in one paragraph, is worth writing down now.

### Legal and institutional options

The law is slow and imperfect, but it can matter, especially for threats, stalking, doxxing, extortion, and non-consensual imagery.

- **Report threats and stalking to the police,** and ask for a report number. Bring your evidence log.
- **Consider a lawyer.** Some offer free consultations, and some nonprofits support victims of online abuse.
- **Look into protective orders** where applicable.
- **Send a formal cease-and-desist** only on legal advice, since it can sometimes inflame things.
- **Use workplace or school processes** if the harasser is a colleague or student. Written complaints create records and obligations.
- **Know that the legal landscape differs** by country and by state. Some places treat online harassment seriously, and others barely at all.

Support organizations worth knowing, among others: Access Now’s Digital Security Helpline for at-risk civil society, the Cyber Civil Rights Initiative for intimate image abuse, PEN America’s Online Harassment Field Manual for practical guidance, and local domestic violence and victim-support organizations. Check which of them operate in your country, and confirm current contact details before you rely on them.

### Bullying specifically: when it is people you know

Sometimes the harasser is not a stranger. It is a classmate, a coworker, a former friend, or an ex. This changes the strategy in a few ways.

- **Institutions can act.** Schools and employers have codes of conduct, and the person you report to may have real power. Put your complaint in writing, and keep copies.
- **Boundaries can be explicit.** A short, firm, written message saying “do not contact me” creates a clear record. Do not argue it.
- **They know more about you,** which raises the account-security stakes. Change passwords, revoke shared access, and check for stalkerware or location sharing set up earlier, such as shared family locations, shared cloud accounts, and old Wi-Fi.
- **Pull your social graph away from them.** Review mutual contacts and consider who might be passing along information.
- **If you are a minor, or support one,** involve a trusted adult, the school, and, when threats or sexual content are involved, the police. Do not handle it alone.

### Protect your mind

This is not a soft add-on. A harassment campaign targets your attention, sleep, and sense of safety. If those collapse, every other part of your plan does too.

- **Limit your exposure.** Mute notifications. Turn off your phone for set hours. Check the feed at fixed times, or not at all.
- **Hand over monitoring** to a trusted person for a defined period, and agree on what they should interrupt you for, such as credible threats.
- **Protect sleep, food, and movement.** They are boring and they work.
- **Stay connected to people** who are on your side. Isolation makes everything worse.
- **Seek professional support** if you feel unsafe, overwhelmed, or hopeless. A counselor with experience in online abuse or trauma can help, and so can a peer support group. If you ever feel you might harm yourself, contact local emergency services or a crisis line in your country right away. You do not have to carry this alone.
- **Remember the shape of a storm.** Attention spikes and then falls. It is hard to believe in the middle, but it is how most campaigns end.

### After the storm

When the peak has passed, use the quiet.

1. **Review what worked and what failed.** Update your threat model.
2. **Finish the cleanup:** data-broker removals, account audits, privacy settings, deleted old content.
3. **Thank the people who helped.**
4. **Decide how you want to show up online going forward:** the same, quieter, pseudonymous, or somewhere else. All of these are legitimate.
5. **Put your monthly routine in place** from Part 7, so the next time is smaller.

Being targeted does not make you weak, and surviving it does not require perfection. It requires a plan, a small team, and the patience to let attention move on.

## Part 9: Common Mistakes, Checklists, and a Sane Way to Start

By now you have seen a lot of tools. Here is the compression: the mistakes that cause most real failures, a staged plan you can actually follow, and some closing thoughts on keeping this sustainable.

### The ten mistakes that cause most failures

1. **Buying tools before defining the threat.** A complex setup aimed at the wrong adversary wastes effort and still leaves the real gap open.
2. **Reusing identifiers.** Usernames, emails, phone numbers, profile photos, and writing quirks link personas faster than any technical attack.
3. **Crossing the streams once.** Logging into a sensitive account from the wrong browser or network “just this once” is how most burns happen.
4. **Trusting a locked phone.** A device that has been unlocked since boot is far more exposed than one that was just restarted.
5. **Forgetting the cloud.** Backups, photo sync, and account history are second copies of your life, held by someone else.
6. **Weak email security.** If your email falls, everything falls.
7. **Ignoring data brokers and public records.** Your home address is probably one search away, and tools do not fix that.
8. **Telling too many people.** Every person who knows two of your identities is a possible link.
9. **Building a setup you cannot maintain.** A sophisticated system abandoned in a month is worse than a simple one used for years.
10. **Skipping backups and rehearsals.** A wipe, a lost key, or a failed update becomes a disaster when you have never tested recovery.

### A staged plan

Do not try to do all of this at once. Work through stages, and stop at the one that matches your threat model.

**Stage 1: the weekend baseline (a few hours)**

- Install a password manager and change your most important passwords, starting with email.
- Turn on hardware-key or app-based two-factor authentication for email, banking, and your main social accounts.
- Enable full-disk encryption and automatic updates on every device.
- Add a port-out PIN or lock at your mobile carrier.
- Lock down social media privacy settings and remove location data from your profiles.
- Search for yourself and note where your personal information appears.

**Stage 2: the cleanup month**

- Submit opt-out requests to data brokers and people-search sites. Set a recurring reminder.
- Create separate email addresses or aliases for different contexts.
- Audit old accounts and delete the ones you do not use.
- Strip metadata before sharing photos and documents.
- Review the apps and connected services on your phone and your accounts.
- Write down your threat model, your red lines, and your emergency contacts.

**Stage 3: the hardened devices (a few weekends)**

- Move to a hardened phone setup such as GrapheneOS on a supported Pixel, if your threat model warrants it. Set a strong passphrase, short auto-reboot, and a restrictive USB-C port mode.
- Create separate profiles for daily and sensitive use.
- Set up encrypted backups and test a restore.
- Learn to use Tor Browser properly. Use bridges if you need them.
- Try Tails on a USB stick for clean, temporary sessions.

**Stage 4: compartmentalization**

- Move to Qubes OS on a dedicated, supported laptop if you manage multiple identities or handle untrusted files regularly.
- Build the persona layout: separate qubes, separate network paths, a vault with no network, disposable qubes for untrusted files.
- Clone Whonix gateways per persona. Review your qrexec policies.
- Automate your configuration with Salt, so you can rebuild it.

**Stage 5: operations**

- Write down your coercion and loss plans, including who to call and what you will and will not do.
- Establish a check-in routine with a trusted person.
- Run your monthly maintenance routine.
- Revisit your threat model every six months, or after any major life change.

### Master checklist

**Identity**

- [ ] Threat model written down, including red lines
- [ ] Separate usernames, emails, and photos per persona
- [ ] No phone number linked to pseudonymous accounts
- [ ] Photos and documents stripped of metadata
- [ ] Persona contact lists kept separate

**Network**

- [ ] Tor Browser used correctly for sensitive browsing
- [ ] Bridges configured where Tor use should not be visible
- [ ] One persona, one network path
- [ ] VPN used only with a specific purpose and a trusted provider

**Devices**

- [ ] Full-disk encryption on every device
- [ ] Strong passphrases, biometrics decided deliberately
- [ ] Phone hardened, with auto-reboot and restricted USB-C port
- [ ] Separate profiles or devices for sensitive use
- [ ] Qubes or equivalent compartments for multiple personas
- [ ] Dom0 kept clean: no browsing, no untrusted files, no network

**Accounts**

- [ ] Password manager, unique passwords everywhere
- [ ] Hardware keys on critical accounts, with a backup key
- [ ] Email secured above everything else
- [ ] Carrier port-out lock and PIN
- [ ] Recovery options reviewed and hardened

**Physical**

- [ ] Own charger and cable, no unknown USB ports or drives
- [ ] Travel device or minimized data when crossing borders
- [ ] Coercion plan written and discussed with a trusted person
- [ ] Tamper evidence for devices left unattended
- [ ] Backups tested and stored separately

**Exposure**

- [ ] Data-broker removals done and scheduled
- [ ] Public records and domain registrations reviewed
- [ ] Social media audited with a hostile eye
- [ ] Family and friends briefed on what not to post

**Harassment readiness**

- [ ] Evidence-logging method decided in advance
- [ ] Trusted “monitor” or ally identified
- [ ] Support organizations bookmarked
- [ ] Short factual statement drafted for employer or close contacts
- [ ] Plan for temporary relocation if an address is published

### Keeping it sustainable

OpSec fails more often from burnout than from technical weakness. A few principles keep it livable.

- **Automate what you can.** Auto-updates, password managers, and scheduled reminders replace willpower.
- **Make the secure path the easy path.** If a safe habit is awkward, you will drop it under stress. Adjust the setup until it is not.
- **Review, do not obsess.** A monthly check is enough. Constant checking is a symptom, not a defense.
- **Do not let it replace your life.** The purpose of security is to let you speak, work, travel, and love people with less fear. If your setup makes you miserable, change the setup.
- **Stay humble.** Tools change, and so do adversaries. Follow the Tor Project, the GrapheneOS and Qubes project announcements, and reputable digital-security organizations, and update your practice.
- **Share carefully.** The best thing you can do for people around you is help them reach Stage 1. A community with decent baseline security is much harder to harass than a few hardened individuals in a weak network.

### Where to keep learning

The following are good starting points. Verify each, since sites, guides, and recommendations change.

- The Electronic Frontier Foundation’s Surveillance Self-Defense guides
- The Tor Project’s documentation and support pages
- The official GrapheneOS website, usage guide, and release notes
- The Qubes OS documentation and security bulletins
- Access Now’s Digital Security Helpline
- PEN America’s Online Harassment Field Manual
- The Cyber Civil Rights Initiative and StopNCII.org for intimate image abuse
- Local digital-rights and victim-support organizations in your country

### Final thoughts

The people who hurt others online are usually not brilliant. They are patient, motivated, and willing to look through a thousand small details until one connects. The defense is not brilliance either. It is a long list of small, boring choices that leave them with nothing to connect.

You do not need to be invisible. You need to be **hard to find, hard to link, hard to pressure, and quick to recover.** Choose the stage that fits your life, build it carefully, practice it, and review it often.

And if you are in the middle of a storm right now: you are more resilient than it feels. Lock down the essentials, tell someone you trust, document calmly, protect your sleep, and let the crowd’s attention move on. It almost always does.

*This article is general educational material, not legal advice or professional security consulting. Laws and software change. Verify current documentation, and consult qualified professionals if your situation is serious.*
