# Bitcoin and Monero: A Practical Privacy Handbook

2026年12月19日 · @EV

## 1. Why Privacy, and Against Whom

Bitcoin is not anonymous. It is pseudonymous, and the pseudonym is permanent, public and searchable. Every payment you will ever make from a Bitcoin address sits on a ledger that anyone can download, and a whole industry exists to read that ledger for a living.

Monero starts from the opposite assumption: the ledger is public, but what it reveals is deliberately useless to an observer.

This guide covers both. It is written for people who want to hold and spend crypto without turning their financial life into a public file. We will start from zero, build a safe Bitcoin setup, and then move into Monero, where privacy is a property of the protocol and not a habit you have to maintain.

### Privacy is not secrecy

Wanting privacy does not mean you are hiding something. You close the bathroom door and you do not publish your salary. Financial privacy is the same instinct.

There are also concrete, practical reasons:

- **Safety.** If a stranger can see that your address holds 4 BTC, you have become a target. Physical coercion against crypto holders, often called a “wrench attack”, is a real and growing crime category. Leaked exchange customer databases have repeatedly made the problem worse.
- **Fungibility.** If coins carry a history, some coins become “worse” than others. A currency where every unit can be blacklisted by its past is not really money.
- **Commercial confidentiality.** A shop that accepts BTC reveals its revenue to every customer. A freelancer reveals every client.
- **Plain dignity.** Your landlord, employer, ex-partner and local government do not need a live view of what you earn and spend.

This guide is about lawful privacy. Taxes, reporting duties and sanctions rules still apply where you live, and nothing here is legal or tax advice. Privacy tools protect you from strangers and data brokers. They do not replace your obligations.

### Who is actually watching

A good privacy setup starts with a threat model: a plain list of who might look, what they can see, and what they can do with it. For public blockchains, the realistic observers are these.

```text
Observer                  What they see                         Typical goal
------------------------  ------------------------------------  ---------------------------
Chain analysis firms      All public transactions, clustered    Sell risk scores and
                          into "entities"                       investigations to exchanges
                                                                and governments
Exchanges / KYC venues    Your ID, your bank link, deposits     Compliance, account bans,
                          and withdrawals                       data that can later leak
Data brokers / leaks      Breached KYC databases, emails,       Targeting, phishing,
                          shipping addresses                    extortion
Counterparties            Any address you give them             Learning your balance and
                                                                history
Network observers         Your IP address when you broadcast    Linking a transaction to
                          or sync                               your home or device
Physical adversaries      Whatever they can find out about      Theft or coercion
                          you from the above
```

Notice that these observers combine. A chain-analysis cluster alone is just a pile of addresses. The moment one address in the pile touches a KYC exchange, the entire pile gets a name. That single sentence explains most of the advice in this guide.

### The four links that betray you

When privacy fails, it almost always fails at one of four links. Keep this list in mind, because every later chapter is about breaking one of them.

```text
1. Identity link   Real person  <->  address     (KYC, shipping, social posts)
2. Address link    Address      <->  address     (change outputs, merged inputs,
                                                   reuse, dust)
3. Value link      Amount/time  <->  amount/time (same amount in and out, same
                                                   minute)
4. Network link    Transaction  <->  IP address  (broadcast, wallet sync)
```

Bitcoin gives you tools to weaken each link, but you must apply them deliberately. Monero’s protocol weakens links 2 and 3 for you by default, and the network layer helps with link 4 when you use it properly. Link 1 is the one that no protocol can fix, because it happens at the moment you hand your passport to a company.

### What we will build

By the end you will understand the following.

- How Bitcoin really works underneath: UTXOs, keys, seeds and address types.
- How to buy BTC with fiat money and what each route reveals.
- How to use many addresses, avoid reuse, ignore dust attacks and manage labels.
- The strengths and weaknesses of Wasabi (CoinJoin), Electrum (light) and Bitcoin Core (full node), and where hardware wallets fit.
- How to verify Bitcoin transactions without trusting a website.
- Why Monero hides senders, receivers and amounts, and how that compares with Zcash.
- Why Monero does not need mixing or dust consolidation.
- How to go from fiat to BTC to XMR, how to use subaddresses, and how to verify Monero payments.

### How to read this guide

If you are new, read it in order. Part 2 gives the vocabulary that everything else depends on. If you already hold Bitcoin and care about privacy, jump to Part 4. If you only want Monero, start at Part 8, but read Part 3 first, because most people still enter Monero through Bitcoin.

Code blocks appear throughout. Some contain commands, but most contain comparison layouts, because plain text blocks display consistently on every device.

One last point before we start. No tool in this guide is magic. Privacy comes from the combination of the right tool, the right habit, and the right expectations. A coin mixer will not save you from posting your address on social media, and a perfect wallet will not help if you type your seed phrase into a website. The tools are the easy part. The habits are what protect you.

## 2. Bitcoin From Zero: Keys, Seeds, Addresses and UTXOs

Before privacy, you need the mental model. Most Bitcoin privacy mistakes come from picturing Bitcoin as a bank balance. It is not. Bitcoin has no accounts and no balances. It has coins that are created by transactions and destroyed by transactions.

### Keys, not coins

Your bitcoin is not stored in your wallet. It lives on the blockchain, locked to a condition. Your wallet holds the keys that can satisfy that condition. Whoever controls the private key controls the coins. This is why the old saying holds: not your keys, not your coins.

The chain of derivation looks like this.

```text
Seed phrase (12 or 24 words)
   |
   v
Master private key
   |
   v
Account keys   (one per "account" and script type)
   |
   v
Many child key pairs  ->  many addresses
```

Three ideas matter here.

- **The seed phrase** is a human-readable backup of everything. Anyone who has it owns all the funds, forever, with no way to revoke access. Write it on paper or metal. Never photograph it, never type it into a website, never store it in a cloud note.
- **Deterministic wallets** generate an almost unlimited number of addresses from that one seed. You back up once, and every future address is recoverable. This is the foundation of using a fresh address for every payment.
- **The passphrase** is an optional extra word or sentence, sometimes called the “25th word”. It is mixed into the derivation, so the same seed with a different passphrase produces a completely different wallet. We will use it in the hardware wallet chapter.

### Address types you will meet

An address is a compact way to say “pay to this locking condition”. There are four formats in common use. They look different, cost different amounts in fees, and have different privacy side effects.

```text
Prefix   Name                    Era     Notes
-------  ----------------------  ------  --------------------------------
1...     Legacy (P2PKH)          2009    Highest fees, widely supported
3...     Nested SegWit (P2SH)    2017    Compatibility format, medium fees
bc1q...  Native SegWit (P2WPKH)  2017    Low fees, the standard choice
bc1p...  Taproot (P2TR)          2021    Lowest fees for many uses, newer
```

For a new wallet, use native SegWit (`bc1q`) or Taproot (`bc1p`). Both are supported by all serious software and both cost less to spend.

One privacy-relevant detail: mixing address types inside one transaction can reveal which output is the payment and which is your change. If you pay a `bc1q` address from a `bc1q` wallet and the change also goes to `bc1q`, nothing leaks. If your wallet is `bc1q` and you pay to a `1...` address, the change output is the one that matches your own type. Observers use this “script type heuristic” all the time.

### The UTXO model: why it matters for privacy

Bitcoin tracks Unspent Transaction Outputs, called UTXOs. A UTXO is a chunk of bitcoin locked to an address. Think of it like a banknote. You do not have a “balance” of 0.5 BTC. You hold, for example, one 0.3 note, one 0.15 note and one 0.05 note.

When you spend, you must spend whole notes. If you owe 0.2 and your smallest suitable note is 0.3, you hand over the 0.3 note and receive 0.1 back as change. In Bitcoin, the “change” is a brand new output that your wallet sends back to you.

Here is a transaction as an observer sees it.

```text
Transaction a1b2...c3d4

INPUTS (spent notes)                OUTPUTS (new notes)
--------------------------         ------------------------------
bc1q...alice1   0.30 BTC    ->      bc1q...shop     0.20 BTC  (payment)
                                    bc1q...alice2   0.0999 BTC (change)
                       fee:         0.0001 BTC
```

This structure is the source of almost every chain-analysis technique:

- **Common-input-ownership heuristic.** If a transaction spends several inputs, analysts assume the same person owns all of them, because only the key holder can sign. This is how clusters of addresses get built.
- **Change detection.** Analysts guess which output is the change by looking at amount patterns, address type, and whether an address is new. The change output points back to you, so finding it links the transaction to your next one.
- **Traversal.** Because every output records which transaction spent it, anyone can follow coins forward and backward through the whole history.

Keep this model in your head. When we later talk about coin control, CoinJoin and dust attacks, we are just manipulating which notes get merged and which outputs appear.

### Fees, confirmations and finality

A transaction is not final when you press send. Miners include it in a block, and each further block on top adds a confirmation.

- Fees depend on **size in virtual bytes**, not on the amount sent. Sending 0.001 BTC costs the same as sending 10 BTC if the inputs and outputs are the same shape. Quotes are given in sat/vB.
- Spending many small UTXOs makes a bigger, more expensive transaction. This is why dust and tiny outputs are a nuisance.
- One confirmation means the transaction is in a block. Six confirmations is the classic safe threshold for large amounts. For small purchases, one to three is common practice.
- A transaction that pays too low a fee can sit unconfirmed. Good wallets let you bump it with **RBF** (replace-by-fee) or **CPFP** (child-pays-for-parent).

### Public keys, xpubs and what to never share

You can receive money safely by sharing an address. You can also share an **extended public key (xpub)**, which lets someone generate all your future receiving addresses and watch your balance. That is useful for accounting software and watch-only wallets, but it is a privacy disaster if handed to the wrong party, because it exposes every address you will ever derive.

```text
Safe to share           Share only with someone you trust completely
----------------------  ---------------------------------------------
A single address        Your xpub / descriptor (reveals all addresses)
A transaction ID        

Never share
-----------
Seed phrase, private keys, wallet passphrase
```

If anyone, including a “support agent”, asks for your seed phrase, it is a scam. No exception exists.

### Summary of the mental model

