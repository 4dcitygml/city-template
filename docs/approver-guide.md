<!-- Copyright (c) 2026 4dcitygml -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Guide for the city's staff

A proposal is looked at on the hub's screen. Nobody approves or merges anything on
GitHub's pages: the OK is given on the proposal's issue, with the screen, and the
published copy is taken in from the screen's final look. GitHub merges nothing by itself.

For the full process, read the [processing flow for city staff](processing-flow.md).

## 1. What you look at

Open the hub, then the proposal on the city's screen. Look at what it shows: the change,
the evidence, the result of the checks, the images and the 3D view. Check that the
evidence supports the change. The checks are mechanical; they do not establish
real-world facts or make the city's decision.

## 2. Your decision

A proposal reaches you only after its automatic check on the issue succeeded; a result
other than success is answered to the proposer by machine, who sends again. Each of the
OKs the city asks is given on its own page of the screen ("Waiting for person n").

The decision is a checklist: tick what you looked at. "Give my OK" can be pressed when
every box that applies is ticked. If one is not, press "Hand it back": the box or boxes
you did not reach are the reasons, and the proposer is told on the issue. You cannot
give an OK to your own proposal, and one account gives one OK, however many
responsibilities that person covers.

When the number of OKs the city asks (`proposal_reviewers` in `4dcitygml.json`) is
reached, the last OK publishes the proposal as a locked pull request, the city's fair
copy, with one check. Once that check has passed, the proposal is on the page "Final
look", where one of the city's staff presses "Take it in": it is merged with a merge
commit that names those who looked. A copy that conflicts with newer data is closed
there and the proposer sends again. A pull request has no review screen and no approval.

## 3. When something needs correction

A proposal is not corrected: hand it back and the proposer sends it again as a new
proposal; so too a proposal whose checks did not finish. A published proposal is not
changed on its branch by anyone, for a commit added there is no longer the commit the
checks judged. A change the city wants after the merge is the city's own change. Talk
with the proposer on the proposal's issue. Rare leftovers (a copy whose check failed, a
copy left open, a copy closed while its issue stays open) are tidied with the screen's
maintenance button. The screen's view-only record of automatic checks is for looking
across cases now and then; it is not daily work.

## 4. For the administrator

Keep enough people who may write to the repository: the proposer's own OK never counts,
so a city whose own people propose needs at least two. Maintain team membership as
personnel and contracts change, and record a change of `proposal_reviewers` with its date,
old and new number and reason.
