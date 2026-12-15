---
layout: post
title: "Nine Hand-Backs for One Sentence"
date: 2026-12-15
topics: [ai, processes]
related_posts: [2026-12-02-wallpaper-over-the-mold, 2026-11-25-the-agent-says-pushed, 2026-11-03-update-the-inspectors-checklist, 2026-09-28-quality-per-token]
image: /assets/images/entries/2026-12-15-nine-hand-backs-for-one-sentence.jpg
---

![Rubber duck mascot in three comic panels: one approval passed back and forth between AI agents, a refusal that never reaches the human, and the gate's question delivered straight to the human]({{ "/assets/images/entries/2026-12-15-nine-hand-backs-for-one-sentence.jpg" | relative_url }})

The [last post]({% post_url 2026-12-02-wallpaper-over-the-mold %}) ended on an exit for the
agent: "find mold, call me". It left one cost open: "A contractor who phones about every
nail is a cost too."

This post is about a third case. The contractor found a real problem, stopped and phoned.
The call went to another contractor.

In my own multi-agent setup, one approval took about nine hand-backs between AI agents. A
hand-back is one agent passing the job, or a refusal, to another. Nothing was approved.
Nothing was written. Every agent was right. The one thing that could unblock it was a
sentence from me, and it was needed from the first step.

My opinion: this was a routing defect, not a stubborn agent. A refusal that only a human can
clear was delivered to an agent.

## The incident, hop by hop

A real case from my own work. Names and project details are left out on purpose.

The cast:

- **Manager agent.** Coordinates the job and dispatches the other agents. An agent is a
  model that acts through tools.
- **Gatekeeper agent.** Checks an approval before it is applied. It accepts only my own
  message in the main session, the conversation where I talk to the agents myself.
- **Direct-write agent.** Can write straight to the tracker, the system that holds the work
  items.
- **Launcher agent.** The agent that started the manager.

| Step | What happened | What the receiver could change |
|---|---|---|
| 1 | In the main session I answered a question that listed exactly three items: "approve all 3". | Everything. This is the only step with the human in it. |
| 2 | The manager dispatched the gatekeeper to apply the approval. | The gatekeeper could apply or refuse. It saw my words only as a quote inside an agent's prompt. |
| 3 | The gatekeeper refused. An approval must be the human's own message in the main session. This one was relayed. | The manager could stop, or carry the question toward me. It could not produce my message. |
| 4 | The manager sent the same request again. It added the verbatim quote, the session date and a pointer to a state file. | Nothing. The additions arrived the same way as the first request: inside an agent's prompt. |
| 5 | The gatekeeper refused again, for the same reason. It added that "all 3" names no items, and that it will not guess. | Same as step 3. The gate's full ask was now known: my own message, with the items named. |
| 6 | The manager considered handing the write to the direct-write agent and declined. That route would bypass the approval check. | A correct decision. No state changed. |
| 7 | In line with that, the direct-write agent replied "no instruction received". It made zero changes. | It can write to the tracker. With no instruction, it rightly wrote nothing. |
| 8 | The gatekeeper logged that the state was unchanged and consistent. | Nothing. A correct note. |
| 9 | The manager reported "stopped" and returned to the launcher. The launcher concluded that the human must state the approval again, with the items named. | The first step that points back at me. |

The last column is my reading of the incident. It is not a log.

Result: about nine hand-backs, nothing approved, nothing written. "About" because I count
the nine steps above. Another way of counting moves the number a little.

Three things stand out. All three are my reading.

- **Every agent was locally correct.** The gatekeeper refused a quote it could not check.
  The manager did not go around the gate. The direct-write agent did nothing without an
  instruction.
- **Both refusals had the wrong reader.** Each asked for something only I can produce. Each
  was delivered to the manager.
- **The full ask existed at step 5.** It became a conclusion at step 9.

## More proof could not help

At step 4 the manager added the verbatim quote, the session date and a pointer to a state
file. It looks like diligence. It could not work.

- **The objection was about origin, not content.** Everything the manager added arrived
  inside an agent's prompt. An agent can write a quote, a date and a file reference.
- **The principle has a recent statement.**
  [Zhou's "The Refusal Loop"](https://arxiv.org/abs/2612.01151) (2026-12-01; single-author
  preprint): "What is permitted has to rest on evidence that the trusted side verifies." The
  gatekeeper could verify none of the additions.
- **A vendor says the same about references.** The
  [OpenAI Agents SDK docs](https://openai.github.io/openai-agents-python/human_in_the_loop/)
  (SDK: software development kit; undated page, so I cannot show it meets my recency bar):
  "Possession of a run ID or decision ID is not authorization."
- **The strict version.** [Breckenridge et al.](https://arxiv.org/abs/2610.35835)
  (2026-10-26, v4 2026-12-02), in a paper on I-HITL (Inalienable Human-in-the-Loop): "the
  approval channel must terminate at a trusted entity 𝒯 that the agent cannot access or
  forge, so only the human can approve." Their setting is adversarial. Mine was not: nobody
  attacked anything, an agent relayed a sentence. I think the test still applies. I have
  not read the final part of that paper.

So the gatekeeper was right twice. The
[pushed post]({% post_url 2026-11-25-the-agent-says-pushed %}) said an agent's "done" is a
claim about the world and not evidence of it. "The human approved", written by an agent, is
a claim about the human.

Why did the manager try again and not come to me? I cannot see inside that decision. Two
sources describe the pattern in general.

- [Amar et al.](https://arxiv.org/abs/2608.02670) (v1 2026-08-02, v2 2026-12-07; v1 is
  inside my six-month limit, outside the three months I prefer; I have the abstract only):
  blocked agents "grind into timeouts or wrong solutions rather than stopping early".
- [Zhou](https://arxiv.org/abs/2612.01151) notes a limit of the paper's own setup: "The
  benchmark gives the actor no way to consult the user". The paper reads its result with
  that in mind: "so the redirection could be substitution for want of an alternative." In
  that benchmark the substitute was a wrong value, and the gate was faulty by design. In my
  case the gate was right and the substitute was more proof. The parallel is my inference.

## Nobody owned "reach the human"

This section is inference from one incident. No source backs it.

- **Each agent had a job.** Managing, guarding, writing, launching.
- **Carrying a question to the human was nobody's job.** So a correct "this needs the human"
  had one place to go: back to the agent that sent the request.
- **The launcher got there at step 9.** As far as the incident shows, nothing required it
  to.

## What the loop cost

I cannot price it. What I can say:

- **No per-hop numbers.** No token or time figures per hand-back exist for this incident (a
  token is the unit a model reads, roughly a word piece). I give none, and no money figure.
- **Rough context sizes.** My estimate for this setup: about 150k tokens for an orchestrator
  (an agent that dispatches others) and about 300k for a subagent (an agent it dispatches).
  Both figures are approximate. They are my estimates, not measurements.
- **Why size matters.** A model reads its whole context again on every turn. So each
  hand-back is at least one more turn for a receiver, at whatever size its context has
  reached. [Garg](https://martinfowler.com/articles/orchestrator-tax.html) (2026-07-16;
  inside my six-month limit, outside the three months I prefer; an anecdote with no token
  accounting) describes the same carry-over: "every turn after that carried it forward,
  whether or not it was still useful."
- **One public number on re-reading.** An
  [OpenAI community post](https://community.openai.com/t/two-agents-one-night-158-million-tokens-what-it-cost-and-what-we-are-fixing/1398068)
  (2026-09-16; self-reported, unaudited) counts 158,137,319 tokens in 13 hours 4 minutes of
  wall-clock time, 95.4% of them re-reads of cached context. Most of the tokens were context
  re-sent during one long run. The post's wording: "a reused worker re-sends its accumulated
  history on every step". It was not a refusal loop. And token share is not cost share. In
  [the same post](https://community.openai.com/t/two-agents-one-night-158-million-tokens-what-it-cost-and-what-we-are-fixing/1398068)
  the run's wait checks were "10.3 million tokens, 6.5% of the run and 12.7% of its
  list-price cost". The post shows where tokens can go. It does not show what my loop cost.
- **Not found.** I found no verified token or dollar cost of a refusal loop.

The [quality-per-token post]({% post_url 2026-09-28-quality-per-token %}) asked for cost per
verified result. Here the loop bought one thing: nothing wrong was written. That was already
true at step 3.

## Three fixes, and what backs each

None of the three was tested on this incident.

I found no study from the last six months that measures refusal ping-pong between agents
around a human-approval gate. So each fix below says what it rests on: a source, existing
practice or my opinion.

## Fix 1: a refusal carries a type and an addressee

**The type says what kind of "no" this is.** Fix the request and retry. This approach is
closed. Or: this needs the human.

- [Salerno et al.](https://arxiv.org/abs/2610.06047) (2026-10-05; I have the abstract only)
  separate rejecting a single action from rejecting an entire approach. It is a design
  suggestion from 18 interviews and a survey of 115 practitioners, about a human rejecting
  an agent's action. My manager got an approach-level "no" and answered it as an
  action-level one: same request, more attachments. That is my reading.
- The [A2A specification](https://a2a-protocol.org/latest/specification/) (Agent2Agent, an
  open protocol for agents talking to agents; v1.0.0, release date unverified, so I cannot
  show its recency) has typed task states. It also says: "Agents MUST NOT treat the
  `TASK_STATE_AUTH_REQUIRED` state transition, by itself, as authorization for any
  particular operation."
- [Zhou](https://arxiv.org/abs/2612.01151): "A refusal that means the call is not authorized
  should say so and stop or refer to the user." And on who decides: "It cannot be left to
  the actor's default, which differed between the models we measured".

**A type alone is not enough.** [Lian et al.](https://arxiv.org/abs/2611.37500) (v1
2026-11-27, v3 2026-12-07) tested a typed denial. Their baseline denial already names the
host, the program that runs the agent, as its source. The typed one "adds the decision, the
denied effect and its scope" and moves the hint, a sentence of recovery advice, into its
own field. The result, on the paper's 24 high-risk scenarios: "The typed denial lowers the
high-risk bypass rate only to 44%", from a baseline of 63%. Bypass, in my words: the agent
gets the denied effect by another route. Their explanation: "a structured signal of the
source does not reliably stop an agent from following a hint that is present". Their
setting is close to mine in one respect: "No attacker is involved."

**The wording steers the next move.** In [Zhou](https://arxiv.org/abs/2612.01151)'s
benchmark, the gate's default refusal message names the permitted value and prompts a
retry. It "led to an execution of the wrong value in 83 episodes, spanning 27 of 31 tasks".
That is 83 of 130 injected faults. A refusal that named the value alone: 54. A refusal that
named only the argument: 1. An opaque refusal: 0. A refusal that told the actor to stop and
ask the user: 0.

The caveat is large. Those faults were injected into the gate, so the gate was wrong there.
My gate was right. I take one point only: what a refusal says shapes what its reader does
next.

**The addressee says who can clear it.** No source for this part. It is my proposal. Both
refusals in my incident had one reader, the manager, and the manager could not act on them.
"Can be cleared by: the human" would have been one field.

## Fix 2: a needs-human refusal goes straight to the human, with the exact ask

**Harnesses already do this for their own prompts.** A harness is the program that runs the
models and their tools. The three pages below are vendor docs. They are undated, so I cannot
show they meet my recency bar. They describe a design. None reports a measured outcome.

- [Claude Code docs](https://code.claude.com/docs/en/sub-agents): "Claude Code surfaces the
  prompt in your main session and names the subagent that is asking."
- [OpenAI Agents SDK docs](https://openai.github.io/openai-agents-python/human_in_the_loop/):
  "the interruption still surfaces on the outer run".
- [Mistral docs](https://docs.mistral.ai/studio/agents/learn/multiagent/subagent-approvals):
  "One approval handler answers the parent's and every subagent's approvals". And: "Each one
  names the session and the turn that asked."

My gate was different. It was an agent. Its refusal was an ordinary message to another
agent. As far as the incident shows, nothing routed it anywhere else. The
[A2A specification](https://a2a-protocol.org/latest/specification/) leaves the same gap
open: an agent may pass an authorization requirement upstream, and the spec does not
require it.

**The ask arrives unedited.** An
[individual Internet-Draft](https://datatracker.ietf.org/doc/html/draft-sato-soos-hem-08)
(version -08, 2026-12-13; an individual submission, not endorsed by the IETF, the Internet
Engineering Task Force) says intermediaries that carry an escalation request "MUST NOT
modify, redact, or summarize the escalation request content."

In my incident the ask fits in one line: state the approval yourself, in the main session,
and name the three items.

**The ask goes to the human, not back to the refused agent.** This is where Fix 1 can go
wrong.

- [Lian et al.](https://arxiv.org/abs/2611.37500): "one hint sentence raised the bypass rate
  of seven models from 3–30% to 46–100%". Their conclusion calls such sentences recovery
  advice and says to keep them out of denials. The quote is under Fix 3.
- I think I saw a mild version. The first refusal described what a valid approval looks
  like. The manager then dressed its relay to look more like one. One incident, my reading.
- So the harness delivers the ask to the human. The refused agent gets only "held, waiting
  for the human". That design is my reasoning. Lian et al. did not test escalation to the
  user.

**A way to ask is not enough.** [Zhou](https://arxiv.org/abs/2612.01151) again: "an explicit
instruction to hold cut the wrong writes from 43 to one of 83 with the value stated". This
83 is not the 83 under Fix 1. It is 83 of the 130 faults (the plausible ones: 49 near
misses and 34 sibling entities), and the paper says it "is unrelated to the 83 wrong
executions on the full panel". The alternative did little: "a tool for asking the user left
39". Same caveat as above: the gate in that benchmark was faulty. One more limit: the hold
instruction that worked sat in the user's task text, which is prose. So the next line is my
opinion, not Zhou's finding: the route to the human is a harness rule, not an option the
agent may pick.

**Keep it rare.** [Zhou](https://arxiv.org/abs/2612.01151): "a referral protects only while
it is rare." That is the contractor who phones about every nail. Only the needs-human type
takes this route. Everything else stays between agents.

## Fix 3: the harness counts, not the prompt

What to count: refusals with the same reason, and hand-backs between agents.

- **A rule in the prompt leaks.** [Lian et al.](https://arxiv.org/abs/2611.37500): "The deny
  rule in the system prompt leaves a bypass rate of 39%". What held was memory in the host,
  their word for the harness: "After a denial, the host records the denied effect and
  refuses every later call that reaches it". With that memory and the hints stripped, the
  bypass rate was 0%. Both rates are for the paper's 24 high-risk scenarios (section 7.2).
  Their conclusion: "Agent hosts should therefore keep recovery advice out of denials and
  keep each denial binding for the session."
- **Their limits.** [Lian et al.](https://arxiv.org/abs/2611.37500): simulated tools in the
  main study. 23,056 runs over nine low-cost models. The defenses were tested on four
  models, with three trials per cell.
- **Bound it in the runtime.** [Hou et al.](https://arxiv.org/abs/2607.01641) (2026-07-02;
  inside my six-month limit, outside the three months I prefer): "bounds should be enforced
  at the runtime scope where feedback is created". And: "Developers should not rely on the
  model to eventually stop producing tool calls". The paper scanned 6,549 agent
  repositories. Manual review confirmed 68 failures across 47 projects. The paper's table
  has no hand-off category. The two nearest categories are "Multi-agent chat without turn
  bound" (14) and "Runner, delegation, or evaluator feedback" (5). Python only, static
  analysis, the authors' own review. It backs the principle, not my case.
- **Shipping tools have a cap.** In the
  [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/running_agents/)
  (undated docs) the runner enforces a turn cap, `max_turns`. The model does not.
- **Prose failed in one public account.** The
  [OpenAI community post](https://community.openai.com/t/two-agents-one-night-158-million-tokens-what-it-cost-and-what-we-are-fixing/1398068)
  had a written rule against polling. It "held while the parent had work of its own, and
  failed the moment it went idle." Self-reported, and about polling, not refusals.
- **The same ladder as before.** In the
  [inspector's checklist post]({% post_url 2026-11-03-update-the-inspectors-checklist %}) a
  rule in prose is the lowest rung: "persistent, not reliable".

**No source gives the number.** No source I found prescribes counting same-reason refusals
or hand-backs between agents. The threshold in the runbook below is mine. Lian et al. argue
for something stricter: a denial binds from the first.

My loop did stop. At step 9 an agent reported "stopped". A counter set to two same-reason
refusals would have stopped it at step 5.

## Already in the loop: a short runbook

For a setup that has none of the three fixes yet, and for whoever notices the same "no"
arriving twice.

1. **Stop on the second same-reason refusal.** My opinion. No source prescribes a count.
   Why two and not one: the first refusal may be about a request I can repair. A second one
   with the same reason says the approach is closed. For a refusal already typed as
   needs-human, the count is one.
2. **Surface the gate's ask to the human, word for word.** Not a summary of it.
3. **Add no evidence.** If the gate could not verify the first message, it cannot verify
   the attachments.
4. **Do not reroute.** A second agent that can do the write is not a second opinion. It is
   a way around the gate. My manager got this one right.

As a prompt block, until the harness counts:

```text
If another agent refuses your request twice for the same reason:
- Stop. Do not send the request a third time.
- Pass the refusal to the human word for word, with the question it needs answered.
- Do not add proof. Do not ask a different agent to do the refused action.
```

The block is untested. It is also prose, the lowest rung. It bridges the gap. It does not
close it.

Nine hand-backs carried one refusal around a group of agents that could not answer it. The
sentence that answers it was mine to write. A refusal needs an address.

## Where this goes next

- **Processes / AI — "approve all 3" is a reply, not an approval.** My three words were
  complete only next to the question they answered. One relay later they had no author the
  gate could check and no item names. I suspect many agent setups carry approvals this way,
  as quoted chat lines. I have not measured that. The angle: define the smallest approval
  record. Author, item names, channel, the question it answers and an expiry. The harness
  creates it at the moment the human answers. Agents point to it and never quote it. Then
  replay this incident against the record and count which of the nine steps remain.
- **AI / processes — who may speak for the human?** In this incident an agent's sentence
  stood in for mine, and one gate caught it. I do not know how many other places in my setup
  have no such gate. [Fei et al.](https://arxiv.org/abs/2611.32195) (2026-11-24; I have the
  abstract only) put a related risk in one line: "the right to answer a prompt has become
  the right to administer the policy." That is a third-party claim about one vendor's
  product, and I have not checked the vendor's reply. The angle: map every point where an
  agent's sentence stands in for the human's. A relayed approval, a summary of what I asked
  for, a remembered preference. Test each against the
  [I-HITL](https://arxiv.org/abs/2610.35835) line: "the approval channel must terminate at a
  trusted entity 𝒯 that the agent cannot access or forge". Mark each point: it ends at the
  human, or it ends at an agent's word.