- Bitcoin is a set of notes (UTXOs), not an account.
- A wallet is a key manager that creates many addresses from one seed.
- Every transaction is a public statement: these inputs belong together, these outputs were created.
- Privacy comes from controlling which notes you merge, which addresses you expose, and who learns the link between an address and your identity.

With that model in place, the first practical question is: how do you get Bitcoin in the first place, and what does that purchase tell the world about you?

## 3. Buying Bitcoin With Fiat: What Each Route Reveals

Your first purchase is the most important privacy decision you will make, because it creates the first link between your identity and an address. Everything that follows is built on top of it.

The question to ask of any route is simple: who learns what, and for how long can they keep it?

### Route 1: A regulated exchange (KYC)

This is the easiest and cheapest path. You verify your identity, link a bank account or card, buy, and withdraw to your own wallet.

What the exchange knows:

- Your legal name, ID document, address, date of birth and often a selfie.
- Your bank account and every deposit you ever made.
- The exact address you withdraw to, and the transaction ID.

What chain analysis learns: the exchange’s wallets are labelled and well known. A withdrawal from an exchange to a fresh address is therefore a **tagged starting point**. Anyone with access to the exchange’s records, whether through a legal request, a leak or a hack, can connect that address to you. Every later transaction that touches the same cluster inherits that link.

The key mental shift is this: **KYC coins are identity-linked coins.** That is not a moral statement, only a description of the data trail. It is also why we will never merge them carelessly with coins you want to keep separate.

Practical rules if you use this route:

- Use a **fresh receiving address** for every withdrawal. Never reuse the address, and never send exchange withdrawals to an address you also gave to a client or posted publicly.
- Withdraw to **your own wallet**, not a custodial one. Leaving coins on an exchange makes your balance the exchange’s liability and subjects it to freezes.
- Be careful with exchange **address whitelists**. They are a good security feature, but they also lock a permanent label on that address in the exchange’s database.
- Keep records for your own tax reporting. Legal compliance and privacy are separate goals.

### Route 2: Peer-to-peer markets

In a P2P trade, you buy directly from another person. The platform provides escrow or a reputation system, and you pay by bank transfer, cash deposit, or another method.

Examples of this category include Bisq and RoboSats. Their exact features change, so check current documentation before you trust any of them with money.

What changes compared to an exchange:

- The platform may not require ID, but your **payment method** still leaves a trail. A bank transfer reveals your name to the seller. Cash by mail or in person reveals less but carries physical and scam risk.
- Prices are usually a few percent worse than on a large exchange.
- Scams are real. Use the platform’s escrow, small first trades, and never move a conversation to an unprotected chat.

P2P is better for privacy than a KYC exchange. It is not magic, and your counterparty is a human being who may talk, be compromised, or later be investigated.

### Route 3: Bitcoin ATMs

A cash-in machine looks private but usually is not. Most operators require a phone number, and often ID above a threshold. The machines record your face on camera. Fees are frequently very high, often many times what an exchange charges.

Use them only if you understand the full cost and accept that the operator keeps records.

### Route 4: Earning or accepting Bitcoin

Being paid in Bitcoin for goods or services avoids a purchase step entirely. The privacy depends on how you receive: generate a new address per invoice, never reuse, and never put one address on your public profile.

### A side-by-side view

```text
Route            Identity known to   Typical cost     Main risk
---------------  ------------------  ---------------  ---------------------
KYC exchange     Exchange, state     Low              Data leaks, freezes,
                                                      permanent address link
P2P market       Counterparty,       Medium           Scams, trade disputes,
                 sometimes platform                   payment trail
BTC ATM          Operator            High             Fees, camera, phone/ID
Getting paid     Payer               None             Address reuse, linking
                                                      to your identity
```

### What a chain analysis firm does with your purchase

Imagine you buy 0.5 BTC on an exchange and withdraw to a fresh address.

```text
Exchange hot wallet  ->  bc1q...A   (your new address, 0.5 BTC)
```

The firm sees that address belongs to a cluster owned by a customer of that exchange. It does not know who. But when you later send 0.1 BTC to an online shop, and the shop is also a customer of a service that shares data, the link between “customer X” and “this address” can be made in one step.

The practical lesson: assume the destination address of an exchange withdrawal is known to the exchange, forever. Plan your next step accordingly. That might mean:

- Keeping those coins in a separate wallet for “regulated” activity, and never mixing it with coins you want to stay private.
- Moving them into Monero through a swap, which breaks the transaction graph entirely. This is covered in Part 11.
- Using CoinJoin, which we examine in Part 5, with the clear understanding that it reduces certain links and does not erase the source.

### On legality and risk

In many countries it is perfectly legal to own and transfer Bitcoin privately, but rules differ. Some jurisdictions restrict mixers, ban privacy coins on exchanges, or require reporting of transfers to self-custody wallets. Know your local rules. Using privacy tools to protect yourself from strangers is normal. Using them to evade lawful obligations is a different thing, and this guide does not help with that.

### Pitfalls to avoid at the buying stage

- **Buying from a stranger who asks for your seed phrase or remote access.** Never.
- **Sending crypto first, getting paid later.** In P2P, only release funds from escrow after payment is confirmed in your own bank account.
- **Giving your real name as a payment reference** when the trade is meant to be private.
- **Reusing the receiving address** because it is convenient.
- **Telling people on social media how much you bought.** Your threat model includes your own mouth.

Now that you have coins in your own wallet, the next problem is managing them without leaking more than you must. That is the subject of the next chapter.

## 4. Address Hygiene: Many Addresses, No Reuse, Dust and Labels

This is the chapter where Bitcoin privacy is won or lost in daily practice. None of it requires special software. It requires a small set of habits.

### Rule one: never reuse an address

An address is meant to be used once. When you hand the same address to five different people, you have given each of them a complete view of everything that address ever received and everything it later sent. You have also handed analysts a single anchor point that ties your payments together.

Address reuse is also a security downgrade. For older address types, the public key is revealed on spending, and reusing the address means more exposure of that key over time.

Modern wallets make this easy. A deterministic wallet derives a new receiving address whenever you ask for one, and all of them can be recovered from the same seed.

```text
Bad:   Invoice 1 -> bc1qAAAA
       Invoice 2 -> bc1qAAAA   (same address, same cluster, same history)
       Invoice 3 -> bc1qAAAA

Good:  Invoice 1 -> bc1qAAAA
       Invoice 2 -> bc1qBBBB
       Invoice 3 -> bc1qCCCC
```

Habit to build: **one address per payer, per purpose, per time.** If you receive from the same person twice, give them a new address the second time.

### Multiple addresses are not multiple identities

Beginners often assume that spreading funds across many addresses creates separation. It does not, unless you also control how they are spent. If you later spend five addresses together in one transaction, the common-input heuristic merges them into a single cluster in an instant.

So the real unit of privacy is not the address. It is the **spending relationship**. Addresses are free. Merging inputs is what costs privacy.

Two working models:

- **Many addresses, one wallet, careful spending.** Good for everyday use. You choose which UTXOs to combine.
- **Separate wallets for separate purposes.** Better for strong separation. One wallet for KYC coins and regulated activity, another for coins you want to keep unlinked, a third for savings. Each has its own seed or its own account.

A simple way to think about it:

```text
Wallet A  "Regulated"   KYC exchange coins, tax-reportable activity
Wallet B  "Private"     Coins acquired without identity links
Wallet C  "Savings"     Long-term cold storage, rarely touched

Rule: never spend inputs from two different wallets in one transaction.
```

### Change addresses and the change problem

Every time you spend part of a UTXO, change comes back to you. A well-behaved wallet sends change to a fresh internal address. That is correct. The problem is that observers try to work out which output is the change.

They use several tells:

- **Round numbers.** If you pay 0.1 BTC exactly, the odd-looking output is probably the change.
- **Address type.** If you pay a `bc1p` address and one output is `bc1q` like your inputs, the `bc1q` is likely the change.
- **Fresh versus reused.** A brand-new address is more likely the change than one with history.
- **Output order and amounts.** Some wallets place change in predictable positions.

What you can do: choose payment amounts that do not look “round” when it matters, try to pay addresses of the same type as your wallet, and prefer wallets that randomise output order and support PayJoin where available.

### Dust attacks: what they are and how to ignore them

A dust attack sends a tiny amount, a few hundred satoshis, to many addresses. The attacker waits. If you later spend that dust together with your normal coins, the attacker sees the two together in one transaction and learns that the addresses are connected. They then trace forward.

The attack only works if you spend the dust. That gives you a clean defence.

```text
Step 1  Notice the tiny incoming amount (often 546 sats or less).
Step 2  Do not spend it. Do not consolidate it.
Step 3  Freeze it using "coin control" / "do not spend" in your wallet.
Step 4  Spend your real coins normally, selecting inputs manually.
```

Practical points:

- Dust is often not malicious. Betting sites, airdrops and token experiments also send tiny outputs. Treat any unexpected tiny deposit as potentially hostile.
- Wallets like Wasabi and Sparrow, and Bitcoin Core with coin control, can flag or exclude dust. Wasabi also has built-in dust attack protection that avoids spending tiny outputs by default.
- Never “clean up” your wallet by sweeping all UTXOs, including dust, into one address. That is exactly what the attacker hopes you will do.
- Check your wallet after posting a donation address publicly. Public addresses attract dust.

### Address poisoning: a different attack, same family

Address poisoning is aimed at your wallet’s history screen. The attacker creates an address that looks almost identical to one you use, same first and last characters, and sends you a tiny transaction from it. Later, when you copy an address from your history to send funds, you may grab the lookalike by mistake.

Defence: never copy an address from a transaction list. Use an address book you built deliberately, verify the full string, and on hardware wallets verify on the device screen, not on the computer.

### Coin control: the tool that makes all of this possible

Coin control means you choose which UTXOs a transaction spends. It is the single most useful privacy feature in any wallet.

```text
UTXO list in your wallet
--------------------------------------------------
[ ] 0.0003 BTC   label: "unknown dust"        FROZEN
[x] 0.25   BTC   label: "salary Mar"
[ ] 0.10   BTC   label: "exchange withdrawal" 
[ ] 0.05   BTC   label: "private, p2p"

Spend only the checked box. Do not mix labels.
```

