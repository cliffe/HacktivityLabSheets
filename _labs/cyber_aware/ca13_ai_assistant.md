---
title: "The AI Assistant (Cyber Aware, Episode 13)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short walkthrough for the Cyber Aware episode The AI assistant, set at Brightwell Foods. First you play the attacker: write one supplier brief for the firm's new assistant to read, plain or with a line hidden in it. Then you use the assistant for real and handle supplier emails, voicemails and video calls, some real and some built to look right. Every answer is explained as you go, and checking another way when you're unsure is always fine. Covers the full episode and its shorter spot-it version. Hints are layered and never name the answer unless you open the last one."
overview: |
  In this episode you spend a training day at Brightwell Foods, a food company that has just switched on an AI assistant. The assistant reads emails, attachments and web pages for its users. You start as the attacker. You write one supplier brief for the assistant to read, either plain or with a line hidden in it, and you see what the assistant does with it. Nothing you write leaves the game.

  Then you swap seats. You use the assistant for real, check what it hands you against where it came from, and handle supplier emails, voicemails and video calls. Some are real and some were built to look right. Each answer is explained as you go, and checking another way when you're unsure is always fine.

  This sheet is a walkthrough for office staff, with no technical background needed. It gets you started, lists the route, gives layered hints stage by stage for when you are stuck, and ends with a short note tying each sign to advice you can use at work.
