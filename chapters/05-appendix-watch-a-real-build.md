---
_$_import: muse-simulator
---

[Jump down to the skills checklist](#skills-checklist)

The best way to learn how a build goes is to watch one. This one is real. The practice phones in this book were built with Muse, in one long chat, by Eli, the author. He wanted a simulator to use in place of videos, and he built it by talking to his agent the way you are about to talk to yours.

The phone below replays that chat in a shortened form. Eli's lines and Muse's replies are trimmed from the real conversation, so it reads quickly. Press Play and watch it go. Pause at any point and tap around if you like, since the phone is yours to use.

::: {.term}
> **GitHub**: A website where people store and share computer code. Near the end of this chat, Eli wants to save his finished code there.
:::

**Simulator: How the simulator was built.** Watch a real build, from the first request to the finished code.

**Follow along in your own Muse.** Open the app and make the same taps on your phone as the lesson makes them on the practice phone, one step at a time.

::: {.simulator #simulator-how-it-was-built setup="first-five-minutes"}
*The interactive simulator appears here. If it does not load, read the lessons below, which cover the same chat.*
:::

::: {.tutor target="#simulator-how-it-was-built"}
- script:
    - user: "I want to build a Muse simulator. Like a video, but interactive. Can you put together a plan with screenshots of how Muse works on the phone?"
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

Look at what Eli did and did not do. He never wrote code, and he never started with a long, perfect description. He worked in a loop: plan first, build in small steps, and check the work. Those three habits are written out in [Build and Share Your App](build-and-ship-your-app){.book-link}, where you use them on your own build.


## Skills checklist

You have finished this appendix when you can do everything on this list:

- [ ] Watched the whole replay of the real build, from the first request to the finished code
- [ ] Noticed the loop the author worked in: plan first, build in small steps, check the work
- [ ] Spotted a moment where the author said no or changed direction, and what his agent did next
