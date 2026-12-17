---
title: "Password Guessing at Scale (Cyber Aware, Episode 18)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short walkthrough for the Cyber Aware episode Password guessing at scale, set at Merrin & Sallow Architects. First you play the attacker: gather names and words from the practice's public pages, build a staff list and a word list, spray one password across every account and run a stolen breach list across many services. Then you swap seats and sort the security alerts that arrive after a campaign like yours. Covers the full episode and its shorter spot-it version. Hints are layered and never name the answer unless you open the last one."
overview: |
  In this episode you spend a training day at Merrin & Sallow Architects, a design practice. You start as the attacker. You read what the practice has made public, build a staff list and a word list from it, try one password across every account at once, then run a stolen breach list against many services. Nothing you do leaves the game, and no real password is ever typed.

  Then you swap seats. After a campaign like yours, the alerts start to arrive: lockouts, sign-in alerts and breach warnings, some genuine and some fakes. You sort them. Each answer is explained as you go.

  This sheet is a walkthrough for office staff, with no technical background needed. It gets you started, lists the route, gives layered hints stage by stage for when you are stuck, and ends with a short note tying each thing you saw to advice you can use at work.
tags: ["cyber-aware", "password-spraying", "credential-stuffing", "passwords", "multi-factor-authentication", "social-engineering", "security-awareness", "break-escape", "game-based-learning"]
categories: ["cyber_aware"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/ca18_credential_attacks_at_scale"
cybok:
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Passwords", "Credential stuffing", "Password spraying", "Security awareness", "Multi-factor authentication"]
---

## Purpose {#purpose}

By the end of this episode you should be able to:

- explain how an attacker turns public details about a workplace into a staff list and a word list, and why trying one password across many accounts avoids the lockouts that guard a single account
- explain why a password you have used on more than one service puts every one of those accounts at risk once a single service leaks
- check an alert about your account without using anything the alert gives you, and say when to trust, verify or report it, remembering that reporting when you are unsure is always fine

## How to Use This Sheet {#how-to-use}

1. Play the episode first. It is about 15 minutes in full, or about 8 minutes in the spot-it version.
2. If you get stuck, open **Stuck? Hints, Stage by Stage** and find your stage. Each stage has a hint you can read straight away, then collapsed sections: one or more **Nudge** sections, and **Steps** last. Open one at a time and go back to the game after each.
3. Read **What You Did** when you have finished. It ties each thing you met to advice for your own workplace.

Nothing here tells you which alert is genuine or what the debrief says. The game explains all of that as you play. The **Steps** in a stage only describe how to check, and what to do once the check has told you something.

> Note: Merrin & Sallow Architects is a fictional practice and everything in the episode is practice. The accounts, sign-in pages and alerts are made up, and no real password is ever typed.

## Getting Started {#getting-started}

You are on a training day at Merrin & Sallow Architects. Ama Owusu, who looks after security for the practice through its outsourced IT provider, welcomes you in the training room and sends you to the kiosk. The kiosk runs the whole episode.

1. \==action: Start **Password guessing at scale** (or **Password guessing at scale: spot it**, the shorter version)==, and choose an avatar if asked.
2. \==action: Talk to Ama Owusu==, who explains what the day is for.
3. \==action: Go to the kiosk and open it==.

### Which version are you playing? {#which-version}

| You see | Version | What to read |
|---|---|---|
| A brief about gathering details from the practice's public pages and trying passwords across the whole staff | Full episode | Every stage below |
| A brief about alerts arriving after a password-guessing campaign | Spot-it version | Stages 1 and 5 (the kiosk shows a short brief first, then the alerts, then the debrief) |

### How to Play {#how-to-play}

Walk with the arrow keys or WASD, or click or tap. Press E to interact. In conversations, the number keys pick a choice and Space continues. Esc closes a window. You can pause at any time, so take your time.

> Tip: There is no way to fail. A wrong answer with the alerts comes back with the reason it was wrong, so read the feedback rather than guessing again.

> Tip: Reporting when you are unsure is always fine. The feedback tells you when a quick check would have been enough, because a genuine alert still takes a colleague's time to look at.

## The Route at a Glance {#route}

1. **The kiosk.** In the training room. Read the brief.
2. **Research** (full episode). The practice's website and a social media page. Note what an attacker could use.
3. **Build and run the guessing** (full episode). A staff list, a word list, one password tried across every account, then a stolen list tried across many services.
4. **The flip** (full episode). See what your run did, from the other side.
5. **Sort the alerts.** A set of security alerts, some genuine and some fakes. Choose a verdict for each, then tick what you noticed.
6. **Debrief.** Each answer explained, plus the habit to keep. In the full episode the kiosk may offer a step into the office first.

## Stuck? Hints, Stage by Stage {#hints}

> Tip: Before you open any hint, ask three questions. Who does this message say it is from, and could I check that another way? What does it want me to type, or where does it want me to go? What would happen if I did it and it was wrong?

### Stage 1: The kiosk {#hints-kiosk}

**Where:** the training room, at the kiosk (both versions). **What it wants:** you to open it and read the brief.

> Hint: The kiosk is the screen in the training room. Walk up to it and press E, or click it.

<details markdown="1">
<summary>Nudge</summary>

The kiosk holds the whole episode: the brief, the research pages and guessing tools in the full episode, and the alerts. If you walk away from the game, your place is kept.

If nothing happens when you press E, you may not be close enough. Step towards it until it is highlighted.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Walk to the kiosk and press **E**==.
2. \==action: Read the brief==.
3. \==action: Follow the on-screen prompt to start==. In the spot-it version this takes you straight to the alerts, so carry on at Stage 5.

</details>

### Stage 2: Research, what is public {#hints-research}

**Where (full episode only):** the research tools on the kiosk: the practice's website and a social media page. **What you are looking for:** who works there, how their work email addresses are built, and any word the practice or its staff talk about openly.

> Hint: Read like a stranger who wants to guess passwords for a whole office. Which names would you need, and which everyday words would a person at this practice be likely to choose?

<details markdown="1">
<summary>Nudge: finding the pages</summary>

The website has a page about the people, a contact page, a page about projects, a home page and a page about visiting. A social media page shows posts by one member of staff. Anything an attacker could use is worth noting. A fact only counts once you have noted it, so use the note option as you read.

Not every fact is useful, and not every post is worth noting. Ask what each one would help you build: a list of who to try, or a list of what to try.

**Learn it:** write down one thing from the people page and one thing from the home or projects pages that you could turn into a password guess. Then ask yourself how many of your colleagues' passwords such a list would cover.

</details>

<details markdown="1">
<summary>Nudge: the game reminds you that something is not noted</summary>

If you close the research browser while something useful is still on screen and not noted, a reminder stops you. The guessing stage needs both halves: a list of who to try and a list of words to try. If a tool later says it is missing something, come back here and note what is missing.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Open the people page and note the staff==.
2. \==action: Open the contact page and note how the practice's email addresses are built==.
3. \==action: Open the projects page, the home page and the visit page, and note the project, the motto and the place that staff talk about==.
4. \==action: Open the social media page and read the posts, noting any that help==.

</details>

> Warning: Do not leave the noting out. The staff list needs the names and the email pattern, and the word list needs the project, the motto and the place. Without them the guessing stage has nothing to work with.

### Stage 3: Build and run the guessing {#hints-guess}

**Where (full episode only):** the guessing tools on the kiosk. **What it wants:** a staff list, a word list, one password tried across every account, then a stolen list tried across many services.

> Hint: A careful attacker avoids tripping the lock on any single account. Think about what each account would see if you tried only one password on it, and about how many accounts you could try that password on.

<details markdown="1">
<summary>Nudge: the staff list and the word list</summary>

The staff list is made from the names you noted and the way the practice builds its email addresses. The word list is made from the words you noted, shaped the way people shape passwords: a word with a number, a capital, a season or a year on the end. Look at how each guess is built from a word, because that is what a real attacker would do.

**Learn it:** think of the last password you changed. Was it a real word with a number on the end, or something that is not in any list?

</details>

<details markdown="1">
<summary>Nudge: the spray</summary>

You choose which guesses to try, and the tool tries one guess across every account in turn. Compare that with trying many guesses on a single account. Ask yourself which of the two a lockout would catch, and which would pass for a few ordinary failed sign-ins.

The game tells you what opened, so read that rather than guessing why. It is a safe copy. No real account is touched.

</details>

<details markdown="1">
<summary>Nudge: the stolen list</summary>

Some of the people at the practice use the same password in more than one place. A list stolen from another service can be tried on the practice's accounts. Look at which rows open and which do not, and ask what the rows that opened have in common.

Near the end, the game may show you an example of a password made from unrelated words. Notice what happens when it is tried.

</details>

<details markdown="1">
<summary>Nudge: the game says something is missing</summary>

If you try to run the spray without a staff list, without a word list, or before choosing your guesses, the game says what is missing. Go back a step and sort it. You can return to the research stage to note anything you missed.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Build the staff list from the names and email pattern you noted==.
2. \==action: Build the word list from the project, the motto and the place you noted==.
3. \==action: Choose your guesses, then run the spray, one password across every account==.
4. \==action: Read what opened==.
5. \==action: Run the stolen list across the services it offers and read which rows opened==.
6. \==action: Continue when the tool lets you==.

</details>

> Warning: If a tool will not run, read its message. It tells you which earlier step is missing. If something looks stuck or broken, tell your facilitator.

### Stage 4: The flip {#hints-flip}

**Where (full episode only):** the kiosk, after the guessing. **What it shows:** what your run found, and then what it looks like from the other side.

> Hint: This stage needs no choices from you. Read what the game shows and ask which parts of your run made it possible.

<details markdown="1">
<summary>Nudge</summary>

Each item shown comes from something you did in the last two stages. Notice which came from public information, which from guessing and which from a reused password. These are the same choices a real attacker makes. If your run opened nothing, the game says so and carries on.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read what the game shows==.
2. \==action: Continue to the alerts==.

</details>

### Stage 5: Sort the alerts {#hints-alerts}

**Where:** the kiosk (the spot-it version starts here, after its short brief). **What it wants:** for each alert, a verdict, then a tick against each thing that gave it away. Feedback comes straight after each answer.

> Hint: Before you read an alert, ask where it wants you to go and what it wants you to type. Then ask whether you could get to the same place without using anything the alert gave you.

<details markdown="1">
<summary>Nudge: the sender and the page</summary>

An alert that looks like it comes from your own IT provider proves very little, because the name and the look are the easy parts to copy. Read the sender's address and any web address in the alert one character at a time, and compare them with the ones you already know. Some alerts arrive as a page rather than a message. Read the web address the page is on, not the heading it shows.

**Learn it:** pick any alert in your own inbox and read the sender's address and any link aloud, one character at a time. You will find you normally read the name and ignore the address.

</details>

<details markdown="1">
<summary>Nudge: the request</summary>

Ask what the alert wants. A real alert tells you something has happened. A fake one needs you to act on its own page or link: to sign in to unlock, to confirm, or to check. A link or phone number in the alert is no use for checking it, because the sender chose it. Ask whether you could check the same thing by going to the service yourself, the way you normally do, or by ringing someone on a number you already hold.

</details>

<details markdown="1">
<summary>Nudge: Report, Verify or Trust?</summary>

**Verify** means checking another way, such as going to the service directly or ringing a number you already hold. **Report** passes the message to the people whose job it is to look at it. Both are fair when you are unsure. A genuine alert that asks you to do nothing unusual does not need either, and the feedback tells you when a check would have been enough, because every report takes a colleague's time.

</details>

<details markdown="1">
<summary>Steps</summary>

For each alert:

1. \==action: Read the sender's address, or the page's web address, character by character==.
2. \==action: Decide whether it asks you to type a password, sign in, confirm something or follow a link or number it supplies==.
3. \==action: If it does, do not use the link or the number. Choose **Verify** and imagine going to the service yourself or ringing someone on a number from your own records==.
4. \==action: If it is the ordinary kind of alert, asking for nothing unusual, choose **Trust**==.
5. \==action: If you are not sure, choose **Report**==. It is always allowed. If the game offers **Delete**, it gets rid of a message but warns nobody, so an alert you suspect is better reported or checked.
6. \==action: Tick what you noticed, then read the explanation==.

</details>

> Warning: Looking like it came from your IT provider does not prove it did. Check the request, not just the look.

### Stage 6: Debrief, and a possible step into the office {#hints-debrief}

**Where:** the kiosk, and in the full episode, sometimes the office floor too. **What it wants:** reading, and an answer if a colleague asks you something.

> Hint: Read the debrief for the answers you missed, not the ones you got right. Each one shows what gave the alert away.

<details markdown="1">
<summary>Nudge</summary>

In the full episode, the kiosk may offer you a step into the office before the debrief. You can take it or carry on, and the wording of the offer can differ from run to run. If you take it, a colleague is waiting, and what happens next plays out in front of you. Answer the way you would at work. The kiosk reopens by itself once the conversation is over, after a short pause.

In the spot-it version there is no step into the office. Ama Owusu may say something once you finish.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: If you take the step into the office, follow the prompt and talk to the colleague who is waiting==.
2. \==action: Wait for the kiosk to come back. If it has not reopened after a short while, walk back to it and press **E**==.
3. \==action: Read each item in the debrief==.
4. \==action: Open the panel that explains how the attack works, if the debrief offers one==.
5. \==action: Read the habit to keep==.

</details>

## What the Game Is Telling You {#signs}

| What you see | What it usually means |
|---|---|
| A reminder about something not noted when you close the research browser | There is still something useful on screen. Note it before you leave. |
| A message from a guessing tool that something is missing | An earlier step is not finished. Go back and complete it. |
| Rows in the stolen list that open and rows that do not | The ones that open share a password with another service. |
| The feedback says a check would have done | A genuine alert still takes a colleague's time. Next time, verify first. |
| An alert that arrives as a page | Read its web address, and ask what it wants you to type. |
| The debrief shows an alert you did not catch | The explanation under it says what gave it away. Read that. |
| The kiosk offers a step into the office after the alerts | Take it or carry on. If you take it, answer the way you would at work. |
| Something looks stuck or broken | Tell your facilitator. |

## What You Did {#what-you-did}

- **You used public details.** Names, an email pattern, a project, a motto and a place were all on pages anyone can read. Real attackers do the same. At work, think before you publish who works where and how your addresses are built, and do not build a password from anything about the workplace.
- **You tried one password across many accounts.** A lockout counts failures on one account, so one guess across everyone slips under it. At work, a different password on every account means no guess works on more than one, and a request to your IT team to watch for many accounts failing at once is worth making.
- **You ran a stolen list.** A password reused on another service opens every account that shares it once any one of them leaks. At work, use a unique password for every account, kept in a password manager, and turn on multi-factor authentication where it is offered.
- **You saw why some passwords did nothing.** Words from a list and predictable changes get found. At work, a long passphrase of unrelated words, or a random one from a manager, is harder to guess.
- **You sorted alerts, real and fake.** An alert about your account can be a trick to make you type a password on someone else's page. At work, never use the link or number in an alert to check it: go to the service the way you normally do, or ring a number you already hold.
- **You chose between Trust, Verify, Report and Delete.** Reporting when you are unsure is always fine, and so is asking a colleague. At work, use the reporting route your organisation gives you, and report early if you think you have typed a password on a page you now doubt. Being quick is thanked.
