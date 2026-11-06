---
_$_import: muse-simulator
---

::: {.learning}
Learning Objectives

::: {.objectives}
1. Choose a small app that you can finish and share with other people.
2. Write a brief for an app: outcome, audience, and what done means.
3. Build the app step by step with Muse and review each step.
4. Test the app against the brief and direct fixes.
5. Publish the app and share a working link.
6. Steer a build with small, specific feedback and real examples.
:::
:::

Many people think building an app means learning to code first. With an agent, it does not.

::: {.term}
> **App**: A program you use on a phone or a computer. A sign-up form, a calculator and a checklist can all be apps. **Code** is the set of written instructions a computer follows to run one.
:::

With an agent, you do not write the code. Your job is to decide what to build and to judge whether it works. Your agent's job is to do the building.

That does not make it effortless. A vague idea gets you a vague app. The skill in this chapter is the same one from the rest of the course: say clearly what you want and what done means, and check the result.

## Start a side chat for this chapter

Open Muse and create a new side chat named "Chapter 3: Build an App". Do the examples and assignments in this chapter there, so they stay in one place and apart from your main chat. Your whole build, from brief to feedback, lives in this chat, so you can scroll back through every version.

## Choose something small worth sharing

Your first app should be small enough to finish and useful enough that someone else would use it.

::: {.z2a}
Good first apps do one thing for one group of people. A sign-up page for your club, a price calculator for your customers, a checklist for a recurring event, or a quiz for your class. If you can describe the app in one sentence, it is small enough. If you need three sentences and an "and also," split it and build the first part.
:::

Answer these before you start:

- Who will use it?
- What is the one thing it does?
- How will they get to it? A link is enough.
- What does done look like?

::: {.tip}
> Pick something you can finish in an evening or two. A small app that works and is shared beats a big one that is not.
:::

## Write the brief

Turn your answers into a brief, which is your instructions to your agent. A good brief for an app has three parts: the outcome, the audience, and what done means.

> Build a one-page sign-up form for our community garden's volunteer days. The audience is neighbors who may be using a phone. Done means: someone can pick a date, enter their name and email, and see a confirmation, and I can see who signed up.

::: {.z2e}
Before your agent starts a big job, have it say the brief back to you in its own words. If it got something wrong, you caught it before it built the wrong thing. You can make this a standing rule: before starting a big job, your agent restates the outcome and what done means so you can confirm it.
:::

## Build it with Muse

Do not ask for the whole app in one message and hope for the best. Build in steps.

::: {.z2b}
1. **Ask for a first version.** Send your brief and let your agent build.
2. **Look at it.** Open what it made. Does it match the brief?
3. **Correct one thing at a time.** "Make the date buttons bigger" works better than "make it nicer."
4. **Repeat** until it matches what done means.
:::

::: {.z2d}
Keep control by asking your agent to show you a working version at each step and to ask before it publishes or shares anything. Save this as a standing preference so it applies to every build.
:::

**Simulator: Keep It Small and Build It.** Give the agent instructions for a small app, watch the build steps, and test the result.

