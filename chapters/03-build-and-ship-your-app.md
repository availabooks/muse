---
_$_import: muse-simulator
---

::: {.learning}
Learning Objectives

::: {.objectives}
1. Explain what a Space is in Muse, and how building in one works.
2. Choose something small to build, inside what a Space can do.
3. Write a brief for a build: the outcome, the audience, and what done means.
4. Build step by step with Muse, steering with specific feedback, one fix at a time.
5. Test what you built against the brief and direct the fixes.
6. Share your Space: publish a page to a working link, or show a Space that keeps its information private.
7. Keep control of a build: see a working version at each step, and approve before anything is published or shared.
:::
:::

Building software used to mean learning to code first. In Muse, it does not. Muse builds in a place called a Space, and it builds the way Muse works best: you describe what you want in plain words, Muse builds it, you look at it and say what to fix, and the two of you go around that loop until it matches what you pictured.

You never write code, and you never touch code. Your job is to decide what to build and to judge whether it works. Muse's job is the building. That does not make it effortless: a vague idea gets you a vague result. The skill in this chapter is the same one from the rest of the book, applied to building: say clearly what you want and what done means, then check what comes back.

::: {.note}
> **This chapter keeps it simple, on purpose.** Its aim is to get your feet wet: build a simple Space, from start to finish, and learn the building cycle by going through it once. You can build far more complex software with an agent, and you may reach a point where what you are asking for has grown too big or too tangled for Muse to maintain well. When that day comes, branch out to a tool that specializes in software engineering, such as Claude Code. The skills you learn here, a clear brief and careful checking, carry straight over.
:::

## Start a side chat for this chapter

Open Muse and create a new side chat named "Chapter 3: Build and Share Your App". Do the examples and exercises in this chapter there, so they stay in one place and apart from your main chat. Your whole build, from brief to feedback, lives in this chat, so you can scroll back through every version.

One distinction matters all through this chapter. The chat is where you talk. What you build lives somewhere else: Muse makes it as a Space. The side chat is where you give instructions, and the Space is the thing you are building.

## What a Space is

::: {.z2g}
A Space is something Muse builds for you and keeps for you in Muse. You describe what you want in plain words, Muse builds it, and the finished Space lives in your Library, where you can open it any time. It can also sit in your sidebar, ready to open the way an app sits on your phone's home screen. Spaces come in two kinds:

1. **A page.** It shows content: text, pictures, a schedule, a sign-up sheet people can read. Pages are for looking at.
2. **A Space that stores information.** It does something and remembers things: it can hold a list, save entries, track sign-ups or keep scores. What it collects is stored inside that Space, in your own Muse, not scattered on the public internet.
:::

::: {.term}
> **Space**: Something Muse builds and keeps for you in your Library. A page shows content. A Space that stores information also collects and remembers things.
:::

Here is how a Space comes into being, in three steps. Hover over each step, or tap it, and the panel under the picture tells you more about it.

<svg id="space-flow" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 780 292" role="img" aria-label="How a Space is created, in three steps: you send a prompt to Muse, Muse generates the code, and your Space is created in your Library. Hover or tap a step to read more about it." style="width:100%;height:auto;display:block;" font-family="system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif">
<style>
@media (prefers-reduced-motion: reduce) {
  #space-flow animateMotion { display: none; }
}
#space-flow .card { transition: filter 0.25s ease; }
#space-flow .step { cursor: pointer; outline: none; }
#space-flow .step:hover .card, #space-flow .step:focus .card { filter: brightness(1.06) drop-shadow(0 0 6px rgba(3, 105, 161, 0.45)); }
#space-flow .name { font-size: 15px; font-weight: 700; fill: #0f172a; }
#space-flow .sub { font-size: 11.5px; fill: #334155; }
#space-flow .node-num { font-size: 13px; font-weight: 700; fill: #0369a1; }
#space-flow .node-num-green { fill: #15803d; }
#space-flow .panel { fill: #f0f9ff; stroke: #0369a1; stroke-width: 1.5; }
#space-flow .pname { font-size: 16px; font-weight: 700; fill: #0f172a; }
#space-flow .ptext { font-size: 13px; fill: #334155; }
#space-flow .desc { opacity: 0; }
#space-flow .step:hover .desc, #space-flow .step:focus .desc { opacity: 1; }
</style>
<!-- timeline -->
<line x1="70" y1="30" x2="710" y2="30" stroke="#7dd3fc" stroke-width="3" stroke-linecap="round"/>
<circle r="6" fill="#0369a1" stroke="#ffffff" stroke-width="2">
  <animateMotion dur="7s" repeatCount="indefinite" path="M 70 30 H 710"/>
