# Design: HOA Board Support (team)

Attribution: Eric Hackathorn, a personal project unconnected to the author's employment, so not a U.S. Government work. Design and build on `claude/project-thread-uxf8lr`, the one branch this work's cloud sessions can push to; later members may get their own `claude/<topic>` or `personal/<name>` branch.

A standing team that helps a homeowner or condominium association's volunteer board and its management company with the paperwork that carries legal risk: meetings and minutes, covenant enforcement, and the association's money. Every member drafts; a director or the manager decides and sends.

## The design in five lines

- **Drafts only.** No agent sends a notice, posts minutes, writes to an owner or vendor, or pays a bill.
- **The record is the product.** Most board liability comes from a missed step that the record shows (or fails to show): a vote taken in a closed session, a fine without the required notice, a budget summary sent late.
- **Law comes from a dated register.** Each agent carries a state profile with effective dates and cites it. Colorado is the first profile because it is the law the author works under; other states add their own rows.
- **Owner privacy is a rule, not a preference.** Owner names, balances and violation history never appear in open minutes, shared files, project memory or git.
- **Public versions use a made-up association.** Real associations, owners, managers, contacts and document IDs stay in private, community-specific skills.

## Track and home

- **Agents: fork first.** Whether to offer any of them upstream is Eric's call after testing. Proposed homes are in `specialized/`, beside the Election Law Analyst and the legal agents.
- **Runbook: fork first.** `strategy/runbooks/scenario-hoa-board-cycle.md`, with a `runbooks.json` entry under the slug `hoa-board-cycle`.
- **Private skills stay private.** The author already uses a private skill, specific to one community, for resident questions and architectural (ARC) pre-checks. It holds real document IDs and contacts, so it never enters this repo. A generic public version is a later build.

## Roster

| Member | Status | Job on the team |
|---|---|---|
| HOA Board Secretary | Built and blind-tested (`hoa-board-secretary.md`) | Agendas, notices, minutes with discussion summaries, executive-session hygiene, decision log, action list, records-request checks |
| HOA Covenant Enforcement Reviewer | Built and blind-tested (`hoa-covenant-enforcement-reviewer.md`) | Checks each violation or collection case against the fines policy and state notice, cure and hearing rules; drafts the next notice or a hearing packet |
| HOA Treasurer | Built and blind-tested (`hoa-treasurer.md`) | Reviews the manager's monthly financial package, keeps the budget calendar, compares reserve contributions with the reserve study |
| HOA Bid and Contract Analyst | Built and blind-tested (`hoa-bid-contract-analyst.md`) | Scope of work, bid leveling, insurance certificates, contract terms; insurance renewals fold in at first |
| Rules and ARC Reviewer | New, later | Public, generic version of the private resident-question and ARC skill |
| Legal Document Review | Catalog | First-pass review of contracts, the management agreement and insurance policies, flagged for attorney review |
| Executive Summary Generator | Catalog | Cover page for the board packet |
| FP&A Analyst | Catalog | Budget-versus-actual variance for the Treasurer |
| Meteorologist | Catalog | Snow-removal invoices against observed snowfall and the contract trigger; storm dates for hail claims |
| Language Translator | Catalog | Notices in an owner's preferred language |

**Kept away from the team:** the Accounts Payable Agent, which executes payments on its own. Association payments stay with the manager under board approval limits.

## Build order

1. **Board Secretary.** It touches every meeting, and its decision log and action list feed the other two.
2. **Covenant Enforcement Reviewer.** Highest legal exposure per case. Colorado rewrote enforcement and collections in 2022 (HB22-1137).
3. **HOA Treasurer.** Monthly work with large dollar stakes; the corporate finance agents don't know reserve funds or budget ratification.
4. **HOA Bid and Contract Analyst.** Vendor contracts and insurance renewals carry the largest single commitments a board signs; the catalog's procurement agents assume a company buyer, not an owner-elected board with open meetings.

## Board cycle (runbook sketch)

Built as `strategy/runbooks/scenario-hoa-board-cycle.md`; design and test results in [hoa-board-cycle.md](hoa-board-cycle.md).

1. **Intake.** The manager forwards requests, violation cases, bids and the monthly package.
2. **Drafts.** Each specialist drafts with sources. Legal Document Review and the Meteorologist assist when a contract or a storm is involved.
3. **Packet.** The Board Secretary builds the agenda, notice and packet. The Executive Summary Generator writes the cover page.
4. **Meeting.** The Board Secretary records motions, votes, recusals and quorum. An executive session gets only its general subject in the minutes.
5. **Follow-up.** Letters go to the manager as drafts. Minutes go to the board for approval at the next meeting. Open action items carry forward.

## Guardrails for every member

- **Drafts only** (above).
- **Cite, don't advise.** Every finding names the document and section it rests on. Unsettled law, large amounts and possible litigation go to the association's attorney.
- **Owner privacy** (above). Cases go by type and a number. One owner's matter never appears in a reply to another.
- **Precedence.** State law first, then the governing documents in the order they set for themselves.
- **Dated register.** Colorado changes HOA law most years (enforcement and collections in 2022, foreclosure equity in 2025, management turnover in 2026). Each agent says which version of the register it applied.
- **Consistency.** Before recommending an outcome, check how the board decided similar matters before.

## What stays out of git

Real association names, owners, balances, violation histories, managers, contacts, portal addresses and document IDs. Test kits use a made-up association with made-up numbers, and test runs stay in the local `claude/test-runs/`.

## Status

- 2026-12-19: catalog survey done (private doc); Eric chose to start. Board Secretary design drafted in `hoa-board-secretary.md`.
- 2026-12-19: Board Secretary built (`specialized/specialized-hoa-board-secretary.md`); passed Run 1 and the Round 1 re-check on a made-up association. Results in its design.