Wallets that provide good coin control include Sparrow, Electrum, Wasabi and Bitcoin Core. We compare them in the next chapter.

### Labels: write down where everything came from

A label is a note you attach to an address or UTXO. It lives in your wallet, not on the blockchain, and it is the cheapest privacy tool you own.

Use a simple naming system. For example:

```text
kyc:exchange-withdrawal-2026-03
p2p:seller-cash-2026-04
income:client-A-invoice-12
dust:do-not-spend
change:from-tx-abc123
```

Before every spend, read the labels of the UTXOs you are about to combine. If two labels should not touch, do not select both.

### An address management routine

This is a simple routine that works for most people.

1. Generate a new receiving address for every incoming payment.
2. Label it before you share it.
3. When funds arrive, label the UTXO the same way.
4. Freeze any unexpected or tiny UTXOs.
5. When spending, select inputs manually and check labels for mixing.
6. Send change to the wallet’s own internal chain and label it too.
7. Back up the seed once, and export labels with your wallet backup. Labels are not recoverable from the seed.

### Network privacy: the forgotten link

Even perfect address hygiene fails if your wallet reveals your IP address to the server it asks for balances. A light wallet that connects to a public server tells that server which addresses you control and where you are.

Options to reduce this: connect over Tor, use your own server, or run a full node. These options appear again in the wallet comparison.

In the next chapter we compare the three main wallet approaches and what each does for these problems.

## 5. Wallets Compared: Wasabi, Electrum and Bitcoin Core

No single wallet is best. Each one makes a different trade between privacy, convenience and trust. The right choice depends on your threat model and how much work you are willing to do.

We compare three on purpose, because they sit at three different points on the map: a CoinJoin wallet, a light wallet and a full-node wallet.

```text
Wasabi        Privacy-first. Built-in CoinJoin, Tor by default.
Electrum      Lightweight. Fast, flexible, trusts a server for data.
Bitcoin Core  Maximum verification. Your own node, your own rules.
```

### Wasabi Wallet: CoinJoin built in

Wasabi is an open-source, non-custodial desktop wallet for Windows, macOS and Linux. Its defining feature is CoinJoin using the WabiSabi protocol: many users contribute inputs to one big transaction with many equal-value outputs, so an observer cannot tell which input paid which output.

How it protects you:

- **CoinJoin.** Your coins are mixed with other participants. The coordinator that organises the round cannot steal funds and, by design, cannot learn which of your inputs maps to which output.
- **Tor by default.** Wasabi talks to its coordinator and servers over Tor, so network observers do not see your IP.
- **Compact block filters (BIP-158).** The wallet downloads filters instead of asking a server for your addresses, which avoids the address-leak problem of classic light wallets.
- **Coin control, labels and dust protection.** Labels are mandatory when you receive, and tiny outputs are handled carefully.

The important 2024 change: the company that ran the original coordinator, zkSNACKs, shut it down on 1 June 2024 after regulatory pressure. Wasabi itself survived. Since version 2.0.8, you choose a coordinator yourself, and a handful of community-run coordinators now operate. One widely used example is run by Kruw and advertises a minimum input count per round to protect anonymity. Always check a coordinator’s current status, fees and track record before using it, because you are placing your trust in their uptime, not in their ability to steal.

Strengths:

- The only mainstream wallet in this list with integrated CoinJoin.
- Good defaults for non-experts: Tor, filters, labels.
- Works with hardware wallets for storage and signing in regular spending.

Weaknesses:

- **Hardware wallets cannot participate in CoinJoin rounds directly.** CoinJoin requires keys to sign automatically and online, so the mixing wallet must be a hot wallet. A safe pattern is to mix in a hot wallet, then move mixed coins to cold storage.
- **Coordinator dependence.** Rounds need enough participants. A coordinator can go offline, or a round can run with few users, giving weak anonymity.
- **Mixing is not magic.** CoinJoin output can be flagged by exchanges and compliance tools, and some venues refuse or freeze coins with a CoinJoin history. Academic work presented at PETS 2026 found that Wasabi 2.x hides large-input wallet activity better than 1.x, yet certain liquidity-based analysis can still detect it. Your leftover “change” coins and your behaviour afterwards can still link you.
- **Legal climate.** The Samourai Wallet case in the United States shows that running or promoting mixing services can carry criminal risk for developers. Check your jurisdiction before relying on it.
- Desktop only, no mobile app.

Best for: users who have coins they want to unlink from a prior history, and who can run a desktop wallet and wait for rounds.

### Electrum: the fast, flexible light wallet

Electrum has existed since 2011. It is a lightweight wallet: it does not download the blockchain. Instead it asks an Electrum server for your transaction history and balance, and verifies what it can using block headers.

How it works for privacy:

- The server learns **which addresses belong to you together**, because your wallet asks about all of them. It also sees your IP unless you connect through Tor.
- You can run **your own Electrum server** (for example Electrs or Fulcrum) on a home machine and point Electrum at it. That removes the third party completely.

Strengths:

- Fast sync, small footprint, works on old hardware.
- Excellent coin control, labels, fee bumping (RBF and CPFP), multisig and PSBT support.
- Wide hardware wallet support, which makes it a good daily manager for cold storage.
- Highly configurable; long track record.

Weaknesses:

- **Server trust.** With a public server you leak your address set. Use Tor at minimum, ideally your own server.
- **Default seed format.** Electrum uses its own seed format, not standard BIP39 phrases. A wallet created in Electrum is easiest to restore in Electrum. Keep this in mind for backups.
- **Phishing history.** Years ago, malicious servers pushed fake “update required” pop-ups that stole funds. Treat any unsolicited update prompt as hostile, and download Electrum only from the official site after verifying the signature.
- No built-in CoinJoin.

Best for: users who want strong control and flexibility, especially if they will connect to their own server or Tor.

### Bitcoin Core: the full node

Bitcoin Core is the reference implementation. When you run it you download and verify the entire blockchain yourself. You trust no one for balance data, fee estimates or transaction validity. Your node enforces the consensus rules directly.

Privacy and security properties:

- **No third party learns your addresses.** Your wallet asks only your own node.
- Your node broadcasts transactions to the network, so your IP can still be seen unless you route traffic through Tor.
- It uses **descriptor wallets** with a clean model for keys and address types.

Strengths:

- Maximum trust minimisation and verification.
- Supports coin control, Tor, pruning, and acts as a back end for other wallets such as Sparrow or Wasabi.
- Helps the network by relaying and validating.

Weaknesses:

- **Resource cost.** The chain is hundreds of gigabytes. Initial sync can take from many hours to several days depending on hardware. A pruned node reduces disk use but still downloads everything once.
- **Basic wallet interface.** The built-in GUI is plain. Many users pair Core with a better front end.
- **Setup effort.** Backups, descriptors and RPC settings take learning.
- No built-in mixing.

Best for: people who want to verify everything, and who will use their own node as the foundation of a wider setup.

A note on **Sparrow**. Although you did not ask for it, many privacy-conscious users run Sparrow as the interface and connect it to their own Bitcoin Core node or Electrum server. It offers detailed UTXO views, labels and strong PSBT workflows. If Core’s interface feels too bare, this combination is a common solution.

### Side-by-side summary

```text
Property               Wasabi            Electrum         Bitcoin Core
---------------------  ----------------  ---------------  ----------------
Trust model            Coordinator for   Server for       None for data,
                       CoinJoin only     history          you verify all
Learns your addresses  No (block         Server, unless   Nobody
                       filters)          self-hosted
IP protection          Tor default       Manual (Tor)     Manual (Tor)
CoinJoin               Yes, built in     No               No
Coin control / labels  Yes               Yes              Yes
Hardware wallet use    Storage/signing   Strong support   Via PSBT / HWI
Resource use           Medium            Very low         High (disk, sync)
Learning curve         Easy to medium    Medium           Medium to hard
Best strength          Unlinking coins   Flexibility      Maximum trust
Biggest weakness       Coordinator and   Server leaks     Heavy setup
                       legal climate
```

### Choosing without overthinking

Here is a rough decision path.

1. **Do you want maximum verification and have a spare computer?** Run Bitcoin Core, and use Sparrow or Electrum on top of it.
2. **Do you want simple, fast and flexible?** Use Electrum, over Tor or against your own server.
3. **Do you need to unlink coins from a known history?** Use Wasabi in a separate hot wallet, accept its limits, and understand your jurisdiction.
4. **Do you hold a meaningful amount?** Keep long-term savings in a hardware wallet, and treat the software wallets above as managers or spending tools.

You can combine them. A very common privacy-focused arrangement is: a Bitcoin Core node at home, Sparrow or Electrum as the interface, a hardware wallet for storage, and Wasabi for occasional mixing in a separate wallet. Each piece does one job.

Next we look at the hardware wallet, which protects the one thing every wallet above depends on: the private key.

## 6. Hardware Wallets: Keeping the Key Away From the Internet

Every software wallet in the previous chapter has the same weak spot: the private key lives on a general-purpose computer that runs a browser, a chat app and a hundred background processes. Malware on that computer can steal the key.

A hardware wallet moves the key onto a small dedicated device that is built to do one thing: sign transactions without ever revealing the key.

### How a hardware wallet works

The flow is the same across brands.

```text
1. Software wallet (Sparrow, Electrum, Wasabi) builds an unsigned
   transaction. This is a PSBT (Partially Signed Bitcoin Transaction).

2. PSBT is sent to the device (USB, Bluetooth, QR code or microSD).

3. The device shows you: amount, destination address, fee.
   You compare them on the DEVICE SCREEN and press confirm.

4. The device signs inside its secure chip and returns the signed PSBT.

5. The software wallet broadcasts it.

The private key never leaves the device.
```

The crucial detail is step 3. A compromised computer can lie about what it displays. The device screen is the one place you can trust. If you do not read the address on the device, you have not gained the main benefit.

### What a hardware wallet protects against, and what it does not

