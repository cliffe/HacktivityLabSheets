---
title: "The Eldritch Hacker lodge: Walkthrough"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A practical walkthrough for the harbour-town lodge mission: how to work the room, read the casebook, keep people on side, prove who serves the circle, and finish what waits below."
overview: "A focused walkthrough with a getting-started guide, a route overview and stage-by-stage hints. It covers the social moves that open people up, the casebook deduction board, what to do when a lead goes cold, and the fight at the end. No concepts section and no exercises; the ideas each step rests on appear as short boxes where they are needed."
tags: ["social-engineering", "elicitation", "pretexting", "osint", "deduction", "awareness"]
categories: ["eldritch_hacker"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/eh_lodge"
cybok:
  - ka: "Human Factors"
    topic: "Usable security and the human as an attack surface"
    keywords: ["social engineering", "elicitation", "pretexting", "reciprocity", "authority"]
  - ka: "Adversarial Behaviours"
    topic: "Reconnaissance and open-source intelligence"
    keywords: ["OSINT", "profiling", "pretext", "physical access"]
---

# The lodge: a practical walkthrough

You are a SAFETYNET field agent at Members' Night, an open evening at a quiet harbour-town society. Five members are under suspicion. The tide bell rang at 21:13 and the vestry door opened. Your job is to work the room, prove who among the five serves the circle, then go below and end the rite.

This is the walkthrough. It tells you what to do, where, and how, with only the ideas you need at each step. It never names a culprit and never prints an answer: the whole point is that you prove it yourself from what you can see and read.

## Purpose

By the end you should be able to:

- Open people up with small talk, favours and the right question at the right time, and recognise when you have pushed too hard.
- Turn what you observe and read into proof on a casebook, and tell proof apart from hearsay.
- Reach a confident accusation, understanding that acting on weak or wrong information has a cost you will feel at the finale.

## Getting Started

You play a prospective member being shown around. You can walk anywhere that is open, talk to anyone, pick things up, examine objects and read records. Everything you confirm goes on your **casebook** board. When you are sure, you accuse; then you go below.

1. \==action: Launch **The Eldritch Hacker lodge** from your course or event and press **Start**==.
2. \==action: Read the **Mission Brief**==. It lists the circle's three signs. Keep them in mind; the casebook shows the same key.
3. \==action: Walk the foyer and say hello to the staff before anything else==. They set the scene and warm you up for the members.

![The lodge foyer on arrival]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/01-foyer.png)

Allow about 45 to 60 minutes for a first run. A good stopping point for a class is the moment you have one confirmed clue on every suspect, before you start accusing (see the route below).

### How to Play

> Tip: Three questions to ask before every move. Who would know or hold this? What is the smallest favour or question that gets it? What can I read or look at instead of asking?

- **Moving and talking.** Tap or click where you want to go. Walk up to a person or object and interact to talk, examine or pick up.
- **The casebook.** Open the board to see a card per suspect with the three signs as slots. A slot turns to ink when you fill it with something you have seen or read. Something you were only told is pencilled in until you confirm it. The footer counts what you have found and what has gone out of reach.
- **The raffle kit.** The handler gives you raffle cards made out to each member. Drop a member's card well inside the room where they are sitting, near them, never in a doorway. They carry it to the drum by the front desk and scan it, which captures their members'-portal login.
- **The capture tablet.** Check it after a raffle card is scanned. It shows the passwords and PINs the night has recorded, in full, so you can sign in as that member on the foyer portal PC and read how they appear online.
- **Goodwill.** Every member has a mood towards you. Favours and small talk raise it; pushing, prying and getting caught lower it. More on this below, because it drives most of the mission.

> Warning: Starting a fight with a member counts as naming them. Do not swing at anyone upstairs.

## How people treat you

Each member has a mood shown as a small pip on their card and in their chat.

