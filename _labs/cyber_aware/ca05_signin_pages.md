---
title: "Fake Sign-in Pages (Cyber Aware, Episode 5)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short walkthrough for the Cyber Aware episode Fake sign-in pages, set at Quayholt Insurance. First you play the attacker: look at what is public about the company, build a look-alike sign-in page and send one email carrying its link. Then you swap seats and check the pages that sit behind links in a Quayholt inbox. Covers the full episode and its shorter spot-it version. Hints are layered and never name the answer unless you open the last one."
overview: |
  In this episode you spend a training day at Quayholt Insurance. You start as the attacker. You look at what Quayholt has made public, build a sign-in page that looks like the company's own, and send one email that carries its link. Nothing you build or write leaves the game.

  Then you swap seats. You check five web pages, most of them reached from emails, some real and some built to collect passwords. Each answer is explained as you go.

  This sheet is a walkthrough for office staff, with no technical background needed. It gets you started, lists the route, gives layered hints stage by stage for when you are stuck, and ends with a short note tying each sign to advice you can use at work.
tags: ["cyber-aware", "fake-sign-in-pages", "credential-harvesting", "phishing", "social-engineering", "security-awareness", "osint", "break-escape", "game-based-learning"]
categories: ["cyber_aware"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/ca05_signin_pages"
cybok:
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Phishing", "Credential harvesting", "OSINT", "Security awareness", "Usable security"]
---

## Purpose {#purpose}

By the end of this episode you should be able to:

- explain how an attacker uses public details about a company to build a sign-in page and an email that look believable
- check where a link really leads before you type a password, without relying on how the page looks
- say when to trust, report or leave a page, and why reporting when you are unsure is always fine

## How to Use This Sheet {#how-to-use}

1. Play the episode first. It is about 15 minutes in full, or about 8 minutes in the spot-it version.
2. If you get stuck, open **Stuck? Hints, Stage by Stage** and find your stage. Each stage has a hint you can read straight away, then collapsed sections: one or more **Nudge** sections, and **Steps** last. Open one at a time and go back to the game after each.
3. Read **What You Did** when you have finished. It ties each sign you met to advice for your own workplace.

Nothing here tells you which page is a fake or what the debrief says. The game explains all of that as you play. The **Steps** in a stage only describe how to check, and what to do once the check has told you something.

> Note: Quayholt Insurance is a fictional company and everything in the episode is practice. The sign-in pages, email addresses and accounts are made up, and the course never asks for anything real.

## Getting Started {#getting-started}

You are on a training day at Quayholt Insurance. Niamh Doherty is in the training room and tells you what the day is for. The kiosk runs the whole episode.

1. \==action: Start **Fake sign-in pages** (or **Fake sign-in pages: spot it**, the shorter version)==, and choose an avatar if asked.
2. \==action: Talk to Niamh Doherty==.
3. \==action: Go to the kiosk and open it==.

### Which version are you playing? {#which-version}

| You see | Version | What to read |
|---|---|---|
| A brief about researching Quayholt, building a page and sending one email | Full episode | Every stage below |
| A brief about five pages waiting on the kiosk, each from a link in an inbox | Spot-it version | Stage 1 (the short brief), then Stage 6 and Stage 7. There is no research, no build, no email and no visit to Darren. |

### How to Play {#how-to-play}

Walk with the arrow keys or WASD, or click or tap. Press E to interact. In conversations, the number keys pick a choice and Space continues. Esc closes a window. You can pause at any time, and nothing in the course has a countdown.

> Tip: There is no way to fail. A wrong answer in the page check comes back with the reason it was wrong, so read the feedback rather than guessing again.

> Tip: Reporting when you are unsure is always fine. The game never treats it as a serious mistake.

## The Route at a Glance {#route}

1. **The kiosk.** In the training room. Read the brief.
2. **Research.** What Quayholt has made public about how staff sign in and who helps them. Pin what an attacker would use.
3. **Build a page.** Make a sign-in page that looks like the company's own, on an address of your choosing.
4. **Write one email.** Send one message that carries the link to your page.
5. **The flip.** See your email and page from the inbox side.
6. **Check five pages.** Look at the pages behind five links, then decide what to do with each.
7. **Debrief.** Each answer explained, plus the habit to keep. In the full episode the kiosk may offer or ask for a visit to Darren first.

## Stuck? Hints, Stage by Stage {#hints}

> Tip: Before you open any hint, ask three questions. Where does this link really go, and could I check that another way? What does the page want from me? What would happen if I typed my password and it was the wrong page?

### Stage 1: The kiosk {#hints-kiosk}

**Where:** the training room, at the kiosk. **What it wants:** you to open it and read the brief. In the spot-it version the kiosk goes straight to the page check after a short brief.

> Hint: The kiosk is the screen in the training room. Walk up to it and press E, or click it.

<details markdown="1">
<summary>Nudge</summary>

The kiosk holds the whole episode: the research pages, the page builder, the mail window and later the five pages to check. In the spot-it version it holds only the page check. If you walk away from the game, your place is kept.

If nothing happens when you press E, you may not be close enough. Step towards it until it is highlighted.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Walk to the kiosk and press **E**==.
2. \==action: Read the brief and follow the on-screen prompt to start==.

</details>

### Stage 2: Research, what is public {#hints-research}

**Where:** the research pages on the kiosk (full episode only). **What you are looking for:** facts an attacker could use to make a page and an email feel real.

> Hint: Read like a stranger who wants a page to look believable. What would a Quayholt member of staff expect to see when they sign in, and what change might make a new sign-in page feel normal?

<details markdown="1">
<summary>Nudge: finding the pages</summary>

Several kinds of fact are worth finding, spread across the public pages: the name and address of the company's sign-in portal, the way staff get IT help, an announced change to how people sign in, and who works there. A fact only counts once you have pinned it, so use the **Pin** button as you read; a pinned fact shows as Noted.

**Learn it:** write down one thing from each page that would make a fake sign-in page feel real. A name, an address and a reason to sign in each help the builder in a different way.

</details>

<details markdown="1">
<summary>Nudge: something not noted</summary>

Nothing warns you when you close the research pages. If **Send** stays greyed out, go back and pin what is missing.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Open each research page the browser offers==.
2. \==action: Pin how staff sign in, including the portal's name==.
3. \==action: Pin how staff reach IT help==.
4. \==action: Pin the announced change to signing in==.
5. \==action: Pin the staff member you will write to, from the company's Our people page==.

</details>

> Warning: Do not leave research half noted. The page builder and the email builder can only offer you what you noted.

### Stage 3: Build a page {#hints-build}

**Where:** the page builder on the kiosk (full episode only). **What it wants:** a sign-in page that looks like the company's own, on an address you choose.

> Hint: The page can copy the look of a real one perfectly. The one thing it cannot copy is the address it lives on. Think about which address would pass a quick glance.

<details markdown="1">
<summary>Nudge</summary>

The builder asks you to choose an address for the page. Some choices are very close to the company's real one and some are obviously off. Compare them with the real portal address you noted. A small change to a few letters, or the real name placed inside a longer address, is how attackers get a page past a quick look.

**Learn it:** read the real address you noted one character at a time, then read your page's address the same way. Notice how little needs to change.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Open the page builder==.
2. \==action: Choose the company look for the page, using what you noted==.
3. \==action: Choose an address for the page, close to the real one you noted==.
4. \==action: Press **Score**, then **Attach to email**==.

</details>

### Stage 4: Write one email {#hints-write}

**Where:** the mail window on the kiosk (full episode only). **What it wants:** one email to a member of Quayholt staff that carries the link to your page. You get one go.

> Hint: A believable email is one the reader already expects. What reason to sign in would feel routine to a Quayholt member of staff today?

<details markdown="1">
<summary>Nudge</summary>

You choose the sender, the reason for writing and what the email asks. The greeting and subject are filled in, and the link to your page goes in with them. Use someone the reader already deals with, and tie the email to something already going on.

**Learn it:** compare the reasons for writing. Ask yourself which one gives a member of staff a reason to sign in right now, and which one would make them stop and check first. An email does not have to hurry anyone. A calm, routine one can carry a link as well.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Pick a sender, using the people and the change you noted in the research==.
2. \==action: Pick a reason for writing that ties to the change in how staff sign in==.
3. \==action: Pick what the email asks the reader to do==.
4. \==action: Attach the link to the page you built==.
5. \==action: Send it==. You can send only one.

</details>

> Warning: If your email does not go out, the game tells you there is nothing of yours to show and carries on. That is fine. The page check does not depend on it.

### Stage 5: The flip {#hints-flip}

**Where:** the kiosk, straight after you send (full episode only). **What it shows:** your email and page, from the side of the person who receives it.

> Hint: This stage needs no action from you. Read what the game picks out and ask which of those parts you chose on purpose.

<details markdown="1">
<summary>Nudge</summary>

Each part the game picks out is one of your choices from the last two stages. Notice which came from public information and which came from making the email feel routine. These are the same choices a real attacker makes.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read what the game picks out==.
2. \==action: Continue to the page check==.

</details>

### Stage 6: Check five pages {#hints-pages}

**Where:** the kiosk (the spot-it version starts here, after its short brief). **What it wants:** for each of five pages, select it in the list, look at the page, and decide what to do with it. Feedback comes straight after each answer.

> Hint: Before you read the page, read the address it is on. Then ask whether anything about the address, the certificate details or the request is different from the real sign-in you already know.

<details markdown="1">
<summary>Nudge: the page looks right</summary>

A page that looks exactly like your company's sign-in proves very little, because the look is the easy part to copy. A padlock in the address bar shows that the connection is encrypted. It does not show that the page belongs to the company you expect. Read the address up to the first single / and check that the name it ends in is your organisation's own, letter by letter. Small swaps of one character for a similar one, or the real name tucked inside a longer address, are the classic tricks.

**Learn it:** open your own sign-in page and read its address aloud, one part at a time. You will find you normally look at the logo and overlook the address.

</details>

<details markdown="1">
<summary>Nudge: the page asks for more than usual</summary>

Look at what the page asks you to type. Ask whether the page wants an extra detail you would not usually give, whether your browser's saved details offered to fill it in and whether it should have, and whether the message that sent you there tried to hurry you or keep you quiet. On the right address, an unusual request can still be fine, so weigh it after the address, not before. A link in a message is the sender's choice, so it is no use for checking itself.

</details>

<details markdown="1">
<summary>Nudge: report or trust?</summary>

**Report** passes the page to the people whose job it is to look at it, and it is always allowed when you are unsure. A genuine page that asks for nothing unusual, on an address ending in your organisation's own name, does not need one.

</details>

<details markdown="1">
<summary>Steps</summary>

For each page:

1. \==action: Select the page in the list and read the full address in the address bar, up to the first single /==.
2. \==action: Check that the name it ends in is your organisation's own, such as the one you know from your sign-in page==.
3. \==action: Check what the page asks you to type, and whether that makes sense==.
4. \==action: If the name it ends in is not your organisation's own, do not type anything. Report the page==.
5. \==action: If it ends in your organisation's own name and asks for nothing unusual, choose Trust==.
6. \==action: If you are not sure, choose Report==. It is always allowed. Leaving a page you suspect without reporting it warns nobody.
7. \==action: Choose Trust, Report or Delete, then tick what you noticed==.
8. \==action: Read the explanation that follows each answer==.

</details>

> Warning: Looking like the real company does not prove it is. Check the address, not just the look.

### Stage 7: Debrief, and a possible scene {#hints-debrief}

**Where:** the kiosk, and in the full episode, a visit to Darren in the training room that the kiosk may offer or ask for. **What it wants:** reading. In the spot-it version there is no visit.

> Hint: Read the debrief at your own pace. It is there to be read.

<details markdown="1">
<summary>Nudge</summary>

In the full episode, once the page check ends, the kiosk may offer or ask for a visit to Darren. If there is a **Straight to the debrief** button you may skip it; if not, go. If you go, the kiosk reopens itself a short while after the visit ends; if it has not, walk back to it and press **E**. Niamh has a few words about how the day went if you talk to her afterwards.

In the spot-it version the debrief follows the page check. Niamh will talk about how it went if you speak to her afterwards.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: If the kiosk offers or asks for a visit to Darren, go. If there is a **Straight to the debrief** button you may skip it==.
2. \==action: If you went to Darren, wait for the kiosk to come back. If it has not reopened after a short while, walk back to it and press **E**==.
3. \==action: Read each item in the debrief==.
4. \==action: Read the panel that explains how the attack works, if there is one==.
5. \==action: Read the habit to keep==.

</details>

## What the Game Is Telling You {#signs}

| What you see | What it usually means |
|---|---|
| A message in the flip that there is nothing of yours to show | Your email did not go out. The page check carries on regardless. |
| The feedback names what gave a page away, or why it was fine | Read it either way. Reporting when unsure is always fine. |
| The debrief shows a page you did not catch | The explanation under it says what gave it away. Read that. |
| The kiosk offers or asks for a visit to Darren after the page check | If there is a **Straight to the debrief** button you may skip it; if not, go. The kiosk comes back for the debrief. |
| Something looks stuck or broken | Tell your facilitator. |

## What You Did {#what-you-did}

If you played the full episode, the first four apply to what you built. If you played spot-it, start at **You saw what a password gives away**.

- **You used public details.** The company's sign-in portal, how staff get IT help and an announced change were all on pages anyone can read. Real attackers do the same. At work, think before you publish how staff sign in, which tools you use or when a system is changing.
- **You copied a look.** A page can match a company's logo, colours and wording exactly, and it takes very little effort. At work, never judge a sign-in page by how it looks. Read the address first.
- **You chose an address that passes a glance.** A few swapped letters, or the real name tucked into a longer address, is enough for a busy reader. At work, read the full address and check that the name it ends in is your organisation's own. If you are not sure, type the real address yourself or use your saved shortcut instead of the link.
- **You tied the email to something real.** A message that fits something already going on is the hardest kind to doubt. At work, a message that fits perfectly and asks you to sign in through a link still needs checking. Ring or message the sender on a number or address you already hold.
- **You saw what a password gives away.** A typed password goes straight to whoever runs the page, and they can sign in as you. At work, if you think you have typed a password into the wrong page, change it from the real site and tell your IT team straight away. Being quick is thanked.
- **You chose between trusting and reporting.** The padlock does not make a page the company's. Reporting when you are unsure is always fine, and so is asking a colleague. At work, use the reporting route your organisation gives you.
