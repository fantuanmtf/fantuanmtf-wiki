# Names Without Masters: DNS, DHTs, Onion Addresses and I2P Naming

2026年12月23日 · @EV

## 1. What a name has to do

Every network has to answer one question before it can do anything useful: when a person says where they want to go, how does the machine know what they mean? The answer looks like a convenience feature. In practice it is a system of power. Whoever controls the mapping from a name to a destination can redirect you, impersonate someone to you, watch what you ask for, or make a place disappear without touching the server that hosts it.

This article follows that question through four very different answers. The Domain Name System (DNS) is the one almost everyone uses. It is a hierarchy of delegated authority, fast and friendly, with a chain of organisations standing behind every name. Distributed hash tables (DHTs) remove the hierarchy and spread a lookup table across thousands of strangers. Tor onion services turn the name itself into a public key, so that no authority is needed to say who owns it, and then use a DHT to say how to reach it. I2P does something similar at the lower layer, but adds a deliberately local, subscription-based address book on top, with community registries that hand out short `.i2p` names on a first come, first served basis.

### Three properties that pull against each other

In 2001, Zooko Wilcox-O’Hearn observed that naming systems struggle to offer three things at once. A name should be **human-meaningful**, so that a person can remember it, say it aloud and type it. It should be **secure**, meaning that it resolves to the intended target and an attacker cannot quietly substitute another. And it should be **decentralised**, meaning that no single party gets to decide what it means. The observation became known as Zooko’s triangle. It was never a theorem, and blockchain naming systems later claimed to square it, at the price of a global ledger, fees and land-grabbing. As a tool for thinking, though, it remains the best map of the territory.

DNS chooses meaningful names and obtains a degree of security by trusting a hierarchy. An onion address chooses security and decentralisation and gives up meaning almost entirely: it is a long string of letters and digits that nobody memorises. I2P’s address book keeps meaningful names and decentralisation by giving up global uniqueness. Two people may legitimately hold different destinations under the same `.i2p` name, and the software considers this normal rather than broken.

### Names, addresses and routes

It helps to separate three things that everyday speech blurs together. A **name** is what a human uses. An **identifier** is what the protocol treats as the true identity of the target. A **locator** is the information needed to send packets there right now.

On the ordinary web, `example.com` is the name, an IP address is the locator, and there is no durable identifier at all beyond the name itself. A TLS certificate bolts one on after the fact, by having a certificate authority vouch that a key belongs to the name. In an anonymity network the arrangement is reversed. The identifier is a public key, which never needs anybody’s permission to exist. The locator is a short-lived list of introduction points or tunnel gateways, signed by that key and published somewhere others can find it. The human name, if there is one, is an optional layer on top.

This separation explains most of the design decisions in the chapters that follow. When a system publishes locators, it needs a database, and the database needs to resist both censorship and surveillance. When a system uses keys as identifiers, it can accept that database from untrusted machines, because a forged record fails its signature check. When a system wants names people can remember, somebody has to decide who gets which one, and that decision cannot be made by mathematics alone.

### What this article assumes about adversaries

Throughout, four kinds of adversary matter. An **off-path attacker** can send forged packets but cannot see yours. An **on-path observer**, such as a local network operator or an internet provider, can read and modify whatever is not protected. A **malicious participant** runs servers inside the system itself: a resolver, a DHT node, a floodfill router or a name registry. Finally, an **authority** can compel an operator to change or remove records through law or pressure.

No naming design defeats all four equally well. The useful question is never whether a system is secure in the abstract. It is which of these parties you are forced to trust, what exactly they can do if they betray you, and whether you would notice.

## 2. DNS: a hierarchy of delegated authority

Before DNS, the mapping from host names to addresses on the early internet lived in a single text file, `HOSTS.TXT`, maintained at the Stanford Research Institute. Administrators emailed changes, and everybody else downloaded the latest copy. It worked while the network was small. As the number of hosts grew, the file grew, the download traffic grew, and name collisions became a constant nuisance. Paul Mockapetris designed the Domain Name System in 1983, and the version still in use was set out in [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034) and [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035) in 1987. Keep that text file in mind. I2P revives the idea, with cryptography and without a central editor.

### The tree

DNS names form a tree. The root sits at the top and is written as an empty label, which is why a fully qualified name technically ends in a dot: `www.example.com.`. Below the root are top-level domains such as `com`, `org`, `uk` or `dev`. Below those are the names that organisations and individuals register, and below those, whatever their holders choose to create.

Each label may be up to 63 octets, and a whole name up to 255 octets. Comparison is case-insensitive for ASCII letters. Non-ASCII names are carried by an encoding called Punycode, which turns a label into an ASCII string beginning with `xn--`. That design kept the wire protocol unchanged, and it also opened the door to homograph attacks, in which characters from one alphabet imitate characters from another.

The crucial idea is **delegation**. The root does not know the address of `www.example.com`. It knows only which servers are responsible for `com`. Those servers know only which servers are responsible for `example.com`. The last set holds the actual records. Each piece of the tree that is administered as a unit is called a **zone**, and a zone can hand any subtree to someone else by publishing name server records that point at them.

### Four roles

A lookup involves four kinds of software, and confusing them causes most misunderstandings about DNS privacy.

| Role | What it does | What it learns |
| --- | --- | --- |
| Stub resolver | Lives in your operating system or browser and asks a recursive resolver for a complete answer | Your own queries |
| Recursive resolver | Walks the tree on your behalf and caches what it finds | Your IP address and every name you ask for |
| Root and TLD servers | Refer the resolver one level further down | The resolver’s address and part or all of the name |
| Authoritative server | Holds the real records for a zone | Which resolvers ask about its names |

The recursive resolver is the important one. It is usually run by your internet provider, by your employer, or by a large public service. It sees the whole of your browsing as a list of names, with timestamps.

### A lookup, step by step

Suppose your machine needs the IPv4 address of `www.example.com` and nothing is cached anywhere.

1. The stub sends a query to its configured recursive resolver, with the “recursion desired” flag set.
2. The resolver contacts one of the root servers, whose addresses it already has in a built-in hints file.
3. The root replies with a **referral**: the names of the `com` name servers, plus “glue” records giving their addresses.
4. The resolver asks a `com` server, which refers it to the name servers for `example.com`.
5. The resolver asks an authoritative server for `example.com`, which returns the address record with the “authoritative answer” flag set.
6. The resolver caches every step and returns the final answer to the stub.

Glue exists to break a circularity. If the name server for `example.com` is `ns1.example.com`, you cannot look up its address without already having reached `example.com`. The parent zone therefore carries the address alongside the delegation.

There are 13 named root server identities, lettered A to M. This does not mean there are 13 machines. Each identity is served from many sites around the world using **anycast**: the same IP address is announced from many places, and routing delivers each query to a nearby instance. Anycast gives the root enormous capacity against flooding and keeps latency low.

### Records

A DNS zone is a set of resource records. Each has an owner name, a type, a class, a time to live (TTL) and data. The types that matter most are these.

| Type | Meaning |
| --- | --- |
| `A` / `AAAA` | IPv4 or IPv6 address |
| `NS` | Delegation to a name server |
| `SOA` | Start of authority: zone serial number and timing parameters |
| `CNAME` | This name is an alias for another name |
| `MX` | Mail exchanger for the domain |
| `TXT` | Free text, now used heavily for email policy and ownership proofs |
| `SRV` | Host and port for a named service |
| `SVCB` / `HTTPS` | Connection parameters for a service, defined in [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460) |
| `CAA` | Which certificate authorities may issue for the name |
| `DS`, `DNSKEY`, `RRSIG`, `NSEC`, `NSEC3` | The DNSSEC machinery |

Two details regularly trip people up. A `CNAME` cannot coexist with other records at the same name, which is why the apex of a zone, `example.com` itself, cannot be a plain alias. And reverse lookups, from address to name, use a separate part of the tree under `in-addr.arpa` and `ip6.arpa`, controlled by whoever holds the address block and not by the domain owner.

### Caching and time

DNS survives its own popularity because of caching. The TTL on each record tells a resolver how long it may reuse the answer. A long TTL reduces load and lets a name keep working through a short outage of the authoritative servers. A short TTL allows rapid failover and load balancing. Negative answers are cached too, according to values in the zone’s `SOA` record, so a typo does not hammer the authoritative servers.

The common phrase “DNS propagation” is misleading. Nothing is pushed outward. Old answers simply remain in caches until their TTL expires. An operator planning a migration lowers the TTL a day or two beforehand, makes the change, and raises it again afterwards.

### On the wire

