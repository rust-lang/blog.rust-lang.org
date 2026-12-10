+++
path = "inside-rust/2026/12/10/leadership-council-update"
title = "Leadership Council update (December 2026)"
authors = ["Jakub Beránek"]

[extra]
team = "Leadership Council"
team_url = "https://www.rust-lang.org/governance/teams/leadership-council"

[taxonomies]
tags = ["council", "program"]
+++

Hello again from the Rust Leadership Council! We wanted to share an update on what the Council has been working on since [our last update][update].

[update]: https://blog.rust-lang.org/inside-rust/2026/09/28/leadership-council-update/

## Accomplishments so far

### Project Director Elections

On October 2, the Leadership Council met to elect two new Project Directors for the Rust Foundation Board of Directors. We are happy to announce that we have elected the following two Project Directors:

- [Jana Dönszelmann](https://github.com/jdonszelmann)
- [Nia Deckers](https://github.com/nia-e)

They will join David Wood, Jack Huey and Niko Matsakis to make up the five members of the Rust Foundation Board of Directors who represent the Rust Project. You can learn more about the new Project Directors in the Rust Foundation's [announcement][rf-pd-announcement].

We would also like to thank the outgoing Project Directors for their contributions and service:

- [Carol Nichols](https://github.com/carols10cents)
- [Ryan Levick](https://github.com/rylev)

Based on our experience with the Project Director election process this year, we further updated our [guidelines][lc-345] for the election.

[lc-345]: https://github.com/rust-lang/leadership-council/pull/345
[rf-pd-announcement]: https://rustfoundation.org/media/rust-foundation-board-updates-october-2026/

### Rust Project Budget

The biggest and most important thing on our agenda for the past few weeks was determining what we will want from our 2027 *Project Budget*. One of the biggest ways that Rust Foundation supports the Rust Project is by providing us with a yearly budget and administrative support to run Project-led initiatives solving the problems that we identify as most pressing. This year, we were supposed to gather a list of broad areas and initiatives that we would like to fund in 2027. Apart from continuing funding items from this and previous year(s), our budget ask also includes funds for the Rust Funding team, to provide funding for Rust Project [Maintainers in Residence][mir] (MiRs). We also put out a call for funding ideas amongst Project members, and got some new proposals for what we could fund. We gathered all the proposals that we received, and put them into a single consolidated ask, which can be found in [#374][lc-374]. Below you can find a short description of each funding proposal that is included in our combined ask. More details can be found in the linked issues.

- **[Extend contracts for the current MiRs][lc-362]** ($190k): extend the contracts for our seven current Maintainers in Residence up until the end of 2027, in case we do not receive enough donations to the Rust Foundation Maintainers Fund.
- **[Hire additional MiRs][lc-364]** ($250k - $500k): hire 2-4 additional MiRs to improve the maintenance status and health of several Rust teams.
- **[Compiler-ops and Program Management support][lc-363]** ($160k - $290k): keep funding two maintainers (who support the compiler team and the Program Management program) who were funded by the Leadership Council in 2026, and perhaps hire one additional maintainer for Program Management. Note that there is a tentative plan to transfer these two roles into the MiR program and make them be managed by the Funding team instead, to consolidate the maintainers funded by the Rust Project in a single place.
- **[Travel grants][lc-371]** ($125k): sponsor attendance (travel, accommodation, tickets) for Rust conferences, the Rust All Hands or in-person team meetings for Rust Project members.
- **[2027 All Hands gathering][lc-370]** ($50k): partial funding for the [2027 Rust All Hands][all-hands-2027] gathering, which will happen in May 2027 in Utrecht.
- **[Team discretionary spending][lc-372]** ($100k): funds for Rust teams to spend for what they find important and most pressing at the given moment.
- **[Content team support][lc-349]** ($25k): sponsor professional photography, videography and video editing to help the Content team record interviews with Rust developers and maintainers at Rust conferences.
- **[Moderation team training][lc-351]** ($45k): sponsor professional training and aid for our moderation team.
- **[Training for Project members][lc-367]** ($10k): paying for various trainings for Rust Project members, e.g. for team leads or Project Directors.
- **[Hardship grants][lc-365]** ($20k): reserved funds to support Rust Project members who face financial hardship.
- **[Hardware grants][lc-366]** ($10k): sponsoring hardware for Rust Project members who are unable to contribute with their own devices.
- **[Outreachy mentorship][lc-356]** ($68k): fund up to 8 interns, and their mentors, in the [Outreachy][outreachy] mentorship program in 2027.
- **[Support open source tools that we depend upon][lc-360]** ($20k): financially support various open source tools that the Rust Project depends on in its everyday work, such as Zulip or Jitsi.
- **[Zulip features][lc-359]** ($10k): fund development of two specific features that would be quite beneficial for security and improved moderation experience in our Rust Zulip instance.
- **[More powerful Mac instances on our CI][lc-369]** ($10k or an in-kind donation): provide more powerful Mac instances for the `rust-lang/rust` CI, so that we could better optimize the macOS Rust toolchain (e.g. with Profile-guided Optimization) and thus distribute a faster compiler on this platform. Note that we would prefer to receive an in-kind donation (e.g. CI or cloud credits) for this, rather than paying it in cash.

In total, the ask was from approx. $600k, which would be a lower bound for "keeping the lights on", to approx. $1.5M, which would be an upper bound of the money that we could manage to spend in a year.

This list served as input for our Project Directors, who championed our funding cause at a Rust Foundation board meeting where it was determined the final budget amount that we will receive. Based on the outcome of that meeting, the Council will operate with approximately $1.3M in 2027 (though some of this will pay for spending we already committed to last year). Now we will have to decide on how exactly to split our budget into individual allocations. That is where the truly difficult decisions will be made.

[mir]: https://rust-lang.org/funding/mir.html
[lc-349]: https://github.com/rust-lang/leadership-council/issues/349
[lc-351]: https://github.com/rust-lang/leadership-council/issues/351
[lc-356]: https://github.com/rust-lang/leadership-council/issues/356
[lc-359]: https://github.com/rust-lang/leadership-council/issues/359
[lc-360]: https://github.com/rust-lang/leadership-council/issues/360
[lc-362]: https://github.com/rust-lang/leadership-council/issues/362
[lc-363]: https://github.com/rust-lang/leadership-council/issues/363
[lc-364]: https://github.com/rust-lang/leadership-council/issues/364
[lc-365]: https://github.com/rust-lang/leadership-council/issues/365
[lc-366]: https://github.com/rust-lang/leadership-council/issues/366
[lc-367]: https://github.com/rust-lang/leadership-council/issues/367
[lc-369]: https://github.com/rust-lang/leadership-council/issues/369
[lc-370]: https://github.com/rust-lang/leadership-council/issues/370
[lc-371]: https://github.com/rust-lang/leadership-council/issues/371
[lc-372]: https://github.com/rust-lang/leadership-council/issues/372
[lc-374]: https://github.com/rust-lang/leadership-council/issues/374
[outreachy]: https://www.outreachy.org/
[all-hands-2027]:https://blog.rust-lang.org/inside-rust/2026/11/23/all-hands-2027/

### Additional items

- We still had some money left in our 2026 budget, and we used some of it to fund two additional items:
  - Training for our moderation team ([#350][lc-350]) in the remainder of 2026.
  - Sponsor development of Zulip features that are important to the Rust Project ([#343][lc-343]). We fund the Zulip Foundation directly to develop these features for us (and everyone else who is using Zulip). In the future, we want to dedicate more funds to sponsor open source tools that we use (see [#360][lc-360] for more details).
- We reviewed an RFC with a [charter][funding-team-charter-rfc] of the Funding team. The FCP vote has been started on it.
- RustNL, which organizes the Rust All Hands gathering, [proposed][lc-340] to pre-book a set of hotel rooms to make accommodation cheaper for Rust Project members, and thus reduce the amount we pay for travel grants for the All Hands. We agreed that we will strongly recommend to Project members to use this accommodation option.
- Relatedly, we discussed if we should perhaps change how we limit the usage of travel grants for Rust Project members. There is no specific proposal yet though. You can track the progress in [#357][lc-357].
- [Jess Izen][jess-izen] submitted an [RFC][t-security-rfc] that introduces a Project-wide Security team. An FCP vote was started on the RFC, which will be ratified by Council members. 

[funding-team-charter-rfc]: https://github.com/rust-lang/rfcs/pull/4029
[lc-340]: https://github.com/rust-lang/leadership-council/issues/340
[lc-343]: https://github.com/rust-lang/leadership-council/issues/343
[lc-350]: https://github.com/rust-lang/leadership-council/issues/350
[lc-357]: https://github.com/rust-lang/leadership-council/issues/357
[jess-izen]: https://github.com/jlizen
[t-security-rfc]: https://github.com/rust-lang/rfcs/pull/4032

## Following our work

As you can see from the many links above, the work of the Council happens mostly in public on GitHub issues posted in [our repository](https://github.com/rust-lang/leadership-council/issues). The items on our meeting agendas are drawn from these. After discussing an item, we summarize that discussion and any shared [rationales](https://aturon.github.io/tech/2018/05/25/listening-part-1/) on the issue. When we make decisions, we propose on the issue a "final comment period" (FCP), and as with all FCPs in the Project, we're interested in and review any feedback that people have before or during this final comment period.

To follow our work in real time, watch our repository. You can also see meeting summaries posted on Zulip in [#council > Meeting minutes & summaries][summaries].

[summaries]: https://rust-lang.zulipchat.com/#narrow/channel/392734-council/topic/Meeting.20minutes.20.26.20summaries/with/561198432

## Meeting minutes

We publish minutes from all Council meetings to the [Leadership Council repo][minutes]. Links to the minutes since our last update are:

- [September 25, 2026](https://github.com/rust-lang/leadership-council/blob/main/minutes/sync-meeting/2026-09-25.md)
- [October 9, 2026](https://github.com/rust-lang/leadership-council/blob/main/minutes/sync-meeting/2026-10-09.md)
- [October 23, 2026](https://github.com/rust-lang/leadership-council/blob/main/minutes/sync-meeting/2026-10-23.md)
- [November 6, 2026](https://github.com/rust-lang/leadership-council/blob/main/minutes/sync-meeting/2026-11-06.md)
- [November 20, 2026](https://github.com/rust-lang/leadership-council/blob/main/minutes/sync-meeting/2026-11-20.md)
- [December 4, 2026](https://github.com/rust-lang/leadership-council/blob/main/minutes/sync-meeting/2026-12-04.md)

[minutes]: https://github.com/rust-lang/leadership-council/tree/main/minutes
