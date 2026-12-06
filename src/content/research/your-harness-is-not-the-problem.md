---
title: "Your harness is not the problem, your context is"
description: "Four architectures people build for AI assisted hunting, where three of them break, and what the fourth has to get right."
pubDatetime: 2026-12-06T06:00:00Z
severity: "note"
target: "AI harness design"
theme: "ai"
tags: ["ai-agents", "harness", "context", "methodology"]
---

Stop asking Claude to write you a harness.

The model is not your problem. The architecture you picked is. There are as
many harness designs as there are people building them, so this is only about
the four that get built again and again and that we have run ourselves. Three
of them fail, and they fail in the same place.

## The generated harness

Everybody starts here. You ask for a hunting harness and you get it. Four
hundred lines of beautiful Python, a config file, colours in the terminal
output, and before it does anything useful it goes and reads every blog ever
written about SSRF.

Why does it fail?

No state. You run it again and again on the same target, and run number
hundred knows exactly as much as run number one. It cannot get better at your
target, pal, it does not even know it has seen your target before.

## One agent per bug class

So you get smarter. Specialisation is the key. `SSRF-Agent.md`, `XSS-Agent.md`,
`IDOR-Agent.md`, a whole folder that looks like a real security team.

And the approach is right, genuinely. This is where most people land second
and the instinct is correct. Keep the agent files.

But on their own they will not save you. Specialisation is routing, it is not
memory. Five agent files are five prompts going into the same window. Your
SSRF agent has no idea what your IDOR agent killed one hour ago, so the same
dead end gets walked three separate times by three specialists, and every one
of them is convinced it thought of it first.

## The methodology file

Next comes `RUN.md`. The whole hunting methodology written down properly, so
the harness reads the framework and follows it.

And it does follow it! For about three runs.

After that the rules start losing to whatever is freshest in the window. By
the tenth run the model has quietly written its own methodology and is
extremely confident about it. Nothing crashes, no error anywhere, the output
still looks like your framework. It is not your framework.

## The coded orchestrator

By now you are annoyed, so you do the proper thing. API key, real
orchestrator, LLM only where it cannot be avoided, plain code everywhere else.

And this one is sound. The architecture is correct and it behaves exactly the
way it should.

It fails on the bills. You pay per token for every wrong turn, and a hunting
harness takes thousands of wrong turns on purpose, that is the job. And it
only fixes context if you deliberately build memory that lives outside the
model. Most people build the orchestration and skip that part, and what they
end up with is a faster version of the agent files.

## Let us take a benefit of doubt

Say you did everything right. Hooks to keep it on rails, evals to steer the
direction, gates to separate false positives from real ones, some open source
context manager from GitHub wired in, and you are happy.

Good. Now go and point it at an open source repo you use every single day.
Something with millions of users and a hundred contributors. Run it and see if
a critical comes out.

If yes, you solved it, stop reading here. If no, then we are all lacking in
the same place.

## And that place is context

The skills, the agent files, the `RUN.md`, the orchestrator. Every one of them
is just a different way of pushing text at a model and praying the part that
matters survives.

You cannot plan your way out of a context problem. Whatever is sitting in that
window right now is what decides where your harness goes next, and if the
window is full of search results, old attempts, half-finished thinking and a
methodology the model stopped reading eight steps ago, then the direction it
picks is basically random. It looks like reasoning. It is not.

So the question was never "how do I write a better harness". It is "what is
the model allowed to know right now, and what happens to everything else".