![A member's chat, with the Influence panel showing their mood and your goodwill]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/02-goodwill-chat.png)

| Pip | What it means |
|---|---|
| Friendly | Talking and helping as normal. |
| Wary | You pushed or were caught. They still talk, but give less. |
| Cold | They have stopped helping. Greeting only. |
| Burned | They tell you nothing more tonight, and their friends hear why. |

What moves it:

- Small talk and doing someone a good turn raise it.
- Asking for something sensitive before they trust you brings up **Not yet** and **Ask anyway**. Asking anyway is a gamble: if it fails you lose goodwill and that request stays shut for the evening; if it works you still pay some goodwill.
- Being seen at someone's things (bag, phone, laptop, desk) costs goodwill, once per catch, up to a limit per evening.
- Friends talk. Push one member too far and their friends cool towards you as well. This happens once, it never chains, and the barman stays out of it.
- A good turn can thaw someone one step. It never brings anyone back from Burned.
- A wrong accusation burns the person you named.

> Tip: Ask the easy questions first, and do favours before you ask for the hard thing.

<details markdown="1">
<summary>Nudge: someone has gone Cold</summary>

Look around the lodge for something that belongs to them: lost property, a dropped item, something left on a bench. Giving it back helps. Meanwhile the clue they would have given you usually has a second route through a document, a photo or a log.

</details>

<details markdown="1">
<summary>Recipe: someone has gone Cold</summary>

![The lost-property box in the cloakroom]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/05-lost-property.png)

1. \==action: Find something of theirs==. The lost-property box is in the **cloakroom**, east of the foyer, behind the cloak hatch. Gwen the steward holds the brass key on her ribbon.
2. \==action: Carry it to them, or file it where the owner will find it==, then talk to them again.
3. A thaw shows as a short narrator note and a warmer greeting: Cold goes back to Wary. Burned does not come back; use another route.

</details>

## The Route at a Glance

1. **Meet everyone.** Talk to the five members and to the three staff (Gwen the steward, the barman, the secretary). Note who is friends with whom.
2. **Open online identities.** Drop raffle cards near members so they scan at the drum, then read their profiles on the foyer portal PC. This is the **Scribe** sign (who posts as DeepOne).
3. **Gather the physical signs.** Examine bags, phones, laptops, the notice board and the lodge's records for the **Sworn** sigil (the Drowned Star) and the **Tidemarked** sign (a wave tattoo or the Tidemark degree).
4. **Place the door at 21:13.** The vestry reader's log and members' own photos say who was at the vestry door when the tide bell rang. That is the second half of **Tidemarked**.
5. **Confirm the hearsay.** Turn every pencilled line to ink, or mark it wrong, by checking it against something you can read or see.
6. **Accuse.** A member belongs to the circle only when their row shows a whole line of the key, in ink. Name the circle; leave the innocent alone.
7. **Go below and end it.** Through the vestry door, settle the rite at the tide gate.

## Stuck? Hints, Stage by Stage

> Tip: Before you open a hint, ask the three questions again. What is this sign made of? What would carry it (a login, a photo, a record, a mark on skin)? What did the object's own description say it holds?

### Before the first clue: working the room {#hints-room}

**Where:** the foyer, bar, library, office, hall and terrace. **What you want:** one honest conversation with each person, and a feel for who is friends with whom.

> Hint: The staff see everyone come and go. Warm them up before you lean on the members.

<details markdown="1">
<summary>Nudge</summary>

Gwen the steward, the barman and the secretary each know more than they first say. Ask what they have seen and be patient; a favour early pays off later. Watch for friendships: pushing one member can cool a friend.

**Learn it:** this is **elicitation**. You are not interrogating; you are giving people easy, friendly reasons to say what they know. Note how often a member volunteers something about *someone else*.

</details>

### The Scribe sign: who posts as DeepOne {#hints-scribe}

**Where:** the foyer portal PC, after a raffle card is scanned at the drum. **Sign wanted:** the member's online identity, plus a Codex leaf or a borrow from the restricted shelf.

> Hint: You do not need to ask a member for their password. Give them a reason to type it where you can capture it.

<details markdown="1">
<summary>Nudge: getting the login</summary>

