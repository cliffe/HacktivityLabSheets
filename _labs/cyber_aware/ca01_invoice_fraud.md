---
title: "Invoice Fraud (Cyber Aware, Episode 1)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short walkthrough for the Cyber Aware episode Invoice fraud, set at Brightwell Foods. First you play the attacker: look at what is public about the company and its supplier, then send one look-alike invoice email to the finance manager. Then you swap seats and sort the payments inbox that a message like yours lands in. Covers the full episode and its shorter spot-it version. Hints are layered and never name the answer unless you open the last one."
overview: |
  In this episode you spend a training day at Brightwell Foods, a food company. You start as the attacker. You look at what Brightwell and its supplier have made public, then write one email to the finance manager that looks as if it came from the supplier. Nothing you write leaves the game.

  Then you swap seats. You cover the payments inbox before the afternoon payment run and sort seven messages, some real and some built to trick you. Each answer is explained as you go.

  This sheet is a walkthrough for office staff, with no technical background needed. It gets you started, lists the route, gives layered hints stage by stage for when you are stuck, and ends with a short note tying each sign to advice you can use at work. It is written to be the pattern for the other Cyber Aware episodes.
tags: ["cyber-aware", "invoice-fraud", "payment-fraud", "business-email-compromise", "phishing", "social-engineering", "security-awareness", "finance", "break-escape", "game-based-learning"]
categories: ["cyber_aware"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/ca01_invoice_fraud"
cybok:
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Phishing", "Security awareness", "Invoice fraud", "OSINT", "Usable security"]
---

## Purpose {#purpose}

By the end of this episode you should be able to:

- explain how an attacker uses public details about a company, its staff and its suppliers to make a fake invoice email believable
- check a payment or bank-detail request before you act on it, without relying on anything the message itself tells you
- say when to trust, verify, report or delete a message in a payments inbox, and why reporting when you are unsure is always fine

## How to Use This Sheet {#how-to-use}

1. Play the episode first. It is about 15 minutes in full, or about 8 minutes in the spot-it version.
2. If you get stuck, open **Stuck? Hints, Stage by Stage** and find your stage. Each stage has a hint you can read straight away, then collapsed sections: one or more **Nudge** sections, and **Steps** last. Open one at a time and go back to the game after each.
3. Read **What You Did** when you have finished. It ties each sign you met to advice for your own workplace.

Nothing here tells you which message in the inbox is a fraud, which message is a fraud, or what the debrief says. The game explains all of that as you play. The **Steps** in a stage only describe how to check, and what to do once the check has told you something.

> Note: Brightwell Foods is a fictional company and everything in the episode is practice. The sign-in pages, email addresses and payments are made up, and the course never asks for anything real.

## Getting Started {#getting-started}

You are on a training day at Brightwell Foods. Adaeze Okafor, the finance manager, welcomes you in the training room and points you at the kiosk. The kiosk runs the whole episode.

1. \==action: Start **Invoice fraud** (or **Invoice fraud: spot it**, the shorter version)==, and choose an avatar if asked.
2. \==action: Talk to Adaeze Okafor==, who explains what the day is for.
3. \==action: Go to the kiosk and open it==.

### Which version are you playing? {#which-version}

| You see | Version | What to read |
|---|---|---|
| A brief about researching Brightwell and writing one email | Full episode | Every stage below |
| A brief about covering the payments inbox, with seven messages waiting | Spot-it version | Stage 1 (a short brief), then stages 5 and 6 |

### How to Play {#how-to-play}

Walk with the arrow keys or WASD, or click or tap. Press E to interact. In conversations, the number keys pick a choice and Space continues. Esc closes a window. You can pause at any time, and nothing in the course has a countdown.

> Tip: There is no way to fail. A wrong answer in the inbox comes back with the reason it was wrong, so read the feedback rather than guessing again.

> Tip: Reporting when you are unsure is always fine. The feedback tells you when a quick check would have been enough, because a real message still takes a colleague's time to look at. It is never treated as a serious mistake.

## The Route at a Glance {#route}

1. **The kiosk.** In the training room. Read the training lead's email.
2. **Research.** Brightwell's website (team, suppliers and finance pages) and a social media page. Note what an attacker would use.
3. **Write one email.** Build it from what you noted: a sender, a greeting, a subject, a reason and a request.
4. **The flip.** See your own email from the payments team's side of the desk.
5. **Sort the payments inbox.** Seven messages. Choose Trust, Report, Delete or Verify, then tick what you noticed.
6. **Debrief.** Each answer explained, plus the habit to keep and how to report at your organisation. Sometimes the kiosk sends you into the office first.

## Stuck? Hints, Stage by Stage {#hints}

> Tip: Before you open any hint, ask three questions. Who does this message say it is from, and could I check that another way? What does it want me to do? What would happen if I did it and it was wrong?

### Stage 1: The kiosk {#hints-kiosk}

**Where:** the training room, at the kiosk. **What it wants:** you to open it and read the brief.

> Hint: The kiosk is the screen against the wall. Walk up to it and press E, or click it.

<details markdown="1">
<summary>Nudge</summary>

The kiosk holds the whole episode: your inbox for the attacker half, the research pages, the email builder and later the payments inbox. If you walk away from the game, your place is kept.

If nothing happens when you press E, you may not be close enough. Step towards it until it is highlighted.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Walk to the kiosk and press **E**==.
2. \==action: Open the email from the training lead==.
3. \==action: Follow the on-screen prompt to start the research==.

</details>

### Stage 2: Research, what is public {#hints-research}

**Where:** the research tools on the kiosk: Brightwell's company website and a social media page. **What you are looking for:** who signs off supplier payments, who the supplier's contact for payments is, which invoice is open, and what the finance team is under pressure about.

> Hint: Read like a stranger who wants to look believable. Which person is trusted with supplier payments, and which outside company do they already deal with?

<details markdown="1">
<summary>Nudge: finding the pages</summary>

The company site has three pages worth opening: the team page, a page about suppliers, and a finance update. The social media page shows posts by one member of the finance team. Anything an attacker could use in an email is worth noting. A fact only counts once you have noted it, so use the note option as you read.

**Learn it:** write down one thing from each page that would make a fake email feel real. A name, an address, a reference number and a deadline each help the writer in a different way.

</details>

<details markdown="1">
<summary>Nudge: the game reminds you that something is not noted</summary>

If you close the research browser while something useful is still on screen and not noted, a reminder stops you. To write an email you also need someone to send it to, so go back and note the finance manager on the team page.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: On the company site, open the team page and note the finance manager==.
2. \==action: Open the suppliers page and note the supplier's contact for payments and their email address==.
3. \==action: Open the finance update page and note the invoice that is still open==.
4. \==action: Open the social media page and note the post about the quarter-end rush==.

</details>

> Warning: Do not skip noting. Without the finance manager, the supplier contact and the open invoice, the email builder has nothing believable to offer you.

### Stage 3: Write one email {#hints-write}

**Where:** the mail window on the kiosk. **What it wants:** one email, built from parts. You get one go.

> Hint: A believable email is one the target already expects. Think about who she trusts for invoices from this supplier, and about an open invoice she would want to deal with.

<details markdown="1">
<summary>Nudge</summary>

The builder gives you a sender, a greeting, a subject, a reason for writing and a request. Each part is a choice. A red-flag meter lists the red flags your email would raise as you build it, and the game's own hints say the same sort of thing: use someone she already trusts, tie it to something she is already expecting, and do not send it from your own address.

**Learn it:** compare the reasons for writing. Some ask for something to be done and some ask for nothing much. Ask yourself which an attacker needs, and why a request tied to a real, open invoice is harder to wave away than a general one. Notice too how a calm reason and an urgent one change the meter: the urgency lesson works both ways, because a calm request can still be a fraud.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Set the **From** line to the supplier contact you noted, using the name and address from the website==.
2. \==action: Pick the greeting==.
3. \==action: Pick the subject that mentions the invoice you noted==.
4. \==action: Pick a reason for writing that refers to the open invoice and asks for the payee details to change==.
5. \==action: Pick a request that asks her to confirm once it is done==.
6. \==action: Send it==. You can send only one.

</details>

> Warning: If your email does not go out, the game tells you there is nothing of yours to show and carries on to the inbox. That is fine. The defend half does not depend on it.

### Stage 4: The flip {#hints-flip}

**Where:** the kiosk, straight after you send. **What it shows:** your email, from the payments team's side, with the believable parts picked out.

> Hint: This stage needs no action from you. Read what the game highlights and ask which of those parts you chose on purpose.

<details markdown="1">
<summary>Nudge</summary>

Each highlighted line is one of your choices from the last stage. Notice which of them came from public information and which came from making the email feel urgent or routine. These are the same choices a real attacker makes.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the highlighted lines==.
2. \==action: Continue to the payments inbox==.

</details>

### Stage 5: Sort the payments inbox {#hints-inbox}

**Where:** the kiosk (the spot-it version starts here). **What it wants:** for each of seven messages, one of **Trust**, **Report**, **Delete** or **Verify**, then a tick against each thing that gave it away. Feedback comes straight after each answer.

> Hint: Before you read the message, read who it says it is from and what it wants you to do. Then ask whether anything about the sender, the request or the way it is asked is different from usual.

<details markdown="1">
<summary>Nudge: the sender looks right</summary>

A name you recognise proves very little, because the name is the easy part to copy. Check the full address, letter by letter, and compare it with the address you already use for that person. Small swaps of one character for a similar one are the classic trick, and busy afternoons are when they get through. Then check whether the message asks you to reply to, or ring, an address or number other than the one you already hold.

**Learn it:** pick any email in your own inbox and read the sender's address aloud, one character at a time. You will find you normally read the name and skip the address.

</details>

<details markdown="1">
<summary>Nudge: the request is about money</summary>

Treat any request to change who gets paid as a request to be checked, however calm and ordinary it sounds. Ask three things. Is this a change to bank details? Does it ask you to keep quiet, skip the usual approval or hurry? Is the contact for checking inside the message or somewhere you already hold? A number or link in the message is no use for checking it, because the sender chose it.

</details>

<details markdown="1">
<summary>Nudge: Report, Verify or Trust?</summary>

**Verify** means ringing someone on a number you already hold. **Report** passes the message to the people whose job it is to look at it. Both are fair when you are unsure. An everyday invoice that asks for nothing unusual does not need either, and the feedback tells you when a check would have been enough, because every report takes a colleague's time.

</details>

<details markdown="1">
<summary>Steps</summary>

For each message:

1. \==action: Read the sender's address character by character==.
2. \==action: Decide whether it asks you to change bank details, pay in a hurry, keep quiet or skip a step, or to use an address or number other than the one you hold==.
3. \==action: If it does, do not reply and do not use any number in it. Choose **Verify** and imagine ringing the contact on a number from your own records==.
4. \==action: If it is the ordinary kind of message from a known contact, asking for nothing unusual, choose **Trust**==.
5. \==action: If you are not sure, choose **Report**==. It is always allowed.
6. \==action: Tick what you noticed, then read the explanation==.

</details>

> Warning: A message can pass every technical check and still be a fraud. Do not assume "it looks like it came from the real company" means it did.

### Stage 6: Debrief, and a possible step into the office {#hints-debrief}

**Where:** the kiosk, and in the full episode, sometimes the office floor too. **What it wants:** reading, and an answer if a colleague asks you something.

> Hint: Read the debrief for the answers you missed, not the ones you got right. Each one shows what gave the message away.

<details markdown="1">
<summary>Nudge</summary>

Depending on how the inbox went, the kiosk may send you into the office before the debrief. If it does, follow it: a colleague asks you something, and your answer plays out in front of you. Answer the way you would at work. The kiosk comes back for the debrief once the conversation is over.

In the spot-it version there is no step into the office. Gwen Pritchard, the service desk lead, may say something once you finish.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: If the kiosk sends you into the office, follow the prompt and talk to Agnieszka Duda==.
2. \==action: Wait for the kiosk to come back. If it has not reopened after a short while, walk back to it and press **E**==.
3. \==action: Read each item in the debrief==.
4. \==action: Open the panel that explains how the attack works, if the debrief offers one==.
5. \==action: Read the habit to keep and the box on how to report where you work==.

</details>

> Tip: The last screen sets you one small task for your own workplace: find out who is allowed to approve a change to a supplier's bank details, and how. Do it this week.

## What the Game Is Telling You {#signs}

| What you see | What it usually means |
|---|---|
| A reminder about something not noted when you close the research browser | There is still something useful on screen. Note it before you leave. |
| A message in the flip that there is nothing of yours to show | Your email did not go out. The defend half carries on regardless. |
| A red-flag meter in the email builder | It lists the red flags your email would raise. It is guidance only. |
| The feedback says a check would have done | A real message still takes a colleague's time. Next time, verify first. |
| The debrief shows a message you did not catch | The explanation under it says what gave it away. Read that. |
| The kiosk sends you to Agnieszka after the inbox | Answer the way you would at work. The kiosk comes back for the debrief afterwards. |
| Something looks stuck or broken | Tell your facilitator. |

## What You Did {#what-you-did}

- **You used public details.** Names, addresses, invoice numbers and a post about a deadline were all on pages anyone can read. Real attackers do the same. At work, think before you publish who signs off payments, who your suppliers' contacts are, or which invoices are open.
- **You borrowed a trusted name.** A sender's name and address can be forged, so a familiar name alone proves nothing. At work, read the address in full and compare it with the one you already hold. In your own mail, also look at the Reply-To address if your email program shows one: a reply can be sent somewhere other than where the message appeared to come from.
- **You tied the request to something real.** An email that fits a task you were expecting is the hardest kind to doubt. At work, a request that fits perfectly still needs checking if it changes who gets paid.
- **You saw how a bank-detail change works.** The attacker only needs the payee details changed, and the payment then goes to them. At work, ring the supplier on a number you already hold before any change to bank details, and never use a number from the message.
- **You looked for pressure and secrecy.** A deadline, a senior name or a request to keep it quiet is how attackers stop you checking. At work, a request to skip the usual approval is a reason to check, not to hurry.
- **You chose between Trust, Verify, Report and Delete.** Reporting when you are unsure is always fine, and so is asking a colleague. At work, use the reporting route your organisation gives you, and report early if you think you have acted on a bad message. Being quick is thanked.
