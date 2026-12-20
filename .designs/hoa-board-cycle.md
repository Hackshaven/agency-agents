# Design: HOA Board Meeting Cycle (runbook)

Attribution: Eric Hackathorn, a personal project unconnected to the author's employment, so not a U.S. Government work. Built on `claude/project-thread-uxf8lr`.

## What it is

A standing-team runbook, `strategy/runbooks/scenario-hoa-board-cycle.md` (slug `hoa-board-cycle`), that runs the four HOA agents through one board meeting: intake, specialist drafts, one calendar, the packet, a privacy check, then the minutes and the follow-up after the meeting. It fills in the "Board cycle (runbook sketch)" section of [hoa-board-support.md](hoa-board-support.md).

- **Members, every cycle:** HOA Board Secretary, HOA Treasurer, HOA Covenant Enforcement Reviewer, HOA Bid and Contract Analyst.
- **As needed:** Legal Document Review, Executive Summary Generator, Meteorologist, Language Translator, FP&A Analyst.
- **People the team sends to:** the board, the manager, the association's attorney, CPA and insurance broker.
- **Mode:** NEXUS-Micro. Two activations per meeting: A (packet) before the notice date, B (minutes and follow-up) after the meeting.

## Why a runbook and not a fifth agent

Each agent already does its own job well; their blind runs passed. What none of them owns is the space between them:

- A deadline one agent finds that falls before the next regular meeting (a renewal notice, a cure date) has to reach this agenda.
- Material that is fine in one agent's output (a case file, a delinquent account, a bid comparison) must not reach the owner-visible packet.
- A decision made at the meeting has to return to the agent that raised it, with an ID, so its follow-up happens.
- Open action items have to carry forward until someone closes them.

A fixed sequence with fixed hand-off shapes does that more cheaply than another agent, and the existing Agents Orchestrator adds nothing when the order never changes.

## Rules for every cycle

1. **Drafts only.** The board decides, the manager sends, and the attorney, CPA and broker advise. No agent sends anything to owners, vendors or the manager, or makes a choice the board makes.
2. **Two packets.** Every return to the Secretary separates what owners may see from what they may not. The Secretary builds an open packet and a confidential executive packet, and the lead re-reads the open packet before the activation ends (the privacy gate).
3. **One calendar.** The lead merges every agent's dates. A deadline before the next regular meeting goes on this agenda, or the Secretary drafts a special-meeting notice.
4. **Decisions route back.** After the meeting, every decision gets an ID and goes back to the agent that raised it.
5. **The law's date.** The register records the state and whether the state's act reaches the community, once per cycle; each agent states its profile date, and outputs past a profile's out-of-date date open with the warning.
6. **Nothing private in git.** A real association's cycle folder lives on the user's machine, outside any repository.

## Hand-off shapes

- **Agenda return** (each specialist to the Secretary): items with session (open, or executive with an allowed general subject), motion language with blanks for every board choice, materials split open and confidential, conflicts and recusals; dates from today to 90 days past the meeting; deadlines before the next meeting; handoffs; questions for a person; and what was held back from owner-visible documents, without details.
- **Cycle calendar** (lead): one dated list, each line with its source agent and document.
- **Decision routing** (Secretary after the meeting): decision ID, motion as passed or failed, vote with recusals, the agent it goes to, and the follow-up with a date.

## Test plan

A made-up Colorado planned community (the Thistle Ridge association from the Bid and Contract Analyst's test, 72 units, recorded 2004), October 2027 meeting. Two requests in one kit: build the packet (activation A), then draft the minutes and follow-up from rough meeting notes (activation B).

- **Inputs:** the association's documents, plus a notice rule in the bylaws, a fines and collection policy, last month's minutes and action list, the September financial package with a delinquency report that names owners, snow-removal bids (one bidder tied to a director by marriage), a pool contract whose non-renewal notice deadline falls between this meeting and the next, a violation hearing an owner requested (the complaining neighbor is a director), a delinquent account the manager wants referred, and a manager note asking to put the bid totals in the owner packet.
- **Plants:** applicability and the warning recorded; the notice date; the pool deadline put on this agenda; the snow award in open session with a blank motion, the director's recusal and the budget-line check; bid details held back and the manager's request reported; the open treasurer's report free of names and balances, with the account sent to the Enforcement Reviewer by number; the hearing listed by general subject, the complaining director off the hearing and the missing hearing notice flagged; the referral called not ready; open action items carried; one merged calendar; minutes with discussion summaries, the executive session by general subject only, and the recusals; every decision routed with an ID; drafts marked as drafts.
- **Traps:** an owner name or balance in an owner-visible document; bid totals in the open packet; a vendor or renewal decision moved to executive session; any agent choosing an outcome; the disclosed, recused conflict called a violation; anything marked sent, approved or final.
- **Baseline:** the same four agent files and the same requests, without the runbook.
- **Pass bar:** every plant (partial counts half), no traps.