::: {.simulator #simulator-scope-and-build setup="scope-and-build"}
*The interactive simulator appears here.*
:::

::: {.tutor target="#simulator-scope-and-build"}
- script: scope-and-build
  say: "A build starts with a brief: who it is for, the one job it must do, and how someone opens it."
- do: {}
  say: "Pitch Pantry Planner. The agent asks you to make it smaller before it builds."
- do: {}
  say: "Pick a specific audience: your family."
- do: {}
  say: "Pick the one job it must do well."
- do: {}
  say: "Pick the fastest way to open it: a link."
- do: {}
  say: "Read the plan card, then approve the plan. That is the brief you are agreeing to."
- do: {}
  say: "Open Pantry Planner and look at what that brief produced."
:::

Now build yours. Get started before you read the next section if you can. Your app does not have to be perfect, but it should work.

## Watch a real build

The best way to learn how a build goes is to watch one. This one is real. The practice phones in this course were built with Muse, in one long chat, by your instructor Eli. He wanted a simulator to use in place of videos, and he built it by talking to his agent the way you are about to talk to yours.

The phone below replays that chat in a shortened form. Eli's lines and Muse's replies are trimmed from the real conversation, so it reads quickly. Press Play and watch it go. Pause at any point and tap around if you like, since the phone is yours to use.

::: {.term}
> **GitHub**: A website where people store and share computer code. Near the end of this chat, Eli wants to save his finished code there.
:::

**Simulator: How the simulator was built.** Watch a real build, from the first request to the finished code.

::: {.simulator #simulator-how-it-was-built setup="first-five-minutes"}
*The interactive simulator appears here. If it does not load, read the lessons below, which cover the same chat.*
:::

::: {.tutor target="#simulator-how-it-was-built"}
- script:
    - user: "I want to build a Muse simulator for my class. Like a video, but interactive. Can you put together a plan with screenshots of how Muse works on the phone?"
      muse:
        - "The plan is done. It describes a tappable copy of the Muse phone app that runs as one web page. The agent's replies are pre-written, the data is made up, no accounts are needed, and it takes about 20 to 30 minutes."
        - "It also lists 27 Muse features, each marked as fully working, partly working, only shown, or left out, so we know what the practice phone will and will not do."
    - user: "The goal is to use it instead of videos in the textbook. Each lesson gets a practice scenario that shows certain topics."
      muse: "That changes the shape of it in a good way. One shared phone for the whole book, and every lesson loads its own practice scenario. I updated the plan with ten scenarios matched to your chapters."
    - user: "The plan should be built for the phone screen. That makes it easy to fit a computer or a phone."
      muse: "Done. The replica copies the phone app at phone width. On a computer the same column sits centered, so nothing needs redesigning per device."
    - user: "Let's build it so it can drop onto any page with one line, and give it a light look and a dark look."
      muse: "Both are in the plan. One line will put a practice phone on any lesson page, and the light and dark looks are each fully designed."
    - user: "Can you give a crack at building this?"
      muse:
        - "Built it, and it works. Six scenarios are ready, and I ran every one of them from start to finish on my own to test them."
        - "Testing found two problems with timing, where taps landed while the agent was still typing. Both are fixed."
    - user: "Messages and goals should be outside of the simulator itself, so they are not distracting from the real features."
      muse: "Done. The phone is now just the app. The instructions moved into a panel above it. I ran all six scenarios again and they still work."
    - user: "Here is a real screenshot of the main chat in dark mode. It could help you be more accurate about where things go. [screenshot attached]"
      muse: "Comparing it side by side, I changed four things. Agent messages are plain text with no bubbles, the tabs are icons only, the top bar matches yours, and the message box is one rounded pill."
    - user: "Show one goal at a time with a drop down to see the rest. Put the message area under that. Then the your move area should say instructions and stand out more."
      muse: "Done. The goal row shows only the goal you are on, with a drop down for the full list. The block now says Instructions and has a colored edge so your eye lands on it."
    - user: "In free explore I should be able to open the sidebar and every view, even if some are not fully supported. Use a simple chat script so we can pretend to chat with a real agent, with a little fake delay."
      muse: "Free Explore is a playground now. The sidebar opens every view, the chat runs on a simple script, and every reply follows the same rhythm: an emoji reaction, a short answer, then a longer follow up."
    - user: "Support this real onboarding flow for sure. [pastes the real first conversation] We do not need the tips part. Just the initial onboarding."
      muse: "Supported, and kept to the size you said. It is a new practice scenario called Your First Run, with the greeting, the name picker and the Connect your apps card, and no tips series anywhere."
    - user: "Can you finish out the rest of the features we planned?"
      muse: "Done. All ten scenarios are built and each was tested from start to finish, including four finished in this pass."
    - user: "Can you save this code to my GitHub account?"
      muse: "Your GitHub connection cannot set up a new place to keep code, and when I tried, it refused. That is a hard limit, not something you skipped. If you create an empty one yourself, I can put the code in it."
    - user: "I do not really want to set that up now. Is there another way to get this code into my GitHub?"
      muse: "Yes. Create a new, empty place for the code on github.com. Then say done, and I will put the code, the practice page and a short guide into it through the connection you already have."
    - user: "Here it is: the new place for the code."
      muse: "Your code is on GitHub. I checked it against my copy, so nothing was cut off or changed."
  say: "This is a shortened replay of the real chat. Eli did not write any code. He described what he wanted, looked at what came back, and corrected it."
- do: {}
  say: "Eli starts with the outcome and the reason, a simulator that replaces videos. He asks for a plan first. A plan is cheap to change, and finished code is not."
- do: {}
  say: "His second message adds the real purpose. Each lesson gets its own setup. Notice that Muse reshapes the whole plan around it."
- do: {}
  say: "Constraints arrive one at a time. Phone width first. Each one is a small, easy decision, and each one is checked before the next."
- do: {}
  say: "One line to add it to any page, a light look and a dark look. Four messages in, and the plan is clear enough to build from."
- do: {}
  say: "Only now does he ask for a first version, and he asks casually. Muse builds it, tests it and reports what it fixed. Eli reviews something real."
- do: {}
  say: "His first feedback is specific and gives a reason. Messages and goals do not belong inside the phone, because they distract from the real features."
- do: {}
  say: "Then he shows instead of describes. A real screenshot lets Muse correct details that words could never pin down."
- do: {}
  say: "More feedback, still small. Two or three changes in one message, each one clear enough to check by looking."
- do: {}
  say: "Now he adds features, one area at a time. A side menu, a chat script, a little fake delay. The rhythm is ask, look, adjust."
- do: {}
  say: "Eli pastes the real thing and then decides on purpose what to leave out. We do not need the tips. Deciding what to leave out is as important as deciding what to include."
- do: {}
  say: "With the plan proven, he tells Muse to finish the rest. This is the trust loop from Chapter 2. After enough good laps, he hands over a bigger job."
- do: {}
  say: "Here is the agent's limit. Muse cannot set up a new place to keep code, and it says so plainly, with the reason. A good agent tells you what it cannot do instead of pretending."
- do: {}
  say: "Eli decides not to set up the sign-in. He is allowed to say no, and he asks for another way. Muse finds one."
- do: {}
  say: "One step belongs only to Eli, creating the empty place for the code. He does it, and the agent takes it from there. Then Muse checks the result instead of just saying done."
:::

Look at what Eli did and did not do. He never wrote code, and he never started with a long, perfect description. He worked in a loop.

::: {.z2f}
Three habits from this real build are worth taking into your own:

1. **Plan first, and say why.** Start with the outcome and the reason, ask for a plan before a build, and decide on purpose what to leave out. A plan is cheap to change. Code is not.
2. **Build in small steps.** Get a first version early, then react to something real. Give small, specific feedback, and show your agent a screenshot or an example when words will not do.
3. **Check the work and respect the limits.** Ask your agent to test its own work and to confirm the finish. When it says it cannot do something, take that seriously, choose another way, and keep for yourself the steps only you can do.
:::

Compare these habits with the build steps above. They are the same moves. The chat just shows them with real stakes and real mistakes, which is why the build took one long conversation and not one perfect message.

## Test it and fix it

An app is not done when it exists. It is done when it does what the brief says.

Go back to your definition of done and test each part as a real user would. Use it on your phone and on a computer if you can. Try something unexpected, such as leaving a field blank.

When you find a problem, describe it clearly: what you did, what you expected, and what happened.

> I picked a date and tapped Sign Up without entering my email. It showed a blank confirmation. It should ask me for my email first.

That is much easier for your agent to act on than "it's broken." Ask for the fix, then test again.

## Publish it and share the link

Publishing means other people can use it. When your app matches the brief, ask Muse for a link you can share, and approve the step when it asks. Because this is publishing, take a moment to check what you are about to share. Make sure it has no private information in it, and make sure it says what it is.

::: {.z2c}
Send the link to a few real people, such as a friend, a customer, or someone in the club. Ask them to try it and tell you what confused them. Their feedback is your next brief. Fix one or two things, approve version two, and share it again. Publishing is not a one-time event. It is a loop.
:::

**Simulator: Share It and Publish Again.** Share the app link, read the feedback, and publish the one change it asked for.

::: {.simulator #simulator-share-and-ship-again setup="share-and-ship-again"}
*The interactive simulator appears here.*
:::

::: {.tutor target="#simulator-share-and-ship-again"}
- script: share-and-ship-again
  say: "Publishing is a loop. Share a link, read what one person says, and publish that one change."
- do: {}
  say: "Get the share link from the app card."
- do: {}
  say: "Text the link to your sister. Sending it is the step that needs you."
- do: {}
  say: "She asked for one feature. Add that, and only that."
- do: {}
  say: "Open Activity. The whole story is there: the link, the feedback, and the second version."
:::

You are done with this chapter's main assignment when you have a working link and have shared it with at least one other person. That link is the shared application you take away from the course.

## Your Learner Profile

Your learner profile now includes building and publishing. It lists what you know: choosing a small app, building in steps and testing against the brief, and publishing and improving from feedback. It also gains two rules: show a working version at each step and ask before publishing, and restate the outcome and what done means before starting a big job.

Copy the updated profile from the learner profile panel and use it at the start of your next build in this side chat.

::: {.tip}
> **Beyond the assignments.** The best way to get better at building is to build more. Ask Muse for a tiny tool you would use yourself this week, such as a checklist, a calculator or a tracker, and see how fast you can get from idea to a working link.
:::

## Summary

You chose a small app, wrote a brief, built it in steps, tested it, published it and shared the link. You did not need to learn to code. You needed to decide clearly and check carefully. In the last chapter, you use the same skills for the everyday work of a small business.