## The architecture that holds

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 716" width="100%" role="img" aria-labelledby="hz-t hz-d" style="max-width:560px;display:block;margin:1.75rem auto;font-family:ui-monospace,'JetBrains Mono',monospace">
<title id="hz-t">A harness built around short lived sessions and an external record</title>
<desc id="hz-d">The researcher sets a goal in a local research chat. A harness coordinator prepares tasks, tracks progress, and reads and writes a research record holding plans, evidence and open questions. The coordinator launches each step as a separate short lived CLI call. Main defines the objective, a planner chooses one focused question, a worker investigates it against local source and analysis tools, a challenger on a different CLI questions the result, and a planner decides what comes next. If more evidence is needed the loop returns to the planner for another focused question. Findings and blockers go back to the coordinator, which writes them to the record. No session outlives the question it was given.</desc>
<defs>
<marker id="hzar" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--muted-foreground,#8b93a7)"/></marker>
<marker id="hzarA" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="var(--accent,#ff6b01)"/></marker>
</defs>
<style>
.hb{fill:var(--muted,#1b1e26);stroke:var(--muted-foreground,#8b93a7);stroke-opacity:.35;stroke-width:1.5}
.hg{fill:none;stroke:var(--muted-foreground,#8b93a7);stroke-opacity:.45;stroke-width:1.5;stroke-dasharray:5 4}
.hr{fill:none;stroke:var(--accent,#ff6b01);stroke-width:1.6}
.ht{fill:var(--foreground,#e8eaf0);font-size:13.5px;font-weight:700}
.hs{fill:var(--muted-foreground,#8b93a7);font-size:11.5px}
.hn{fill:var(--accent,#ff6b01);font-size:11.5px;font-weight:700}
.he{fill:var(--muted-foreground,#8b93a7);font-size:11px;font-style:italic}
.hl{stroke:var(--muted-foreground,#8b93a7);stroke-width:1.5;fill:none}
.hlA{stroke:var(--accent,#ff6b01);stroke-width:1.6;fill:none}
</style>

<rect x="60" y="8" width="440" height="44" rx="6" class="hb"/>
<text x="76" y="28" class="ht">Researcher</text>
<text x="76" y="44" class="hs">goal and follow-up messages</text>
<path d="M280,52 L280,80" class="hl" marker-end="url(#hzar)"/>

<rect x="60" y="80" width="440" height="38" rx="6" class="hb"/>
<text x="76" y="104" class="ht">Local research chat</text>
<path d="M280,118 L280,148" class="hl" marker-start="url(#hzar)" marker-end="url(#hzar)"/>

<rect x="20" y="148" width="250" height="58" rx="6" class="hb"/>
<text x="36" y="172" class="ht">Harness coordinator</text>
<text x="36" y="190" class="hs">prepares tasks, tracks progress</text>

<rect x="290" y="148" width="250" height="58" rx="6" class="hr"/>
<text x="306" y="172" class="ht">Research record</text>
<text x="306" y="190" class="hs">plans, evidence, open questions</text>
<path d="M272,177 L288,177" class="hlA" marker-start="url(#hzarA)" marker-end="url(#hzarA)"/>

<path d="M145,206 L145,238" class="hl" marker-end="url(#hzar)"/>
<text x="156" y="232" class="he">one question per session</text>

<rect x="20" y="238" width="520" height="462" rx="8" class="hg"/>
<text x="36" y="262" class="hs">Separate, short-lived CLI calls</text>

<rect x="56" y="276" width="448" height="46" rx="6" class="hb"/>
<text x="72" y="297" class="hn">1</text>
<text x="88" y="297" class="ht">Main defines the objective</text>
<text x="88" y="314" class="hs">Claude Code CLI</text>
<path d="M280,322 L280,348" class="hl" marker-end="url(#hzar)"/>

<rect x="56" y="348" width="448" height="46" rx="6" class="hb"/>
<text x="72" y="369" class="hn">2</text>
<text x="88" y="369" class="ht">Planner chooses a focused question</text>
<text x="88" y="386" class="hs">Claude Code CLI</text>
<path d="M280,394 L280,420" class="hl" marker-end="url(#hzar)"/>

<rect x="56" y="420" width="448" height="62" rx="6" class="hb"/>
<text x="72" y="441" class="hn">3</text>
<text x="88" y="441" class="ht">Worker investigates</text>
<text x="88" y="458" class="hs">Claude Code CLI</text>
<text x="88" y="474" class="he">reads local source with analysis tools</text>
<path d="M280,482 L280,508" class="hl" marker-end="url(#hzar)"/>

<rect x="56" y="508" width="448" height="46" rx="6" class="hb"/>
<text x="72" y="529" class="hn">4</text>
<text x="88" y="529" class="ht">Challenger questions the result</text>
<text x="88" y="546" class="hs">Codex CLI</text>
<path d="M280,554 L280,580" class="hl" marker-end="url(#hzar)"/>

<rect x="56" y="580" width="448" height="46" rx="6" class="hb"/>
<text x="72" y="601" class="hn">5</text>
<text x="88" y="601" class="ht">Planner decides what comes next</text>
<text x="88" y="618" class="hs">Claude Code CLI</text>
<path d="M280,626 L280,654" class="hl" marker-end="url(#hzar)"/>

<rect x="180" y="654" width="200" height="32" rx="16" class="hb"/>
<text x="200" y="675" class="hs">more evidence needed</text>
<path d="M180,670 L38,670 L38,371 L54,371" class="hl" marker-end="url(#hzar)"/>

<path d="M504,603 L526,603 L526,220 L240,220 L240,206" class="hlA" marker-end="url(#hzarA)"/>
<text x="336" y="214" class="he">findings and blockers</text>
</svg>

> No architecture here is the best in the world, and none of them drops a
> critical on the first run.

Three things make the difference and not one of them is about model quality.

**Workers are disposable.** One question in, one answer out, session killed.
The context dies with it, and that is the whole point. Nothing a worker picked
up along the way is allowed to leak into the next question as noise.

**Memory lives outside the model, in a database.** What was attempted, what it
hit, where it got stuck, what the code looked like at that moment. That
database is the actual product. The harness is just the thing that writes to
it.

**The planner reads the record, not the transcript.** A few hundred structured
lines instead of a conversation it half remembers. This is why the plans get
better over time instead of degrading, and none of the three above can do it.

The cost problem solves itself after that. Run Claude Code, Codex and OpenCode
as separate CLI sessions, treat each session as a worker, same orchestration,
nobody is metering you.

## Now where do you point it

Architecture gives you a harness that improves. It does not tell you where to
look.

Point it at the grey areas. The code paths the models skim over, the ones the
AI scanners mark low risk, the parts that are boring to read. Everything
obvious has already been through a hundred harnesses this month. The boring
code has not.

## Experience beats the harness, and the harness beats the model

In that order, always. A harness is an amplifier. Point it somewhere stupid
and it reaches a stupid conclusion faster than any human ever could.

And no architecture exhausts a product. I have reported bugs, RCEs included,
in programs where researchers I genuinely look up to had already been through
the same code. Somebody can turn up tomorrow, think about it sideways, and
beat all of us in a file we have all already read.

So nobody's harness makes a product safe, and nobody's harness is going to
work for you off the shelf.

You need to find a way your own, adapted to your hunting style!!!