</circle>
<!-- arrows between the cards -->
<line x1="238" y1="106" x2="280" y2="106" stroke="#0369a1" stroke-width="3" stroke-linecap="round"/>
<polygon points="282,106 269,99 269,113" fill="#0369a1"/>
<line x1="498" y1="106" x2="540" y2="106" stroke="#0369a1" stroke-width="3" stroke-linecap="round"/>
<polygon points="542,106 529,99 529,113" fill="#0369a1"/>
<!-- default panel -->
<g>
<rect class="panel" x="14" y="176" width="752" height="92" rx="8"/>
<text class="pname" x="34" y="208">How a Space is created</text>
<text class="ptext" x="34" y="232">Hover over a step, or tap it, and this panel tells you what happens at that step.</text>
<text class="ptext" x="34" y="252">Three steps, and only the first one is yours to do.</text>
</g>
<!-- step 1: prompt sent to Muse -->
<g class="step" tabindex="0">
<title>Prompt sent to Muse: You describe what you want in a chat, in plain words: who it is for, what it should do, and what done means. No code and no special commands.</title>
<circle cx="130" cy="30" r="13" fill="#ffffff" stroke="#0369a1" stroke-width="2.5"/>
<text class="node-num" x="130" y="35" text-anchor="middle">1</text>
<rect class="card" x="28" y="58" width="204" height="96" rx="12" fill="#e0f2fe" stroke="#0369a1" stroke-width="2"/>
<rect x="112" y="68" width="36" height="26" rx="7" fill="#ffffff" stroke="#0369a1" stroke-width="2"/>
<path d="M 122 94 l -3 8 l 10 -8" fill="#ffffff" stroke="#0369a1" stroke-width="2" stroke-linejoin="round"/>
<line x1="119" y1="78" x2="141" y2="78" stroke="#0369a1" stroke-width="2" stroke-linecap="round"/>
<line x1="119" y1="86" x2="134" y2="86" stroke="#0369a1" stroke-width="2" stroke-linecap="round"/>
<text class="name" x="130" y="124" text-anchor="middle">Prompt sent to Muse</text>
<text class="sub" x="130" y="144" text-anchor="middle">You describe it in plain words</text>
<g class="desc">
<rect class="panel" x="14" y="176" width="752" height="92" rx="8"/>
<text class="pname" x="34" y="208">1. Prompt sent to Muse</text>
<text class="ptext" x="34" y="232">You describe what you want in a chat, in plain words: who it is for,</text>
<text class="ptext" x="34" y="252">what it should do, and what done means. No code and no special commands.</text>
</g>
</g>
<!-- step 2: code generated -->
<g class="step" tabindex="0">
<title>Code generated: Muse turns your words into code and builds from it, behind the scenes. You never write, see, or touch the code, and you do not need to.</title>
<circle cx="390" cy="30" r="13" fill="#ffffff" stroke="#0369a1" stroke-width="2.5"/>
<text class="node-num" x="390" y="35" text-anchor="middle">2</text>
<rect class="card" x="288" y="58" width="204" height="96" rx="12" fill="#dbeafe" stroke="#0369a1" stroke-width="2"/>
<path d="M 378 72 L 365 82 L 378 92" fill="none" stroke="#0369a1" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
<path d="M 402 72 L 415 82 L 402 92" fill="none" stroke="#0369a1" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
<line x1="396" y1="70" x2="384" y2="94" stroke="#0369a1" stroke-width="2.5" stroke-linecap="round"/>
<text class="name" x="390" y="124" text-anchor="middle">Code generated</text>
<text class="sub" x="390" y="144" text-anchor="middle">Muse does the coding for you</text>
<g class="desc">
<rect class="panel" x="14" y="176" width="752" height="92" rx="8"/>
<text class="pname" x="34" y="208">2. Code generated</text>
<text class="ptext" x="34" y="232">Muse turns your words into code and builds from it, behind the scenes.</text>
<text class="ptext" x="34" y="252">You never write, see, or touch the code, and you do not need to.</text>
</g>
</g>
<!-- step 3: space created -->
<g class="step" tabindex="0">
<title>Space created: The finished Space appears in your Library, ready to open and use. Ask for a change in the chat, and Muse updates this same Space.</title>
<circle cx="650" cy="30" r="13" fill="#ffffff" stroke="#15803d" stroke-width="2.5"/>
<text class="node-num node-num-green" x="650" y="35" text-anchor="middle">3</text>
<rect class="card" x="548" y="58" width="204" height="96" rx="12" fill="#dcfce7" stroke="#15803d" stroke-width="2"/>
<rect x="622" y="66" width="56" height="36" rx="6" fill="#ffffff" stroke="#15803d" stroke-width="2"/>
<line x1="622" y1="78" x2="678" y2="78" stroke="#15803d" stroke-width="2"/>
<circle cx="630" cy="72" r="2" fill="#15803d"/>
<circle cx="638" cy="72" r="2" fill="#15803d"/>
<text class="name" x="650" y="124" text-anchor="middle">Space created</text>
<text class="sub" x="650" y="144" text-anchor="middle">Ready in your Library</text>
<g class="desc">
<rect class="panel" x="14" y="176" width="752" height="92" rx="8"/>
<text class="pname" x="34" y="208">3. Space created</text>
<text class="ptext" x="34" y="232">The finished Space appears in your Library, ready to open and use.</text>
<text class="ptext" x="34" y="252">Ask for a change in the chat, and Muse updates this same Space.</text>
</g>
</g>
</svg>

