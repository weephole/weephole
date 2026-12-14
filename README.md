<div align="center">

<img src="banner.png" alt="Weephole" width="100%">

**Scan a crypto project before you trust it.**

One Weephole score for any repo, site, token or X post, with the evidence behind every part.

<p>
  <a href="https://weephole.run"><img src="https://img.shields.io/badge/Site-weephole.run-4b3cf5?style=flat-square&labelColor=0d0e1a" alt="Site"></a>
  <a href="https://robinhoodchain.blockscout.com"><img src="https://img.shields.io/badge/Robinhood_Chain-4663-4b3cf5?style=flat-square&labelColor=0d0e1a" alt="Robinhood Chain 4663"></a>
  <a href="https://github.com/weephole/contracts#reproduce-the-deployment"><img src="https://img.shields.io/badge/bytecode-reproducible-4b3cf5?style=flat-square&labelColor=0d0e1a&logo=ethereum&logoColor=white" alt="Reproducible bytecode"></a>
  <a href="https://github.com/weephole/api"><img src="https://img.shields.io/badge/API-public-4b3cf5?style=flat-square&labelColor=0d0e1a" alt="Public API"></a>
  <img src="https://img.shields.io/badge/license-MIT-4b3cf5?style=flat-square&labelColor=0d0e1a" alt="MIT">
  <a href="https://x.com/weepholerun"><img src="https://img.shields.io/badge/X-@weepholerun-4b3cf5?style=flat-square&labelColor=0d0e1a&logo=x&logoColor=white" alt="X"></a>
</p>

</div>

---

Weephole runs on Robinhood Chain. Paste a GitHub repo, a website, a contract or token address, or an X post. Weephole
reads the code, the site and the contracts on Robinhood Chain, Elysium, Base, Ethereum, Arbitrum, BNB Chain,
HyperEVM and Solana, then gives one Weephole score with the evidence behind every part: security, whether the product does what it says, the
repository's history, the builder behind it, the token's holders and the site's health. Teams scan privately before a
launch, and a verified owner sees where each open key, approval and contract power sits.

A contract address pasted on its own is looked for on Robinhood Chain first, then on Elysium,
then on the other EVM chains. Results with a verified
owner are recorded on Robinhood Chain, and a project whose contract lives on Elysium is recorded there as well.

## How a scan works

| Part | What Weephole reads |
| :--- | :--- |
| Repository | Every file and the commit history: keys in code and in past commits, dependency advisories, tests, CI, lockfile, policy, license, branch protection, signed commits |
| Site | Every page with its scripts: keys in the bundle, wallet requests wider than the action needs, security headers, domain, DNS and certificate, wallet blocklists, speed on a phone |
| Contracts | Verified source, who controls each contract, mint, pause, upgrade, fee and blacklist powers, static analysis, and a buy and a sell on a fork, then each owner power used on that fork |
| Token | The top ten holders' share, the deployer and the wallets it funded, liquidity, trading controls, linked wallets and first-block buyers |
| Reality check | The site opened in a sandboxed browser and used like a visitor would, its API and the chain compared with what the project says |

A value shaped like a key counts only after it passes its own check: a checksum, a matching key pair, an address
derived from the key, or a read on chain. Every read runs in a sealed sandbox.

## The Weephole score

| Part | Weight | Applies when |
| :--- | ---: | :--- |
| Security | 30 | Always: half open confirmed findings, half verified practices |
| Reality | 25 | The Reality check finished with a score |
| Holders | 20 | A token was read |
| Repo history | 10 | A repository was read (20 when the Builder check does not apply) |
| Builder check | 10 | A GitHub account or repository has builder evidence (20 when Repo history does not apply) |
| Site health | 5 | The site was measured |

The weights of the parts that apply are scaled to 100. **STRONG** starts at 85, **GOOD** at 70, **FAIR** at 50,
**WEAK** at 30, and **LOW** sits under it; **PARTIAL READ** when less than half of the project was read.

| Limit | The score stays at |
| :--- | :--- |
| Weakest part | No more than 30 above it |
| A repository less than 30 days old | 70 or less |
| Fewer than 100 holders, when the full count is known | 60 or less |
| Reality reads NOT SHOWN: the product was not shown working | 40 or less |
| An open critical finding | 20 or less |
| An open high finding | 45 or less |
| Less than half of the project read | 60 or less |