```text
Protects against                       Does NOT protect against
-------------------------------------  --------------------------------------
Malware stealing your key              You approving a malicious address
Keyloggers and clipboard hijackers     Losing your seed backup
Fake wallet apps on your computer      Someone who has your seed and PIN
Remote theft of a signing key          A physical wrench attack
                                       Privacy leaks from your software wallet
```

That last row matters for this guide. A hardware wallet secures funds. It does not make your transactions private. Address reuse, input merging and a leaky wallet server still reveal everything. The privacy work is done by the software and your habits.

### Choosing a device

Models change quickly, so judge by principles instead of brand loyalty. Look for these.

- **Open-source or well-audited firmware.** You want a design that independent researchers can inspect.
- **Bitcoin-only options.** Fewer coins and features mean a smaller attack surface. Several manufacturers sell Bitcoin-only firmware or devices.
- **A secure element, or a clear explanation of why it is not used.** Both designs exist, with different trade-offs.
- **Air-gapped operation.** Some devices sign over QR codes or a microSD card and never connect to a computer at all. This removes an entire class of attacks.
- **Passphrase and multisig support.** These unlock stronger setups, covered below.
- **No cloud recovery services you cannot disable.** Be cautious about any feature that splits or sends your seed material off the device, even as an opt-in.

Well-known names in this space include Coldcard, Trezor, BitBox, Foundation, Blockstream Jade and Ledger. Each has a different philosophy and its own history. Read recent independent reviews and changelogs before buying, because security claims and product lines change.

### Buy it safely

The supply chain is an attack surface.

- **Buy directly from the manufacturer** or an authorised reseller. Never from an online marketplace or a second-hand listing.
- **Check tamper-evident packaging.** Assume any pre-written seed card or pre-set PIN is a scam. A genuine device is blank.
- **Verify the firmware** with the manufacturer’s instructions when you set it up, and update only through the official app.
- **Generate the seed on the device**, never on your computer, and never accept a seed provided to you.

### Setting it up: the seed and the backup

The seed is everything. Treat the backup like cash that cannot be replaced.

```text
Do                                     Do not
-------------------------------------  --------------------------------
Write words by hand on paper or        Photograph the seed
stamp them into metal                  Store it in a password manager
Store two copies in two places         Type it into any website or app
Test recovery with a small amount      Keep it next to the device
Use a PIN you can remember             Share it with "support"
```

Before you fund the wallet seriously, do a **recovery test**. Send a small amount, wipe the device or use a second one, restore from the seed, and confirm the same addresses appear. Many losses happen because the backup was never tested.

### The passphrase: a hidden wallet

A passphrase turns one seed into many wallets. The same 24 words plus a different passphrase generate a completely different set of addresses.

Two common uses:

- **Protection against theft of the seed.** If someone finds your paper backup, they still cannot reach the funds without the passphrase.
- **A decoy wallet.** Keep a small balance on the plain seed, and the real funds behind the passphrase. Under duress you can reveal the decoy.

The risk is serious: if you forget the passphrase, **the funds are gone forever**. There is no reset. Back it up separately from the seed, in a different place. A passphrase is powerful and unforgiving, so use it only if you will manage it properly.

### Multisig: removing the single point of failure

With a multisig wallet, spending requires, for example, two signatures out of three keys. Those keys can sit on three different devices in three locations.

```text
2-of-3 multisig example

Key 1  Hardware wallet A   (at home)
Key 2  Hardware wallet B   (in a safe elsewhere)
Key 3  Backup key          (with a trusted party or deposit box)

Any two can spend. Losing one key does not lose the funds.
```

Multisig is excellent for larger holdings, but it adds complexity and a new privacy cost: on-chain, multisig scripts can be distinguishable from ordinary single-key spends, depending on the type. You must also back up the wallet **descriptor**, not only the seeds. Start with single-signature, and move to multisig when your holdings justify it.

### Using a hardware wallet with the wallets from Part 5

```text
Electrum + hardware   Strong support. Good daily manager for cold storage.
Bitcoin Core + HWI    Works through PSBT. More manual, fully self-hosted.
Sparrow + hardware    Popular combination, especially with your own node.
Wasabi + hardware     Fine for ordinary spending and storage. NOT usable
                      for automatic CoinJoin; mix in a hot wallet, then
                      move to cold storage.
```

### Verify every address on the device

We covered address poisoning earlier. The hardware wallet is your defence, but only if you use it properly. When you receive, ask the device to display the receiving address and compare it character by character with what the computer shows. When you send, read the full destination on the device, not just the first and last few characters.

### Common ways people lose money

- Entering the seed phrase into a “recovery” website after a fake support message.
- Buying a pre-initialised device from a marketplace.
- Never testing the backup, then discovering a mistake years later.
- Forgetting a passphrase.
- Keeping the only copy of the seed in a single house.

With storage covered, the next question is how to check that a payment really happened without trusting whatever a website tells you.

## 7. Verifying Bitcoin Transactions Without Trusting Anyone

Verification answers three questions. Did the payment really happen? Did it reach the right address and amount? Is it final enough to rely on? Doing this well also means not leaking your own activity while you check.

### Step 1: Find the transaction ID

Every Bitcoin transaction has a 64-character hexadecimal ID, the **txid**. Your wallet shows it after you send. The recipient can ask you for it, and you can look it up yourself.

```text
Example txid (format only):
3f2a9c1e5b7d4e8a9c217d4e5f6a8b90c1d2e3f405162738495a6b7c8d9e0f1a
```

A txid proves nothing by itself. It is a lookup key. What matters is what the chain says about it.

### Step 2: Read the transaction

Open the txid in a block explorer, or better, in your own node. Check four things.

```text
Check             What to confirm
----------------  ---------------------------------------------------
Outputs           The recipient address and exact amount are present
Confirmations     Number of blocks on top of the one containing it
Fee               Reasonable for the size; explains confirmation speed
Status            Confirmed, or still in the mempool (unconfirmed)
```

Compare the destination address **in full**, not only the first and last characters. Remember address poisoning: lookalike addresses are cheap to generate.

### Step 3: Understand confirmations

- **Zero confirmations.** The transaction is broadcast and sitting in the mempool. It can be replaced if it signalled RBF, and it can be dropped. Do not hand over goods based on this.
- **One confirmation.** It is in a block. A short chain reorganisation could still undo it, though this is uncommon.
- **Three confirmations.** Reasonable for modest amounts.
- **Six confirmations.** The traditional standard for large amounts.

The larger the value, the more confirmations you should wait for. The decision is yours as the receiver.

### Step 4: Pick your verification source

This is where privacy and trust trade off.

```text
Source                   Trust needed         Privacy cost
-----------------------  -------------------  ------------------------------
Your own full node       None                 None (query stays local)
Self-hosted explorer     None                 None (e.g. mempool.space
                                              instance on your node)
Public block explorer    Trust the site       Site learns your IP and the
                                              txids/addresses you look up
Public explorer via Tor  Trust the site       IP hidden, queries still seen
Wallet only              Trust server/wallet  Depends on wallet back end
```

If you paste your own address into a public explorer, the site can link that address to your IP address and browser. For a private setup, use your own node, or a self-hosted explorer on top of it. At minimum, use Tor Browser and avoid searching addresses you want to keep unlinked.

### Verifying with your own node

If you run Bitcoin Core, you can query it directly. A few useful commands:

```text
bitcoin-cli getrawtransaction <txid> true
bitcoin-cli gettransaction <txid>
bitcoin-cli getblockchaininfo
bitcoin-cli getmempoolentry <txid>
```

The first shows the decoded inputs and outputs of any transaction when your node has transaction indexing enabled. The second reports wallet transactions and their confirmation count. Because the data comes from software you run and blocks you validated, nobody can feed you a false history.

### Verifying an address before you send

Before sending, confirm the address through a second channel. If a counterparty sends you an address by email or chat, call them or use another trusted channel to verify at least several characters at the start, middle and end. Messages can be altered, and clipboard malware can swap addresses at copy time.

```text
Checklist before sending
[ ] Address pasted from a trusted source, not from tx history
[ ] Full address compared, not just first/last characters
[ ] Address re-read on hardware wallet screen
[ ] Amount and fee match what you intended
[ ] Test with a small amount first, if the sum is large
```

### Proving you made a payment

Sometimes you must prove a payment to a third party, for example a merchant or a dispute. For Bitcoin this is simple, because everything is public. You give them the txid, the address and the amount. They confirm it themselves.

This simplicity is also a privacy cost: once the recipient knows the txid, they can follow your change output and see your further activity. Keep that in mind when paying someone you do not fully trust. It is another reason to separate wallets by purpose.

### Signing messages: proving you control an address

A wallet can sign an arbitrary message with the key of an address. Anyone can verify the signature against the address. This proves control without moving funds, and without revealing the private key. It is useful when a counterparty asks you to prove that you own the address you gave them.

### Verifying software and downloads

Verification is also about wallet binaries. A tampered installer is the easiest way to steal a seed phrase. Before running Bitcoin Core, Electrum, Sparrow or Wasabi, verify the download.

1. Download the installer and the signature file from the official site.
2. Import the developer’s public key from a channel you can cross-check.
3. Verify the signature with GPG, and check the file hash.
4. If anything does not match, delete the file and start again.

```text
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Skipping this step is how many real thefts happen.

### Common mistakes

- Treating one confirmation on a large payment as final.
- Looking up your own private addresses on a public explorer from your home IP.
- Trusting a screenshot of a transaction. Screenshots are trivial to forge. Always check the txid yourself.
- Skipping signature checks on wallet downloads.

This completes the Bitcoin half of the guide. You now know how to buy, store, manage and verify. Next we change worlds and look at Monero, where much of the work we just did is performed by the protocol.

## 8. Monero: How the Cryptography Hides Everything

Bitcoin asks you to build privacy on top of a transparent ledger. Monero hides the three things that analysts rely on, inside the protocol, for every transaction, with no opt-in.

```text
What a Bitcoin tx reveals          How Monero hides it
---------------------------------  ----------------------------------
Who SENT it (input addresses)      Ring signatures (decoy inputs)
Who RECEIVED it (output address)   Stealth addresses (one-time keys)
HOW MUCH was sent                  RingCT (hidden amounts)
Where it came from (IP)            Dandelion++ and Tor/I2P support
```

Privacy is **mandatory**. There is no transparent mode, so there is no small “private pool” that stands out. Every user is in the same crowd.

### Your keys and your address

A Monero wallet has two pairs of keys.

- **Spend key.** Authorises spending. Keep it secret, like a Bitcoin private key.
- **View key.** Lets someone see incoming transactions, but not spend. Useful for audits and for proving a payment.

Your public address (long, starting with `4` on mainnet) encodes the public versions of both. The wallet seed is normally 25 words and regenerates both key pairs.

```text
Seed (25 words)
   |
   +--> Private spend key --> Public spend key  \
   |                                              >-- Primary address
   +--> Private view key  --> Public view key   /
