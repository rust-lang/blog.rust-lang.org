+++
path = "inside-rust/2026/12/21/program-management-2026-fall"
title = "Program management in Fall 2026"
authors = ["Tomáš Šedovič", "Nurzhan Saken"]

[extra]
team = "the Program Management team"
team_url = "https://www.rust-lang.org/governance/teams/launching-pad#team-program"
+++
It's been a while since [the last update](https://blog.rust-lang.org/inside-rust/2026/08/31/program-management-2026-jul-aug/), so we're covering everything that's happened in one go!

We (Nurzhan and Tomáš) have also been thinking about these updates and how they could be improved. If you are reading this, we'd love to hear from you! More on that at the end.

## Project Goals

Since the last update, two goals have been completed: [the never type (`!`) got stabilized](https://github.com/rust-lang/goals/issues/653#issuecomment-6857513643), and [the FLS team improved the release cadence of the FLS specification](https://github.com/rust-lang/goals/issues/651#issuecomment-7623775075)! And with Rust 1.100, [the `Allocator` trait has been stabilized](https://github.com/rust-lang/goals/issues/762#issuecomment-5796914789) (though the goal has more in store), and [Cargo lints are available on stable](https://github.com/rust-lang/goals/issues/650#issuecomment-5451728278).

We've opened 13 new goals:

+ Compiler performance and build times
    - [Compiler performance optimizations](https://github.com/rust-lang/goals/issues/789)
    - [Add an experimental TPDE compilation option](https://github.com/rust-lang/goals/issues/802)
    - [Target directory size reduction](https://github.com/rust-lang/goals/issues/830)
    - [Relink Don't Rebuild](https://github.com/rust-lang/goals/issues/843)
+ Language features
    - [Generic integers](https://github.com/rust-lang/goals/issues/871)
    - [Extend reflection for custom code analysis](https://github.com/rust-lang/goals/issues/893)
    - [Reflect from Wasm](https://github.com/rust-lang/goals/issues/894)
+ Standard library
    - [Path reform](https://github.com/rust-lang/goals/issues/851)
    - [`BTree`-`HashTable` parity](https://github.com/rust-lang/goals/issues/852)
    - [`hashbrown` Refactor](https://github.com/rust-lang/goals/issues/853)
+ Supply chain security
    - [crates.io hardening against supply chain attacks](https://github.com/rust-lang/goals/issues/816)
    - [Modeling downstream registry divergence](https://github.com/rust-lang/goals/issues/877)
+ Infra
    - [Simplify the simpleinfra IaC setup](https://github.com/rust-lang/goals/issues/820)

In an unprecedented move, we also opened [our very own Project Goal](https://goals.rust-lang.org/2026/stabilize-goals.html)! The idea is to track the evolution of the Goals program, i.e. clarifying the process, and making documentation and tooling more robust. We also think it's really important to have hands-on experience with the entire goal lifecycle *from the perspective of the owner*. Feel free to look around and provide feedback.

A lot of the Goals tooling is brittle and no longer reflecting what we're actually doing now. Our documentation is stale or missing any time we make a change to the structure of the goal document itself, we have to update not just all the current ones, but also all the historical goals as well. This, as well as finding ways to accommodate the processes what people actually need now is precisely the work we want to cover in that meta goal.

Nurzhan's been working on making much needed changes to the Goals repository and related tooling, like triagebot, which we use for generating the Zulip updates and reminders. These update posts now [render links and usernames better](https://github.com/rust-lang/triagebot/pull/2528).

The three active members of the team (Nurzhan, lcnr and Tomáš) have been [meeting regularly (feel free to show up!)](https://rust-lang.zulipchat.com/#narrow/channel/478266-goals.2Fmeta/topic/Recurring.20meeting/with/648923629). We've started making progress on a bunch of things we wanted to address, but hadn't gotten around to. From now on, these will be handled as part of the goal, and we'll be posting regular updates on our progress in the [tracking issue](https://github.com/rust-lang/goals/issues/900).

We're also generating the agenda based on [nominated items](https://github.com/rust-lang/goals/issues?q=state%3Aopen%20label%3AI-goals-nominated) just like the Lang, Libs and Council teams do, and that feels like being in the big league now ;-). (We've also been promoting this agenda style in other meetings, e.g., the FLS team meetings.)

### This Week in Rust (TWiR)

Back at RustConf 2026, Tomáš got to talking with [llogiq](https://github.com/llogiq) about having a project goals section there. [This Week in Rust](https://this-week-in-rust.org) is a fantastic resource that the Rust community uses to see what's happening. As the goals are garnering more attention (and even funding!), it would be great to showcase what's coming up, what needs help and what's happened.

It's exciting, because while we don't have any metrics to compare this to, TWiR is probably read by far more people than the Rust Blog or Zulip.

We've added a [Project Goals section](https://this-week-in-rust.org/blog/2026/12/16/this-week-in-rust-682/#project-goals) to This Week in Rust, and at the risk of repeating ourselves, feedback is very much appreciated! What would you like to see in there?

This first update has been done manually, but this seems like something we can easily automate (famous last words).

### Funding

Speaking of funding, these last few months have seen several Project Goals funded, often by quite high-profile companies. This is fantastic to see and we hope we'll see more of this — getting people paid to improve Rust is wonderful.

The funding arrangement [can differ a lot](https://goals.rust-lang.org/2026/funding.html#by-funding-contact). Sometimes, the developers are paid directly by the sponsor (typically a company interested to see a particular feature done) and other times it's mediated by the Foundation or other entities, such as Hexcat ([here are their updates](https://hexcat.nl/updates/)) — they take care of the contracts, money transfer and anything else.

The Foundation had two active sponsors reach out to us for updates, achievements and plans for the goals they're funding. Tomáš provided those and we'd like to surface them in the next goals blog post. We're also thinking of ways to expose that information better and make it easier to collect. These are relatively high-level updates and can't be easily automated, but making this available at least for all the funded goals would help show the impact sponsors can make and the way the whole Project benefits.

Given this overlap, Tomáš has also joined the funding-advisors group and attended a meeting with the Funding team. One of our shared concerns is that sponsors will fund goals, then these get stuck on design or review capacity and that would (a) result in more pressure on the affected teams and (b) make sponsors less likely to fund goals in the future.

We're still trying to figure that out, but it's looking like the Maintainer in Residence and the funded goals programs need some sort of cross-pollination. At the very least, we can serve as a canary in a coalmine when we notice that goals start getting stalled because the reviewers are over capacity.

## Editions

[Rust Editions](https://doc.rust-lang.org/edition-guide/editions/index.html) currently come out roughly every three years. This keeps them not too intrusive for users, but also has certain downsides. For example, missing an Edition deadline means that a feature has to wait until the next one, and that puts pressure on the people working on that feature.

The Edition team [has been exploring](https://rust-lang.zulipchat.com/#narrow/channel/268952-edition) ways to improve the release cadence of Editions to make the process more predictable and less stressful for those involved. One approach they've been considering is [an "edition train"](https://hackmd.io/A9bC2VbFTQOXzuVMFGUV2Q), i.e. including changes into a `future` edition as they become ready, and shipping editions more frequently, possibly once a year. This is sort of similar to how Rust releases work, only the cycles are longer.

Note that this is still just a draft, and it will have to go through the RFC process.

## Council meetings

As a reminder, every [Project member](https://github.com/rust-lang/team/blob/main/teams/all.toml) may attend the [Leadership Council](https://rust-lang.org/governance/teams/leadership-council/) meetings. You can read more in the [Meeting observers](https://github.com/rust-lang/leadership-council/blob/c8b88563c714d74b1d895195cb1873d6f5177c6b/procedures/meeting-observers.md) document, but in short, to join, contact a council member, send a Zulip message [#council](https://rust-lang.zulipchat.com/#narrow/stream/392734-council) or email `council@rust-lang.org`. 

The meetings happen every other Friday at 11:30 AM New York time. This *mostly* corresponds to 16:30 UK, 17:30 Central European and 08:30 Pacific (check your timezone, as daylight savings can shift these around).

We take very detailed notes of the conversation ([read them in the leadership-council repository](https://github.com/rust-lang/leadership-council/tree/main/minutes/sync-meeting)) and we provide highlights in the [Meeting minutes & summaries channel](https://rust-lang.zulipchat.com/#narrow/channel/392734-council/topic/Meeting.20minutes.20.26.20summaries/with/648232085).


## Tomáš joins the Rust Foundation

Some time over the summer, the Foundation offered employing me. This was a very pleasant and welcome surprise. Until then, I've worked for the Project as a contractor and while everyone's circumstance is different, having the safety net that proper employment provides (not having to balance taking time off / being sick against making money) is a huge relief.

And since I'll have an opportunity to get to know the Foundation folks and the organization as a whole, [I hope I'll be able to use that information (and trust I have on both sides) to bring it and the Project closer together](https://rustfoundation.org/media/welcoming-rust-program-manager-tomas-sedovic-to-the-rust-foundation-team/).

## Conferences

September and October were really busy, because in addition to onboarding to the Foundation, there were three events I traveled to.

The first one was RustConf, where I joined the Team Health Summit (and where, among other things, the plan to publish Project Goal updates in This Week in Rust came together), gave a [talk on the CPython initiative](https://www.youtube.com/watch?v=r31I4eDU104), and, with my Content team hat on, interviewed Rakhi Sharma about her work on [Servo](https://servo.org/), the web rendering engine written in Rust (the interview will be posted online at some point).

[You can read my trip report](https://rustfoundation.org/media/rust-program-manager-updates/).

Less than a week later, I once again attended Kangrejos — the Rust for Linux conference. I [gave an update on the Project Goals](https://lwn.net/Articles/1098617/) relevant to the Linux folks, and, again, got to talk to everyone which was really valuable. 

[You can read about that, too](https://rustfoundation.org/media/rust-program-manager-updates-2/).

Finally, as a Foundation employee, I attended the Foundation-only offsite in Rome and this was a wonderful opportunity to spend more time with my new colleagues and participate in the planning for the next year. I did my best to represent the Project there — what people would like to see, where I thought we could do better.

I also got a good understanding what everyone actually does. A lot of the work is not particularly visible and I think that's to the Foundation's detriment. There's desire to improve that and I'll do my part.

## Articles of interest

- [Making rustc faster with TPDE](https://technop.org/blog/tpde/)
    - [TPDE](https://github.com/tpde2/tpde) is an alternative codegen backend that aims to do unoptimized codegen *very* quickly
    - The author (Maya Janzen) is looking for funding to work on the [Project goal to make TPDE a viable backend for rustc](https://goals.rust-lang.org/2026/tpde.html).
- [t-lang-research subteam](https://rust-lang.zulipchat.com/#narrow/channel/213817-t-lang/topic/t-lang-research.20subteam/with/648216020)
    - Nadrieril announced a new language subteam that aims to bring all the various "research projects" into new language features together. Many of these correspond to ongoing Project Goals.

Here are also some recent updates from the Project and Foundation you may have missed:

### Project posts

* [Rust All Hands 2027](https://blog.rust-lang.org/inside-rust/2026/11/23/all-hands-2027/)
    * If you're a Project Goal owner, you're also eligible to attend the All Hands! Don't forget to register.
* [How to fund Rust contributors](https://blog.rust-lang.org/2026/10/26/how-to-fund-rust-contributors/)
* Security
    * [Be alert: targeted attacks on prominent Rustaceans](https://blog.rust-lang.org/2026/09/17/targeted-attacks/)
    * [GitHub Actions leaking secrets when Miri output is cached](https://blog.rust-lang.org/2026/09/21/github-actions-leaking-secrets-when-miri-output-is-cached/)
* Rust releases:
    * [Announcing Rust 1.98.1](https://blog.rust-lang.org/2026/09/03/Rust-1.98.1/)
    * [Announcing Rust 1.99.0](https://blog.rust-lang.org/2026/10/01/Rust-1.99.0/)
    * [Announcing Rust 1.99.1](https://blog.rust-lang.org/2026/10/15/Rust-1.99.1/)
    * [Announcing Rust 1.100.0 (ZOMG!!1)](https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/)
        * It just so worked out that this is a doozy of a release, not just because of the round number
    * [Announcing Rust 1.100.1](https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/)
* Rustup releases:
    * [Announcing rustup 1.29.1](https://blog.rust-lang.org/2026/09/01/Rustup-1.29.1/)
    * [Announcing rustup 1.29.2](https://blog.rust-lang.org/2026/10/20/Rustup-1.29.2/)
    * [Announcing rustup 1.29.3](https://blog.rust-lang.org/2026/11/03/Rustup-1.29.3/)
    * [Announcing rustup 1.29.4](https://blog.rust-lang.org/2026/12/17/Rustup-1.29.4/)
* [Announcing a Maintainer in Residence: Scott Schafer for the Cargo team](https://blog.rust-lang.org/2026/09/22/announcing-a-maintainer-in-residence-scott-schafer-for-the-cargo-team/)
* [Welcome Dongpo and Ross to the Cargo team](https://blog.rust-lang.org/inside-rust/2026/09/08/welcome-dongpo-and-ross-to-the-cargo-team/)
* [Generic Const Args and You](https://blog.rust-lang.org/inside-rust/2026/10/02/generic-const-args-and-you/)
* [Enabling the parallel frontend on nightly](https://blog.rust-lang.org/2026/11/16/enabling-parallel-frontend-on-nightly/)
* [Maintainer spotlight: Alejandra González (@blyxyas)](https://blog.rust-lang.org/inside-rust/2026/09/21/maintainer-spotlight-alejandra-gonzalez-blyxyas/)
* [Maintainer spotlight: Anthony Bolden (@Walnut356)](https://blog.rust-lang.org/inside-rust/2026/11/02/maintainer-spotlight-anthony-bolden-walnut356/)
* [Google Summer of Code 2026 results](https://blog.rust-lang.org/2026/11/11/gsoc-2026-results/)
* [Demoting i686 Windows targets to std-only](https://blog.rust-lang.org/2026/10/02/demoting-i686-windows-targets-to-std-only/)
* [Leadership Council update — September 2026](https://blog.rust-lang.org/inside-rust/2026/09/28/leadership-council-update/)
* [Leadership Council update (December 2026)](https://blog.rust-lang.org/inside-rust/2026/12/10/leadership-council-update/)
* [Infrastructure Team 2026 Q3 Recap and Q4 Plan](https://blog.rust-lang.org/inside-rust/2026/10/12/infrastructure-team-q3-recap-and-q4-plan/)
* [Announcing the GPU notification group and Linker Working Area](https://blog.rust-lang.org/inside-rust/2026/10/20/gpu-target-notification-group/)
* [https://blog.rust-lang.org/2026/09/07/rust-debugging-survey-2026-results/](https://blog.rust-lang.org/2026/09/07/rust-debugging-survey-2026-results/)
* [Variadic Generics Micro Survey results](https://blog.rust-lang.org/inside-rust/2026/10/27/variadic-generics-micro-survey-results/)


### Foundation posts

* [RustConf 2027 CFP is Open!](https://rustfoundation.org/media/cfp-is-open/)
* [Welcoming Jess Izen as Engineer in Residence at the Rust Foundation](https://rustfoundation.org/media/welcoming-jess-izen-as-engineer-in-residence-at-the-rust-foundation/)
* [How the Rust Standard Library Verification Contest Scaled Past Manual Proof Engineering](https://rustfoundation.org/media/how-the-rust-standard-library-verification-contest-scaled-past-manual-proof-engineering/)
* [Welcoming Rust Program Manager, Tomáš Šedovič, to the Rust Foundation Team!](https://rustfoundation.org/media/welcoming-rust-program-manager-tomas-sedovic-to-the-rust-foundation-team/)
* [Rust Foundation Trusted Training Spotlight: Doulos](https://rustfoundation.org/media/rust-foundation-trusted-training-spotlight-doulos/)
* [Rust/C++ Interop Initiative: Progress Update, September 2026](https://rustfoundation.org/media/rust-cpp-interop-initiative-progress-update/)
* [Guest Post: Rust Is Tier-1 Language at Microsoft](https://rustfoundation.org/media/guest-post-rust-is-tier-1-language-at-microsoft/)
* [Guest Post: Peeriot releases Myrmic Developer Preview at RustConf 2026](https://rustfoundation.org/media/guest-post-peeriot-releases-myrmic-developer-preview-at-rustconf-2026/)
* [Guest Post: A Decade of Rustls](https://rustfoundation.org/media/guest-post-a-decade-of-rustls/)
* [Announcing a Maintainer in Residence: Scott Schafer for the Cargo team](https://rustfoundation.org/media/announcing-a-maintainer-in-residence-scott-schafer-for-the-cargo-team/)
* [Meet Arlo Siemsen: Distribution Engineer for the Rust Supply Chain](https://rustfoundation.org/media/meet-arlo-siemsen-distribution-engineer-for-the-rust-supply-chain/)
* [Welcoming the Josh Project to the Rust Innovation Lab](https://rustfoundation.org/media/welcoming-the-josh-project-to-the-rust-innovation-lab/)
* [A Fond Farewell To Three Rust Foundation Colleagues](https://rustfoundation.org/media/a-fond-farewell-to-three-rust-foundation-colleagues/)
* [Rust Foundation Board Updates | October 2026](https://rustfoundation.org/media/rust-foundation-board-updates-october-2026/)
* [Update on Rust Foundation Staffing](https://rustfoundation.org/media/update-on-rust-foundation-staffing/)
* [Rust Program Manager Updates (RustConf 2026)](https://rustfoundation.org/media/rust-program-manager-updates/)
* [Rust Program Manager Updates (Kangrejos 2026)](https://rustfoundation.org/media/rust-program-manager-updates-2/)
* [How Policy Is Shaping Development – Tune in to the Next JetBrains | Rust Foundation Livestream](https://rustfoundation.org/media/how-policy-is-shaping-development-tune-in-to-the-next-jetbrains-rust-foundation-livestream/)
* [Rust Foundation Trusted Training Spotlight: Integer 32](https://rustfoundation.org/media/rust-foundation-trusted-training-spotlight-integer-32/)
* [Needles, Haystacks, and Numbers Between 0 and 1](https://rustfoundation.org/media/needles-haystacks-and-numbers-between-0-and-1/)
* [Goals: A Pathway to Funding the Rust Programming Language](https://rustfoundation.org/media/goals-a-pathway-to-funding-the-rust-programming-language/)
* [End of Year Rewind: RustConf 2026](https://rustfoundation.org/media/end-of-year-rewind-rustconf-2026/)
* [Rust, Post-Quantum Cryptography, and You](https://rustfoundation.org/media/rust-post-quantum-cryptography-and-you/)

## Talk to us, please!

As we mentioned at the start, we've been thinking about how to improve these updates. What do you find interesting? How often should we post these? (We've been aiming at posting these monthly, but now we've batched the last few posts — did anyone notice? Does anyone care either way?)

We've put together [a short anonymous survey](https://forms.gle/FsLVo7FixqfcJCdt6) to help us figure that out (it should take a couple of minutes to fill out). We'd love to hear from you.

Thanks for reading! <3
