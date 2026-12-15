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
  <a href="#reviews">Reviews</a> ·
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

HEY Security Review reads the code of projects on any chain. Stoa, AgentCity, NOUNY, Ostra and Plankton are among the
teams whose code we have reviewed. This is how a review works:

1. **Public code.** We review code anyone can read: a public repository, or contracts verified on an explorer.
2. **A pinned commit.** The repository, the commit and the contracts in scope (and the deployed addresses, if any) are
   fixed before we start. We review exactly that commit, so every finding points at a line that does not move.
3. **A public post that the review is under way.** The team says on its own channel that HEY Research Lab is reviewing
   it, and what is in scope. Readers then know a review is running, and that results come later.
4. **Findings go to the team privately first, each with a test.** Each finding comes with a test that reproduces it on
   a local fork, through GitHub private vulnerability reporting or the channel the team names. Nothing is published
   until the team has fixed it and chosen to publish.
5. **Free until 15 December 2026.** After that, HEY Security Review is a paid service for projects on any chain. Each
   week HEY still picks one or two projects for a free, one-time review. We take no tokens for a review.
6. **A review, not an audit.** It is one careful read by an independent team, with tests for what we find. It does not
   certify the code as safe, and no one should describe it as an audit.

HEY picks the projects for the free weekly reviews. There is no form, and we are not taking new review requests now.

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
  the team's own programme, never a condition.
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
| **Your repository** | Turn on [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository) and we report there. |

<p align="center"><sub>The pictures on this page are redrawn every day by <a href="scripts/refresh.mjs">scripts/refresh.mjs</a>: the advisory counts are kept by hand in
<a href="data/advisories.json">data/advisories.json</a>, the pull requests are read from GitHub search. The text, data and pictures here are CC BY 4.0 (<a href="LICENSE">LICENSE</a>). Community-run by HEY Research Lab ·
not affiliated with or endorsed by Robinhood · not investment advice.</sub></p>
