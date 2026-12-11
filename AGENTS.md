# AI instructions for muse

<!-- availabooks:start (Author Tools keeps this part current; write your own rules outside it) -->
## How to work on this book (any AI assistant)

This is an Availabooks book. The house rules for writing it are in
`.claude/skills/availabooks/SKILL.md`, with the full formats in
`.claude/skills/availabooks/references/`. **Read `SKILL.md` before changing
anything, and the reference file for whatever you're about to write.** This applies
to every assistant, not only Claude.

In short: work on your own branch and push it; the author previews, stages and
publishes it in Author Tools (https://author.availabooks.org). Don't edit the `site`,
`published` or `audio` branches, `.claude/skills/availabooks/` or `.github/workflows/`, and don't merge into
`manuscript`, unless the author asks. Where this file and the skill disagree, this
file wins for this book.
<!-- availabooks:end -->

This file is for AI assistants working on this book only. The platform's general rules for writing chapters are in `tools/system-files/authoring-chapters.md` in the monorepo (also published at https://availabooks-system.pages.dev/authoring-chapters.md), and they apply here too. Where this file and that one disagree, this file wins for this book.

This file and `CLAUDE.md` are not published. The build reads only `chapters/`, `assessments/` and `images/`.

## About this book

**Hire Your First Agent: Hands on with Muse.** This is a standalone short textbook about how to use Muse. The book does not know about any course and must never refer to one. Do not mention a course, class, cohort, instructor, students, lessons schedule, office hours, signup, pricing, or payment in the book. A course may use the book, but the book speaks only to its reader and frames progress as reading and practicing with the book.

The skills are about working with AI agents in general, practiced hands on with Muse, Meta's personal AI agent. The audience is people who want to build with AI but don't know where to start. No experience needed.

By the end, readers can brief an agent with an outcome and what "done" means, run a real goal over several weeks, automate a daily watch, delegate shopping and website work with approvals, use draft, review, edit, approve before anything is sent, and build and share a small app with a working link. Proof they leave with: an onboarded Muse, a completed goal, one running daily watch, one approved draft workflow, and one shared application.

Chapters: 1 Getting Started with Muse (pre-work), 2 Automate the Boring Stuff, 3 Build and Share Your App, 4 Running the Business of Life. Appendix A, Watch a Real Build, holds the replay of the chat the author used to build the simulator; Chapter 3 links to it. The appendix has no Learner Profile or Summary section.

Outline (current): https://docs.google.com/document/d/1q8mJB44je7kAMQRtbwwpMm9qRe6o8txw-zSXCOekzic. It also has the source page on Spaces for Chapter 3.

- Chapter 1 opens with Welcome (and a "How to use this book" subsection covering the learner profile and simulators), then "Why we are using Muse" with an "Other agents you could use" subsection. Setting up Muse gives the author's referral code, S7Y8KZ, which gives readers 1 billion tokens that never expire; say plainly that it is the author's code.
- Chapter 2 opens with "The Importance of Critical Thinking": checking an agent's work instead of trusting it because it sounds sure.
- Chapter 3 teaches Spaces. A Space is a page or small app Muse builds and keeps in the Library. A page can be published to a public link (approved every time, including updates; a published page is a snapshot). An app that stores information cannot be made public; readers can show it in person or share screenshots. Deleting a Space is permanent. Never promise that every Space can get a public link.
- Chapter 4 is about the "business of life": a small business, a job, a household, a club or a volunteer group, not only a business.

Tone: plain, practical and encouraging, for beginners. Don't describe Muse features the author hasn't confirmed.

## How to treat AI in the book

AI is both the subject and the practice tool. The agent skills are the main topic, and Muse is where readers practice them. Chapters include hands-on exercises in Muse, including simulator lessons (each lesson has its own simulator setup instead of a video). Do not add rules about how readers should or shouldn't use AI.

## Learner profile

The book uses the learner profile (`skills.yaml`) as a standing brief for working with an agent, fitted to Muse. Environment starts as a beginner learning to work with an AI agent using Muse. Rules are added in chapters 2-4 (draft before sending, ask before important steps, sign off as "[Name]'s Agent" and label agent-sent email, and building/shipping rules). "What I know so far" items are the skills each chapter teaches. By the end of chapter 4, the profile lists every skill as proficient and drops the beginner wording, and chapter 4 tells readers how to update Muse so it knows the book is finished and treats them like an experienced user.

Personal facts (the reader's business and goal) are not stored by AvailaBooks. In chapter 1, readers write an "About me and my goal" paragraph and save it as a standing preference in Muse. Chapter 1 also has them turn off **Help improve our AI models** in Data controls, so their chats are not used to improve AI at Meta. The switch is confirmed from the app: the line under it says interactions with Muse may be used to develop and improve AI at Meta. Reset, on that same screen, permanently deletes Muse data. Do not tell readers that this switch stops every kind of data use.

## The Muse simulator and tutor

Every simulator in this book comes with a `.tutor` lesson, and the tutor's voice matters as much as the moves it performs. The reader should feel like they are getting a first-class tutorial from someone friendly who is sitting next to them inside the practice phone.

- **Sound like a person talking, not a caption.** Write each `say` line the way a friendly person would explain it out loud. Use two or three natural sentences, not one clipped fragment. Short, flat lines like "Open the Ideas tab. Two offers are waiting." feel cold and robotic.
- **Do three things in most lines:** say what is happening, say why it matters or what to notice, and, when it helps, hint at what comes next. Warm transitions ("Great, now...", "Here is the part I like...", "Don't worry if...") are welcome.
- **Be succinct, not terse.** Don't ramble, repeat yourself, or pile up facts. Every sentence should earn its place. Aim for lines a person can say comfortably in a few seconds, roughly 25 to 50 words, and keep the occasional very short line for a quick beat.
- **Speak to the reader as "you,"** and use "we" when doing something together. Encourage them: tell them it is fine to pause, tap around, or make a mistake, since nothing in the simulator is real.
- **Plain words only,** as the rule for the whole book. No jargon, and define any term the first time you use it.
- **Make the opening and closing count.** The first line says what the reader is about to see and why it is worth their time. The last line says what they just learned and points them to doing it in their own Muse.
- **Keep it in the voice of the book,** warm and practical, never salesy.

The same voice applies to the lines Muse says in an inline `script`, which should read like a helpful agent, not a status message.

## Conventions

- Never put week numbers or dates in chapters.
- When a passage is really a list, and it is reasonable to present it as one, use a real bullet or numbered list instead of running the items together in prose. This applies to summaries and recaps especially.
- Elijah Allen is the main author; Muse AI is the co-author. Stories and anecdotes come from the main author's life, so tell them from his perspective: first person, or as "the author" or Elijah Allen. Never write an anecdote as if it happened to Muse.
- Readers are not technical. Use plain words, short sentences, and no jargon. If a technical term is unavoidable, define it the first time with a `.term` callout. Use "hand off" not "delegate", "publish" not "ship", "plan" not "spec", and "sign-in details" not "credentials". Keep Muse's own screen names (Connectors, Wallet, Data controls) exactly as they appear, and explain each in plain words.
- Chapter 1 has a "What to know about privacy" section. It states the facts plainly (chats can be kept out of AI training, Muse cannot see credentials, usage is not used for ads, but on a standard Muse setup work is not necessarily confidential because the Muse team can access the virtual machine for debugging; confidential setups, where Meta cannot access private content, are not out yet and are expected in 2027) and links the Muse privacy policy. Keep the tone factual and calm, never alarming.
- Chapter 1 names the other companies' agent offerings, the ones comparable to Muse rather than their chatbots: Grok Bot (xAI, x.ai/bot), Dots (OpenAI, chatgpt.com/dots) and Claude Duet (Anthropic, still in early access), with links to each product page. All examples come from Muse because it is free to start (free use has a limit; paid plans exist) and easy for readers to start with. Don't describe the other agents' features, since the author hasn't given any.
- Muse runs on phone, on the web at muse.ai, and as a Mac app. The Feed is short posts the agent writes for the user, not posts it schedules.
- Side chat names use the full chapter title, for example "Chapter 2: Automate the Boring Stuff". Example sign-offs use the placeholder "[Your Name]'s Agent", never the author's name.
- Muse has one main chat for everyday work, like texting a secretary, plus side chats. Chapter 1 explains this. From chapter 2 on, each chapter starts with a "Start a side chat for this chapter" section, and the book's running examples live in that side chat. The finished-book step in chapter 4 and the learner profile in chapter 1 go in the main chat.
- Encourage readers throughout to use Muse on real tasks outside the exercises, which solidifies what they learn. Chapter 1 has a section on it, and chapters 2-4 end with a "Beyond the exercises" tip.
- Each chapter has a "Your Learner Profile" section, and ends with a Summary.
- Simulator lessons are `::: {.simulator #id setup="..."}` blocks. The phone is always free to use: no suggestion chips and no highlighted next tap. A `::: {.tutor target="#id"}` starts with `script:` (a catalog id, or a list of beats) so that lesson's Muse behaves its own way, then `do: {}` performs the next line of that script. Chapter setup names are mapped in `src/setups.js`. Edit setups in `src/engine.js`, then `npm run build muse-simulator` in `tools/modules`.
- Book resources are in the author's Google Drive folder: https://drive.google.com/drive/u/0/folders/1nOp6EoJOB1IvEbQ1mBqiZWFb2UM6P0oF
- Older outline: https://docs.google.com/document/d/1zxIomuKGXJRVdC9OnxtmdhO6YAouOJygDMFGBu_A_Ws (the current outline is linked under "About this book")