A classic DNS message has a 12-byte header followed by four sections: question, answer, authority and additional. It was designed for UDP with a 512-byte limit, falling back to TCP when a response was truncated. The EDNS(0) extension, in [RFC 6891](https://www.rfc-editor.org/rfc/rfc6891), lets the two sides negotiate larger messages and carry extra options. It is what made DNSSEC’s bulky signatures practical.

The original protocol has no authentication at all. A resolver accepts a reply if it arrives from the expected address and port and carries the matching 16-bit transaction identifier. An off-path attacker who guesses those values can inject a false answer, which is then cached and served to every user of that resolver. In 2008, Dan Kaminsky showed how to make this **cache poisoning** practical by triggering many lookups for random, nonexistent subdomains, each one a fresh chance to guess, with forged delegation data riding along. The emergency response was to randomise source ports as well as transaction identifiers. That made guessing far harder without making forgery impossible in principle.

### Who actually owns a domain

The technical tree is mirrored by a commercial and political one. ICANN coordinates the root zone. A **registry** operates each top-level domain. **Registrars** sell registrations to the public, and the **registrant** is the customer. You do not own a domain in the way you own an object. You hold a renewable entry in a registry’s database, governed by contract, and ultimately by the courts of the places where the registry and registrar operate.

That arrangement has real benefits. A stolen domain can often be recovered. A lost password is not the end of a business. Trademark disputes have a procedure. It also means that a name can be suspended, transferred or seized without any cooperation from the person who uses it. Country-code domains are subject to their national authorities, and generic domains to the jurisdiction of their operators. Law enforcement agencies routinely take over domains and replace websites with notices. Whether that is protection or censorship depends on the case, but the capability is the same in both.

### Watching a resolution happen

The quickest way to make the tree concrete is to walk it yourself. The `dig` tool, shipped with most Unix-like systems, can imitate a recursive resolver.

```bash
dig +trace www.example.com A
```

The output shows the chain in order. First come the `NS` records for the root. Then a root server answers with the delegation for `com`, a `com` server answers with the delegation for the domain, and an authoritative server finally returns the address. Each block ends with a line naming which server replied and how long it took. If you run it on a network that intercepts DNS, the trace often looks strange or fails, which is itself a useful diagnostic.

A few flags in ordinary `dig` output are worth learning to read. `qr` marks a response. `aa` means the answering server is authoritative for the name. `rd` and `ra` mean that recursion was desired and is available. `ad` means the resolver claims to have validated the data with DNSSEC, a claim that is only as trustworthy as your path to that resolver. The status field distinguishes `NOERROR` from `NXDOMAIN`, meaning the name does not exist, and from `SERVFAIL`, which frequently signals a broken delegation or a failed validation.

Note also the difference between a name that does not exist and a name that exists but has no record of the requested type. The second returns `NOERROR` with an empty answer section. Software that treats the two alike will produce confusing failures, especially with IPv6 lookups.

### Delegation in practice

Running a domain means keeping two views of it consistent. The parent zone holds the `NS` records, any glue and the `DS` record. These are changed through your registrar. The child zone holds its own `NS` records and everything else, changed at your DNS host. When the two disagree, the result is a **lame delegation**: resolvers are sent to servers that do not answer for the zone, and the symptoms come and go depending on what each resolver has cached.

Good practice is to run authoritative servers in at least two separate networks. Many large outages have come from placing every name server behind one provider, one data centre or one routing announcement. Secondary servers copy the zone from a primary using zone transfers, triggered by notifications and checked against the serial number in the `SOA` record. Transfers should be restricted and authenticated, since an open transfer hands a full inventory of your hosts to anyone who asks.

Delegation also creates a class of security problem that has nothing to do with cryptography. A `CNAME` or `NS` record that points at a service you no longer rent can be claimed by whoever rents it next. This **dangling record** lets a stranger publish content under your name, often with a valid certificate. The remedy is dull and effective: remove DNS records before releasing the resources they point to.

### Split views and private names

The same name need not resolve the same way everywhere. Organisations commonly run **split-horizon** DNS, in which internal clients receive private addresses and outsiders receive public ones or nothing at all. Home routers and virtual private networks do something similar. It is useful, and it is a frequent source of leaks: when a laptop leaves the office or a tunnel drops, queries for internal names go to whatever resolver is now configured, announcing those names to a stranger. The same mechanism is why a `.onion` or `.i2p` address typed into an ordinary browser may be sent to your provider before the browser gives up.

### Certificates, the other half of the name

On the modern web a DNS answer is rarely the end of authentication. After connecting, the browser demands a TLS certificate for the name, signed by a certificate authority it trusts. Most authorities verify control of a domain by asking the applicant to publish a particular DNS record or to serve a particular file from the address the name resolves to.

This gives the web a second check, but the check rests on the first. Whoever controls the zone, or can reliably forge answers to an authority, can obtain a valid certificate. Authorities reduce the risk by validating from several network vantage points. **Certificate Transparency** requires certificates to be recorded in public append-only logs, so that a domain owner can notice one that they never requested. `CAA` records narrow which authorities may issue at all. None of these stops the legitimate controller of a zone, including one who obtained control through a court order, from getting a certificate. They make quiet abuse visible, which is valuable and is not the same as making it impossible.

It is worth comparing this with a self-authenticating address. The web needs a resolver, a registry, a certificate authority and transparency logs to establish that a key belongs to a name. An onion service needs none of them, because the name is the key. What the web gets for all that machinery is a name a person can say over the telephone, and the ability to replace the key on a Tuesday afternoon without telling anyone.

## 3. DNS under pressure: integrity, privacy and censorship

The original design assumed a cooperative network. Almost everything added since has been an attempt to remove one part of that assumption without breaking the billions of devices that already speak the old protocol. The result is a stack of extensions, each of which solves one problem and is often mistaken for solving several.

### DNSSEC: signed answers

The DNS Security Extensions, specified in [RFC 4033](https://www.rfc-editor.org/rfc/rfc4033) and its companions, let a zone sign its records. A resolver that validates can tell whether the data it received is what the zone owner published.

Each signed zone publishes its public keys in `DNSKEY` records and attaches an `RRSIG` signature to each set of records. The parent zone publishes a `DS` record containing a hash of the child’s key. That link lets a validator walk a **chain of trust**: it starts with the root’s public key, which is configured in advance as the trust anchor, verifies the `DS` record for `com`, then the key for `com`, then the `DS` record for `example.com`, and so on to the answer.

Zones usually separate two keys. The Key Signing Key (KSK) signs the zone’s key set and is referenced by the parent. The Zone Signing Key (ZSK) signs everything else and can be rotated without involving the parent. Changing the root’s KSK is delicate, because every validating resolver in the world has to learn the new anchor first. The root’s newest key, identified by key tag 38696, [began signing on 11 October 2026](https://www.iana.org/news/2026/root-zone-begins-using-new-ksk-2026). It was only the second such change in the root’s history, after the one in 2018. The retired key is [scheduled for revocation and removal in 2027](https://www.iana.org/dnssec/files).

Proving that a name does not exist needs special care. A server cannot sign every possible missing name in advance. `NSEC` records solve this by signing statements of the form “there is nothing between this name and that one”. The side effect is that anyone can walk the chain and list the whole zone. `NSEC3`, in [RFC 5155](https://www.rfc-editor.org/rfc/rfc5155), replaces names with salted hashes, which raises the cost of enumeration but does not prevent an offline dictionary attack on predictable names.

It is just as important to state what DNSSEC does not do. It provides **no confidentiality**: every query and answer remains readable. It does not protect the path between your stub and the resolver unless the stub validates for itself. It does nothing against a registrar, registry or government that changes the records legitimately, from the protocol’s point of view, because the new data will be signed correctly. And deployment remains partial, since a broken signature makes a domain vanish for validating users, which discourages cautious operators.

### Encrypting the path to the resolver

A second family of extensions protects queries in transit between you and your resolver.

| Protocol | Specification | Transport | Character |
| --- | --- | --- | --- |
| DNS over TLS (DoT) | [RFC 7858](https://www.rfc-editor.org/rfc/rfc7858) | TLS on port 853 | Easy to identify and therefore easy to block |
| DNS over HTTPS (DoH) | [RFC 8484](https://www.rfc-editor.org/rfc/rfc8484) | HTTPS on port 443 | Blends with web traffic |
| DNS over QUIC (DoQ) | [RFC 9250](https://www.rfc-editor.org/rfc/rfc9250) | QUIC on port 853 | Avoids TCP head-of-line blocking |
| Oblivious DoH (ODoH) | [RFC 9230](https://www.rfc-editor.org/rfc/rfc9230) | HTTPS through a proxy | Splits who you are from what you ask |

Encryption changes who can watch, not whether anyone can. With DoH, your internet provider no longer reads your queries, but the resolver operator still reads all of them. Choosing a large public resolver moves trust from one company to another, and concentrates the browsing histories of many people in few places. Oblivious DoH addresses this by sending an encrypted query through a proxy: the proxy knows your address but not the question, and the target knows the question but not your address. The protection holds only while the two are not colluding.

On the other side of the resolver, **QNAME minimisation** ([RFC 9156](https://www.rfc-editor.org/rfc/rfc9156)) limits what upstream servers learn. Instead of sending the full name to the root, the resolver asks only about `com`, then only about `example.com`, revealing each label only to the servers that need it.

### The leak after the lookup

Even perfectly private DNS does not hide where you go. The destination IP address is visible to your network, and for a site with its own address that is often enough. TLS has also historically sent the server name in clear text, in the Server Name Indication field, so that one address could host many certificates.

**Encrypted Client Hello** closes that second gap. It became [RFC 9849](https://www.rfc-editor.org/info/rfc9849) in March 2026, with a companion, [RFC 9848](https://datatracker.ietf.org/doc/rfc9848/), describing how a server publishes the necessary key in an `SVCB` or `HTTPS` record. The client encrypts the real server name to that key and shows the network only a generic outer name. It works best behind large shared front ends, where one address serves many sites, so the privacy it offers is partly a product of centralisation. It also creates a dependency: if the DNS lookup that delivers the key can be observed or tampered with, the protection weakens. That is why encrypted DNS and ECH are usually discussed together.

### Censorship techniques

Because DNS is the first step of almost every connection, it is a favourite point of control. The methods form a ladder.

- **Resolver filtering.** The provider’s resolver returns “no such name” or the address of a warning page. Changing resolvers usually evades it.
- **Injection.** Equipment on the network path watches for queries about forbidden names and races a forged answer back before the real one arrives. Changing resolvers does not help, because the forgery is aimed at whatever you ask.
- **Blocking encrypted DNS.** Port 853 is dropped, and the addresses of known DoH services are blacklisted, forcing users back to readable queries.
- **Action at the source.** A registry or registrar suspends the name, or the authoritative provider is ordered to stop answering. Every user everywhere is affected, and no client setting helps.

The first two are attacks on transport, and cryptography answers them reasonably well. The last is not an attack on the protocol at all. It is the protocol working as designed, with authority flowing down the tree. No extension to DNS can fix that, because the hierarchy is the thing being used.

### What DNS gets right

It would be a mistake to treat DNS as a failed system. It resolves an enormous volume of queries every second with remarkable reliability. Names are short and memorable. Ownership disputes can be settled. Keys and addresses can change while the name stays put. Every alternative in the rest of this article gives up at least one of these properties, and most give up several.

It also remains a dependency of its alternatives in ways that are easy to miss. People find onion addresses on websites with ordinary domains. I2P routers bootstrap from reseed servers reached over the ordinary web. And the names `.onion` and `.alt` have had to be reserved inside the DNS namespace, by [RFC 7686](https://www.rfc-editor.org/rfc/rfc7686) and [RFC 9476](https://www.rfc-editor.org/rfc/rfc9476), precisely so that resolvers do not leak those lookups to the public hierarchy.

### Choosing and checking a resolver

For an ordinary user, the practical decision is which recursive resolver to trust and how to reach it. A provider’s default is usually fast and close, and it falls under local law and local filtering rules. A large public resolver may offer encryption and a published retention policy, at the price of centralising your history with a company that serves a great many others. Running your own validating resolver at home removes that middleman, though your provider can then see your queries leaving for authoritative servers, most of which still arrive in clear text.

There is no configuration that is private against everyone. A sensible approach is to write down whom you are worried about first. Against a snooping coffee-shop network, encrypted DNS is a large improvement. Against your resolver operator, it does nothing. Against a state that can see both ends of your connections, it is only one small layer, and tools designed for anonymity are the appropriate answer. In that last case, do not combine them carelessly: an application that sends traffic through Tor but resolves names through the system resolver has told your provider exactly what the tunnel was meant to hide. Tor’s SOCKS interface accepts host names for this reason, so that resolution happens at the exit or, for onion addresses, inside the protocol itself.

### The operational cost of signing

DNSSEC shows how a sound design can spread slowly when its failures are louder than its successes. A zone operator has to generate keys, sign records, refresh signatures before they expire and keep the parent’s `DS` record in step with the child’s keys. Signatures carry expiry times, so a signing job that silently stops will take the whole zone offline for validating users some days or weeks later. Changing DNS providers is delicate, since the old and new signing keys must overlap in the parent and in caches.

Much of this is now automated by managed DNS services, which helps, and also moves the private keys to the provider. The owner gains protection against forgery on the network and remains as dependent as before on whoever holds the account. It is a recurring pattern in naming: cryptography protects a link in the chain, and the remaining trust gathers at whoever operates the keys.

Signed data does make other things possible. **DANE** lets a zone publish, in `TLSA` records, which certificate or key a service should present, so that the check no longer depends solely on certificate authorities. It has found real use between mail servers and very little in web browsers. Publishing SSH host key fingerprints in `SSHFP` records is another small example. Both are only as good as validation at the point where the decision is made.

## 4. Distributed hash tables: a database with no owner

Suppose you want the usefulness of a lookup service without anyone who runs it. You have millions of key and value pairs and a large, shifting population of computers, none of which you trust and any of which may vanish in the next minute. A distributed hash table is the standard answer. It offers the two operations of an ordinary hash table, store a value under a key and fetch the value for a key, but spreads the table itself across the participants.

### Why not ask everyone

The naive approaches fail in instructive ways. A central index is fast, and it is also a single target, which is what ended early file-sharing services. Flooding every query to every neighbour has no centre to attack, but traffic grows with the size of the network and a rare item may never be found. A DHT sits between the two. Every node has a clearly defined share of the data, and every node knows just enough about others to reach the right one in a small number of steps.

The early designs of 2001, among them Chord, Pastry, Tapestry and CAN, showed several ways to do this. The design that won in practice was **Kademlia**, published by Petar Maymounkov and David Mazières in 2002. It underpins the BitTorrent DHT and strongly influenced the network database in I2P.

### Identifiers and the XOR metric

Kademlia gives every node an identifier drawn from the same large space as the keys. In BitTorrent, both are 160 bits long. A key is stored on the nodes whose identifiers are closest to it, and “close” has a precise and slightly strange meaning: the distance between two identifiers is their bitwise exclusive OR, read as a number.

```text
A          = 1011 0110
B          = 1011 0010
A XOR B    = 0000 0100   (distance 4: long shared prefix, very close)

A          = 1011 0110
C          = 0011 0110
A XOR C    = 1000 0000   (distance 128: first bit differs, very far)
```

This distance has useful properties. The distance from a point to itself is zero. It is symmetric, so if B is close to A then A is equally close to B. And for any point and any distance there is exactly one other point at that distance. The symmetry matters in practice: a node learns about useful contacts from the queries it receives, because whoever considers it nearby is also nearby from its own point of view.

XOR distance has nothing to do with geography. Your closest neighbour in the table may be on the other side of the planet. It is a purely logical arrangement, and that is part of its strength, since a government cannot capture a region of the key space by controlling a region of the map.

### Routing tables and k-buckets

A node cannot know everybody. Instead it keeps its contacts in **k-buckets**, grouped by how long a prefix they share with its own identifier. Half of the whole space differs from you in the very first bit, and you keep only a handful of contacts there. A quarter of the space matches the first bit and differs in the second, and you keep a handful there too. The pattern continues toward your own identifier, so you know your immediate neighbourhood in great detail and distant regions only sparsely.

The bucket size, k, is a redundancy parameter. The BitTorrent specification, [BEP 5](https://www.bittorrent.org/beps/bep_0005.html), sets it to 8. A table starts as a single bucket covering everything. A full bucket is split only if the node’s own identifier falls inside its range, which is what produces the dense neighbourhood and the sparse horizon.

Kademlia prefers old contacts to new ones. In BEP 5 terms, a node is **good** if it has been responsive within the last 15 minutes, **questionable** after 15 minutes of silence, and **bad** once it fails several queries in a row. A newcomer displaces a bad node at once, but a questionable one only after it fails to answer pings. The reason is empirical: a node that has stayed online for a long time is likely to stay online longer. The preference also makes it harder to flush a routing table by flooding it with fresh identities.

### Iterative lookup

To find a key, a node picks the closest contacts it already knows and asks each of them for contacts closer still. It takes the answers, asks the best of those, and repeats until nobody can name anyone closer. Because each round typically fixes at least one more bit of the shared prefix, the number of rounds grows with the logarithm of the network size. A network of millions of nodes needs only around twenty steps in the simplest analysis, and usually fewer, since each node knows many contacts at each level.

The lookup is **iterative**: the node that wants the answer sends every query itself. In a recursive design, the query would be passed along from node to node. Iteration lets the searcher detect slow or lying nodes and route around them, at the cost of revealing its address to every node it contacts.

### The BitTorrent Mainline DHT

The largest public Kademlia network is the one BitTorrent clients use to find each other without a tracker. The key is a torrent’s infohash, and the value is a list of peers downloading it. Messages are small bencoded dictionaries sent over UDP, and there are only four queries.

| Query | Purpose | Typical reply |
| --- | --- | --- |
| `ping` | Check that a node is alive | Its identifier |
| `find_node` | Locate nodes near a target identifier | Compact contact details for the closest nodes |
| `get_peers` | Ask who has a given infohash | Peers if known, otherwise closer nodes, plus a token |
| `announce_peer` | Say that you are downloading an infohash | Acknowledgement |

The **token** is a small but important defence. A node will accept an announcement only if it carries a token that the same node recently issued to the same IP address. Without it, an attacker could forge announcements listing a victim as a peer and direct a flood of connections at them. The reference implementation derives the token from a hash of the requester’s address and a secret that changes every five minutes, and accepts tokens up to ten minutes old, so it needs to store nothing per requester.

A new node needs one contact to get started. Clients ship with the host names of well-known bootstrap nodes, which are, notably, resolved through DNS. After that, the routing table is saved between runs.

### Storing things other than peers

Later extensions let the same network hold small pieces of arbitrary data. [BEP 44](https://www.bittorrent.org/beps/bep_0044.html) defines two kinds. An **immutable** item is stored under the hash of its own content, so any reader can verify it by hashing what was returned. A **mutable** item is stored under a key derived from a public key and is signed, with a sequence number so that newer versions replace older ones. The second kind is, in effect, a name system: a public key that points to whatever its owner last signed.

This illustrates the basic rule of DHT security. **Make the data verify itself.** If the key is a hash of the value, or the value is signed by a key bound to the lookup key, then a malicious node cannot forge an answer. It can still refuse to answer, return a stale version or observe who asked.

### How DHTs are attacked

Self-verifying data protects integrity. It does little for availability or privacy, and most attacks aim at those.

In a **Sybil attack**, one operator creates a great many identities. Nothing in basic Kademlia makes an identifier expensive, so a single machine can claim thousands. In an **eclipse attack**, the identities are chosen rather than random: the attacker generates identifiers very close to a particular key, becomes the set of nodes responsible for it, and then denies that the value exists or logs everyone who asks. In a **routing attack**, malicious nodes answer lookups with referrals to other malicious nodes, steering a searcher into a region the attacker controls.

The defences all raise costs without reaching zero. [BEP 42](https://www.bittorrent.org/beps/bep_0042.html) ties part of a node’s identifier to its IP address, so an attacker needs many addresses to occupy chosen positions. Limiting how many contacts from one address block may enter a bucket has a similar effect. Querying several disjoint paths makes it harder for one group to control every answer. And changing the storage positions on a schedule, using a value that cannot be predicted far ahead, means that an attacker who has surrounded a key today must start again tomorrow. Tor and I2P both use this last idea, in different forms.

### What a DHT is not

A DHT is a lookup structure, not a naming system and not an anonymity system. It maps a key you already know to a value. It offers no way to decide who deserves a memorable key, and it provides no search. In the public BitTorrent DHT, every participant can see the addresses of the peers, and anyone can crawl the network and collect infohashes. A DHT becomes private only when something else hides who is talking to it, as Tor circuits and I2P tunnels do.

### A worked lookup

A toy example shows why the method converges. Imagine identifiers only eight bits long and a node with identifier `0001 0110` looking for the key `1101 0010`. The first bits already differ, so the searcher consults the bucket for the far half of the space, where it knows a few nodes. Suppose the best of them is `1000 1111`. It shares one leading bit with the target.

The searcher asks that node for closer contacts. Because `1000 1111` lives in the half of the space that begins with `1`, it knows that region far better than the searcher does, and can offer `1100 0001`, which shares three leading bits. That node in turn knows its own neighbourhood in detail and offers `1101 0111`, sharing five. One more question yields the nodes that actually hold the value. Each step hands the search to someone whose routing table is denser around the target.

Real implementations do not follow a single chain. They keep a short list of the best candidates seen so far, query several of them concurrently, and add the replies to the list. A slow or dead node then costs little, because other queries are already in flight. The search ends when the closest candidates have all replied and none can name anyone better. Concurrency trades bandwidth for speed and resilience, and it is one of the main settings that distinguishes a sluggish DHT client from a responsive one.

### Churn: the permanent emergency

The hardest practical problem in a public DHT is not attack but turnover. Nodes are home computers and phones. Many join for a few minutes and leave without saying goodbye. A value stored on eight nodes this hour may be held by only a few of them the next.

DHTs cope through repetition. Publishers store each value on several nodes and announce it again at intervals. Entries expire unless renewed, so stale information cleans itself up. Routing tables are refreshed by performing lookups in any region that has been quiet. In BEP 5 a bucket unchanged for 15 minutes gets exactly this treatment.

The consequence for anyone building a naming service on a DHT is important. **A DHT is not storage.** It will not keep your record because you once put it there. Something must stay online, or appoint someone to stay online, to republish it. Onion descriptors and I2P LeaseSets both embrace this: they are deliberately short-lived, and a service that goes offline disappears from the database within hours or minutes. For a locator, that is the desired behaviour. For a permanent name, it would be a disaster.

### NAT, firewalls and who really participates

Many computers cannot accept unsolicited packets because they sit behind network address translation. Such a node can send queries and receive replies, but others cannot reach it. If it is placed in routing tables anyway, it wastes everybody’s time. Implementations therefore try to include only contacts that have proved reachable, and some distinguish full participants from clients that only query. I2P makes the same distinction explicitly, since only floodfills store the network database for others.

The effect is that the burden of a decentralised system falls on the minority with stable, reachable connections. This is worth remembering when a protocol is described as serverless. There are servers. They are numerous, voluntary and interchangeable, which is a real and valuable difference, but someone still pays for the bandwidth.

### Open and curated membership

DHT designs differ most in who may join the set that stores records. BitTorrent is fully open: generate an identifier and start. I2P is partly open: any capable router may volunteer as a floodfill, with software checks on bandwidth and health and peer profiling by others. Tor is curated: a relay gets the HSDir flag from the directory authorities after meeting their criteria, and clients learn the member list from a signed document and not from each other.

| Network | Who stores records | How members are discovered | Defence against chosen positions |
| --- | --- | --- | --- |
| BitTorrent Mainline | Any reachable node | Crawling from bootstrap nodes | Optional identifier rules tied to IP address |
| I2P netDb | Floodfill routers | Reseed, then network database | Daily routing key rotation and peer profiling |
| Tor HSDir ring | Relays with the HSDir flag | Signed consensus | Flag requirements and unpredictable daily shared value |

Curation buys resistance to Sybil attacks, since an attacker cannot simply mint thousands of members, and every client sees the same ring. It costs a trusted group whose compromise or coercion would affect everyone. Openness removes that group and accepts that identities are cheap. Here is Zooko’s tension again, one layer down. Even the database that serves self-authenticating names has to decide who is allowed to hold the records.

### Bootstrapping, the unavoidable centre

A newcomer to any of these networks knows nothing and must be told where to begin. BitTorrent clients carry bootstrap host names. I2P routers download an initial set of router records from reseed servers over HTTPS, in signed bundles, ideally from several independent sources. Tor clients ship with the identities of the directory authorities and a list of fallback directories.

This first step is the most centralised moment in the life of a decentralised node, and therefore a natural target. A censor blocks the bootstrap addresses. An attacker who controls them can surround the newcomer with their own nodes before it has any independent view. Signed data, multiple sources, saved routing state and alternative entry points, such as Tor’s bridges or a manually transferred I2P reseed file, all reduce the exposure. Once a node has a healthy table of contacts, it need not depend on the starting points again.

### Mutable records as names

The mutable items of BEP 44 deserve a closer look, since they show both the promise and the limit of naming on a DHT. A publisher holds an Ed25519 key pair. The storage key is derived from the public key, optionally combined with a short label called a salt, so that one key pair can own several records. The publisher signs the value together with a sequence number. Storing nodes accept a replacement only if the signature verifies and the number is not older than what they hold.

A reader who knows the public key can therefore always ask for the current value and check that it is genuine. [BEP 46](https://www.bittorrent.org/beps/bep_0046.html) applies this to torrents, letting a publisher point a stable key at whatever the latest release happens to be. Structurally this is close to what onion services and LeaseSets do: a permanent key, a temporary record and a schedule of republication.

The limits are just as instructive. The record must be small. It vanishes unless someone keeps refreshing it. A node that was offline or is dishonest can serve an older version, and a reader has to query several nodes and prefer the highest sequence number. And the name is still a public key. A DHT can make a key point somewhere new as often as its owner likes, but it cannot tell anyone which key belongs to the project they are looking for.

## 5. Onion services: the name is the key

A Tor onion service is a server that can be reached through Tor without either side learning the other’s IP address. Its address ends in `.onion` and looks like noise. That appearance is not an accident or a failure of design. The address is the service’s public key, written in a form that fits in a browser’s address bar. Once you see that, the rest of the system follows almost by necessity.

### From version 2 to version 3

The first generation of onion addresses was 16 characters long. The client took a SHA-1 hash of the service’s RSA-1024 public key, kept the first 80 bits, and encoded them in base32. By the middle of the last decade every ingredient of that recipe was ageing: the key was short, the hash was deprecated, and 80 bits left little margin. The design also let the servers that stored service descriptors learn addresses, which allowed large-scale harvesting of supposedly unlisted services.

The replacement, **version 3**, was specified as Proposal 224 and now lives in the [Tor Rendezvous Specification](https://spec.torproject.org/rend-spec/overview.html). It uses Ed25519 keys, SHA3 and much longer addresses. Version 2 has since been removed from the network, so any 16-character onion address is now dead. Old links that carry one cannot be converted, because the new address derives from a different key altogether.

### Encoding the address

A version 3 address is defined by a [very short formula](https://spec.torproject.org/rend-spec/encoding-onion-addresses.html):

```text
onion_address = base32(PUBKEY | CHECKSUM | VERSION) + ".onion"
CHECKSUM      = SHA3_256(".onion checksum" | PUBKEY | VERSION)[:2]

PUBKEY   : 32 bytes, the service's Ed25519 master identity public key
CHECKSUM : 2 bytes
VERSION  : 1 byte, 0x03
```

That is 35 bytes, or 280 bits. Base32 carries 5 bits per character, so the result is exactly 56 characters with no padding. The version byte sits at the end, which is why every version 3 address finishes with the letter `d`. Putting the key first means that two different addresses differ from their very first characters, where people tend to look.

The checksum protects against typing errors, not against attackers. Anyone can compute a valid checksum for any key. What protects against attackers is that the address contains the **whole** public key. To impersonate a service, you need the matching private key. No certificate authority, registrar or directory is involved in establishing that fact, and none can override it. This property is usually called a **self-authenticating name**.

### Vanity addresses and lookalikes

People like recognisable prefixes, and they can get them by generating keys until one happens to encode to a string that begins as desired. Each additional chosen character multiplies the expected work by 32. A prefix of five or six characters is cheap on an ordinary computer. Ten is expensive, and a full chosen address is out of reach.

The convenience carries a risk. If users have learned to recognise a site by its first few characters, a phisher can generate a different key with the same prefix. The cryptography is flawless and the victim is still deceived, because the victim compared only part of the name. With onion addresses, the only safe comparison is of all 56 characters, or better, no manual comparison at all: use a bookmark taken from a source you trust.

### Blinded keys: hiding the address from the directory

The service has to publish how to reach it. That information goes into a **descriptor**, stored on relays that act as hidden service directories (HSDirs). If the descriptor were filed under the public key and signed by it, every HSDir would learn which services exist. Version 3 prevents this with **key blinding**.

For each time period, the service derives a fresh **blinded key pair** from its long-term key, using a factor computed from the public key and the period number. In Tor’s construction, the blinded public key is the master public key multiplied on the curve by that factor. Two facts make this useful. Anyone who knows the onion address can compute the same blinded public key, because the factor depends only on public values (unless a secret is added). But someone who sees only a blinded public key cannot work backwards to the address, and cannot link this period’s key to the next.

The descriptor is signed under the blinded key, filed under an index computed from it, and encrypted with keys that require knowledge of the unblinded address. A directory can check that an upload is properly signed, yet it cannot read the contents or tell which service it belongs to. The [key derivation rules](https://spec.torproject.org/rend-spec/deriving-keys.html) also define a per-period “subcredential” that feeds into the encryption, so that knowing last week’s directory data gives no help today.

### The HSDir hash ring

Where does the descriptor go? Tor arranges the directories on a ring of hash values. This is a DHT in structure, with one large difference from BitTorrent: nobody discovers members by crawling. The list of relays, and which of them carry the HSDir flag, comes from the **consensus**, a document signed by a small set of directory authorities that every client downloads.

Two indices are computed.

```text
hs_service_index = SHA3_256("store-at-idx" | blinded_public_key
                   | replica_num | period_length | period_num)

hs_relay_index   = SHA3_256("node-idx" | node_identity
                   | shared_random_value | period_num | period_length)
```

The first places a descriptor on the ring. The second places each directory on it. By default there are two replicas, each a separate position. For each one, the service uploads to the next four directories on the ring, and a client fetches from a randomly chosen one among the first three. These numbers are consensus parameters and can be tuned without new software.

The **shared random value** is what defeats pre-positioning. The directory authorities jointly produce a new unpredictable number every day. Because it enters each relay’s index, the whole arrangement of directories is reshuffled, and an attacker cannot grind out a relay identity today that will sit next to a chosen service next week.

Time periods last one day by default, and are offset by twelve hours from the daily update of the random value. To cope with clients and services whose clocks or consensus documents differ slightly, a service maintains two overlapping descriptors. Each descriptor lives for three hours and is re-uploaded every one to two hours.

### Introduction and rendezvous

The descriptor does not contain the service’s IP address. It lists **introduction points**. The [full exchange](https://spec.torproject.org/rend-spec/protocol-overview.html) runs like this.

1. The service chooses several relays as introduction points and builds Tor circuits to them.
2. It publishes a descriptor naming those points to the responsible directories.
3. A client who knows the address derives the blinded key, fetches the descriptor over a circuit and decrypts it.
4. The client chooses another relay as a **rendezvous point**, builds a circuit to it and leaves a one-time secret there.
5. The client sends a message through an introduction point, naming the rendezvous point and starting a cryptographic handshake.
6. The service builds its own circuit to the rendezvous point, presents the secret and completes the handshake.
7. The rendezvous point joins the two circuits. Traffic now flows end to end, encrypted between client and service.

Each side keeps a full circuit of its own, so neither learns the other’s location, and no single relay knows both. The introduction points carry only the first contact, never the data. The rendezvous point carries the data but cannot read it and does not know which service it is serving.

### Access control and offline keys

The layers above give a kind of access control for free: without the address you cannot find or decrypt the descriptor. That is secrecy by obscurity of a strong sort, but addresses get shared, logged and leaked. **Restricted discovery**, previously called client authorisation, goes further. The operator collects an x25519 public key from each permitted client, and part of the descriptor is encrypted to those keys. Someone who has the address but no authorised key cannot learn the introduction points, and therefore cannot even send a connection attempt. For a private administration interface or a small community this is a very effective defence, including against denial of service.

The design also allows the master identity key to stay offline. Because descriptors are signed under derived keys, an operator can generate a batch of future keys on a disconnected machine and copy only those to the server. A compromised server then allows impersonation until the batch runs out, not forever. This needs care and suitable tooling, but it changes what losing a server means.

### Living with unmemorable names

Tor has no official naming system for onion services. Several workarounds fill the gap. A website can send an `Onion-Location` header so that Tor Browser offers its onion version, which borrows the trust of the ordinary domain and certificate. SecureDrop maintains [onion names](https://docs.securedrop.org/en/stable/admin/deployment/onion_name.html) such as `organisation.securedrop.tor.onion`, resolved in Tor Browser by a curated ruleset. Researchers have explored [other discovery methods](https://onionservices.torproject.org/research/proposals/usability/discovery/), including publishing associations in certificate transparency logs, an idea nicknamed sauteed onions.

Every one of these reintroduces somebody to trust: a web domain, a list maintainer or a log. That is Zooko’s triangle again. The address itself needs no one. The friendly name always does.

### Running a service: what the files mean

Setting up an onion service takes two lines in Tor’s configuration file.

```text
HiddenServiceDir /var/lib/tor/mysite/
HiddenServicePort 80 127.0.0.1:8080
```

The first names a directory that Tor will manage. The second says that connections to port 80 of the onion address should be passed to a web server listening locally on port 8080. After a restart, the directory contains a `hostname` file with the address, along with the public and secret key files. The secret key file, `hs_ed25519_secret_key`, is the service’s identity. Back it up securely and restrict its permissions. Restoring those files on another machine moves the service, address and all. Losing them ends it.

No port needs to be opened on your router and no DNS record needs to be created, since the service only makes outbound connections into the Tor network. That makes onion services useful well beyond anonymity, for instance as a way to reach a machine behind a restrictive network.

### What breaks anonymity

The address protects authenticity and the circuits protect location, but neither protects a careless application. The common failures are mundane. A web server that listens on a public interface as well as on the local one can be matched by scanning the internet for identical pages. Error messages and headers that reveal host names or internal addresses give away the machine. A page that loads images or scripts from ordinary domains tells those third parties about visitors and may link the site to other properties. A TLS certificate or an analytics identifier shared with a public website ties the two together permanently.

The safest arrangement binds the application to a local interface or a socket, runs it on a host that cannot reach the internet except through Tor, and strips identifying detail from what it serves. Not every service wants to be hidden. A public organisation offering an onion address for its readers’ benefit has no location to conceal, and its priorities are reliability and clear proof that the address is genuine.

### Proving an address is yours

That last point is the real weakness of long names. The protocol guarantees that you are talking to the holder of the key in the address you used. It guarantees nothing about whether that was the address you wanted. Phishing on onion services therefore works by substitution: a directory page, a forum post or a search result lists a lookalike, the clone proxies the real site, and everything appears to function.

Operators can make substitution harder. Publish the address on several independent channels that an attacker would have to compromise together. Include it in a statement signed with a long-standing key. Serve an `Onion-Location` header from the ordinary site, where one exists. Some organisations also obtain TLS certificates that list their onion address, which lets a certificate authority’s validation vouch for the association. Users, for their part, should take an address from the most authoritative source available and then keep it, instead of searching again on each visit.

### A descriptor in layers

The descriptor deserves a closer look, because its structure shows how carefully information is rationed. The outermost part is all that a directory can read: a version number, a lifetime, a certificate for the short-term signing key, a revision counter and a signature. The revision counter stops anyone from replaying an older descriptor over a newer one.

Inside is a first encrypted layer, which can be opened only by someone who knows the onion address. It holds the information needed for restricted discovery: an entry for each authorised client, carrying an encrypted key. Services can add dummy entries so that the number of real clients is not revealed. Inside that is a second encrypted layer with the actual introduction points, their keys and parameters. Without restricted discovery, knowing the address opens both layers. With it, a client also needs an authorised private key for the second.

Three audiences therefore see three different documents. A directory sees an opaque signed blob. A person with the address but no authorisation sees that a restricted service exists. An authorised client sees how to reach it. Each layer answers exactly one question and no more.

### Client keys in practice

With restricted discovery, the operator places one small file per client, with a name ending in .auth, in the service’s `authorized_clients` directory. The file holds a single line naming the method and the client’s public key.

```text
descriptor:x25519:<BASE32_PUBLIC_KEY>
```

The client stores the matching private key, in a file ending in .auth\_private, in the directory named by the `ClientOnionAuthDir` option, or simply pastes it into Tor Browser when prompted. It is best for clients to generate their own key pairs and send only the public half. To revoke someone, delete their file and restart or reload the service. Revocation stops them from reading future descriptors, though introduction points they have already learned may remain usable until the service rotates them.

### Load, denial of service and availability

A self-authenticating address cannot be seized, but the service behind it can still be overwhelmed. Because each introduction forces the service to build a new circuit, a flood of cheap requests can exhaust it. Tor has added defences over time, including rate limits at introduction points and an optional proof-of-work scheme in which clients solve a puzzle and the service prioritises those who spent more effort when it is under load. Restricted discovery remains the strongest measure for private services, since unauthorised parties cannot even find an introduction point.

This is a useful correction to the slogan that onion services cannot be taken down. No authority can reassign the name. The machine can still be found through operational mistakes, seized, attacked or simply switched off.

### Subdomains and multiple services

An onion address can carry extra labels in front, such as `blog.` followed by the 56 characters. Tor ignores them when locating the service and uses only the key, but passes the full host name on in the application protocol. A web server can therefore serve different sites under different labels, exactly as with virtual hosts on the ordinary web. All of them share one identity and one set of keys, so anyone who can see two of them knows they are run together. Where separation matters, use separate services with separate keys, and preferably separate machines.

A single service can also expose several ports, forwarding web traffic to one local program and SSH to another. This is convenient for administration, but a public address that also offers a login port invites attempts against it. A second, restricted onion service for management costs a few lines of configuration and keeps the two audiences apart.

## 6. I2P naming: local names over global keys

The Invisible Internet Project, I2P, is an anonymity network designed mainly for services inside the network and not for reaching the ordinary web. Its building blocks differ from Tor’s. Traffic travels through one-way tunnels, inbound and outbound separately, and by default every router also carries traffic for others. For naming, the most important difference is that I2P has no directory authorities and set out from the start to have no central naming authority either.

### Destinations

The identity of an I2P service is its **destination**. It is a binary structure containing public keys and a certificate describing their types, at least 387 bytes long. Written in I2P’s variant of Base64, that is 516 characters or more. The destination plays the role that the public key plays in an onion address. Holding the private keys is what it means to be that service.

A destination says who, not where. To reach it you need its **LeaseSet**: a short-lived, signed record listing the gateways of its current inbound tunnels, together with the keys needed to encrypt messages to it. Tunnels are rebuilt constantly, so LeaseSets expire within minutes and are republished.

### The network database

LeaseSets and router records (RouterInfos) live in the [network database](https://i2p.net/en/docs/overview/network-database/), or netDb. It is a DHT derived from Kademlia ideas and run by a subset of routers called **floodfills**. Any router with enough bandwidth and a good health record may become one, and the project’s documentation puts their number at about 1,700, roughly six percent of routers.

A router publishing an entry sends it to a nearby floodfill, which passes it on to the three floodfills closest to the key. A router looking something up asks the closest floodfill it knows. It gets back either the record or a list of floodfills that are closer, and continues. About ten seconds after storing, the publisher checks that a different nearby floodfill can return the entry.

“Closest” is computed with a **routing key**: the SHA-256 hash of the entry’s key concatenated with the current UTC date. Every midnight the positions change, so an attacker who has clustered routers around a destination loses that advantage and must rebuild it. This is not a complete defence. The documentation itself notes research showing that a few hostile floodfills can surround a range of keys again fairly quickly after rotation. Unlike the Tor ring, the date is predictable in advance, because there is no authority to issue an unpredictable shared value.

### Base32 names

The simplest way to shorten a destination is to hash it. A **b32 address** is the SHA-256 hash of the destination, encoded in base32 and followed by `.b32.i2p`. It is always 52 characters before the suffix.

```text
b32 = base32(SHA-256(destination)) + ".b32.i2p"
```

The name is self-authenticating, much like an onion address. To resolve it, the router finds the LeaseSet stored under that hash, takes the full destination from inside it, and verifies that the destination hashes back to the name and that the signature is valid. No registration is needed and no list is consulted.

There is one practical difference from Tor. A v3 onion address **contains** the public key, while a classic b32 address contains only a hash of the destination. The key cannot be recovered from the name alone, so resolution works only while the service is publishing a LeaseSet. It also means that a classic b32 name cannot be used to blind the lookup.

### Encrypted LeaseSets and the longer address

A classic LeaseSet is readable by the floodfill that stores it, which therefore sees the destination and its gateways. [Encrypted LeaseSet2](https://i2p.net/en/docs/specs/encryptedleaseset/) borrows the blinding idea. Each UTC day, the destination derives a new blinded key from its signing key, the date and an optional secret. The record is stored under a hash of that blinded key, signed with it, and encrypted in layers. A floodfill cannot tell which destination it belongs to. Optional per-client authorisation, using either Diffie-Hellman keys or pre-shared keys, restricts decryption to approved clients.

A hash of the destination is useless here, because the client must derive the blinded key and therefore needs the public key itself. So a second base32 format exists, informally called **b33**. It keeps the `.b32.i2p` suffix but is [56 characters or longer](https://geti2p.net/spec/b32encrypted.txt). The binary form holds a flags byte, the signature types of the unblinded and blinded keys, and the public key, with a CRC-32 checksum mixed into the first three bytes. The flags say whether a secret or a client key will also be required. Software distinguishes the two formats by length.

### The address book

Hashes are still unmemorable, so I2P offers names like `forum.i2p` through its [address book](https://i2p.net/en/docs/overview/naming/). The key idea is that **these names are local**. There is no lookup in the network. Your router consults files on your own machine that map names to full destinations.

Three databases are searched in order, and the first match wins.

| Order | File | Intended use |
| --- | --- | --- |
| 1 | `privatehosts.txt` | Your own private names, never shared and never touched by subscriptions |
| 2 | `userhosts.txt` | Entries you added yourself |
| 3 | `hosts.txt` | Entries merged from subscriptions |

The file format of early releases was exactly as simple as it sounds, one `name=base64destination` per line. Since release 0.8.8, the Java router has stored these in an indexed database file called the blockfile, but the logic is unchanged. The `i2pd` router, written in C++, keeps its own address book with the same subscription format.

### Subscriptions and conflicts

An address book periodically downloads `hosts.txt` files from sources you have chosen and merges in names you do not yet have. It uses HTTP caching headers so that an unchanged file costs very little. A fresh Java installation subscribes only to the project’s own list. You add others yourself.

The merge rule is **first come, first kept**. If a subscription offers a name that you already hold with a different destination, your existing entry stays. A later publisher cannot silently take over a name you have been using. The corollary is that two users with different subscriptions, or the same subscriptions added at different times, may resolve one name differently. This is the deliberate sacrifice of global uniqueness.

Imported names must also pass hygiene rules. They must end in `.i2p`, be at most 67 characters including the suffix, use only letters, digits, hyphens and dots, and avoid sequences such as `..` or a leading hyphen. Certain names used by the router itself are reserved, and `.b32.i2p` names cannot be imported. Dots imply no hierarchy in the address book: holding `host.i2p` gives no automatic control over `a.host.i2p`.

### Signed updates

Plain `name=destination` lines cannot express change. An owner could not replace a lost or outdated destination, and a subscriber had no way to check who was asking. Release 0.9.26 added [signed feed commands](https://i2p.net/en/docs/specs/subscription/), appended to a line after `#!` so that older software ignores them.

The commands let an owner add a name or a subdomain, rename it, add an alias, move to a new destination, or remove an entry. Each is signed with the destination’s signing key. Changes that involve two destinations carry two signatures, one from the old and one from the new. A name server therefore relays the owner’s instruction, and the subscriber can verify it independently. The flip side is that a stolen destination key lets the thief rewrite every name attached to it.

### When a name is unknown

If your address book has no entry, the HTTP proxy shows an error page with links to **jump services**. A jump service looks up the name in its own large list and redirects you with the destination attached as an `i2paddresshelper` parameter. You may then use it for the session or save it. This is convenient, and it is also a moment of complete trust: a dishonest jump service can send you anywhere.

I2P’s status in the wider namespace is modest. An application to reserve `.i2p` as a special-use name did not succeed. The project has since registered `.i2p.alt` in an unofficial registry under the reserved `.alt` domain, mainly so that compliant DNS software will not leak such queries.

### A request from start to finish

Following one click shows how the pieces fit. A user enters `http://example.i2p/` in a browser configured to use the router’s HTTP proxy. The browser does no DNS lookup of its own; it hands the whole URL to the proxy.

The proxy sees the `.i2p` suffix and asks the router’s naming service. The service checks the three local databases in order. If it finds the name, it now holds a full destination. The router then needs a LeaseSet for that destination. It may already have one cached. If not, it computes the routing key for today, chooses the closest floodfills it knows and sends a lookup through one of its own outbound tunnels, asking for the reply to come back through an inbound tunnel.

With the LeaseSet in hand, the router picks one of the listed gateways and sends an encrypted message out through its outbound tunnel to that gateway, which forwards it down the service’s inbound tunnel. The reply travels back along a different pair of tunnels: the service’s outbound and the user’s inbound. Neither end learns the other’s IP address, and no single intermediate router sees the whole path.

For a b32 name, only the first stage differs. There is no address book entry, so the router takes the hash straight from the name, fetches the LeaseSet stored under it and reads the destination from inside. For the longer encrypted form, it first derives today’s blinded key from the public key in the name, and only then knows where to look.

### Why names are kept out of the network database

A natural question is why I2P does not simply store `name to destination` pairs in the netDb. The answer is that a DHT can verify only what is mathematically bound to its key. A LeaseSet filed under the hash of a destination can be checked. A record filed under the hash of the word `forum` cannot: anyone can create one, with a valid signature from their own key, and nothing shows which claimant is right. The floodfills would have to judge priority, and a few hostile ones could answer differently to different people.

The address book moves that judgement out of the network and onto the user’s machine, where it can follow an explicit and stable rule. This is a form of **petname system**, in which names are meaningful to the person holding them and are bound to secure identifiers by that person’s own choices. The subscription mechanism adds a social layer: you may borrow other people’s choices, as many or as few as you like.

### Trust in subscriptions

Adding a subscription gives its publisher a specific power. They can define the meaning of every name you do not yet hold. They cannot overwrite the ones you do, apart from honouring signed commands from the destination’s owner. So the order in which you add sources matters, and so does what you have already saved.

A cautious user can follow a few habits. Keep the default project list, which changes rarely. Add one or two registries whose policies you have actually read. Put destinations that matter to you into `privatehosts.txt` or `userhosts.txt`, obtained through a channel you trust, so that no list can define them. Treat a surprising change of destination as a warning. A user who subscribes to everything available has effectively handed naming to whichever publisher lists a name first.

Publishers, in turn, hold a kind of soft power without formal authority. A registry that delists a site does not affect those who already have the entry, but it does make the site harder for newcomers to find. That is less than a seizure and more than nothing.

### Moving to newer cryptography

Because the destination is the identity, changing algorithms is awkward. An old destination and a new one are different identities with different b32 addresses. The signed feed commands soften the blow for short names: an owner can add a second destination to a name, signed by both keys, run the two side by side and later retire the old one. Hash-based names get no such help, since the hash is the identity. Anyone who has published only a b32 address must announce the new one and hope that readers hear.

Onion services have the same problem, as the move from version 2 to version 3 showed: every service needed a new address, and old links simply stopped working. Self-authenticating names are durable exactly as long as their cryptography is. DNS names, by contrast, have survived several generations of key types, because the name was never the key. That is an underrated argument for keeping a replaceable layer of human names above the permanent layer of keys, provided that the person relying on it knows who maintains it.

### Comparing the two anonymity designs

It is tempting to read I2P’s naming as a weaker version of Tor’s, or the reverse. They answer slightly different needs. Tor starts from a curated view of the network, which makes its directory ring consistent and its shared randomness possible, and it leaves human names to outside conventions. I2P starts from a peer-to-peer view with no authorities, which limits what the network database can promise, and it supplies human names as a local application with opt-in sharing.

The convergences are striking. Both hash or encode a public key to make a permanent address. Both arrived at key blinding with daily rotation to stop the directory from learning what it stores. Both let a service restrict who can even locate it. Where they differ is mostly in who holds the records and who, if anyone, is allowed to say what a word means.

## 7. Registering an I2P short domain

A “short domain” in I2P means a name such as `example.i2p`, as opposed to the 52-character b32 form. Since there is no central authority, it is worth being precise about what registering one achieves. You are not acquiring ownership. You are asking the operator of a name registry to add your name and destination to the list it publishes. Users who subscribe to that list, directly or through another service that copies from it, will then resolve your name. Users who do not will see nothing.

In practice a few widely used registries give a name very broad reach, and first come, first served means that the good names go to whoever asks first. But the authority of a registry is exactly the set of people who choose to listen to it.

### Step 1: run the service first

Start with a working server tunnel. In Java I2P this is done in the Hidden Services Manager; in `i2pd` it is an entry in the tunnels configuration file. Point the tunnel at your web server or other service, bound to the local machine, and confirm that you can reach it from another I2P router through its b32 address. Registries commonly check that a destination is alive before listing it, so an unreachable service wastes the attempt.

A minimal `i2pd` tunnel definition looks like this.

```ini
[mysite]
type = http
host = 127.0.0.1
port = 8080
keys = mysite.dat
```

The `keys` file is created on first start if it does not exist. It holds the private keys of your destination.

### Step 2: protect the key

This deserves its own step. The key file **is** your site. Anyone who copies it can impersonate you and can issue signed commands that change or remove your name. If you lose it, you cannot prove that you are the holder of the name, and no registrar has a password reset. Make an encrypted backup before registering, keep at least one copy off the server, and never paste the file into a chat, a ticket or a web form. What you submit to a registry is a signed public string, never the private keys.

Also decide on the key type before you publish a name. Modern tunnels should use Ed25519 signatures. If you plan to use encrypted LeaseSets, check which signature types your router supports for blinding and set that up at the start, since changing the destination later is a migration.

### Step 3: choose a name

The name must satisfy the address book rules described earlier: lowercase letters, digits, hyphens and dots, ending in `.i2p`, no longer than 67 characters. Avoid `www.`, which some registries refuse and some software strips. Check that the name is not already taken by searching more than one registry and jump service, since each sees a slightly different world.

Think about lookalikes and honesty too. A name imitating another project invites rejection and harms users. A short, distinctive name is easier to defend socially than a generic one.

### Step 4: generate the authentication string

Registries need proof that the person asking for a name controls the destination. That proof is an **authentication string**: the familiar `name=destination` line followed by signed fields in the subscription feed format.

With `i2pd`, the companion [i2pd-tools](https://github.com/PurpleI2P/i2pd-tools) repository provides the commands. Clone it with its submodules, build it, and run `regaddr` on a machine that holds the key.

```bash
git clone --recursive https://github.com/PurpleI2P/i2pd-tools
cd i2pd-tools
make

./regaddr mysite.dat example.i2p > auth_string.txt
cat auth_string.txt
```

The output has this general shape, with the long values abbreviated.

```text
example.i2p=AbCd...AAAA#!sig=XyZ...
```

Some versions add further fields, such as an action and a timestamp. Do not edit the line. The signature covers its contents, so changing even one character invalidates it. Watch for editors or terminals that wrap the string and insert line breaks.

Java I2P users can generate the equivalent from the router console: recent releases offer a registration authentication option alongside the server tunnel’s settings. Menu labels change between versions, so follow the wording in your own console.

You can generate a destination from scratch with `./keygen mysite.dat 7`, where 7 is the signature type number for Ed25519 (ED25519-SHA512, the `i2pd` default). An existing tunnel key works just as well and is what you should normally use.

### Step 5: submit to registries

Registration services are themselves I2P sites, so you visit them through your router’s HTTP proxy. The `i2pd-tools` documentation points to two submission pages.

- `http://reg.i2p/add`
- `http://stats.i2p/i2p/addkey.html`

Paste the authentication string into the form, add a short honest description, and submit. If your browser cannot resolve the registry’s name, use its b32 address from a source you trust, or add the registry’s subscription to your address book first.

The two registries are [reg.i2p](http://reg.i2p/) and [stats.i2p](http://stats.i2p/). Both links open only through an I2P router. Their policies can differ and change, so read the rules on each site at the time you register.

| Registry | Home | Submission page |
| --- | --- | --- |
| reg.i2p | <http://reg.i2p/> | `http://reg.i2p/add` |
| stats.i2p | <http://stats.i2p/> | `http://stats.i2p/i2p/addkey.html` |

A short name usually depends on **uptime**. A registry is not selling you a year of ownership. It may check whether your service still answers and, under its own rules, hide or release a name that stays unreachable.

### Step 6: verify and distribute

Wait, then check from a router that has never seen your service. Subscribe it to the registry’s `hosts.txt`, force an update or wait for the next fetch, and open `http://example.i2p/`. Confirm that the destination it resolved to is yours by comparing the b32 address.

Until the name has spread, you can share an **address helper** link, which carries the destination inside the URL.

```text
http://example.i2p/?i2paddresshelper=YourBase64Destination
```

Publish your b32 address next to your short name wherever you announce the site. The b32 form cannot be hijacked by a registry, so it lets careful users check the name.

### Subdomains, aliases and changes

The registries also accept signed requests for related operations, though not every registry supports all of them.

A **subdomain** such as `blog.example.i2p` needs proof from both the subdomain’s key and the parent’s key. The tool splits this into three steps so that the two keys never have to sit on the same machine.

```bash
./regaddr_3ld step1 blog.dat blog.example.i2p > step1.txt
./regaddr_3ld step2 step1.txt mysite.dat example.i2p > step2.txt
./regaddr_3ld step3 step2.txt blog.dat > step3.txt
```

Submit the contents of `step3.txt`. The `regaddralias` tool, despite what its name suggests, is documented as taking the old keys, the new keys and the domain, to register an alias destination for an existing name.

```bash
./regaddralias domain-oldkeys.dat domain-newkeys.dat example.i2p > auth_string.txt
```

In feed terms, adding a second destination (`adddest`) supports an upgrade to newer cryptography while the old destination still works. Changing the destination (`changedest`) replaces it. Both require the old key as well as the new one, which is one more reason never to lose the original.

### When things go wrong

| Symptom | Likely cause | What to check |
| --- | --- | --- |
| Registry rejects the string | Broken or wrapped line, wrong key file, invalid name | Regenerate and copy it as one line |
| Name reported as taken | Someone registered it earlier | Choose another; disputes have no formal court |
| Listed but not resolving for you | Your router has not fetched the list, or you hold a conflicting entry | Subscriptions, and `userhosts.txt` |
| Resolves but does not load | Tunnel or web server down | b32 access from a second router, router logs |
| Name disappeared | Service was unreachable too long | The registry’s expiry rules |

### Reading the authentication string

It helps to understand what you are submitting, because it explains most rejections. The part before `#!` is a normal address book line: your name and your full destination. Everything after it is a list of `key=value` pairs separated by `#`, one of which is the signature.

The signature is computed over a canonical form of the line. To build it, the signature field is removed, the `name=destination` part is kept in front, and any remaining fields are sorted by key and joined with `#`. There is no trailing newline, the hostname is lowercase, and the text uses I2P’s own Base64 alphabet, which replaces two characters of the standard one. The verifier takes the signing public key from the destination in the line itself and checks the signature against it.

This has two consequences. First, the string proves that whoever produced it holds the private key for that destination. A stranger cannot register your destination under an offensive name, because they cannot sign it. Second, it proves nothing else. It does not show that you have any right to the word you chose, that the service is honest or that you are the project the name suggests. Those judgements belong to the registry and to readers.

Two-key operations use a second signature, `oldsig`, made with the previous destination’s key. It is computed first, with both signature fields removed, and the outer `sig` then covers everything including `oldsig`. You will not normally build these by hand, but knowing the order helps if you write tooling.

### Publishing your own list

Nothing obliges you to use a public registry. Because the format is just a text file, a community can publish its own `hosts.txt` on its own I2P site and ask members to subscribe. A forum might list itself and its sister services. A small group might keep a private list that is never advertised.

Serve the file with correct `ETag` or `Last-Modified` headers so that subscribers can skip unchanged downloads. Keep it to valid lines, one entry per line. If you accept submissions from others, verify signatures, check the hostname rules, decide and publish your policy on expiry and disputes, and keep a history of commands so that routers that were offline can catch up. A carelessly run list is worse than none, since its subscribers have trusted it to define names they have not seen.

### An operator’s checklist

Before submitting, confirm each of these.

1. The service answers on its b32 address from a second router.
2. The destination key file is backed up, encrypted, in at least two places.
3. The key type is the one you intend to keep.
4. The name is free on the registries and jump services you can check.
5. The authentication string is a single unbroken line.
6. You have read the current rules of each registry you are submitting to.
7. You know how you will keep the service online for the first several days.

After listing, the work is mostly monitoring. Fetch your own site through the short name from time to time, using a router that relies only on the public subscription. Watch for the name being released after an outage, and re-register promptly if a registry permits it. If you retire the service, submit a signed removal command where the registry supports one, so that the name does not linger pointing at nothing.

### Privacy while registering

Registration happens inside I2P, so the registry does not receive your IP address. It does receive whatever you type. A description, a contact address, a distinctive writing style or a name that matches an account elsewhere can all connect the service to you. So can timing: announcing a brand new I2P name on a personal social account minutes after registering it links the two beyond recall. Decide beforehand whether the service is meant to be associated with you. If it is not, keep its key, its name, its web content and its announcements separate from your other identities, and check the files you serve for embedded metadata.

A related point concerns the address itself. A destination is public and permanent. Every list that ever carried your name may keep a copy. Removal from one registry does not remove the entry from address books that have already merged it, which is the same property that protects readers from seizure, seen from the other side.

### Disputes and squatting

First come, first served is simple to run and invites squatting. There is no arbitration body, no trademark procedure and no refund. Registries may refuse or remove entries under their own rules, and expiry for dead hosts returns abandoned names to the pool over time. Beyond that, the remedy is social. Projects announce their genuine destination through channels their users already trust, and users who care save it themselves.

If the name you wanted is taken, choosing another is almost always better than fighting over it. And if someone else registers a name resembling yours, the defence is the same one that protects onion services: a b32 address published widely and early, which no registry can reassign.

## 8. Choosing what to trust

Four systems have now answered the same question. Setting them side by side shows that none is simply better than the others. Each has moved trust to a different place.

| Question | DNS | Onion service | I2P b32 / b33 | I2P short name |
| --- | --- | --- | --- | --- |
| Memorable? | Yes | No | No | Yes |
| Globally unique? | Yes | Yes | Yes | No |
| Who decides the meaning? | Registry hierarchy | The key itself | The key itself | Your address book and its sources |
| Where is the locator stored? | Authoritative servers | HSDir hash ring | Floodfill netDb | Resolves to a destination, then netDb |
| Who can take the name away? | Registrar, registry, courts | Nobody, though the service can be disrupted | Nobody, though the service can be disrupted | A registry can delist it; your existing entry stays |
| Main way to fail | Seizure, poisoning, surveillance | Lookalike addresses, lost key | Lookalike addresses, lost key | Dishonest or divergent lists, lost key |
| Recovery after key loss | Change the records | None | None | None without the old key, apart from registry discretion |

### Five lessons

**Self-verification changes what infrastructure can do to you.** A DNS resolver can lie, and without validation you will not notice. An HSDir or a floodfill can refuse to answer or watch who asks, but cannot forge a record that passes verification. This turns integrity from a matter of reputation into a matter of arithmetic. It leaves availability and privacy to be defended by other means: replication, rotating positions and anonymous routes to the database.

**Meaning is a social product.** Every memorable name in this article depends on people: registries and courts for DNS, list maintainers for SecureDrop onion names, subscription publishers for I2P. Cryptography can prove that a key signed a statement. It cannot prove that the key belongs to the project you have heard of. Some human or institution always makes that link, and you should know who it is.

**Local names are an underrated design.** I2P’s answer can look untidy, since the same name may mean different things to different people. In exchange, no single seizure can redirect everyone, and a name you already trust does not change beneath you. The cost is that new users tend to subscribe to the same few lists, so practical centralisation creeps back through convenience. Decentralisation that nobody exercises exists only on paper.

**Keys are unforgiving.** The systems that remove the registrar also remove the help desk. Offline identity keys, encrypted backups and a tested restore procedure are not optional extras. They are what ownership consists of when no institution will confirm it for you.

**Privacy is a property of the whole path.** Encrypting DNS while leaving the destination address visible hides little. A self-authenticating address reached through a misconfigured browser can still leak. A DHT reached directly exposes your IP address to strangers. Judge the chain, from the moment you learn a name to the moment bytes arrive.

### Practical guidance

For a **reader**, the safest habit is the same everywhere: obtain a long address once from a source you have good reason to trust, save it as a bookmark, and do not retype it or accept it from a search result or a stranger’s message. Treat a short I2P name as a convenience and compare the underlying b32 address when the stakes are high.

For an **operator**, publish your names together and cross-reference them. Put the onion and b32 addresses on your ordinary website, and link back the other way. Sign announcements with a key that readers already know. Keep identity keys off production machines where the tooling allows it. If you register an I2P short name, watch your uptime, because the registries do.

For a **designer**, decide which corner of Zooko’s triangle you are giving up and say so plainly. Systems get into trouble when they promise all three and deliver the third through a company, a committee or a token sale that the user did not notice.

### Closing

DNS asks you to trust a chain of institutions, and in return it gives you names you can remember and someone to complain to. Onion services ask you to trust mathematics and your own care with a long string. I2P asks you to decide for yourself whose list of names you believe. The DHTs underneath ask for very little trust and offer, in return, only what can be checked.

The right choice depends on which failure you can least afford. A shop can survive surveillance of its lookups far better than it can survive an unrecoverable name. A dissident publisher may feel exactly the opposite. Understanding the machinery does not make that choice for you, but it does show what you are choosing.

### One project, four names

Consider a small community forum that wants to be reachable by as many of its members as possible, including some who live behind national filtering. It can reasonably use everything described here at once.

Its ordinary domain is what newcomers find and remember. It carries the longest explanation, a certificate and the announcements. The operator protects the registrar account with strong authentication, signs the zone if the DNS host makes that practical, restricts certificate issuance with a `CAA` record and keeps a record of who can change what. The operator also accepts that this name can be blocked or taken away, and plans for it.

The onion address is the fallback that no registrar controls. The website advertises it with an `Onion-Location` header, and members are asked to bookmark it while the website is still reachable, because the moment the domain is blocked is too late to learn a new address.

The I2P destination is a second fallback on a separate network with separate software. It gets a b32 address immediately and a short name on one or two registries for convenience. All three addresses appear together in a statement signed with a key the community already knows.

Each name then covers a failure of the others. A seized domain leaves two working addresses that members already hold. Trouble in one anonymity network leaves the other. A lost registry listing leaves the b32 form. What does not survive is a single machine holding every key and serving every address. Independence of names means little if one server, one administrator or one password sits under all of them.

### Questions worth asking of any new system

Proposals for better naming appear regularly, and the same questions expose most of their assumptions. Who can create a name, and what does it cost an attacker to create a million of them? Who can change or revoke it, and how would the holder or a reader find out? What happens when a key is lost or stolen? Who sees the lookups? How does a newcomer bootstrap, and what can whoever controls that step do? What happens in ten years, when the cryptography has aged and the original maintainers have moved on?

A system that answers these plainly may still be the wrong one for a given purpose, but its users can make that judgement. A system that answers them with the word decentralised and nothing else has usually hidden an authority somewhere: in a bootstrap list, a default configuration, an upgrade key or a single website where everyone goes to search.

### Glossary

| Term | Meaning |
| --- | --- |
| Anycast | One IP address announced from many places, with routing choosing a nearby instance |
| Authoritative server | A server that holds the real records for a DNS zone |
| Recursive resolver | A server that walks the DNS tree for a client and caches results |
| Delegation | Handing responsibility for part of the DNS tree to other name servers |
| Trust anchor | A public key accepted in advance, from which signatures are verified |
| Distributed hash table | A key and value table spread across many nodes |
| XOR distance | The Kademlia measure of closeness between two identifiers |
| Sybil attack | One operator posing as many participants |
| Eclipse attack | Surrounding a node or key so that all its information comes from the attacker |
| Self-authenticating name | A name from which the target’s authenticity can be checked without a third party |
| Key blinding | Deriving a temporary public key that cannot be linked to the permanent one without extra knowledge |
| Descriptor | The signed, encrypted record that says how to reach an onion service |
| Introduction point | A Tor relay that receives first contact on behalf of a service |
| Rendezvous point | A Tor relay that joins the client’s circuit to the service’s |
| Destination | The permanent cryptographic identity of an I2P service |
| LeaseSet | A short-lived record of the tunnel gateways for a destination |
| Floodfill | An I2P router that stores part of the network database |
| Address book | The local I2P mapping from names to destinations |
| Jump service | An I2P site that redirects a name to a destination from its own list |
| Authentication string | A signed line proving control of a destination when requesting a name |

## Sources

The inline links point to the specifications and pages used. The main ones are these.

- [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034), [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035), [RFC 9849](https://www.rfc-editor.org/info/rfc9849)
- [IANA trust anchors and rollovers](https://www.iana.org/dnssec/files)
- [BEP 5: DHT Protocol](https://www.bittorrent.org/beps/bep_0005.html)
- [Tor Rendezvous Specification](https://spec.torproject.org/rend-spec/overview.html)
- [I2P naming and address book](https://i2p.net/en/docs/overview/naming/), [network database](https://i2p.net/en/docs/overview/network-database/), [subscription feed commands](https://i2p.net/en/docs/specs/subscription/)
- [i2pd-tools](https://github.com/PurpleI2P/i2pd-tools)

Registry policies and software menus change. Check them at the time you use them.