Here is how working with one goes. You talk to Muse in a chat and describe a change in plain words. Muse updates the Space. You open the Space from your Library and try it, the way someone meeting it for the first time would. Chats scroll away; a Space stays put, ready to use.

A Space is not a document either. A document is a file you download and keep. A Space is live: you open it, tap around in it, and use it. And you never edit it directly. Every change goes through the chat, in plain words, which is why specific requests work best.

## Decide what to work on

Your first build should be small enough to finish and useful enough that someone else would use it.

::: {.z2a}
Good first builds do one thing for one group of people. A page of volunteer dates for your club, a price calculator for your customers, a checklist for a recurring event, or a quiz for your group. If you can describe yours in one sentence, it is small enough. If you need three sentences and an "and also," split it and build the first part.
:::

Answer these before you start:

- Who will use it?
- What is the one thing it does?
- Is it a page, or does it need to collect or remember anything?
- How will people get to it? For a page, a link is enough. For a Space that stores information, plan to show it to people yourself.
- What does done look like?

::: {.tip}
> Pick something you can finish in an evening or two. A small Space that works and is shared beats a big one that is not.
:::

Sometimes the hardest part is figuring out what to build at all. So for the rest of this chapter, we will build one example together: the Pantry Planner, a small Space that keeps a running list of what is in your pantry and what needs buying. Use it as a frame for your own idea. If you have something of your own in mind, build that instead, and follow the same steps. And if nothing comes to mind, that is fine too: build the Pantry Planner with your own Muse, exactly as shown, and you will learn the same skills.

## Build it with Muse

Building in a Space runs in a cycle, and the cycle is the whole method:

![](images/build-cycle.svg)

You write the brief. Muse builds. You test what came back against the brief. You say what to fix, in specific words, one fix at a time. Then around again. Each pass gets closer to what you pictured, and you stop when it matches what done means. The next two parts take the cycle one half at a time: first the brief, then the building.

### Write the brief

Turn your answers into a brief, which is your instructions to your agent. A good brief for a build has three parts: the outcome, the audience, and what done means. Also say whether you want a page or a Space that stores information, and why. Muse builds your Space from this brief.

> Build me a Space called the Pantry Planner. It is a Space that stores information, because it has to remember my list between visits. I will use it on my phone, in the kitchen and at the store. Done means: I can add an item and how many I have, see at a glance what is running low, and check an item off when I buy it.

::: {.z2e}
Before your agent starts a big job, have it say the brief back to you in its own words. If it got something wrong, you caught it before it built the wrong thing. You can make this a standing rule: before starting a big job, your agent restates the outcome and what done means so you can confirm it.
:::

### Build it, step by step

Do not ask for the whole thing in one message and hope for the best. Build in steps.

::: {.z2b}
1. **Ask for a first version.** Send your brief and let your agent build.
2. **Look at it.** Open the Space. Does it match the brief?
3. **Correct one thing at a time.** "Make the check-off boxes bigger" works better than "make it nicer."
4. **Repeat** until it matches what done means.
:::

::: {.z2d}
Keep control by asking your agent to show you a working version at each step and to ask before it publishes or shares anything. Save this as a standing preference so it applies to every build.
:::

**Simulator: Keep It Small and Build It.** Give the agent instructions for a small build, watch the build steps, and test the result.