```

### Stealth addresses: hiding the receiver

When someone pays you, they never put your address on the blockchain. For each payment the sender derives a brand-new, one-time destination key from your public address plus a random value only they know.

```text
One-time output key = Hash(r * ViewPub) * G + SpendPub

r          random number chosen by the sender for this tx
ViewPub    receiver's public view key
SpendPub   receiver's public spend key
```

Only you can recognise the output, by scanning with your private view key. Only you can spend it, using your private spend key. To everyone else it is a random-looking key that is unrelated to any address.

Result: **two payments to the same address look unconnected on-chain.** This is why address reuse is not a privacy problem in Monero the way it is in Bitcoin.

### Ring signatures: hiding the sender

When you spend, you do not point at one output. You sign with a **ring** that contains your real output plus decoy outputs taken from other transactions. The signature proves that one member of the ring authorised the spend, without saying which.

```text
Ring of 16 possible inputs

[ out A ] [ out B ] [ out C ] [ YOURS ] [ out E ] ... [ out P ]

Observer sees: "one of these 16 was spent"
Observer cannot tell which
```

The current network uses a ring size of 16, meaning each input has 15 decoys. The wallet picks decoys according to a distribution that mimics how real outputs are spent, so that fakes are hard to distinguish from the real thing.

A deliberate side effect: the chain does not tell you an output was spent. That would require pointing to the real input.

### Key images: stopping double spends

If the sender is hidden, how does the network stop someone from spending the same output twice? Each real input produces a unique **key image**, a value derived from the private key and the output. Nodes remember all key images. If the same one appears again, the transaction is rejected.

The key image cannot be traced back to the output it came from, so it blocks double spends without revealing which ring member was real.

### RingCT: hiding the amount

Monero hides amounts using **Pedersen commitments**, a cryptographic way to commit to a number without revealing it, while allowing the network to check that inputs equal outputs plus fee.

To prevent a sender from committing to a negative or enormous number, each output carries a **range proof** that shows the hidden amount lies within a valid range. Monero uses Bulletproofs+, which are compact and cheap to verify.

```text
Public on the chain:     commitments (look like random points)
Proved without showing:  sum(inputs) = sum(outputs) + fee
Proved without showing:  every output amount is non-negative and in range
```

The fee is visible. The receiver learns the amount, because the sender passes it to them in an encrypted field.

### The network layer: Dandelion++

Hiding data on-chain is not enough if an observer can see which node first broadcast the transaction. Monero uses **Dandelion++**: a transaction first travels along a random “stem” through a few peers, and only later spreads widely in a “fluff” phase. This makes it much harder to tie the first broadcast to your IP.

For stronger protection, run your wallet or node over **Tor or I2P**. Many Monero wallets have built-in proxy settings for this.

### What Monero does not hide

- That a transaction happened, and its time.
- The fee.
- Your IP address if you broadcast from your home connection with no anonymity network.
- Anything you reveal outside the chain: an invoice, a shipping label, an exchange record.

Like every privacy system, it protects the ledger. It does not protect you from your own disclosures.

### The upgrade you should watch: FCMP++

Ring signatures give each input an anonymity set of 16. The planned upgrade called **FCMP++** (full-chain membership proofs) replaces rings with a proof that your input is one of all eligible outputs on the chain, which would expand the anonymity set into the tens or hundreds of millions.

As of this writing in December 2026, reports describe a tentative target around March 2027, but I could not find an official activation date or fork height, and some websites claim it already shipped. Treat those claims with caution and check the official Monero project site before relying on any date. After the fork, wallets must be updated, and some features such as hardware wallet and multisig support were reported as still in progress during testing.

### Summary

```text
Property        Technique              Effect
--------------  ---------------------  -------------------------------
Sender          Ring signature         Real input hidden among decoys
Receiver        Stealth address        Every payment goes to new key
Amount          RingCT + Bulletproofs+ Value hidden, still verifiable
Double spend    Key images             Blocks reuse without tracing
Network         Dandelion++, Tor/I2P   Origin of broadcast obscured
```

Now that you know how it works, the natural question is how it compares with the other well-known privacy coin, Zcash.

## 9. Monero vs Zcash: Two Different Answers to the Same Problem

Monero and Zcash are the two best-known privacy coins, and they are often compared as if they were rivals with the same design. They are not. They make opposite choices about how privacy should work, and each choice has consequences.

### The core difference in one picture

```text
MONERO                               ZCASH
-----------------------------------  ------------------------------------
Privacy is the only mode.            Two modes: transparent and shielded.
Every tx hides sender, receiver,     Shielded txs hide sender, receiver
and amount.                          and amount using zk-SNARKs.
Decoy-based: you hide in a crowd     Proof-based: the proof shows a valid
of other outputs.                    note exists, without naming it.
No trusted setup.                    Modern pools (Orchard) need no
                                     trusted setup.
```

The philosophical gap is simple. Monero says privacy must be the default for everyone, or it becomes a signal. Zcash says users can choose, and that the cryptography is strong enough to make the shielded choice excellent.

### How Zcash hides data

Zcash uses **zero-knowledge proofs** (zk-SNARKs). A shielded transaction contains a proof that says: “I own some notes in the pool, I am spending them correctly, and the totals balance”, without saying which notes, who owns them, or how much.

Zcash has had several shielded pools over time. Sprout was first, Sapling followed, and Orchard is the current main one. In 2026 a further upgrade called Ironwood introduced a replacement shielded pool whose soundness is backed by a machine-checked proof, and holders reportedly moved into it quickly.

Two features worth knowing:

- **Unified addresses.** One address string can contain several receiver types. Wallets can then route a payment to the most private receiver both sides support.
- **Viewing keys.** Like Monero’s view key, they allow selective disclosure.

### Where each design is stronger

**Zcash strengths**

- **A mathematically cleaner anonymity set.** In a shielded pool, a spend is hidden among all notes in that pool, not just 16 chosen decoys. The set size of a pool has been reported in the hundreds of millions of notes.
- **Efficient verification and light clients.** Proofs are small and quick to check.
- **Selective transparency.** Companies and regulated users can choose to use transparent addresses, which makes integration with exchanges easier.
- **Hardware wallet progress.** Reports indicate shielded Zcash became available on Ledger devices in late 2026.

**Monero strengths**

- **Mandatory privacy.** Because everyone is private, no one is singled out for using privacy. Every transaction contributes to the same crowd.
- **No transparent leakage path.** There is no way to “accidentally” send from a public address and reveal your history.
- **No trusted-setup history.** Monero never depended on a ceremony to generate parameters.
- **Simple user model.** One address type, one behaviour.
- **Battle-tested over a decade** with frequent scheduled upgrades, and an upgrade (FCMP++) planned to move its sender anonymity from a ring of 16 toward the entire chain.

### The weak points, stated honestly

No system is perfect. Here are the real limitations researchers and critics discuss.

```text
Monero weaknesses today               Zcash weaknesses today
------------------------------------  --------------------------------------
Sender anonymity set is only 16        Optional privacy means a portion of
(until FCMP++ ships).                  supply and transactions is public.
Decoy selection can be attacked        Moving money between transparent and
statistically, especially with         shielded pools can leak by amount and
timing analysis or a malicious         timing ("t to z to t" correlation).
node seeing many txs.

Delisted on some exchanges due to      Tracking firms try to correlate
regulatory pressure.                   shielding/unshielding events.

Hardware wallet support is limited     A 2026 bug scare in the Orchard pool
and FCMP++ support in progress.        was handled via the turnstile
                                       mechanism; confidence depends on
                                       the integrity of the proof system.
```

Note the Zcash point on the left side of the pool boundary. Privacy depends on how people actually use the system, not on the maximum capability. If most funds sit in the transparent pool, the shielded crowd is smaller in practice, and people who unshield with a recognisable amount can be linked.

### What the adoption numbers say

The share of Zcash supply held in shielded pools rose sharply during 2025 and 2026. Different trackers disagree on the exact figure, and quarterly reports put it roughly between the mid-twenties and about 30 percent of circulating supply during 2026. Another analysis reported that the share of shielded *transactions* hit about 59 percent in February 2026, driven by wallets that default to shielded transfers.

Those are real improvements. They also show the structural point: Zcash’s privacy is a moving target that depends on wallet defaults and user behaviour. Monero’s is fixed at 100 percent by design.

### Address linkage and identity

This ties back to the central theme of the guide.

- In **Monero**, two payments to the same address cannot be linked, because each uses a fresh one-time key. Your subaddresses are never visible on-chain.
- In **Zcash**, a transparent address behaves like Bitcoin: all payments to it are linked. A shielded address hides them. A unified address may contain both, and the wallet decides which receiver a payment uses.

For an everyday user, the safer habit with Zcash is to use shielded-only addresses and avoid ever interacting with the transparent pool, so there is never a visible bridge between your identity and your coins.

### Supply and governance

The two projects differ outside cryptography.

- **Monero** has a tail emission (a small, constant reward after the main supply is issued) which pays miners permanently. It is developed by a decentralised group of contributors funded by community donations.
- **Zcash** has a fixed 21 million supply and an organisational history that includes a development fund model. Governance and funding structures have changed over time, so check the current arrangement if this matters to you.

### Which should you choose?

It depends on the job.

```text
You want...                                      Lean toward
-----------------------------------------------  -----------
Privacy as the default, no choices to get wrong  Monero
Integration with services that accept            Zcash
regulated rails and selective disclosure
To avoid trusted-setup history and keep a        Monero
simple model
Proofs covering a very large anonymity set       Zcash (shielded)
Now, plus a planned jump for sender privacy      Monero (after FCMP++)
```

This guide goes deeper on Monero, because its model makes address and dust problems vanish in a way that is easy to demonstrate. That does not mean Zcash is a bad tool. It means the two tools demand different habits.

The next chapter shows why Monero does not need the mixing and dust management techniques we spent so long on in Bitcoin.

## 10. Why Monero Needs No Mixing and No Dust Management

In Bitcoin, privacy is a workflow: separate wallets, coin control, labels, CoinJoin, dust freezing. In Monero, most of that workflow does not exist. This is not laziness. It is a consequence of what the chain exposes.

To see why, go back to the four links from Part 1.

```text
Link                 Bitcoin                     Monero
-------------------  --------------------------  ---------------------------
Address <-> address  Exposed by shared inputs,   Hidden. Outputs are one-time
                     change, reuse                keys; inputs hide in rings
