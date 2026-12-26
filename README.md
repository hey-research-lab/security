<a href="https://heyresearch.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img alt="HEY Research Lab security: get your code read before someone else does" src="assets/hero-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="HALL_OF_FAME.md"><img alt="Hall of fame" src="assets/badges/hall-of-fame.svg"></a>
  <a href="https://x.com/HeyResearch"><img alt="X" src="assets/badges/x.svg"></a>
  <a href="mailto:hi@heyresearch.xyz"><img alt="Email" src="assets/badges/email.svg"></a>
  <a href="https://heyresearch.xyz"><img alt="Website" src="assets/badges/web.svg"></a>
</p>

<p align="center">
  We read the open-source code of projects building on any chain, and of the wallets, SDKs and agent tools they<br>
  depend on. When we find a security problem, we report it to the team privately, give them time to fix it, and credit<br>
  them when it ships. This page is how we do that, how our reviews work, what we ask in return and when we speak<br>
  publicly. It applies to every project the same way, whatever its size.
</p>

<p align="center">
  <b>HEY Security Review is now a paid service.</b> Free review requests closed on 15 December 2026.<br>
  Pay in $HEY and we can start now, at 25% off. From 1 January 2027 you can also pay in USDC on Base or USDG on<br>
  Robinhood Chain at <a href="https://heyresearch.xyz/security">heyresearch.xyz/security</a>. See <a href="#prices">prices</a>.
</p>

<p align="center">
  <a href="#reviews">Reviews</a> ·
  <a href="#prices">Prices</a> ·
  <a href="#how-disclosure-works">How disclosure works</a> ·
  <a href="#timeline">Timeline</a> ·
  <a href="#what-we-never-do">What we never do</a> ·
  <a href="#what-we-ask">What we ask</a> ·
  <a href="#hall-of-fame">Hall of fame</a> ·
  <a href="#published-reviews">Published reviews</a> ·
  <a href="#contact">Contact</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/numbers-dark.svg">
  <img alt="Security work in numbers: private advisories filed and accepted, pull requests sent and merged, teams in the hall of fame" src="assets/numbers-light.svg" width="100%">
</picture>

## Reviews

HEY Security Review reads the code of projects on any chain, and of the wallets, SDKs and agent tools they depend on.
Paradigm, Starknet, Sourcify, Ethernal, Ocean Protocol, Taho and ApeWorX are among the teams that fixed what we found,
with 23 more in the [hall of fame](HALL_OF_FAME.md). This is how a review works:

1. **Public code.** We review code anyone can read: a public repository, or contracts verified on an explorer.
2. **A pinned commit.** The repository, the commit and the contracts in scope (and the deployed addresses, if any) are
   fixed before we start. We review exactly that commit, so every finding points at a line that does not move.
3. **A public post that the review is under way.** The team says on its own channel that HEY Research Lab is reviewing
   it, and what is in scope. Readers then know a review is running, and that results come later.
4. **Findings go to the team privately first, each with a test.** Each finding comes with a test that reproduces it on
   a local fork, through GitHub private vulnerability reporting or the channel the team names. Nothing is published
   until the team has fixed it and chosen to publish.