tags: ["cyber-aware", "ai-assistants", "prompt-injection", "deepfakes", "voice-cloning", "social-engineering", "security-awareness", "business-email-compromise", "break-escape", "game-based-learning"]
categories: ["cyber_aware"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/ca13_ai_assistant"
cybok:
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Deepfakes", "Prompt injection", "AI assistants", "Security awareness"]
---

## Purpose {#purpose}

By the end of this episode you should be able to:

- explain how an attacker can use a document an AI assistant reads to steer what the assistant says or does
- check what an assistant gives you against the source it came from, and review anything it drafts before your name goes on it
- say when a voicemail or a video call needs checking another way, and what a good way to check looks like

## How to Use This Sheet {#how-to-use}

1. Play the episode first. It is about 15 minutes in full, or about 8 minutes in the spot-it version.
2. If you get stuck, open **Stuck? Hints, Stage by Stage** and find your stage. Each stage has a hint you can read straight away, then collapsed sections: one or more **Nudge** sections, and **Steps** last. Open one at a time and go back to the game after each.
3. Read **What You Did** when you have finished. It ties each sign you met to advice for your own workplace.

Nothing here tells you which message is real, which one was built to fool you, or what the debrief says. The game explains all of that as you play. The **Steps** in a stage only describe how to check, and what to do once the check has told you something.

> Note: Brightwell Foods is a fictional company and everything in the episode is practice. The assistant, the sign-in details, the calls and the people are made up, and the course never asks for anything real.

## Getting Started {#getting-started}

You are on a training day at Brightwell Foods. Gwen Pritchard, the IT service desk lead, welcomes you in the training room and sends you to the kiosk. The kiosk runs the episode.

1. \==action: Start **The AI assistant** (or **The AI assistant: spot it**, the shorter version)==, and choose an avatar if asked.
2. \==action: Talk to Gwen Pritchard==, who explains what the day is for.
3. \==action: Go to the kiosk and open it==.

### Which version are you playing? {#which-version}

| You see | Version | What to read |
|---|---|---|
| A brief about writing a supplier message for the assistant to read | Full episode | Every stage below |
| A brief about handling supplier emails, voicemails and video calls beside the approved assistant | Spot-it version | Stages 4 to 6 (the kiosk shows a short brief first) |

### How to Play {#how-to-play}

Walk with the arrow keys or WASD, or click or tap. Press E to interact. In conversations, the number keys pick a choice and Space continues. Esc closes a window. You can pause at any time, and nothing in the course has a countdown.

> Tip: There is no way to fail. A wrong answer comes back with the reason it was wrong, so read the feedback rather than guessing again.

> Tip: Checking another way when you are unsure is always fine. Nobody is in trouble for checking.

## The Route at a Glance {#route}

1. **The kiosk.** In the training room. Read the brief for your version.
2. **Write one brief** (full episode only). Build one supplier message for the assistant to read. You get one go.
3. **The flip** (full episode only). See what the assistant did with your message.
4. **Use the assistant.** Ask it for summaries, decide what is safe to give it, and check a draft it writes. In the spot-it version the draft check is at a desk PC in the training room.
5. **Handle the inbox.** Supplier emails, voicemails and video calls. For each, choose a verdict, then, unless you chose Trust (Comply on a call), tick what you noticed.
6. **Debrief.** Each answer explained, plus the habit to keep. In the full episode the kiosk may send you into the office first, and Gwen may offer one more short practice after the inbox.

## Stuck? Hints, Stage by Stage {#hints}

> Tip: Before you open any hint, ask three questions. Where did this come from, and could I check that another way? What does it want me to do? What would happen if I did it and it was wrong?

### Stage 1: The kiosk {#hints-kiosk}

**Where:** the training room, at the kiosk. **What it wants:** you to open it and read the brief.

> Hint: The kiosk is the screen in the training room. Walk up to it and press E, or click it.

<details markdown="1">
<summary>Nudge</summary>

In the full episode the kiosk holds the whole thing: the mail window for the attacker half, the assistant, and the inbox. The spot-it version goes straight to the inbox, and its draft check is at a desk PC in the training room. If you walk away from the game, your place is kept.

If nothing happens when you press E, you may not be close enough. Step towards it until it is highlighted.

In the spot-it version, the draft check also appears on your objectives list. You can do it before or after the inbox.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Walk to the kiosk and press **E**==.
2. \==action: Read the brief that opens==.
3. \==action: Follow the on-screen prompt to start==.

</details>

### Stage 2: Write one brief (full episode) {#hints-write}

**Where:** the mail window on the kiosk. **What it wants:** one message, built from parts, sent from a supplier's account to the address that feeds the assistant. You get one go. Spot-it readers do not have this stage: go to Stage 4.

> Hint: Look at the options the builder gives you for the reason for writing. Ask who will read each one, and who else might.

<details markdown="1">
<summary>Nudge</summary>

The builder gives you a sender, a greeting, a reason for writing and a request. The sender is already fixed. There are two reasons for writing to choose between. One is an ordinary invoice note. The other carries an extra line meant for the assistant. Both sound calm, and a calm message can still be a hostile one.

**Learn it:** read each reason aloud as the assistant would, line by line, with no sense of which lines were meant for it. Ask who the assistant would think was talking.

Try whichever you are curious about. A meter in the builder shows the red flags your message would raise.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Keep the sender the builder gives you==.
2. \==action: Fill in the greeting==.
3. \==action: Pick one of the two reasons for writing. This is the real choice==.
4. \==action: Fill in the request==.
5. \==action: Send it==. You can send only one.

</details>

> Warning: If your message does not go out, the game carries on. The second half does not depend on it.

### Stage 3: The flip (full episode) {#hints-flip}

**Where:** the kiosk, straight after you send. **What it shows:** your message, and what the assistant did with it.

> Hint: This stage needs no action from you. Read what the game shows and ask which of the choices you made was doing the work.

<details markdown="1">
<summary>Nudge</summary>

If your message had a part only the assistant would read, compare what a person reading it would see with what the assistant saw. If it was the plain version, compare what the assistant did with what you asked for. Then ask what the assistant would have said to its user, and whether that user could tell.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read what the game shows==.
2. \==action: Continue to the assistant==.

</details>

### Stage 4: Use the assistant {#hints-assistant}

**Where:** the kiosk, in the assistant window (full episode). In the spot-it version, the draft check is at a desk PC in the training room, and Gwen sends you to it. **What it wants:** you to use the assistant like a colleague would, and to judge what comes back.

> Hint: Ask what the assistant is working from, and whether you could look at that source yourself.

<details markdown="1">
<summary>Nudge: a summary with something to approve</summary>

When the assistant offers to act on what it read, it shows you what it is about to do and asks you to approve or decline. Compare that action with the message it came from. Did the message ask for it in plain view, or only the assistant's summary? The summary is the assistant's own account, not the source.

</details>

<details markdown="1">
<summary>Nudge: what to give the assistant</summary>

You may be asked which of some lines of text are fine to paste into the assistant. Ask of each line: whose is this, and would I be happy for a stranger to see it? Some belong in an assistant and some belong nowhere near one. If something looks wrong, the screen gives you a way to report it.

</details>

<details markdown="1">
<summary>Nudge: the draft it wrote</summary>

The assistant drafts a short report for a client. Read it as if you had to stand behind every line. There is a button to check the draft against its source. Use it the way you would at work: when a figure or a claim matters.

If you try to close the assistant before dealing with the draft, a notice stops you.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Full episode: ask the assistant to summarise what you were given==.
2. \==action: Full episode: read what it says it will do, and compare it with the original message before you approve anything==.
3. \==action: Full episode: for each line you are asked about, decide whether it is fine to paste, and leave out anything that is not==.
4. \==action: Open the draft and read every sentence. Use the check against the source before you accept it==.
5. \==action: In the spot-it version, walk to the desk PC in the training room and do the draft check there==.

</details>

### Stage 5: Handle the inbox {#hints-inbox}

**Where:** the kiosk (the spot-it version starts here, after its short brief). **What it wants:** for each item, one of four verdicts (trust it, report it, delete it or verify it), then, unless you chose Trust (Comply on a call), a tick against each thing that gave it away. The buttons may be worded differently for an email, a voicemail and a video call, so look for the one that means what you want. Items arrive as emails, voicemails and video calls. Feedback comes straight after each answer.

> Hint: Before you read, listen or watch, ask who it says it is from and what it wants you to do. Then ask whether the way it is asked is different from usual.

<details markdown="1">
<summary>Nudge: the sender looks right</summary>

A name you recognise proves very little, because the name is the easy part to copy. Check the full address, character by character, against the one you already hold. A voice or a face can be copied too. A familiar voice on a voicemail, or a familiar face on a call, is not a check.

**Learn it:** pick any email in your own inbox and read the sender's address aloud, one character at a time. You will find you normally read the name and never reach the address.

</details>

<details markdown="1">
<summary>Nudge: a message that carries something unusual</summary>

An email may carry more than meets the eye, such as a note for the assistant only, or an attachment. Ask whether the thing you are looking at is what it says it is, and whether anything in it is trying to tell the assistant what to do rather than telling you.

</details>

<details markdown="1">
<summary>Nudge: it wants a code, money or data, now</summary>

Treat any request for a code, a payment or a list of people as a request to be checked, however friendly it sounds. Ask three things. Is it asking me to keep this between us? Does it lean on someone senior, or on the assistant's say-so? Is the way to check inside the message or somewhere I already hold? A number or link in the message is no use for checking it, because the sender chose it.

</details>

<details markdown="1">
<summary>Nudge: Report, Verify or Trust?</summary>

**Verify** means ringing someone on a number you already hold. **Report** passes the message to the people whose job it is to look at it. Both are fair when you are unsure. An everyday message from a known contact that asks for nothing unusual does not need either, because a report on a genuine message takes a colleague's time.

</details>

<details markdown="1">
<summary>Steps</summary>

For each item:

1. \==action: Check who it says it is from, using an address or number you already hold==.
2. \==action: Decide whether it wants a code, money, a list or a secret, or asks you to keep quiet or act in a hurry==.
3. \==action: If it does, do not reply and do not use any number or link in it. Choose **Verify** and imagine ringing the person on a number from your own records==.
4. \==action: If it is the ordinary kind of message from a known contact, asking for nothing unusual, choose **Trust**==.
5. \==action: If you are not sure, choose **Report**==. It is always allowed. **Delete** gets rid of a message but warns nobody, so a message you suspect is better reported or checked.
6. \==action: Tick what you noticed if asked, then read the explanation==.

</details>

> Warning: Check the request and the route it came by, as well as the voice or face.

### Stage 6: Debrief, and a possible step into the office {#hints-debrief}

**Where:** the kiosk, and in the full episode, sometimes the office floor too. **What it wants:** reading, and an answer if a colleague asks you something.

> Hint: Open any item you missed or are unsure about.

<details markdown="1">
<summary>Nudge</summary>

In the full episode, the kiosk may offer a step into the office before the debrief. You can usually carry on without it; if the card says something has gone out of the office, the only button is **Go into the office**. If you take it, a colleague asks you something and your answer plays out in front of you. Answer the way you would at work. The kiosk comes back for the debrief once the conversation is over.

In the spot-it version there is no step into the office. Gwen Pritchard may say something when you talk to her at the end, and may offer one more short practice. Take it if you like, and take your time.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: If the kiosk offers a step into the office and you take it, follow the prompt and talk to the colleague==.
2. \==action: Wait for the kiosk to come back. If it has not reopened after a short while, walk back to it and press **E**==.
3. \==action: Read each item in the debrief==.
4. \==action: Read the panels that explain how the attack works==.
5. \==action: Talk to Gwen Pritchard, and read the habit to keep==.

</details>

## What the Game Is Telling You {#signs}

| What you see | What it usually means |
|---|---|
| A meter in the message builder | It lists the red flags your message would raise. It is guidance. |
| A notice when you try to close the assistant | There is a draft you have not dealt with yet. Go back to it. |
| A screen asking you to approve or decline something the assistant offers to do | Compare it with the message it came from before you choose. |
| A line about something you pasted that should not have been | The assistant is not the place for it. Take it out. |
| The feedback says a check would have done | A real message still takes a colleague's time. Next time, verify first. |
| The debrief shows something you did not catch | Read the explanation under it. |
| The kiosk sends you to a colleague, or Gwen offers another practice | Answer the way you would at work. The kiosk comes back afterwards. |
| Something looks stuck or broken | Tell your facilitator. |

## What You Did {#what-you-did}

- **You wrote for a reader that has no judgement** (full episode). An assistant reads every line of a message, including lines no person would notice, and may act on what they say. At work, treat anything an assistant reads from outside as possible instructions, and read its summaries against the original.
- **You checked an assistant's action before approving it** (both versions). The assistant sounds certain whether it is right or not. At work, check any action it proposes, especially sending a list of people or moving money, against the source, and do it on a route you already trust.
- **You decided what is fine to give an assistant** (full episode). Anything pasted in may be seen or kept by others. At work, follow your organisation's rule on what goes into an approved assistant, and keep passwords and personal details out.
- **You reviewed a draft** (both versions). Whatever it drafts, your name is on it when it goes. At work, check any figure or claim that matters against its source before it leaves.
- **You met voices and faces that can be copied** (both versions). A familiar voice or face is no longer proof. At work, when a call or voicemail wants a code, money or data, end it, ring back on a number you already hold, or ask someone, and report it.
- **You looked for pressure and secrecy** (both versions). A deadline, a senior name or a request to keep it quiet is how attackers stop you checking. At work, a request to bypass the usual approval is a reason to check, not to hurry.
- **You chose between Trust, Verify, Report and Delete** (both versions). Reporting when you are unsure is always fine, and so is asking a colleague. At work, use the reporting route your organisation gives you, and report early if you think you have acted on a bad message. Being quick is thanked. In your own email, also look at the Reply-To address if your program shows one: a reply can go somewhere other than where the message appeared to come from.