Value <-> value      Exposed. Amounts are         Hidden by RingCT
                     public and traceable
Identity <-> address Depends on your own care     Same, at the point you
                                                  disclose or use KYC
Network <-> tx       Depends on your setup        Helped by Dandelion++,
                                                  Tor/I2P
```

### Why “mixing” is the wrong frame

A Bitcoin mixer exists to create doubt in a graph where every edge is visible. Monero has no such graph to repair.

- **Every input is already mixed.** When you spend, your input is signed inside a ring with decoys. A third party cannot point at one output and say “this was the one spent”.
- **Every output is already unlinkable.** The destination is a one-time key, so the output cannot be tied to your address, even by someone who knows that address.
- **Every amount is already hidden.** Without visible values, an analyst cannot match “1.37 in, 1.37 out” across hops, which is the most reliable way to trace through Bitcoin mixers and peel chains.

So each Monero transaction does, in a small way, what a CoinJoin does. The crowd is every transaction, not a special round that needs a coordinator and a minimum number of volunteers.

### No coordinator, no legal exposure from a service

Bitcoin CoinJoin relies on coordinators. As we saw, the best-known one shut down in 2024 under regulatory pressure, and developers of another mixing wallet were prosecuted. Monero does not have a mixing service to shut down, because mixing is part of how every transaction is built. There is no “mixed” versus “unmixed” status for a regulator or exchange to flag by looking at the chain alone.

That is a design property, not legal advice. Exchanges and jurisdictions can still restrict or delist Monero, which is a separate matter from how the protocol works.

### No dust attack in the Bitcoin sense

The Bitcoin dust attack works because three things are true.

1. Inputs are public.
2. Multiple inputs in one transaction imply common ownership.
3. The attacker can see which of your addresses received the dust and then watch where it goes.

In Monero:

- The attacker can send you a tiny amount, but they cannot see **which output is yours** after receiving it, and the receiving address does not appear on-chain.
- If you spend it alongside other outputs, each input hides inside its own ring. The observer sees ring members, not your outputs.
- There is no on-chain address graph for the attacker to extend.

So a Bitcoin-style “do not touch the dust” rule is not needed for privacy.

```text
Bitcoin:  Dust received -> do NOT spend, freeze it.
Monero:   Dust received -> invisible link. Spending is a fee question,
          not a privacy question.
```

There is a practical issue in the other direction. Tiny outputs cost more in fees to spend than they are worth. Many wallets simply handle selection for you, and you do not need to micromanage.

### “Do I need to consolidate UTXOs?”

In Bitcoin, consolidation is dangerous for privacy, because it merges addresses into one cluster. In Monero, there is no address to merge. Merging many outputs into one transaction does reveal that those inputs belong to the same transaction, but it does not reveal which ring members were real, and it does not expose your address.

The real reasons to consolidate in Monero are practical:

- Large transactions with many inputs are bigger and cost more.
- A wallet with a huge number of small outputs can take longer to build a transaction.

So consolidate when it saves you money or avoids wallet limits, not for privacy reasons.

### The honest caveats

Privacy in Monero is strong, not absolute. Researchers have documented real limitations, and a good guide should list them.

- **Ring size 16 is a limited anonymity set.** Statistical analysis, especially when combined with other data, can narrow the likely real input in some cases. FCMP++ is intended to address this.
- **Poisoned outputs.** If an adversary sends you outputs, and later spends or tracks the same outputs they control, they can eliminate decoys from rings that include their known outputs. This weakens the privacy of some inputs, in certain situations, but it does not reveal your address.
- **Timing and behaviour.** If you receive a payment, immediately spend the exact amount, and do so from a single IP, your behaviour can create correlations that the cryptography cannot remove.
- **Your node and network.** A remote node you do not control learns your IP address and which transactions you asked about. Use your own node, or Tor.
- **Off-chain data.** An exchange record, an invoice, or a shipping label is outside the protocol.

### What to do in practice

Monero does not remove the need for habits. It changes which habits matter.

```text
Bitcoin habit                  Monero equivalent
-----------------------------  -----------------------------------------
Fresh address per payment      Fresh subaddress per payer (Part 12)
Freeze dust                    Not needed for privacy
CoinJoin before spending       Not needed
Labels to avoid merging        Labels still useful for bookkeeping
Verify via own node            Use own node or Tor (Part 13)
Separate wallets by purpose    Use separate accounts or wallets
Do not reuse addresses         Reuse is not a chain-level link, but
                               still gives the payer a way to correlate
```

That last line deserves emphasis. Even though two payments to the same Monero address cannot be linked on-chain, **the payer knows both came to the same address** and can correlate them. The protection is against third parties, not against your counterparties. This is why we use subaddresses.

### The practical reason to like this

The best privacy system is one you can use without thinking. For most people, a Bitcoin privacy workflow has many steps that can fail. A single forgotten freeze or a single wrong input selection can undo months of care. Monero removes many of those failure points by making the safe behaviour the default behaviour.

That does not make it a magic shield. It makes mistakes harder to commit.

With the theory done, we move to practice: how to get XMR in the first place when your money starts as fiat.

## 11. Getting XMR: From Fiat to Bitcoin to Monero

Many exchanges have delisted Monero under regulatory pressure, and fiat on-ramps for it are rare. So the most common route is two hops: fiat to Bitcoin, then Bitcoin to Monero. The second hop is where your transaction graph is cut.

```text
Fiat  ->  BTC (exchange or P2P)  ->  Your BTC wallet  ->  Swap  ->  XMR wallet
          [identity known]           [fresh address]      [cut]     [subaddress]
```

This chapter walks through each step, what each party learns, and where people go wrong. Rules differ by country. Check that using a swap service and holding Monero is lawful where you live before you start.

### Step 0: Set up the Monero wallet first

You need a destination before you start. Install a Monero wallet from the official source and verify the signature, as described for Bitcoin wallets in Part 7.

Good options include the official GUI, Feather Wallet (desktop) and mobile wallets such as Cake Wallet or Monerujo. Each has trade-offs in node handling and features, so read current reviews before you choose.

When you create the wallet:

- Write down the 25-word seed on paper or metal. The same rules apply as for Bitcoin: no photos, no cloud notes.
- Note the **restore height** if the wallet shows it. It speeds up recovery later.
- Set a strong wallet password, which protects the local file, not the seed.
- Choose your node: your own node is best. Otherwise connect over Tor, or at least use a remote node you trust.

### Step 1: Buy BTC

Use one of the routes in Part 3. If you use a KYC exchange, remember that the withdrawal address is permanently linked to you. Withdraw to a fresh address in your own Bitcoin wallet, or in some cases directly to the swap service.

Withdrawing first to your own wallet has two advantages. You verify that you control the coins, and you create a pause, which breaks the “instant” timing pattern.

### Step 2: Choose a swap method

There are three main categories. Each moves trust in a different place.

```text
Method                 How it works                    Trust / risk
---------------------  ------------------------------  --------------------------
Instant swap services  You send BTC to a deposit        You trust the service to
(custodial)            address; they send XMR to you.   deliver. May freeze or
                       Often no account.                require KYC. Rates vary.
Aggregators            A site that compares several     Same trust as the chosen
                       swap providers.                  provider, plus the site.
Atomic swaps /         Peer-to-peer swap enforced by    Non-custodial. Newer, needs
Decentralised P2P      cryptography or escrow, with     more technical care and
                       no central custodian.            liquidity may be limited.
```

Typical examples of these categories exist and change over time. Verify the current name, domain and reputation from several independent sources, because **fake swap sites and cloned domains are common**. Bookmark the correct address after you confirm it.

For a decentralised route, projects such as atomic swap tools for BTC and XMR, and decentralised Monero exchanges, aim to remove the custodian. They are less convenient but reduce trust.

### Step 3: Prepare the transaction

Before sending, do these in order.

1. **Create a fresh Monero subaddress** in your wallet for this swap.
2. **Create a fresh Bitcoin refund address** in your BTC wallet. If the swap fails, the service needs somewhere to return funds. Never use an address tied to your identity.
3. **Do a small test swap** if the amount is large. Fees and rates become visible without much risk.
4. **Check the rate, the fee and the minimum.** Rates have a spread. Do not compare only the headline fee.
5. **Read the service’s terms** on KYC, limits and holds. Some freeze flagged funds.

### Step 4: Execute the swap

```text
1. On the swap site: choose BTC -> XMR, paste your XMR subaddress.
2. Re-read the whole address. Compare it with your wallet screen.
3. The site gives you a BTC deposit address and an amount.
4. From your BTC wallet, send exactly that amount to that address.
5. Wait for the required BTC confirmations.
6. XMR is sent to your subaddress and appears after the network
   confirms it.
