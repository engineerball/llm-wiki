---
title: "12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory"
source_url: https://www.youtube.com/watch?v=-NFMsM2y0Vk
talk_page: https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship
channel: AI Engineer
channel_url: https://www.youtube.com/channel/UCLKPca3kwwd-B59HNr-_lvA
speaker: Dex Horthy
speaker_affiliation: Factory
uploaded_at: 2026-11-23
published_at: 2026-11-23
length: "20:24"
category: Science & Technology
visibility: Public
retrieved: 2026-11-28
transcript_source: "Official AI Engineer talk corpus (machine-source-reviewed segments). YouTube timedtext/caption endpoints returned empty from this environment."
transcript_object_sha256: 03bc018d9ac2f277ab291407caec0e857ff25e4c1918f2b41a03b9cf5d4af860
transcript_segment_count: 604
views_at_retrieval: 271755
---

# [12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory](https://www.youtube.com/watch?v=-NFMsM2y0Vk)

**Visibility**: Public
**Uploaded by**: [AI Engineer](https://www.youtube.com/channel/UCLKPca3kwwd-B59HNr-_lvA)
**Speaker**: Dex Horthy, Factory
**Uploaded at**: 2026-11-23
**Published at**: 2026-11-23
**Length**: 20:24
**Views at retrieval**: 271755
**Category**: Science & Technology
**Official talk page**: https://ai.engineer/talks/-NFMsM2y0Vk-12-rules-software-factory-that-doesnt-ship
**Retrieved**: 2026-11-28

## Description

```
The best model scores about 16% on Slop Code Bench, a new benchmark for how well agents evolve a code base over time. Dex Horthy uses that data to argue that software factories aren't new: they are good engineering with agents doing the building. He lays out 12 practices, from forward and back pressure to planning, visual alignment, lint rules against slop and a unified forge. Then he launches the Anti-Slop Manifesto and makes the case that reviewing work still matters.

Read the manifesto: https://slopmanifesto.com

Speaker info:
- https://x.com/dexhorthy
- https://factory.ai

Timestamps:
0:00 - 12 factor factories and the war on slop
0:57 - Slop Code Bench: the best model scores 16%
1:42 - Software factories are just good engineering
4:01 - Forward pressure and back pressure
5:31 - 12 practices for software factories
6:16 - Know your enemy: models don't maintain code
9:20 - Plan before you build
10:50 - Align visually and let agents test
11:35 - Fight slop with lint rules
12:20 - Feature flags, evals and a unified forge
13:05 - What you can't buy
14:39 - The Anti-Slop Manifesto
18:24 - Why reviewing still matters
```

## Transcript

The spoken transcript below was retrieved on 2026-11-28 from the official AI Engineer talk corpus for this video (`reviewStatus`: machine-source-reviewed, 604 segments). Line timestamps are the segment start times.

[0:12] Hi everybody. Uh I'm Dex. This is 12
[0:15] Factor Factories. Uh which started as a
[0:17] joke title, but then everyone started
[0:18] calling it that. So uh and the war on
[0:20] slop. Uh so thank you all for coming.
[0:23] Um, I like to yap about coding agents on
[0:27] the internet and like a year ago we did
[0:29] the whole context engineering thing. Uh,
[0:31] a lot of views on YouTube and up until
[0:33] about a week ago, uh, I was the CEO and
[0:35] co-founder at a company called Human
[0:36] Layer, uh, the multiplayer coding agent
[0:38] workspace. Uh, and for those of you who
[0:41] are blessed to not be, uh, quite as
[0:43] terminally online as, uh, some of us may
[0:45] be, uh, we are now part of Factory,
[0:47] which I'm very excited about and I will
[0:49] be touching on during this talk. Uh, but
[0:50] I want to get right into it. uh last
[0:52] summer was all about this like you know
[0:55] 3 months ago it feels like forever
[0:56] factories were all the hype um and I
[0:58] gave an intuition based talk back in
[0:59] June of like we should probably still
[1:01] read the code and here's how RL and
[1:03] verifiers are working and like exactly
[1:06] as um our friends at Google were saying
[1:08] you know models really like just solving
[1:09] the tests just getting them to pass um I
[1:12] now have some data beyond just that
[1:13] intuition um there's a benchmark called
[1:15] slap code bench which we just released
[1:17] actually today uh a bunch of new data on
[1:19] uh from the lab at University of
[1:21] Wisconsin. Um, but very unsaturated
[1:24] benchmark. You know, GPT 5.5 got a 15%,
[1:27] Astra, I think, scored 16.3. So, like we
[1:30] are getting better at this, but there's
[1:31] a lot of a lot of ways to go. I'll talk
[1:33] all about that data in a sec. We of
[1:35] course have the study from Feros of, you
[1:37] know, 30% of PRs merging without review,
[1:39] longer comments, more comments, more
[1:41] incidents per PR, more bugs per
[1:43] developer. Uh, and I I titled this talk,
[1:45] I don't I don't think it was quite
[1:46] correct. I said, why software factories
[1:48] fail? And everyone said, "Oh, Dex is the
[1:50] anti-software factory guy. Dex hates
[1:52] software factories." I actually love
[1:54] software factories. I'm a huge fan. Uh
[1:56] the the title was probably more along
[1:58] the lines of, you know, there are
[1:59] certain things you could do in your
[2:01] software factory that would cause it to
[2:03] fail. And uh here's what those things
[2:05] what I think those things might be. And
[2:07] you know, please uh please don't do
[2:08] them. Uh maybe the dark factory thing.
[2:11] Um but I think the main takeaway here,
[2:13] and I think we've heard this from a lot
[2:14] of folks, uh is software factories is
[2:16] just good engineering. um friend of the
[2:19] friend of the friend of the pod friend
[2:20] of the conference uh Lauren was talking
[2:22] about this yesterday of like a lot of
[2:23] this is just stuff we've been doing for
[2:25] a long time actually Eno from factory
[2:27] had a really the post is much longer but
[2:28] it's like the factory mindset is about
[2:30] how do we standardize our process not
[2:32] just the output um and there's a whole
[2:34] bunch of stuff we'll dig into there on
[2:36] like how we're thinking about that um
[2:38] but I try to kind of make the same point
[2:39] right is like your standard software
[2:41] factory is going to look something like
[2:43] you have some engineers some product
[2:46] managers maybe CEO or someone to drive
[2:49] the vision and uh those people are going
[2:52] to come up with stuff that we want to
[2:53] build and they're going to put it in a
[2:55] tracker. This is again this is preAI. A
[2:58] lot of the things we hear about software
[2:59] factories today were around for 30
[3:02] years, right? You take stuff off the
[3:03] tracker, you build it, you run some unit
[3:05] tests, automated tests, maybe you poke
[3:07] it locally. When you're ready, you make
[3:08] a pull request. At that point, someone
[3:10] might pull it down, uh interact with it,
[3:13] test it. um your CI is going to run a
[3:15] bunch of checks and static llinters and
[3:17] like none of this is like that new uh
[3:19] and if anything is wrong with it you
[3:20] send it back you go fix the problems and
[3:23] uh when it's actually ready to go to
[3:25] prod we do some canaries and rollouts
[3:28] and feature flags and all kinds of fun
[3:29] stuff there uh and eventually it makes
[3:32] contact with our users and uh I love our
[3:34] users I love customers uh but uh they do
[3:37] like to complain about things that are
[3:38] broken and uh ask for stuff that we
[3:40] haven't built yet uh and so that goes
[3:42] back to the team uh and at some point
[3:44] something breaks at 3 in the morning and
[3:46] the customers are the first one to
[3:47] figure it out. So we add monitoring so
[3:49] that we can wake people up at 3 in the
[3:50] morning and they can solve it before
[3:51] anybody notices. Uh this is your preAI
[3:54] software factory and the basic point is
[3:56] like all you need to do to make this
[3:58] agentic is replace someone builds the
[4:01] thing with an agent builds the thing. Uh
[4:02] so you have orchestration. I'm not going
[4:03] to go into the details of the sandbox
[4:05] and the model and all this stuff. Um but
[4:07] you can incrementally build this up by
[4:08] adding what I'll call forward pressure.
[4:11] What causes work to start? Can we take
[4:13] all of the feature requests and just
[4:14] route them straight to our factory? Can
[4:16] we take all of the incidents that happen
[4:17] so that when I get paged at three in the
[4:19] morning, I'm looking at a pull request
[4:20] that we think is going to solve it, not
[4:22] just uh a stack trace about what went
[4:25] wrong. Um, so the forward pressure, what
[4:28] causes new work to start, uh, and back
[4:30] pressure, which is sort of like, okay,
[4:32] cool. Now we can build things in minutes
[4:33] or hours. Uh, but the review and testing
[4:36] still takes hours or days if we're doing
[4:37] it in the old way. So we bring in
[4:39] agentic code review, agentic testing.
[4:41] Anyone doing agent agents code reviewing
[4:43] their poll requests?
[4:45] Okay, I thought it would be a little bit
[4:47] more, but that's pretty good. Y'all are
[4:48] y'all are catching up. Um, and then we
[4:50] invest heavily into our CI/CD and our
[4:52] llinters and our doing like lean checks
[4:55] on their code, like formal verification.
[4:57] All right, hardcore. I like it. Um, so
[5:00] the back pressure, how how do we let
[5:01] agents hill climb to a better outcome
[5:03] without needing to involve humans? How
[5:05] do we just overall increase the quality
[5:06] of what is coming out of our build step?
[5:09] and agents help here, but a lot of what
[5:10] makes software factories good is stuff
[5:13] we've kind of had for decades. Uh, and
[5:15] just like context engineering, uh, which
[5:17] was a thing that I was talking about
[5:18] last summer in like June of 2025, there
[5:21] was all these ideas of like rag and
[5:22] memory and state and history and all
[5:24] this stuff. And we tried to like distill
[5:26] out what are the timeless things that go
[5:28] into building agents. Uh, and so I want
[5:30] to distill out now some of like what I
[5:31] think are the timeless things that go
[5:33] into building and designing a software
[5:34] factory. Um, because there's a lot of
[5:36] noise and hype. Uh, like I said,
[5:38] termally online, Twitter is going to
[5:39] break your brain if you uh spend too
[5:41] much time wondering what everyone else
[5:42] is doing. Um, I'm also going to talk
[5:44] about slop uh because I have a very fun
[5:47] project that I've been working on with
[5:48] Swix and a couple handful of other
[5:50] speakers here. Uh, but we'll get to that
[5:52] later. Um, we're going to do 12 great
[5:54] practices for software factories. And I
[5:56] think the first time I started talking
[5:57] about this, it was only like nine, but
[5:59] we are at 12 now. So, I'm very excited
[6:00] about this. Um, I touched on this, but
[6:02] loops was this concept that was very in
[6:04] vogue. I think this is much more useful
[6:06] if you think about the uh interplay of
[6:08] forward pressure and back pressure. Um
[6:11] so you know again very hyped up but the
[6:13] actual tactical thing is like how do you
[6:15] start work automatically and how do you
[6:17] make sure that whatever comes out and is
[6:19] touched by a human by the end all the
[6:21] lowhanging stuff is already fixed. The
[6:22] outcome is as good as it can be uh
[6:24] autonomously. Uh number two I will call
[6:27] know your enemy. I will still posit that
[6:29] uh unattended uh models don't do a great
[6:32] job of maintaining and improving
[6:33] codebase quality over time. So if you
[6:35] care about having a system that's going
[6:36] to be still maintainable in three or six
[6:38] months um I mean again I gave this talk
[6:41] I said please read the code because a
[6:42] lot of it is slop uh agents got really
[6:44] good at solving one-off problems and
[6:46] making video games and blender slop and
[6:49] all this stuff. Uh I don't think you
[6:51] know if you steer a model to fix your
[6:52] codebase it can go fix your codebase but
[6:54] then you have to know what is there and
[6:56] what you want. Uh so if you are just
[6:58] handsoff pushing features into the
[7:00] machine, you may not find that it
[7:02] autonomously will make things better
[7:04] over time. Um back then I didn't have a
[7:06] benchmark. Now I have a benchmark uh
[7:08] that basically has the model solve
[7:10] problems in checkpoints. Like a model
[7:12] can clone all of Excel or Reddus in a
[7:14] couple days uh maybe even a couple hours
[7:16] now with like agent swarms. Uh but that
[7:18] requires knowing the entire problem in
[7:20] advance. And most of us don't write
[7:22] software that way. Most of us ship a
[7:24] feature and then ship another feature
[7:25] and then ship another feature. And if
[7:27] you're building by hand without AI,
[7:28] along the way you say, "Oh, that's a bad
[7:30] abstraction. We need to centralize this
[7:31] or we need to remove this." And so this
[7:33] is a benchmark that metals measures a
[7:34] model's ability to evolve a codebase
[7:37] over time. Um, and so Astra again is 16%
[7:41] very unsaturated. Um, there's a bunch of
[7:43] data here. I probably don't have time to
[7:44] look at all of it, but we can look at uh
[7:46] code quality metrics like uh cyclomatic
[7:49] complexity, lines per symbol, high uh
[7:52] the the percentage of functions that
[7:53] have high complexity. There's more.
[7:55] There's 200 custom rules. Uh 50 of them
[7:57] are based on things we've been doing for
[7:58] a while and a lot of them are custom
[7:59] based on looking at code that models
[8:01] write, comparing it to pre-AII repos. Um
[8:04] I wrote a long article about I've wrote
[8:06] a bunch. uh Gabe Waransky who runs the
[8:08] lab that does this benchmark just uh put
[8:10] up this paper today uh based on some of
[8:12] the research we did with them. Uh
[8:14] there's a bunch of stuff in here. I
[8:15] probably don't have time to go through
[8:16] all of it, but they also test the
[8:18] model's ability to design good libraries
[8:20] and interfaces. Uh the most the craziest
[8:22] one here is like models did learn uh to
[8:25] use exceptions instead of returning
[8:26] tupils in Python. uh there was a lot of
[8:29] patterns that were identified as like
[8:30] probably not great uh that were way less
[8:33] present in the you know six months ago
[8:35] models than they are in today's models.
[8:37] So it almost feels like we're like learn
[8:39] the the slop is amplifying over time. Um
[8:42] and Claude and GLM are now writing
[8:43] Python 3 in Python 2 style. So we have
[8:46] uh you know percent s uh format strings
[8:49] are back and they will not use frrs by
[8:51] default anymore. So things to be aware
[8:53] of. You may not care about this. I care
[8:54] about this. Um the jury is still out on
[8:56] fable 5.2. I love reading the entropic
[8:59] blog posts about like how to prompt the
[9:00] new models. And so the allegedly if you
[9:02] tell Fable it owns the codebase, it
[9:04] should keep it clean. I haven't tested
[9:05] this yet. We're running the benchmark in
[9:07] the background right now. Uh but for
[9:08] those of us not building FPS games,
[9:10] shouts out to Ben. Built a cool game. Uh
[9:12] you should go watch this video. It's
[9:13] insane. Uh you should know your enemy.
[9:16] You should understand that like work
[9:18] with this in mind that if you need your
[9:20] codebase to last a long time or your
[9:21] codebase has been around for a long time
[9:23] um we should probably maintain
[9:25] understanding of the system and the
[9:27] code. Um to do this we like to plan
[9:29] before we build. Uh I highly encourage
[9:31] this. You should do this. We used to do
[9:33] this before in this old software
[9:34] factory. people realize especially when
[9:37] building things took uh hours or days
[9:40] and when testing and reviewing things
[9:42] took hours or days. Even if this part is
[9:44] faster, this part is probably still slow
[9:45] if you're doing it properly. We would
[9:47] have architecture review and we would
[9:49] have sprint planning and we would talk
[9:50] as a team and we would align in the
[9:52] hopes that we might decrease the percent
[9:54] chance that we'd have to rework
[9:56] something later. We wanted to be rather
[9:58] sure that we're building the right thing
[9:59] in the right way before we actually go
[10:02] and spend time building it time in
[10:03] tokens and then get to review and have
[10:05] to rework it. Um, a lot of people uh
[10:08] overdo this as well. I've overdone this
[10:10] for sure where you spend six hours
[10:11] working on a spec and you're like, I
[10:12] feel like I could have just yoloed this.
[10:15] Uh, because sometimes you can just yolo
[10:16] two sentence prompt and if it's smaller,
[10:18] you don't care. There's maybe a 50%
[10:20] chance you send a couple more prompts
[10:21] and then it's good. You could spend five
[10:23] hours handwriting a detailed spec and
[10:25] maybe there's a 10% of it you have to
[10:27] change afterwards. Uh or you could write
[10:29] all the code by hand in 20 hours and
[10:31] then there's like a 0% chance well the
[10:32] 0% chance you have to rework it because
[10:34] of something the agent did. You know
[10:35] people still make mistakes too. Um but I
[10:38] think about this in terms of expected
[10:39] pain like how likely will this have to
[10:41] change later times how hard will it be
[10:45] to change? Uh, I don't argue with the
[10:47] model during planning about what color
[10:48] the button is going to be, but I do want
[10:50] to make sure we get like our database
[10:51] schemas right and stuff like that. Um,
[10:53] because that's really hard to change
[10:54] later. So, based on your problem and
[10:56] what you're doing and your codebase, you
[10:58] should probably decide where on this
[10:59] spectrum you want to land. Um, align
[11:02] visually, uh, I published a skill called
[11:03] show me, which is like optimized for
[11:05] instead of reading walls of text, you
[11:07] get HTML mockups, you get tables, you
[11:09] get charts, you get all this stuff that,
[11:10] you know, is optimized for, uh, the
[11:13] human brain, which is very visual. Uh
[11:15] we've been I think Kod has said you know
[11:16] we've been running away from predators
[11:18] and eating fruit for uh for millions of
[11:20] years. We've only been reading text for
[11:22] about 5,000. Uh anyways you can get this
[11:24] got about 40,000 installs. Um you should
[11:26] help agents test their work. Um
[11:28] screenshots, browsers, videos, curl,
[11:30] whatever you can do to help the agent.
[11:31] Again, he'll climb against an outcome.
[11:33] Give it an if you're building an iOS
[11:34] app, make sure it can build, run, and
[11:36] test that app in whatever environment
[11:37] it's running. Um you should fight slop
[11:39] with anyone here writing in TypeScript.
[11:42] Okay, some people are feeling lazy. I
[11:44] feel like it should be more than that,
[11:45] but
[11:47] um this is a repo from uh Dylan Moy,
[11:49] who's a principal engineer at Cloudflare
[11:51] Anti-Slop. If you haven't, if you're not
[11:52] using this, you should go check it out.
[11:53] It's 100ish rules on like stopping
[11:56] agents from building slop. Uh factory
[11:58] also has an ESLint plugin that I should
[12:00] probably mention. Um and also again the
[12:02] you can go slop fork all of the uh
[12:04] Python code quality rules out of slop
[12:07] codebench. This this exists for your
[12:09] language. You should use it. Um slop is
[12:11] a tool. Not all slop is bad. Vibe
[12:13] coding, prototypes, side projects. If
[12:15] you have something behind a feature
[12:15] flag, you just need to like figure out
[12:17] if people even want it uh before you go
[12:19] put in the time. I think it's like it's
[12:20] great. I don't think there's like always
[12:22] always always every line of code has to
[12:24] be perfect. Um you should give models a
[12:26] feature flagging system uh post hog or
[12:29] statig or launch darkly or whatever it
[12:30] is. So they can try stuff and see if it
[12:32] performs better and then make decisions
[12:33] about uh what the right thing to be in
[12:36] your tool. Uh you should compound over
[12:38] time, eval everything, learn from past
[12:40] sessions. Uh, and you should unify your
[12:42] forge. Uh, what I mean by this is, you
[12:44] know, we used to send git patches around
[12:45] on mailing lists. I think Lionus and the
[12:47] Linux people still do this, but most
[12:49] people keep all their code in GitHub.
[12:51] Um, and so before the ANA for Forge, we
[12:53] have centralized patches, but uh we
[12:56] still have uh people pasting like clawed
[12:58] answers back and forth in Slack and
[13:00] hopefully like not doing too many rounds
[13:03] of that because it's like I copy out of
[13:04] mine and send it to my coworker. He
[13:06] paste it into his agent and then they
[13:07] send it back to me and then I paste it
[13:09] into my agent. maybe we get an answer.
[13:11] So like centralizing all of your designs
[13:12] and decisions and like whatever you have
[13:14] in like notion and Google docs and
[13:16] whatever it is uh should like you should
[13:18] try to bring those things as close as
[13:19] possible together so you can understand
[13:21] not just the code about what something
[13:22] was built but all the decisions that
[13:24] went into it. Um you can't buy
[13:26] everything. I think there's things in
[13:28] this space that just cannot be
[13:29] productized. Obviously you can buy VMs
[13:32] or you can bring your own dev
[13:33] environment I think is very personal to
[13:35] most teams. Uh the harness of course you
[13:37] can go get a frontier harness or you can
[13:38] use something minimal like open code or
[13:40] pi and customize the heck out of it. Uh
[13:42] and then you have this control plane
[13:43] picture of like how do you collaborate
[13:45] on sessions and plans? How do you do
[13:47] automations and scheduling? How do you
[13:48] respond to events? All this governance
[13:50] stuff. Uh part of the reason I'm really
[13:52] excited to be working with factory on
[13:53] all this stuff is like they have a much
[13:55] bigger view of this picture and have a
[13:56] lot more stuff solved here. uh but there
[13:59] are parts especially at the top here is
[14:01] like I don't think anyone can sell you
[14:03] verification of your code because only
[14:04] you know if you have hundreds of
[14:05] engineers and hundreds of repos you have
[14:07] those opinions and you know how to test
[14:09] your code uh not just a black box you
[14:12] can buy there are building blocks that
[14:13] are undifferiated but the idea of
[14:15] software factory I think is it's a way
[14:16] of thinking about our work um so that's
[14:20] software factories I also want to talk
[14:21] about slop um it's factories are about
[14:25] how do we increase human leverage right
[14:27] how do we get the return on our time.
[14:29] Uh, and I've talked a little bit about
[14:30] why humans should be involved and like
[14:32] what it means to be a diligent steward
[14:34] of what we're building and what we're
[14:35] doing. Um, but it's I think it's bigger
[14:37] than just software. So, I'm very excited
[14:39] to announce the uh anti-slop manifesto.
[14:42] Um, which you can go if you go to slop
[14:44] manifesto.com, you can read it. I'll put
[14:46] their URL up later. Uh, but we built
[14:49] this in collaboration with a lot of
[14:50] people here, both attendees and
[14:52] speakers. Uh, special shouts out to Swix
[14:54] and Philip. Uh it has signers from uh
[14:57] Zoom Info and uh I think XAI and OpenAI
[15:01] and like there's a lot of cool people on
[15:03] there. I I encourage you to go read it
[15:04] and check it out uh and be a part of you
[15:06] know but I'll tell you what's in it. Um
[15:09] we value outcomes over outputs. We value
[15:12] understanding over speed. We value our
[15:15] own thinking over whatever the model
[15:17] came up with as a first draft. Um we
[15:19] value better work over easier work. Um,
[15:23] we value improving the system over just
[15:25] patching outputs. Um, and the things we
[15:28] believe are that AI is the most useful
[15:30] tool most of us have ever worked with.
[15:32] But it can create a like a swarm of
[15:34] agents can produce more work in a single
[15:36] day than a human can review in their
[15:38] entire career. Look at some of the math
[15:40] stuff coming out of OpenAI. Um, slop is
[15:42] when we put less effort into producing
[15:44] something than we ask their consumer on
[15:46] the other end to spend understanding it.
[15:49] Um, and using AI doesn't necessarily
[15:51] make something slop. Um, but it happens
[15:53] when we pass off AI output without
[15:56] taking responsibility for its quality or
[15:58] for the reader's experience. Um, I
[16:00] believe strongly been saying this for a
[16:02] year now. AI cannot replace human
[16:04] judgment. It can only amplify our
[16:06] judgment or uh maybe perhaps our lack of
[16:08] judgment in certain cases. Um, and the
[16:11] slop is asymmetric. um the cost of
[16:13] producing a th a thousand line PR or a
[16:15] 10-page doc is approaching zero, but the
[16:18] cost of reviewing it is still uh fairly
[16:20] constant and slop proliferates when we
[16:23] repeatedly work around problems instead
[16:25] of solving them correctly. It comes from
[16:27] tools that love to add and are not
[16:29] biased towards subtracting. Um I'm not
[16:32] going to name names. Uh but I I think a
[16:35] lot of slop comes from pressure. Uh
[16:37] companies are pushing their people to
[16:38] redefine what is humanly possible. Um,
[16:42] and I think slop compounds. So the more
[16:44] slop sits in our knowledge base, in
[16:46] chat, in code, the more of it the next
[16:49] agent reads and copies. Um, and the more
[16:52] slop flying around our team, the more we
[16:54] lose the will to fight it. And
[16:56] everything gets worse over time.
[16:57] Communication and quality and all of
[16:59] this. So, uh, as the sign we the
[17:01] undersigned of the anti-slot manifesto.
[17:04] H, guys, is it, uh, a little hot in
[17:06] here? Uh, I might just have to pop off
[17:09] the jack. There we go. Uh they couldn't
[17:11] give me one of these with a factory logo
[17:13] on it yet, but I'm sure it's coming
[17:14] soon. Um thus we uh the anti-slop uh
[17:19] undersigners resolve that human time and
[17:21] attention is incredibly valuable. Uh so
[17:24] we optimize for using it wisely. Uh we
[17:27] fight slop because AI should make our
[17:29] work better, not not uh not just easier.
[17:32] Um we optimize our systems and tools and
[17:34] products for the efficient elicitation
[17:36] of human intent and for efficient human
[17:39] understanding. Um, and we do our own
[17:41] thinking when working with a model. Uh,
[17:43] we explore resources, code, prior art.
[17:45] We really want to understand the problem
[17:46] before we actually get to work. Um, and
[17:48] we own the intent and the taste and the
[17:50] consequences of what we ship. However
[17:52] much AI helps us to make it, we own it.
[17:55] And when an agent wrote something that
[17:56] we're sending somebody, we make that
[17:58] clear and we actually make sure it's
[17:59] good before we drop it in Slack or email
[18:01] or whatever it is. Um, and when someone
[18:04] sends us slop, this is also like we have
[18:05] to we have to push back. we have to tell
[18:07] people, you know, kindly,
[18:07] empathetically, then ask them to like
[18:09] review it first. Um, and most of us,
[18:11] it's a journey. I've been I've been on
[18:13] both sides of this one. Uh, so I've had
[18:15] to have that note. Um, I believe there
[18:17] will always be alpha in reviewing
[18:20] something. Um, as models get better, we
[18:22] may stop reading most of the code. Uh,
[18:24] we may still review a plan or a design
[18:26] or a result, but if you don't review
[18:28] anything, if you bring nothing to the
[18:30] table, no thinking, then you're just
[18:31] going to get the same AI output as
[18:33] everybody else.
[18:34] um agent reviewers, llinters, verifiers,
[18:37] they're very useful, but they are not,
[18:40] excuse me, they are not sufficient. So,
[18:42] for now, we'll still review some subset
[18:44] of the outputs. Uh what subset of course
[18:46] depends on the stakes. Um but what
[18:48] shipped, who's using it, and how it's
[18:50] helping them matters far more than lines
[18:53] of code or PRs merge or god forbid the
[18:55] number of agents were running in
[18:56] parallel. Uh it's cool if it gets you to
[18:59] the outcome. Um but unreed output isn't
[19:01] always necessarily bad. You know, slop
[19:03] is a cool oneshot prompts, um,
[19:06] vibe coding, these are all like high
[19:08] leverage things that are in the right
[19:09] place. Slop is bad when it undermines
[19:11] our outcome. If we want to make a good
[19:12] product, a maintainable system, we want
[19:14] to save people time and energy. Uh, if
[19:17] slop undermines that, then it's bad. Uh,
[19:19] and I guess finally, like none of us has
[19:21] this figured out. Uh, we're each
[19:23] relearning what we will and won't
[19:24] accept. And there's no single right
[19:26] answer here. You got to calibrate
[19:28] yourself. Um, the world moves fast. Um
[19:30] my goal here is these are principles
[19:32] that we can use to embrace our important
[19:34] human role in harnessing AI safely
[19:37] responsibly in a way that creates value
[19:40] for everyone um for many years to come.
[19:44] So you can read and sign the manifesto
[19:45] at slot manifesto.com.
[19:48] Um TLDDR uh you know give a [&nbsp;__&nbsp;] care
[19:51] about what you're doing. Um I'm going to
[19:54] stick around for Tariq's talk but then
[19:56] uh what is that slide? All right. I'll
[19:58] be hanging in the hallway afterwards.
[19:59] Um, come say hi. Uh, keep learning, keep
[20:02] giving a [&nbsp;__&nbsp;] Uh, I'm excited to keep
[20:04] building with y'all. Thank you so much.