::: {.simulator #simulator-scope-and-build setup="scope-and-build"}
*The interactive simulator appears here.*
:::

::: {.tutor target="#simulator-scope-and-build"}
- script: scope-and-build
  say: "A build starts with a brief: who it is for, the one job it must do, and how someone opens it. A good brief is what lets Muse build the right Space the first time, so we will shape one together here."
- do: {}
  say: "Here is a first pitch, the Pantry Planner, and notice what the agent does: it asks you to make the idea smaller before it builds anything. That pushback is a favor, so take it seriously."
- do: {}
  say: "Now pick a specific audience: one person, yourself, in the kitchen and at the store. A build aimed at everyone usually lands with no one, so naming the real user sharpens every choice that follows."
- do: {}
  say: "Next, pick the one job it must do well. One job done well beats five jobs done halfway, and you can always build the next job later."
- do: {}
  say: "Now pick the fastest way to open it: a link. How people reach your Space shapes what kind of Space it should be, so this choice belongs in the brief."
- do: {}
  say: "Now have Muse say the brief back to you in the chat, in its own words. Read it closely, because that restatement is your chance to catch a wrong turn before any building starts, and correct anything that sounds off in plain words."
- do: {}
  say: "Open the Pantry Planner and look at what that brief produced. In your own Muse you will do exactly this: brief first, then build, then look with your own eyes."
:::

Now build yours. If you are following the example, send the Pantry Planner brief in your side chat. If you are building your own idea, send your brief instead. Get a first version started before you read the next section if you can. It does not have to be perfect. It should work.

## Test it and fix it

A build is not done when it exists. It is done when it does what the brief says. This is the second half of the cycle, and it deserves the same care as the first.

Go back to your definition of done and test each part as a real user would. If you built the Pantry Planner, that means adding an item, saying how many are left, and checking it off at the store. Use your Space on your phone and on a computer if you can. Try something unexpected, such as leaving a field blank or turning your phone sideways.

When you find a problem, describe it clearly: what you did, what you expected, and what happened.

> I added eggs to the Pantry Planner and left the number blank. It saved the item with no count, so I cannot tell whether I have twelve eggs or none. It should ask how many before it saves.

That is much easier for your agent to act on than "it's broken." Ask for the fix, then test again. Around the cycle once more, until the tests pass.

## Share your Space

Sharing means other people can use what you built. How you share depends on which kind of Space it is.

- **A page can be published to a public link that anyone can open.** When your page matches the brief, ask Muse to publish it. Muse asks you to approve before anything is published, every time, including later updates to a link you already shared. A published page is a snapshot of how it looks at that moment. It does not keep updating itself, so after you change the Space, you publish again.
- **A Space that stores information cannot be made public that way.** It stays in your Library, yours to use. That is on purpose: what it remembers stays yours. To share one, show it to people in person, or share screenshots and the story of how you built it.

Before you publish, take a moment to check what you are about to share. Make sure it has no private information in it, and make sure it says what it is.

::: {.z2c}
Share your work with a few real people, such as a friend, a customer, or someone in the club. Send the link to a page, or show them your Space. Ask them to try it and tell you what confused them. Their feedback is your next brief. Fix one or two things, approve the new version, and share it again. Sharing is not a one-time event. It is the cycle, one more time around.
:::

**Simulator: Share It and Publish Again.** Share the link, read the feedback, and publish the one change it asked for.

::: {.simulator #simulator-share-and-ship-again setup="share-and-ship-again"}
*The interactive simulator appears here.*
:::

::: {.tutor target="#simulator-share-and-ship-again"}
- script: share-and-ship-again
  say: "Sharing is part of the cycle, not the end of it. You will share a link, read what one person says about it, and publish the one change she asks for, which is how a Space gets better."
- do: {}
  say: "Get the share link from the Space's card. That link is what anyone can open, so it is the thing you hand to a real person."
- do: {}
  say: "Text the link to your sister. Sending it is the step that needs you, and it is worth doing: feedback from a real person beats your own tenth look at the page."
- do: {}
  say: "She asked for one feature. Add that, and only that. One change at a time keeps the cycle honest, because you can tell exactly what the change did."
- do: {}
  say: "Open Activity. The whole story is there: the link, the feedback, and the second version. In your own Muse, your Space's story will read the same way."
:::

You have finished this chapter's project when you have shared what you built with at least one other person: a working link to your page, or your Space shown in person or through screenshots and your story. That is the shared Space you take away from this chapter.

## Your Learner Profile

Your learner profile now includes building in Spaces. It lists what you know: what a Space is and the difference between a page and a Space that stores information, how to choose something small to build, building in steps and testing against the brief, and sharing and improving from feedback. It also gains two rules: show a working version at each step and ask before publishing, and restate the outcome and what done means before starting a big job.

Copy the updated profile from the learner profile panel and use it at the start of your next build in this side chat.

::: {.tip}
> **Beyond the exercises.** The best way to get better at building is to build more. Ask Muse for a tiny tool you would use yourself this week, such as a checklist, a calculator or a tracker, and see how fast you can get from idea to a working Space.
:::

## Summary

In this chapter you learned to build the way Muse works:

- A Space is what Muse builds and keeps for you in your Library: a page that shows content, or a Space that also stores information.
- You chose something small, inside what a Space can do, and wrote a brief: outcome, audience, and what done means.
- You built in a cycle: brief, build, test, fix, and around again, steering with specific feedback, one fix at a time.
- You tested against the brief, fixed what the tests found, and shared the result: a page published to a link, or a Space shown in person.

You did not need to learn to code. You needed to decide clearly and check carefully. In the last chapter, you use the same skills for the everyday business of life.