```

Expect XMR funds to be locked for roughly ten blocks, about twenty minutes, before you can spend them. This is a normal Monero rule.

Save the order ID in case of a dispute, and take your time. If something looks off, such as a changed address, a surprise fee, or a message demanding extra verification, stop and do not send more funds.

### What each party learns

```text
Party              Learns
-----------------  ------------------------------------------------------
KYC exchange       Your identity, your BTC withdrawal address
Chain analysis     BTC withdrawal went to a fresh address, then to a swap
Swap service       BTC deposit, your XMR address, possibly your IP
Monero chain       Nothing about the BTC side (the graph stops here)
You                Your XMR in a subaddress that nobody can link on-chain
```

The swap service is the one party that sees both sides. That is why choosing a provider with a good reputation, and connecting over Tor, matters. Their logs, if they exist, are the only bridge across the cut. Do not assume that no logs exist.

### Reduce correlations around the swap

The Monero chain does not reveal the link, but observers can still correlate by amount and timing.

- Avoid swapping the exact amount you withdrew from an exchange within minutes of the withdrawal.
- Split large amounts into several swaps at different times, if that fits your situation.
- Avoid a pattern like “same amount, same hour, every week”.
- Do not post screenshots of your swap, your address or your wallet.
- Use Tor or a VPN-over-Tor setup you understand, rather than your home IP, when you interact with the swap site.

### Alternatives to the two-hop route

- **Decentralised P2P Monero markets.** Some platforms let you trade fiat for XMR directly with escrow, avoiding BTC entirely. Liquidity and payment methods vary.
- **Accepting XMR for work or sales.** Receiving payment in XMR skips the buying step.
- **Cash trades.** In person trades reduce digital trails but carry physical and scam risks.

### Common mistakes

- Using a lookalike swap website found through an advert or search result.
- Reusing the same Monero address for every swap and every payer.
- Sending from the exchange straight to the swap without understanding that the exchange knows the destination.
- Ignoring the minimum or the amount, causing the swap to hang.
- Panic-clicking in support chats, where scammers pose as helpers.

### After the XMR arrives

The XMR is now in your wallet, but your job is not finished.

- Wait for the unlock and confirm the balance in your wallet.
- Make a **backup** of the seed if you have not already.
- Test a small outgoing transaction to a second subaddress of your own, so you know the wallet works.
- Keep the swap order details for your own records, if you need them for taxes.

The next chapter explains how to organise your wallet, and why you should almost never use the main address.

## 12. Accounts and Subaddresses: Why Not Use the Main Address

A Monero wallet gives you a lot of addresses, but only one of them is the “main” one. Almost every privacy rule in this chapter boils down to a single habit: **do not hand out your primary address.**

### The structure of a Monero wallet

One seed produces one primary address. From that same seed, the wallet can derive many **accounts**, and each account can have many **subaddresses**.

```text
Seed (25 words)
 |
 +-- Account 0  (contains the primary address)
 |     +-- Subaddress 0,0   <- primary address (starts with 4)
 |     +-- Subaddress 0,1   (starts with 8)
 |     +-- Subaddress 0,2   (starts with 8)
 |
 +-- Account 1  "Freelance"
 |     +-- Subaddress 1,0
 |     +-- Subaddress 1,1
 |
 +-- Account 2  "Savings"
       +-- Subaddress 2,0
```

On mainnet, the primary address starts with `4`, and subaddresses start with `8`. They all recover from the same seed, so one backup covers everything. You do not need extra seeds or extra files.

### What a subaddress does

A subaddress is another receiving destination that points to your wallet. Funds sent to it arrive in the same wallet, and you can spend them freely. The difference is on the sender’s side.

- **Third parties cannot tell that two subaddresses belong to the same wallet.** Looking at two subaddresses, you cannot work out that they share a seed.
- **You can tell which subaddress was paid.** Your wallet labels incoming funds by the subaddress that received them, so you know who paid what.

So subaddresses give you what Bitcoin gives you with fresh addresses, but without the clustering risk.

### Why not use the primary address

This is the question that matters. Using the primary address for everything has several problems.

**1. It is a permanent public identifier.** If you publish the primary address on a profile, a website or a donation page, everybody who sees it knows the same address. Anyone can send you a tiny payment and claim a link. They cannot see your balance, but they can attach a persistent label to “the owner of this address”.

**2. Payers can correlate their payments.** When two different people both pay your primary address, each one knows it is the same destination. If they compare notes, or if one of them is a company, they can link their payments to each other and to you. With a subaddress per payer, this correlation is much harder.

**3. Integrated payment IDs and metadata.** The primary address is also the one most services, old tools and some exchanges assume. That makes it the most commonly leaked and the most commonly stored in third-party databases. A service that holds your primary address in a customer record permanently ties that address to you.

**4. It cannot be separated by purpose.** With a subaddress per client, you can see exactly which client paid. You can stop using a subaddress that has been leaked or abused, and you do not lose the wallet.

**5. A leaked or poisoned address is harder to retire.** If you have used the primary address publicly for years, you cannot change it without moving to a new wallet. Subaddresses are disposable.

```text
Primary address   Public, permanent, shared by everyone who ever paid you.
Subaddress        One per payer or purpose. Easy to create, easy to retire.
```

In short: using the primary address everywhere is the Monero equivalent of address reuse in Bitcoin. Not on-chain, but between you and your counterparties.

### Subaddresses versus accounts

They solve different problems.

- **Subaddresses** separate individual payers or invoices inside one purpose.
- **Accounts** separate whole categories of money inside one wallet, such as “income”, “savings” and “spending”, each with its own set of subaddresses and its own balance display.

A practical layout:

```text
Account 0  "Main"      Rarely used. Do not give out the primary address.
Account 1  "Receive"   One subaddress per payer. Label every one.
Account 2  "Savings"   Only moved to when you consolidate.
Account 3  "Spending"  Funds you plan to use soon.
```

Note the limits. Accounts inside one wallet all share one seed, so they are for organisation, not for strong separation. If one needs to stay completely unlinked from another, for example for a business and a personal identity, use **separate wallets with separate seeds**.

### A good labelling system

The wallet lets you label every subaddress. Treat that as mandatory.

```text
Account 1 "Receive"
  1,1   client-A, invoice 12
  1,2   client-B, invoice 03
  1,3   donation page, public (rotate quarterly)
  1,4   swap 2026-12, BTC->XMR
  1,5   friend-C, repayment
```

When funds arrive, you know exactly where they came from, and you can retire an address by simply not giving it out again. Labels are stored in the wallet file, so keep a backup of the file or export the labels, because the seed alone does not restore them.

### Public addresses: donations and websites

If you must publish an address publicly, for donations or a storefront, do not use your primary address. Use a dedicated subaddress, and rotate it from time to time. Better still, use one wallet for public receipts and another for private holdings, so that anyone who watches the public address cannot be tied to your main funds.

Be aware of one limitation: with a plain subaddress, everyone paying it knows the same destination. If you want a unique destination per visitor, you need a payment server that creates a new subaddress for each order. This is how many merchant tools work.

### Payment IDs and integrated addresses

Older Monero systems used **payment IDs** to tell payments apart, often attached to an address. That approach is deprecated. Plain payment IDs leaked information and are no longer recommended, and modern wallets use subaddresses instead. If a service still asks you for a payment ID, be careful and read its documentation. In most new work, you should use a unique subaddress per order.

### Operating habits

- Create a new subaddress before you share anything.
- Label it with the payer and purpose before it leaves your hands.
- Never publish the primary address.
- Keep different identities in different wallets.
- Avoid sending from your “public receipts” wallet into your private savings wallet right away. Timing and amounts are still correlations that sit outside the protocol.
- Keep software updated. Address formats and wallet features evolve, and the planned FCMP++ upgrade is expected to bring new address-related work with it.

### Quick FAQ

Can someone tell that two of my subaddresses belong to me? Not from the blockchain.

Do I need a separate seed for each subaddress? No. One seed recovers them all.

Will using lots of subaddresses slow my wallet? Slightly, because the wallet scans for more outputs, but the effect is small for normal use.

Is it a problem if I reused a subaddress by accident? Not on-chain. It only tells that one payer, or whoever saw it, that the same destination received more than once.

Subaddresses answer how to receive safely. The remaining question is how to prove, on request, that a payment arrived or was sent. That is the subject of the next chapter.

## 13. Verifying Monero Transactions

In Bitcoin you can prove a payment by pointing at a public transaction. In Monero you cannot, because the chain does not show the recipient or the amount. A Monero txid on its own proves only that some transaction exists.

This looks like a problem, but the design provides better tools: **cryptographic payment proofs** that reveal exactly what you choose, and nothing else.

### What a block explorer can and cannot show

A Monero block explorer can show you a transaction’s fee, its size, how many confirmations it has, and the ring members for each input. It cannot show who paid, who received, or how much.

```text
Visible on a public explorer      Hidden by design
--------------------------------  ----------------------------------
Transaction exists, txid          Sender
Block height, confirmations       Recipient
Fee, size                         Amount
Key images, ring members          Which ring member was real
```

That means **you cannot verify a payment by pasting a txid into an explorer.** If someone shows you a screenshot saying “I paid you”, the screenshot proves nothing. You verify with your own wallet or with a proof.

### Method 1: Check your own wallet (the receiver)

If you are the receiver, your wallet is the verifier. It scans the chain with your private view key and finds outputs that belong to you.

- Open your wallet, connected to your own node or over Tor.
- Wait until it is synced to the current block height.
- Find the incoming transfer. Confirm the amount, the subaddress and the txid.
- Wait for the output to unlock, which takes ten blocks (about twenty minutes), before you treat the funds as spendable.

This is the most private verification, because you reveal nothing to anyone.

For larger amounts, wait for more confirmations before releasing goods or services, as you would in Bitcoin. Many exchanges and merchants use ten or more.

### Method 2: A view-only wallet

A **view-only wallet** holds only your private view key and public spend key. It can see incoming payments but cannot spend. It is ideal for a shop server that must notice payments without holding spending power.

```text
Full wallet       Spend key + view key  -> can send and receive
View-only wallet  View key only         -> can see incoming, cannot spend
```

Warning: sharing a view key reveals your **entire incoming history** for that wallet or account. Give it only to someone you trust fully, such as your own accountant or your own server. Do not paste a view key into a website.

### Method 3: Proofs the sender can produce

When you send a payment, your wallet generates a secret value for that transaction, the **transaction key**. You can use it, or related proof tools, to prove to a third party that you paid a specific address in a specific transaction.

There are several proof types. In the command-line wallet they look like this.

```text
get_tx_key <txid>
   -> prints the secret tx key for a transaction you sent