5. **A paid service, with one retest included.** Free review requests closed on 15 December 2026. A review is now paid,
   for projects on any chain, and includes one retest of your fixes. Prices are [below](#prices).
6. **A review, not an audit.** It is one careful read by an independent team, with tests for what we find. It does not
   certify the code as safe, and no one should describe it as an audit.

Each week HEY still picks one project for a free, one-time review. We choose it ourselves, so there is no form for it.

## Prices

| Review | What it covers | Price | Paid in $HEY (25% off) |
|---|---|---|---|
| **Diff review** | A change to code we already reviewed: a new version, a set of fixes, an upgrade | $250 | $187.50 |
| **Review S** | A small codebase: a few contracts or one service | $800 | $600 |
| **Review M** | A full product: contracts, a backend or an SDK of moderate size | $2,000 | $1,500 |
| **Review L** | A large or multi-part codebase, quoted after a first read | from $4,000 | from $3,000 |

- **One retest of your fixes is included.** An extra retest is $200.
- **Paying in $HEY, from today**, by hand: the steps are [below](#paying-in-hey). The discount comes from paying in $HEY.
  Holding $HEY takes nothing off.
- **From 1 January 2027** you can request, pay and track a review at
  [heyresearch.xyz/security](https://heyresearch.xyz/security), in USDC on Base or USDG on Robinhood Chain.
- **Every payment in public.** Each payment HEY receives through HEY Pay is listed at
  [heyresearch.xyz/security/revenue](https://heyresearch.xyz/security/revenue) with its transaction, next to the
  addresses we are paid at.
- **Not sure which size you are?** Send the repository anyway and we will tell you.
- We never take a project's own token as payment for a review.

### Paying in $HEY

1. **Send us your repository** on [X](https://x.com/HeyResearch) or at hi@heyresearch.xyz. We read it and tell you the
   size.
2. **We quote the $HEY amount** at that day's price, if we take the review.
3. **Get $HEY on Robinhood Chain** from its launch page on
   [Pons](https://ponsfamily.com/launchpad/0xB33eb16782776b4D738c0Fd643577cb0284Db610). The official contract is
   `0xB33eb16782776b4D738c0Fd643577cb0284Db610`
   ([explorer](https://robinhoodchain.blockscout.com/token/0xB33eb16782776b4D738c0Fd643577cb0284Db610)). Check the
   contract before you swap: any other token called HEY is not ours.
4. **Send the quoted amount on Robinhood Chain** (chain ID 4663) to HEY's payment address:

   ```
   0x2DC397FAfAE4495756238CE5aE74D8a7945Ce73E
   ```

   ([explorer](https://robinhoodchain.blockscout.com/address/0x2DC397FAfAE4495756238CE5aE74D8a7945Ce73E)). It is the
   same address listed on [heyresearch.xyz/security/revenue](https://heyresearch.xyz/security/revenue).
5. **Send us the transaction hash.** We check it on chain and start.

Send $HEY only after we have quoted you, and only on Robinhood Chain. We will never ask you to pay to any other
address, and we never send a payment address by DM that differs from the one on this page.

## How disclosure works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <img alt="Read the code, report privately, the team fixes, publish and credit. An answer within 14 days, 90 days to fix." src="assets/flow-light.svg" width="100%">
</picture>

1. **Privately first, always.** We use the project's own channel: GitHub private vulnerability reporting, a security
   email, or a direct message to the team.
2. **No private channel?** We open a short "Security contact request" issue on the repository. It names no finding, no
   file and no severity. It only asks where to send the details.
3. **What a report contains.** The commit we read, where the problem is, a step-by-step sequence, the impact, what we
   measured on chain (read-only), and a suggested fix.

## Timeline

| Day | What happens |
|---|---|
| **0** | We send the report privately, or the contact request when there is no private channel. |
| **14** | If nobody has acknowledged it, we follow up privately: once on the report itself, and once through a second channel the team uses (an e-mail, a direct message, or a detail-free contact request issue). We do not name the project publicly while the problem is unfixed. |
| **90** | The fix window ends, whether or not the team has replied. If the team is working on a fix, we extend it: just tell us. Silence does not extend it. |
| **After the fix, or at 90 days** | We publish a short summary and credit the team that fixed it. If it is still unfixed at 90 days, we tell users how to protect themselves and still leave out anything that would help someone exploit it. |

If we see a problem being exploited in the wild, we may shorten these steps to warn users sooner.

## What we never do

- **Touch live systems.** We never send a transaction, touch user funds or test against live systems. We read source
  code and on-chain state, and we reproduce on local forks only.
- **Publish an exploit early.** No exploit code or step-by-step details before a fix ships.
- **Make a report depend on payment.** A finding we report goes to the team whether or not anyone pays. A bounty is
  the team's own programme, never a condition. A paid review gets the same report: we never soften a finding or leave
  one out for a customer.
- **Sell a ranking.** Paying for a review changes nothing HEY says about your project. No status, badge, score or
  position on HEY moves because a team paid us.
- **Mix it with our research.** A report never changes how HEY ranks or scores a project. Security reports are kept
  apart from HEY's research.

## What we ask

- **An acknowledgement**, so we know the report arrived.
- **A fix**, or a clear "we accept this risk" with a reason.
- **Credit**: on the GitHub advisory, in your changelog, or a short post on X tagging
  [x.com/HeyResearch](https://x.com/HeyResearch). We are a small team, and credit is how other builders find us.

## Hall of fame

<a href="HALL_OF_FAME.md">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hall-dark.svg">
    <img alt="Hall of fame, largest projects first: Paradigm, Starknet, Sourcify, Ethernal, Ocean Protocol, Taho, ApeWorX, Hookr, Priors, QHooks, Gloam, LoomDesk, predict FWA, AgentCity, Stoa, NOUNY, Agraris, Purser, Agent402, 1Shot, Autonomo, x402fi, Fillmark, Rheilon, Cirrava, Sigil, Elyora, Furtive, Mortise and Magic Money, with what we reported and how fast each fixed it" src="assets/hall-light.svg" width="100%">
  </picture>
</a>

Every credit with its link, and the numbers so far: [HALL_OF_FAME.md](HALL_OF_FAME.md).

## Published reviews

Reviews we have written up in full, published once the fixes shipped:

- [JazzCat #1 · chain reads](reviews/2026-11-27-jazzcat-1-chain-reads.md) (x402fi listing, 27 Nov 2026): 1 Medium and 4 Low, all fixed and re-tested at `007d04b`.

## Contact

| | |
| --- | --- |
| **X** | [x.com/HeyResearch](https://x.com/HeyResearch) |
| **Email** | hi@heyresearch.xyz |
| **Ask for a review** | Send your repository to [x.com/HeyResearch](https://x.com/HeyResearch) or hi@heyresearch.xyz. Prices: [above](#prices). |
| **Your repository** | Turn on [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository) and we report there. |

<p align="center"><sub>The pictures on this page are redrawn every day by <a href="scripts/refresh.mjs">scripts/refresh.mjs</a>: the advisory counts are read once a day into
<a href="data/advisories.json">data/advisories.json</a>, the pull requests are read from GitHub search. The text, data and pictures here are CC BY 4.0 (<a href="LICENSE">LICENSE</a>). Community-run by HEY Research Lab ·
not affiliated with or endorsed by Robinhood · not investment advice.</sub></p>