Drop that member's raffle card well inside the room where they sit, near them, not in a doorway. They take it to the drum and scan it, and the capture tablet records the login. Then sign in as them on the portal PC and read the profile.

**Learn it:** this is a **pretext** (the raffle) carrying a **capture** step. The lesson for defenders is on the last page.

</details>

<details markdown="1">
<summary>Nudge: the Codex half</summary>

Posting as DeepOne is only half of Scribe. The member must also hold a leaf of the Codex (or a copy) or have borrowed from the restricted shelf. The library keeps a record of who borrowed what, and the copier remembers what it printed.

</details>

### The Sworn sign: the Drowned Star sigil {#hints-sworn}

**Where:** on a member, in a bag, on a ring, or in the notice-board photos. **Sign wanted:** a clear sighting of the Drowned Star sigil tied to that member.

> Hint: A sigil can be worn, carried, or caught in a photo someone else took. You do not always have to open a bag to find it.

<details markdown="1">
<summary>Nudge</summary>

Some sigil routes need no talk and no key: a second figure in a notice-board photo, a ring visible on a page. Others sit in a locked bag or a robing chest. If one route is shut because you burned someone or cannot reach the vestry, look for the photo or the printed page instead.

</details>

### The Tidemarked sign: a mark, and the door at 21:13 {#hints-tidemark}

**Where:** skin and sleeves for the wave tattoo or the Tidemark degree; the vestry reader's log and members' photos for who was at the door. **Sign wanted:** the mark *and* a place at the vestry door at 21:13.

> Hint: Tidemarked needs two things in the same row. A tattoo alone is not enough, and being at the door alone is not enough.

<details markdown="1">
<summary>Nudge: the mark</summary>

A wave tattoo shows on skin or in a photo; the Tidemark degree shows on a certificate or a members' record. Either one satisfies the mark half.

</details>

<details markdown="1">
<summary>Nudge: the door at 21:13</summary>

The vestry reader logs which print opened the door and when. Members who were nearby took photos; read the zoomed detail and anything reflected in the glass of a framed notice. One member's account may leave out what another's photo shows, so cross-check.

</details>

### Hearsay: turning pencil to ink {#hints-hearsay}

**Where:** anywhere someone tells you about someone else. **What it is:** a pencilled line marked "Heard from <name>".

![A pencilled hearsay line, marked "Heard from Kwame Mensah" and unconfirmed, on a suspect row of the casebook]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/04-casebook-hearsay.png)

> Hint: Pencil cannot fill a slot or support an accusation. Only confirm it with something you can read or look at.

<details markdown="1">
<summary>Nudge</summary>

Ask the teller what they could have seen, then go and find the receipt, log, printout or photo that says the same. A confirming clue turns pencil to ink; a contradicting one marks it **Wrong**, which means someone was mistaken or lying. When two accounts disagree, trust the evidence, not the louder voice.

</details>

### A card is Out of reach {#hints-out-of-reach}

**What it means:** a slot or clue has lost every route you could take tonight (the only person who would show you has gone Cold or Burned, or the object is locked behind someone you burned). The footer counts these.

> Hint: Out of reach is about tonight and these routes, not about whether the member is guilty.

<details markdown="1">
<summary>Nudge</summary>

Check whether another clue type fills the same slot, or another person or object offers it. A thaw (hand back lost property) can reopen a route a Cold member was holding. At the debrief you are told if you accused anyone whose card was out of reach, so try not to go in blind.

</details>

### Accusing: a whole line of the key {#hints-accuse}

**Where:** the casebook. **What it needs:** every suspect you name must show a whole line of the key, in ink.

![The casebook's key page, listing the circle's signs]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/03-casebook-key.png)

> Hint: One handle, one tattoo or one loan proves nothing on its own. Look for the signs that together cannot point anywhere else.

<details markdown="1">
<summary>Nudge</summary>

Read each row as the three signs together. A member is in the circle only when Sworn, Scribe and Tidemarked are all inked for them. If a row is short a sign, you are not done: find the missing route or leave that member alone. Naming an innocent burns them and makes the night harder.