check_tx_key <txid> <txkey> <address>
   -> anyone can run this to confirm that <address> received funds
      in <txid>, and see how much

get_tx_proof <txid> <address> [message]
   -> produces a signed proof (OutProof) for a specific address;
      the optional message ties it to a context

check_tx_proof <txid> <address> <message> <signature>
   -> verifies that proof
```

How to use them:

1. The sender runs the command and gives the proof to the receiver, or to an auditor.
2. The verifier checks it against the blockchain with their own wallet or node.
3. The proof reveals that one transaction paid one address and how much. It does not reveal your other activity.

Two more proof types exist for special cases.

```text
get_spend_proof <txid> [message]
   -> proves that you authorised the spending of this transaction

get_reserve_proof <amount> [message]
   -> proves that you control at least <amount> in your wallet
      (useful for solvency or collateral)
```

Before relying on any of these, check the documentation for your wallet version, because command names and options differ between the command-line wallet, the GUI and mobile apps. Some wallets expose proofs through menus instead.

### Keep the proof material

A warning that catches many people: after you send, the transaction key is stored in your wallet’s local data. If you lose the wallet file or later restore only from the seed, you may not be able to produce a proof for old transactions. If you ever expect a dispute, such as a purchase, a payroll payment or a large trade, do two things.

- Save the txid, destination address and transaction key right after sending, in your own records.
- Keep a backup of the wallet files, not only the seed.

### Where proof checking leaks information

Some websites offer a “check payment” form where you type a txid, an address and a tx key. This works, but you are giving all three values to the site operator. That reveals that the address received that amount in that transaction. For small, non-sensitive checks it may be fine. For anything sensitive, run the check in your own wallet or against your own node.

```text
Safe-ish:   Own wallet or own node verifies the proof
Risky:      A third-party web form that learns txid + address + key
Never:      Share your seed, spend key or private view key
```

### Verifying that a payment will not be reversed

Monero is final in the same way Bitcoin is: after enough confirmations, a payment is practically irreversible. Choose a confirmation count that fits the value. For a coffee, one or two is common. For goods worth thousands, wait for ten or more, which also covers the unlock time.

### Verifying the software itself

The supply-chain steps from Part 7 apply here too. Monero’s developers publish signed hashes. Verify them with GPG before running a downloaded wallet or node. A modified binary can steal funds without any visible warning.

### Verifying that you are on the right chain and node

If you use a remote node, remember that the node can lie about the state of the blockchain, or log your IP and queries. The more value is at stake, the more reasonable it is to run your own node. Running your own node also removes the need to trust anyone for the answers that your wallet shows.

### A short checklist

```text
Receiving a payment
[ ] Wallet synced to current height
[ ] Payment arrived at the correct subaddress
[ ] Amount matches the invoice
[ ] Waited for unlock and enough confirmations

Proving a payment you sent
[ ] Saved txid, address and tx key at the time of sending
[ ] Produced a proof using the wallet's proof tools
[ ] Shared only what the verifier needs

Always
[ ] Never share seed, spend key or private view key
[ ] Prefer own node, or Tor when using remote nodes
```

You now have the whole workflow, from buying coins to proving payments. The final chapter pulls it together into a short operating guide.

## 14. The OpSec Checklist and Closing Thoughts

If you remember one thing from this guide, make it this: **privacy tools fail at the edges, not in the cryptography.** The math is rarely what breaks. A reused address, a screenshot, a rushed swap on a fake website, a seed in a photo library: these are how real people lose privacy and money.

Here is the whole guide compressed into a working routine.

### The Bitcoin routine

```text
SETUP
[ ] Pick a wallet that fits your threat model (Part 5)
[ ] Verify the download signature before you run it
[ ] Create the seed on a hardware wallet when possible
[ ] Write the seed on paper or metal, two copies, two places
[ ] Test a recovery with a small amount
[ ] Add a passphrase only if you can back it up safely

RECEIVING
[ ] New address for every payer and purpose
[ ] Label the address before sharing it
[ ] Never post an address publicly if you can avoid it

HOLDING
[ ] Keep KYC coins and private coins in separate wallets
[ ] Freeze unexpected tiny deposits; never sweep them
[ ] Review labels before every spend

SPENDING
[ ] Use coin control; never mix wallets in one transaction
[ ] Match address types where you can
[ ] Verify the full destination on the hardware wallet screen
[ ] Use Tor or your own node for lookups
```

### The Monero routine

```text
SETUP
[ ] Install the wallet from the official source and verify it
[ ] Back up the 25-word seed and the wallet files
[ ] Use your own node, or connect through Tor

RECEIVING
[ ] Never hand out the primary address
[ ] One subaddress per payer or purpose, with a label
[ ] Separate wallets (not just accounts) for separate identities

BUYING
[ ] BTC first, to a fresh address in your own wallet
[ ] Swap with a provider you verified from independent sources
[ ] Fresh refund address; avoid matching amounts and timing
[ ] Test with a small amount first

VERIFYING
[ ] Receiver: check your own wallet, wait for unlock and confirmations
[ ] Sender: save txid, address and tx key right after sending
[ ] Never share the seed, spend key or private view key
```

### Mistakes that cost the most

These come up again and again.

1. **A seed phrase typed into a website or sent to a “support agent”.** No legitimate service ever needs it.
2. **An unverified download.** Fake wallet installers are a standard way to steal funds.
3. **A lookalike address copied from transaction history.** Address poisoning works because people trust what their wallet displays.
4. **Merging KYC coins with private coins.** One transaction can connect them permanently.
5. **A single backup in a single place.** Fire, flood or burglary then becomes a total loss.
6. **Talking about holdings.** Posts, screenshots and casual remarks are the most common privacy leak of all.
7. **Never testing recovery.** A backup you have not tried is only a belief.

### A realistic view of each tool

```text
Tool            What it gives you                  What it does not give you
--------------  ---------------------------------  --------------------------
Bitcoin wallet  Control of your keys               Privacy by default
CoinJoin        Weaker coin history links          Erasure of the source;
                                                   acceptance everywhere
Hardware wallet Key safety from malware            Transaction privacy
Monero          On-chain privacy by default        Protection from your own
                                                   disclosures or your IP
Subaddresses    Separation between payers          Separation of identities
                                                   (use separate wallets)
Own node + Tor  Hides queries and IP               Anonymity if you then
                                                   log in to a KYC service
```

### Choosing a path

- **If you are brand new:** buy a small amount, practice receiving to fresh addresses, practise a recovery, and only then scale up.
- **If you hold Bitcoin and want privacy:** separate wallets, strict coin control, a hardware wallet for savings, and your own node when you can.
- **If you want strong on-chain privacy with less work:** use Monero for the funds you want private, and treat the BTC-to-XMR swap as the point where you cut the graph.
- **If you hold both:** keep the same discipline in both, and do not let identity leak across them. Posting a Monero address and a KYC exchange account name in the same place defeats the purpose.

### Keep your expectations honest

Privacy is a spectrum, not a switch. Bitcoin can be made reasonably private with effort, but it was not designed for it, and the weak points are many. Monero provides far stronger defaults, but it is not invisible: your network, your behaviour and your off-chain records remain your responsibility. The protocol also continues to change, with FCMP++ the most important pending upgrade, so recheck the facts before relying on any detail in this guide, especially regulatory status, exchange support and wallet features.

This guide is educational. It is not legal, tax or investment advice. Laws on privacy tools, mixers and privacy coins differ widely and change often. Follow the rules where you live.

### Final word

The goal is not to vanish. It is to make sure that your financial life is yours to share, rather than a public file that anyone can open. Start with small, boring habits: a fresh address, a label, a verified download, a tested backup. They do more for you than any clever trick.

Stay safe, and verify everything yourself.

### Sources

Figures and claims about fast-moving topics were checked against these pages in December 2026. Treat them as a snapshot and re-verify.

- [CoinJoin ecosystem insights for Wasabi 1.x, Wasabi 2.x and Whirlpool (PETS 2026)](https://petsymposium.org/popets/2026/popets-2026-0061.php)
- [Wasabi Wallet review, coordinator landscape after the 2024 shutdown](https://coincodecap.com/wasabi-wallet-review-bitcoin-privacy-for-everyone)
- [Kruw coordinator thread on Bitcointalk](https://bitcointalk.org/index.php?topic=5498549.0)
- [Wasabi Wallet releases (v2.0.8, v2.0.8.1)](https://github.com/WalletWasabi/WalletWasabi/releases)
- [Monero FCMP upgrade, March 2027 target (CoinStats)](https://coinstats.app/news/46ac0949af17fe176f741e49a4af0441a38780bef6453e56b778b4b0ba5da308_Monero-FCMP-Upgrade-What-Changes-With-the-March-2027-Target/)
- [Monero FCMP++ status as of November 2026 (CoinStats)](https://coinstats.app/news/ba5bb47b283b9522cf31bed62feb6850116120e3a494b4a0680ac3bf426236df_Monero-FCMP-Explained-The-Next-Big-Privacy-Leap/)
- [Zcash Token Holder Report Q3 2026 (Messari)](https://messari.io/report/zcash-token-holder-report-q3-2026)
- [Zcash Token Holder Report Q2 2026 (Blockworks)](https://blockworks.com/api/investor-report/zcash-token-holder-report-q2-2026/pdf)
- [Encryption Supremacy: Zcash and Privacy in the Age of Scale (CoinDesk)](https://www.coindesk.com/research/encryption-supremacy-zcash-and-privacy-in-the-age-of-scale)
- [What Is a Dusting Attack? (Binance Academy)](https://www.binance.com/it/academy/articles/what-is-a-dusting-attack)
- [Bitcoin Address Poisoning Attacks (Jameson Lopp)](https://blog.lopp.net/bitcoin-address-poisoning-attacks/)
