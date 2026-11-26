# Architecture review board charter

**State:** draft. Periods and numbers are suggestions.

## Purpose

Check selected designs against the [guidelines](https://github.com/cloud-platform-core/tl-guidelines) and external obligations before they become costly to change.

## What comes to review

An RFC needs review if any of these is true:

- It affects several teams or a shared platform.
- It introduces a technology into Trial that handles sensitive or regulated data.
- It departs from a standard marked must.
- It is costly to reverse.
- Its decider asks for it.

Routine work that follows adopted defaults does not come to the board.

## Members

| Role | Brings |
| --- | --- |
| Chair | Runs the review and records the outcome |
| Two engineers from different areas | Design and operating experience |
| Security | Threats and data protection |
| Quality or legal, when relevant | Regulatory interpretation |

An author does not review their own RFC.

## How a review works

1. The author opens an [intake](intake-template.md) linking the RFC.
2. Members comment in writing within five working days.
3. A meeting is held only for unresolved blocking comments.
4. The chair records one outcome.

| Outcome | Meaning |
| --- | --- |
| Approve | The decider may accept the RFC |
| Approve with conditions | Each condition has an owner and a date |
| Return | Reasons and what would resolve them; the RFC is not accepted yet |

The RFC's decider makes the decision, but cannot accept a returned RFC until the board's concerns are resolved.

## What the board does not do

It does not own the guidelines, replace security, legal or quality approval, or design the solution for the author.

## Alternative to consider

Some teams replace approval with an [advice process](https://martinfowler.com/articles/scaling-architecture-conversationally.html), where the decider must seek advice but is not gated by a board.

## Review of this charter

After six months: how many reviews, how long they took, and whether outcomes changed designs.