</details>

<details markdown="1">
<summary>Steps: reaching a confident call</summary>

1. \==action: Open the casebook and read every row==. Count inked signs per suspect; ignore pencil.
2. \==action: For any suspect with two of three signs, work the missing route== using the stage above for that sign.
3. \==action: Name only the suspects whose row is a complete line of the key==. Leave partial rows alone rather than guessing.
4. \==action: Check the footer== for anything still out of reach before you commit.

</details>

### Below: the rite at the tide gate {#hints-finale}

**Where:** through the vestry door, once you have accused. **What it needs:** stand your ground, then close the tide gate.

> Hint: What you did upstairs decides what you meet down here. Fewer wrong calls and favours mean a weaker thing to face.

<details markdown="1">
<summary>Nudge: the fight</summary>

You can block and strike. On touch, the buttons are bottom-right: tap **Punch** (tap again quickly for a jab, jab, cross combo) and hold **Block**. On desktop, right-click or press **F** to punch and hold **Q** to block. Time your blocks to its wind-ups, and step out of the ring when the floor warns you. If a second figure joins, deal with it and keep moving.

</details>

<details markdown="1">
<summary>Steps: ending it</summary>

1. \==action: Survive the rite==. Block its heavy swings, break off to strike, and leave the ring before each wave lands.
2. \==action: When the Dreamer goes down, go to the tide gate and close it==.
3. The credits roll on a quiet note. Nothing flashes "complete": that is deliberate.

</details>

> Warning: Every wrong name, and every favour you did a member of the circle, feeds the rite. Pile up enough and the rite finishes before you can stop it, and you lose the night. Weak information has a cost; do not accuse to fill the board.

## What the Tools and Locks Are Telling You

| What you see or hear | What it usually means |
|---|---|
| "Not yet" when you ask for something | You have not earned it. Do a favour or make small talk, then ask again. |
| "Ask anyway" offered | A gamble. Success still costs goodwill; failure shuts that request for the night. |
| A pencilled "Heard from <name>" line | Hearsay. It cannot fill a slot. Confirm it against something you can read or see. |
| A clue or slot marked **Out of reach** | Every route you could take tonight is shut. Try another clue type, another person, or thaw a Cold member. |
| "Nothing here you don't already have." | You have taken everything this object offers. Move on. |
| A member's greeting turns curt | Their mood dropped to Wary or Cold. Ease off and look for a favour. |
| A member stops talking to you | Cold or Burned. Hand back lost property to thaw a Cold one; Burned is final. |
| A new line on the vestry log under a member's name | The reader records whose print opened the door, not whose hand. Read it with the photos. |

## What You Did

- **Elicitation and rapport.** You got people to volunteer what they knew by being easy to talk to and doing favours first, rather than interrogating.
- **Pretexting.** The raffle card was a pretext: a harmless reason for a member to do something (scan at the drum) that served your goal (capturing a login).
- **Credential capture and OSINT.** You read members' portal profiles to tie an online identity to a real person, and pieced together photos, logs and records to place people and spot their marks.
- **Physical access.** You reached locked things through keys, lost property and the room itself, and learned that being seen at someone's belongings has a social cost.
- **Weighing evidence.** You told proof from hearsay, confirmed or discarded what you were told, and understood that a wrong or thin accusation carries a real penalty at the finale.

### For defenders

The night runs on ordinary human reflexes an attacker exploits. The raffle works because people do not refuse a free draw and will scan an unknown QR code at a familiar desk. The portal gives up identities because one login reveals a whole profile. Members leak each other's whereabouts because gossip feels harmless. The lesson is not that people are careless, but that courtesy, reciprocity and routine are the attack surface: verify unexpected requests, be wary of "harmless" prompts to authenticate, and treat who-was-where as sensitive even among friends.

## Further Reading

- CyBOK Human Factors Knowledge Area, on usable security and social engineering.
- CyBOK Adversarial Behaviours Knowledge Area, on reconnaissance and OSINT.