[How every part is scored](https://github.com/weephole/docs/blob/main/score.md)

## Pricing

| Plan | Price | What it includes |
| :--- | :--- | :--- |
| Free | Free | 2 new scans a day per address, every public card, your owner report once you prove a project is yours |
| Pro | $15 for 30 days | More scans, a rescan with an alert when your code or site changes, 40 questions and 3 deeper checks a day, a 50-token watchlist |

Pro is paid in ETH on Robinhood Chain through `WeepholePass`, at the Chainlink ETH/USD price at the moment you pay. The
other direct way is HYPE on Elysium, through the `WeepholePass` there at the HYPE/USD price of `WeepholeFeed`. Each pass
adds 30 days, with no subscription. Pro also comes from burning the Weephole coin on Robinhood Chain ($12 of it for 30
days, or $1 for a stored scan), and the launch offer gives 3 months for $9 in ETH, all of it spent buying back and burning the coin.

**Reviews**

| Review | Price | Scope | Also included |
| :--- | :--- | :--- | :--- |
| Token Review | $49 | 1 contract, up to 500 nSLOC | 1 read after fixes within 14 days |
| Project Review | $149 | Up to 5 contracts and 2,000 nSLOC, with the repository and site | 3 reads after fixes within 30 days, 30 days of Pro |
| Protocol Review | $399 | Up to 20 contracts and 8,000 nSLOC, with the repository and site | 10 reads after fixes within 60 days, 60 days of Pro |

A Review runs every check on the scope, from start to finish on its own, and hands the team a report with each finding
and a plain explanation, a review page with a README badge, and an onchain record in `WeepholeRegistry`. It is ordered by the
project's verified owner and paid once through `WeepholeReview`.
[What a review reads](https://github.com/weephole/docs/blob/main/reviews.md)

## Repositories

| Repository | What it holds |
| :--- | :--- |
| [contracts](https://github.com/weephole/contracts) | The Solidity contracts on Robinhood Chain and Elysium, their tests, and a byte-for-byte rebuild of every deployed contract |
| [interfaces](https://github.com/weephole/interfaces) | ABIs and addresses as JSON and as const TypeScript |
| [api](https://github.com/weephole/api) | The public read API at `https://weephole.run/v1`, with examples in curl, Node and Python |
| [docs](https://github.com/weephole/docs) | How a scan works, how the score is made, how to read a card, pricing and Reviews |
| [verify](https://github.com/weephole/verify) | Checks the live deployment and the API from your machine |

## Contracts on Robinhood Chain

| Contract | Address |
| --- | --- |
| WeepholeRegistry, records of released scans | [`0xf316597654286C39dC880270360bBd20710c7976`](https://robinhoodchain.blockscout.com/address/0xf316597654286C39dC880270360bBd20710c7976) |
| WeepholePass | [`0xd67857cd2f52114820B7B49966032785320134e3`](https://robinhoodchain.blockscout.com/address/0xd67857cd2f52114820B7B49966032785320134e3) |
| WeepholeReview | [`0xC75170A8b3c89d5ad3Dd9BAA0eB0449A3b2F9B4f`](https://robinhoodchain.blockscout.com/address/0xC75170A8b3c89d5ad3Dd9BAA0eB0449A3b2F9B4f) |
| WeepholeRouter | [`0xCC9F7f80BFC26e67ae59EC6667d161b9aeCaBEBe`](https://robinhoodchain.blockscout.com/address/0xCC9F7f80BFC26e67ae59EC6667d161b9aeCaBEBe) |
| Chainlink ETH/USD (read by the pass and the Review contract) | [`0x78F3556b67E17Df817D51Ef5a990cDaF09E8d3A9`](https://robinhoodchain.blockscout.com/address/0x78F3556b67E17Df817D51Ef5a990cDaF09E8d3A9) |

### Contracts on Elysium

Elysium holds a second registry, where a project whose contract lives on Elysium is recorded as well, and the pass
and Review contract for paying in HYPE, the other direct way.

| Contract | Address |
| --- | --- |
| WeepholeRegistry | [`0x9c8c11d21C73aCB373AdbC57B7f8429b3b477f04`](https://elysium.kinetiq.xyz/address/0x9c8c11d21C73aCB373AdbC57B7f8429b3b477f04) |
| WeepholePass | [`0x23076B109fB4657B2023805ac77D3c09C2936526`](https://elysium.kinetiq.xyz/address/0x23076B109fB4657B2023805ac77D3c09C2936526) |
| WeepholeReview | [`0xb2B96dEEb0C406A9c4d2ac79841DC81FAf2914E3`](https://elysium.kinetiq.xyz/address/0xb2B96dEEb0C406A9c4d2ac79841DC81FAf2914E3) |
| WeepholeFeed, HYPE/USD (read by both) | [`0xd67857cd2f52114820B7B49966032785320134e3`](https://elysium.kinetiq.xyz/address/0xd67857cd2f52114820B7B49966032785320134e3) |

All addresses: [Robinhood Chain](https://github.com/weephole/interfaces/blob/main/deployments/4663.json) · [Elysium](https://github.com/weephole/interfaces/blob/main/deployments/99901.json) · `git clone --recurse-submodules https://github.com/weephole/contracts && node contracts/script/reproduce.mjs` rebuilds each one and compares it with its chain.
