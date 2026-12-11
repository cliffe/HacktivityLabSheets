---
title: "The Eldritch Hacker lodge: Walkthrough"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A practical walkthrough for the harbour-town lodge mission: how to work the room, read the casebook, keep people on side, prove who serves the circle on one whole line of the key, and finish what waits below."
overview: "A focused walkthrough with a getting-started guide, a kit rundown, a route overview and stage-by-stage hints. It covers the social moves that open people up, the casebook deduction board and its Where, Online and Has slots, what to do when a lead goes cold or the circle tidies up after a wrong call, and the fight at the end. No concepts section and no exercises; the ideas each step rests on appear as short boxes where they are needed."
tags: ["social-engineering", "elicitation", "pretexting", "osint", "phishing", "deduction", "physical-security", "awareness", "break-escape"]
categories: ["eldritch_hacker"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/eh_lodge"
cybok:
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["social engineering", "elicitation", "pretexting", "reciprocity", "authority"]
  - ka: "AB"
    topic: "Adversarial Behaviours"
    keywords: ["OSINT", "profiling", "phishing", "credential harvesting"]
  - ka: "CPS"
    topic: "Physical Security"
    keywords: ["lock bypass", "lockpicking", "RFID readers", "fingerprint spoofing"]
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["weak PINs", "shared logins", "unauthorised account access", "MFA"]
---

# The lodge: a practical walkthrough

You are a SAFETYNET field agent at Members' Night, an open evening at a quiet harbour-town society. Five members are under suspicion. The tide bell rang at 21:13 and the vestry door opened. Your job is to work the room, prove who among the five serves the circle, then go below and end the rite.

This is the walkthrough. It tells you what to do, where, and how, with only the ideas you need at each step. It never names a culprit and never prints an answer: the whole point is that you prove it yourself from what you can see and read.

## Purpose

By the end you should be able to:

- Open people up with small talk, favours and the right question at the right time, and recognise when you have pushed too hard.
- Turn what you observe and read into proof on a casebook, read the board's three slots, and tell proof apart from hearsay.
- Reach a confident accusation on a whole line of the key, understanding that a wrong call, a vouch for a cultist or a favour for one has a cost you will feel at the finale.

## Getting Started

You play a prospective member being shown around. You can walk anywhere that is open, talk to anyone, pick things up, examine objects and read records. Everything you confirm goes on your **casebook** board. When you are sure, you name the members of the circle; then you go below.

1. \==action: Launch **The Eldritch Hacker lodge** from your course or event and press **Start**==.
2. \==action: Answer the call from your handler==. It rings as you start, down on the quay. He gives you the case in a few lines: the five suspects, the three signs, how to name someone, and the tide.
3. \==action: Take the quay steps up to the chapel door==. It shuts behind you and does not open outward, so you are in for the night.
4. \==action: Open your casebook first==. It holds the key (the circle's three signs) and a row for each of the five members.
5. \==action: Walk the foyer and say hello to the staff before anything else==. They set the scene and warm you up for the members.

![The lodge foyer on arrival]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/01-foyer.png)

> Tip: Allow about 45 to 60 minutes for a first run. A good stopping point for a class is the moment you have a confirmed line of the key, in ink, on each person you mean to name, and before you report anyone (see the route below).

### How to Play

> Tip: Three questions to ask before every move. Who would know or hold this? What is the smallest favour or question that gets it? What can I read or look at instead of asking?

- **Moving and talking.** Tap or click where you want to go. Walk up to a person or object and interact to talk, examine or pick up.
- **The casebook.** Open the board to see a card per suspect with three slots: **Where** (where they were when the bell rang), **Online** (how they post on the forum) and **Has** (what they carry or hold). A slot fills with ink when you confirm it with something you have seen or read. Something you were only told is pencilled in until you confirm it. The key sits on its own page: the three signs are the lines of the key, and each line is read across the slots. The footer counts what you have found.
- **The raffle cards.** The handler gives you raffle cards made out to each member. Drop a member's card well inside the room where they are sitting, near them, never in a doorway. They carry it to the drum by the front desk and scan it, and your capture log records their members'-portal login.
- **The capture log.** This is your tablet. Check it after a raffle card is scanned, or after you collect a keylogger. It shows the passwords and PINs the night has recorded, in full, so you can sign in as that member on the foyer portal PC and read how they appear online.
- **Goodwill.** Every member has a mood towards you. Favours and small talk raise it; pushing, prying and getting caught lower it. More on this below, because it drives most of the mission.

> Warning: Starting a fight with a member counts as naming them. Do not swing at anyone upstairs.

### Your kit

You start with more than your phone and your casebook. Open the handler's thread and choose **[How does the kit work?]** for his own rundown of each tool, and **[Where do I start?]** for how to look. Here is the short version.

- **Lockpick.** Opens luggage locks and the lodge's few key locks. It will not work with the owner sitting right there, so get them to leave the room first (see the Sworn stage).
- **Fingerprint kit (powder, brush, lifting tape).** Two jobs. Dust a PIN pad to see which keys get pressed and narrow a code. Lift a print from a glass or cup to open the vestry reader, which wants the print of someone who is enrolled.
- **Two hardware keyloggers.** Clip one behind a desk keyboard while the owner is away. It records the password they type when they come back and unlock the screen; collect it and read the capture log.
- **Raffle cards and the capture log.** Covered above: the raffle captures a login, the keyloggers capture a password, and both land on the capture log.

Other ways in turn up as you explore: PINs people build from dates they post on Tidings (the library catalogue PC), the office key safe whose code the secretary set, and the guest mailbox on the foyer PC. The stages below point you at each as you need it.

## Stakes

A tide gauge sits on your screen once the briefing is done, marked in feet of water. It drifts up a little on its own, but what moves it is your calls.

- **Name an innocent** and the circle is warned and the tide jumps. A wrong name is a big rise on the gauge, and a vouch for a cultist is a little bigger.
- **Vouch for a cultist** (tell the handler they are clear) and the tide comes in harder still, and they walk into the circle.
- **Do a favour for a cultist** and you feed the rite: a figure that should not be there joins the fight below.
- **Clear an innocent** correctly and the water draws back a little.

Three warnings sit on the gauge, and each one makes what waits below worse:

| Mark | What it means |
|---|---|
| Wave | The circle stirs: Dagon wakes stronger. |
| Eye | Robes on the vestry stair: doormen hold the foot of the steps below. |
| Skull | The rite has begun: the water is at the top of the gauge. |

Pile up enough bad calls (roughly five, counting wrong names, missed cultists and favours done for the circle) and the rite finishes before you can stop it. That is the lost ending. Weak information has a cost, so do not name people to fill the board.

## How people treat you

Each member has a mood shown as a small pip on their card and in their chat.

![A member's chat, with the Influence panel showing their mood and your goodwill]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/02-goodwill-chat.png)

| Pip | What it means |
|---|---|
| Friendly | Talking and helping as normal. |
| Wary | You pushed or were caught. They still talk, but give less. |
| Cold | They have stopped giving you anything new. Small talk, a favour and naming them all still work. |
| Burned | They tell you nothing more tonight, and a wrong accusation or a fight puts them here. Their friends hear why. |

What moves it:

- Small talk and doing someone a good turn raise it.
- Asking for something sensitive before they trust you brings up **Not yet** and **Ask anyway**. Asking anyway is a gamble: if it fails you lose goodwill and that request stays shut for the evening; if it works you still pay some goodwill.
- Getting **caught** costs goodwill: using the lockpick, or opening their machine, while they can see you. Once per catch, up to a limit for the evening. Being seen in a room, or examining something openly, is not a catch.
- Friends talk. Push one member too far and their friends cool towards you as well. This happens once, it never chains, and Kwame the barman stays out of it.
- Handing back a thing they lost can thaw someone one step, from Cold back to Wary or from Wary back to Friendly. It never brings anyone back from Burned.
- A wrong accusation burns the person you named.

> Tip: Ask the easy questions first, and do favours before you ask for the hard thing. Save favours for members you have cleared: a favour for a cultist feeds the rite.

> Hint: A cold member still talks about the small things. Give them back something that was theirs.

<details markdown="1">
<summary>Nudge: someone has gone Cold</summary>

Look around the lodge for something that belongs to them: lost property in the cloakroom, a dropped item, something left on a bench. Giving an item back to its owner helps. Meanwhile the clue they would have given you usually has a second route through a document, a photo or a log.

</details>

<details markdown="1">
<summary>Recipe: thawing a Cold or Wary member</summary>

![The lost-property box in the cloakroom]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/05-lost-property.png)

1. \==action: Find something that member lost==. Gwen Pryce the steward and Kwame the barman keep lost property; the cloakroom (east of the foyer, behind the cloak hatch) has the lost-property box, and Gwen holds the brass key on her ribbon.
2. \==action: Drop their own item on the floor where they will see it, near them==, and let them pick it up. That thaws them one step, and it works once per person.
3. The lost-property box is different: it only takes items. Filing a lost item in it thanks you and thaws Gwen alone, and it uses the item up.
4. A thaw shows as a short narrator note and a warmer greeting. Burned does not come back; use another route for that clue.

</details>

## The Route at a Glance

1. **Meet everyone.** Talk to the five members and to the staff: Gwen Pryce the steward, Kwame Mensah the barman, and Siobhan Doyle the secretary. Note who is friends with whom.
2. **Open online identities.** Drop raffle cards near members so they scan at the drum, then read their profiles on the foyer portal PC. This is the start of the **Scribe** sign (who posts as DeepOne). The library catalogue PC shows the forum for free.
3. **Gather the physical signs.** Examine bags, phones, laptops, the notice board and the lodge's records for the **Sworn** sign (the Drowned Star sigil) and the **Tidemarked** sign (a wave tattoo or the Tidemark degree).
4. **Place the door at 21:13.** The vestry reader's log, the office's own records and members' own photos say who was at the vestry door when the tide bell rang. That is the second half of **Tidemarked**.
5. **Confirm the hearsay.** Turn every pencilled line to ink by checking it against something you can read or see. The board strikes out anything a clue contradicts.
6. **Name the circle.** A member belongs to the circle only when their row shows a whole line of the key, in ink. Name them to their face, or report them to your handler. Leave the innocent alone, and clear them if you are sure.
7. **Go below and end it.** Tell the handler you are ready, read his debrief, then take the stair down and settle the rite at the tide gate.

## Stuck? Hints, Stage by Stage

> Tip: Before you open a hint, ask the three questions again. What is this sign made of? What would carry it (a login, a photo, a record, a mark on skin)? What did the object's own description say it holds?

### Before the first clue: working the room {#hints-room}

**Where:** the foyer, bar, library, office, hall and terrace. **What you want:** one honest conversation with each person, and a feel for who is friends with whom.

> Hint: The staff see everyone come and go. Warm them up before you lean on the members.

<details markdown="1">
<summary>Nudge</summary>

Gwen Pryce the steward and Kwame Mensah the barman see everything; Siobhan Doyle the secretary knows who holds what and who posts under which name. Ask people about themselves first; once they are chatting, they tell you about each other. Watch for friendships: pushing one member can cool a friend.

**Learn it:** this is **elicitation**, and it means giving people easy, friendly reasons to say what they know. Note how often a member volunteers something about *someone else*.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Say hello to Gwen, Kwame and Siobhan== before you approach the members.
2. \==action: Talk to each of the five members about themselves== until they offer small talk freely.
3. \==action: Note every friendship== a conversation mentions, so you know whose mood you put at risk.

</details>

> Warning: A member you push too far cools, and so can a friend of theirs, once. Do the easy talk first.

### The Scribe sign: who posts as DeepOne {#hints-scribe}

**Where:** the library catalogue PC for the forum, and the foyer portal PC for a member's own profile. **Sign wanted:** posts as DeepOne, **and** either a leaf of the Codex (or a copy) or a borrow from the restricted shelf.

> Hint: You do not need to ask a member for their password. There is a free reading, and there is a way to get them to hand a login over without knowing it.

<details markdown="1">
<summary>Nudge: who posts as DeepOne</summary>

The catalogue PC in the library shows the forum for free: who posts, and under what name. That is one route to the DeepOne half, with no trick needed. For a member's own account, drop that member's raffle card well inside the room where they sit, near them, not in a doorway. They take it to the drum and scan it, your capture log records the login, and then you sign in as them on the foyer portal PC.

**Learn it:** the raffle is **bait**. A free draw and a code to scan is a lure that harvests a login. Your cover as a prospective member is the pretext; the raffle is the hook.

</details>

<details markdown="1">
<summary>Nudge: the Codex half</summary>

Posting as DeepOne is only half of Scribe. The member must also hold a leaf of the Codex (or a copy) or have borrowed from the restricted shelf. The library desk keeps a loan register of who borrowed what, and a leaf or copy may sit in a member's tote, briefcase, phone or mailbox. Look for the record that names the borrow.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the forum on the library catalogue PC==, and note who posts as DeepOne.
2. \==action: For a member's own account, drop their raffle card near them==, wait for the scan, then read the capture log and sign in on the foyer portal PC.
3. \==action: Find the Codex half==: the loan register at the library desk, or a leaf or copy in the member's tote, briefcase, phone or mailbox.
4. \==action: Confirm both halves on the board== before you count Scribe as proven.
5. \==action: If a member's file or record is in the shut office, work the key safe==: its wrong-PIN hint says to read the notice board for who Siobhan would read the code to, and that leads to her desk line on the foyer phone.

</details>

> Warning: DeepOne alone does not prove Scribe. A handle with no Codex leaf and no restricted loan is half a line, and half a line proves nothing.

### The Sworn sign: the Drowned Star sigil {#hints-sworn}

**Where:** in a bag, on a ring, in the robing room, or in a members' record online. **Sign wanted:** a clear sighting of the Drowned Star sigil tied to that member. Sworn is one whole line on its own.

> Hint: A sigil can be worn, carried, kept in the robing room, or caught on a page someone published. You do not always have to open a bag to find it.

<details markdown="1">
<summary>Nudge</summary>

The sigil routes are what members carry and keep, and what they post. Look in handbags and the robing chest, and at a page saved on a member's own machine that still shows the chapter ring before it was edited out. The robing chest and the vestry sit behind the vestry reader; if a bag is shut, lure the owner away and pick it, or find the published page instead.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Get an owner to leave their room==: drop something of theirs well inside, near them, and step back. They go to put it away, and the bag is yours for a minute.
2. \==action: Pick the luggage lock while they are gone== and read what is inside.
3. \==action: For the robing chest, first get into the vestry== : lift a print with the fingerprint kit from a glass or cup someone enrolled has touched, and open the vestry reader. The chest inside is not locked.
4. \==action: For a no-key route, read the saved officers' page on the webmaster's machine== , which shows the chapter ring. Confirm the sighting on the board.

</details>

> Warning: The notice-board photos show **tattoos**, not the sigil. Do not file a wave tattoo under Sworn; it belongs to Tidemarked.

### The Tidemarked sign: a mark, and the door at 21:13 {#hints-tidemark}

**Where:** skin and sleeves for the wave tattoo; a member file or summons for the Tidemark degree; the vestry reader's log, the office records and members' photos for who was at the door. **Sign wanted:** the mark *and* a place at the vestry door at 21:13.

> Hint: Tidemarked needs two things in the same row. A tattoo alone is not enough, and being at the door alone is not enough.

<details markdown="1">
<summary>Nudge: the mark</summary>

A wave tattoo shows on skin or in the notice-board photos (the harbour pilots' dinner, the Tidemark Chapter supper). The Tidemark degree shows on a member file on the secretary's PC, or on a chapter summons in a handbag. Either the tattoo or the degree satisfies the mark half.

</details>

<details markdown="1">
<summary>Nudge: the door at 21:13</summary>

The vestry reader logs which enrolled print opened the door, and when. The secretary's office keeps records of the same, and members who were nearby took photos; read the zoomed detail, and anything reflected in the glass of a framed notice. One member's account may leave out what another's photo shows, so cross-check. The other places a member could have been (the Great Hall, the terrace) rule the vestry door out for them.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Find the mark==: a wave tattoo in a notice-board photo, or the Tidemark degree in a member file or a handbag summons.
2. \==action: Place the member at the vestry door at 21:13==: the vestry reader log, the office records, or a member's photo. \==action: If the office is shut, work the key safe==: its wrong-PIN hint says to read the notice board for who Siobhan would read the code to, and that leads to her desk line on the foyer phone.
3. \==action: Fill the Has slot (the mark) and the Where slot (the door) on the board== before you count Tidemarked.

</details>

> Warning: A member placed in the Great Hall or out on the terrace when the bell rang was not at the vestry door. Mark the Where slot by what the evidence says, not by where you expect them to be.

### Hearsay: turning pencil to ink {#hints-hearsay}

**Where:** anywhere someone tells you about someone else. **What it is:** a pencilled line marked "Heard from &lt;name&gt;".

![A pencilled hearsay line, marked "Heard from Kwame Mensah" and unconfirmed, on a suspect row of the casebook]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/04-casebook-hearsay.png)

> Hint: Pencil does not fill a slot. You can accuse on hearsay, but it is a gamble: confirm it with something you can read or look at first.

<details markdown="1">
<summary>Nudge</summary>

Ask the teller what they could have seen, then go and find the receipt, log, printout or photo that says the same. A confirming clue turns pencil to ink; a contradicting one is struck out by the board, which means someone was mistaken or lying. When two accounts disagree, trust the evidence, not the louder voice.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the pencilled line and note who it came from==.
2. \==action: Ask the teller what they saw==, then find the document, photo or log that would show the same thing.
3. \==action: Confirm or contradict it==. The board inks a confirmed line and strikes a contradicted one by itself.

</details>

> Warning: A row filled only with pencil is not proven. Naming on hearsay alone can be wrong, and a wrong name burns an innocent and brings the tide in.

### A lead has gone dead {#hints-out-of-reach}

**What it means:** a place, person or clue that used to give you a fact now gives you nothing. In this mission every slot on the board has at least one route that nothing can close, so a dead lead never leaves a slot stuck for good.

> Hint: A dead lead closes one route, not the whole slot. Look for the same fact from a different clue type, a different place or a different person.

<details markdown="1">
<summary>Nudge</summary>

Two things close a route. A witness who goes Cold, or who refuses to show you something, closes their own route and no one else's. A wrong call makes the circle tidy up: the narrator says "Someone's been tidying up. Evidence you hadn't found yet is gone." One fact you had not yet found is lost at its place, and going back there shows you nothing new. A place whose facts you already hold tells you "Nothing here you don't already have." That means you are done there, not that it has failed. Find the fact another way. If a Cold member was your only lead, hand back something they lost (Gwen's items go in the lost-property box) to thaw them.

</details>

<details markdown="1">
<summary>Steps: finding another route</summary>

1. \==action: Work out which kind of dead end it is==: a member gone Cold or refusing, a place that was tidied up after a wrong call, or a place you have already emptied.
2. \==action: Try another clue type for the same slot==, or another place or person who holds the same fact.
3. \==action: Thaw a Cold member== by dropping their own lost item near them. For Gwen, file it in the lost-property box.
4. If the circle tidied up after a wrong call, that fact is gone for tonight. Use a different route to it.

</details>

### Accusing: a whole line of the key {#hints-accuse}

**Where:** to the member's face, or reported to your handler. **What it needs:** every member you name must show a whole line of the key, in ink.

![The casebook's key page, listing the circle's signs]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/03-casebook-key.png)

> Hint: Marks on the board are only notes. To make a call, say it to a member's face or report them to your handler. One handle, one tattoo or one loan proves nothing on its own.

<details markdown="1">
<summary>Nudge</summary>

A member is one of the circle when every sign on **one whole line** of the key is inked for them. One line is enough: Sworn on its own, or Scribe on its own, or Tidemarked on its own. You do not need all three. If a line is short a sign, you are not done: find the missing route, or leave that member alone. Naming an innocent burns them and brings the tide in.

**The Deduced stamp:** sometimes a sign has a limited count, and once every other member's row is full, the last missing sign can only belong to one person. When the count leaves it nowhere else, name that person: the board stamps the call **Deduced**.

</details>

<details markdown="1">
<summary>Steps: making the calls</summary>

1. \==action: Open the casebook and read every row==. Count inked signs per line; ignore pencil.
2. \==action: For any member one sign short of a line, work the missing route== using the stage above for that sign, or settle it by count if the board allows a Deduced call.
3. \==action: Name the circle==. Tell a member to their face ("I know what you are"), or open the handler's thread and choose **[I want to name someone.]** to report them. You can also **vouch** for someone you are sure is innocent, which clears them.
4. \==action: Leave partial rows alone== rather than guessing, and check the footer count before you commit.

</details>

> Warning: Every wrong name, every vouch for a member of the circle, and every favour you did one of them, feeds the rite. Naming an innocent, or leaving a cultist unnamed, both cost you below. Do not accuse to fill the board.

### Going below: the rite at the tide gate {#hints-finale}

**Where:** through the vestry, down the stair, once the case is closed. **What it needs:** put Dagon down, then close the tide gate.

![The undercroft below the lodge: Dagon at the centre with his health bar, a ring warning on the floor around him, and the tide gauge down the right edge]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/06-finale.png)

> Hint: What you did upstairs decides what you meet down here. Fewer wrong calls, vouches and favours for the circle mean a weaker thing to face.

<details markdown="1">
<summary>Nudge: closing the case and getting down</summary>

Open the handler's thread and choose **[I'm ready to go below.]**. He makes you name or clear at least one person first, then gives his debrief and your case file. Reading it opens the way down. The vestry and the stair unlock, and if a member showed you the sea door, that opens too. Nothing flashes "complete" when the mission ends; that is on purpose, so finish up before you commit.

</details>

<details markdown="1">
<summary>Nudge: the fight</summary>

You can block and strike. On touch, the buttons are bottom-right: tap **Punch** (tap again quickly for a jab, jab, cross combo) and hold **Block**. On desktop, right-click or press **F** to punch and hold **Q** to block. Mashing the attack loses against the strongest form of Dagon, so time your blocks to his wind-ups and break off to hit.

Who you meet below depends on your calls:

- **Dagon** stands in the circle at the centre. He is weaker when you named the circle right and the tide stayed low, and stronger the higher the tide rose.
- **Dagon's rings.** He slams a ring of water around himself. There is a wind-up and the floor warns you; step out of the ring before it lands ("Get out of the ring, or hit back!"). If a member whose favour you did pressed a ward charm on you, it blocks a whole ring wave.
- **Deep ones** rise from the font, one for each innocent you named wrongly. They are slow, heavy hitters with a long, readable wind-up.
- **Robed figures** stand for cultists you missed or vouched for; **extra figures** come from favours you did a cultist.
- **Robed doormen** hold the foot of the stair once the tide passed the eye mark. They do not follow you up: step back into the vestry to catch your breath, and your health comes back out of combat. If a member you cleared correctly showed you the sea door, you can come in behind them.
- At his strongest, Dagon brings in an extra fighter partway through, as the fight changes phase.

</details>

<details markdown="1">
<summary>Steps: ending it</summary>

1. \==action: Survive the rite==. Block his heavy swings, break off to strike, and step out of each ring before it lands.
2. \==action: Put Dagon down==. The tide gate reads "NOT ARMED" and will not answer while he stands.
3. \==action: Go to the tide gate and close it== once Dagon is down.
4. The credits roll on a quiet note. Nothing flashes "complete": that is deliberate.

</details>

> Warning: If you are knocked out, you respawn in the vestry and Dagon keeps the damage you had done, so you are not starting over. Retreating up the stair is safe; the doormen do not follow.

## What the Tools and Locks Are Telling You

| What you see or hear | What it usually means |
|---|---|
| "Not yet" when you ask for something | You have not earned it. Do a favour or make small talk, then ask again. |
| "Ask anyway" offered | A gamble. Success still costs goodwill; failure shuts that request for the night. |
| A pencilled "Heard from &lt;name&gt;" line | Hearsay. It does not fill a slot. Confirm it against something you can read or see. |
| A lead gives you nothing, or the board says "Nothing here you don't already have." | One route is closed (a witness went Cold or refused, or the circle tidied up after a wrong call), or you already hold everything there. The slot has another route: try another clue type, place or person, or thaw a Cold member.
| "Someone's been tidying up…" | Your first wrong name warned the circle, and evidence you had not found is gone. |
| "Nothing here you don't already have." | You have taken everything this object offers. Move on. |
| A member's greeting turns curt | Their mood dropped to Wary or Cold. Ease off and look for a favour. |
| A member stops giving you anything new | Cold. Hand back lost property to thaw them. A wrong accusation or a fight makes it Burned, which is final. |
| "NOT ARMED" at the tide gate | Dagon is still standing. Put him down, then the gate will close. |

## What You Did

- **Elicitation and rapport.** You got people to volunteer what they knew by being easy to talk to and doing favours first, rather than interrogating.
- **Pretexting.** Your cover as a prospective member was the pretext: a story that let you move around and ask questions without being challenged.
- **A phishing lure and credential harvesting.** The raffle card was bait. A free draw and a code to scan is the everyday shape of a QR phishing lure, and it harvested a members'-portal login. The guest mailbox on the foyer PC carries lures of the same kind.
- **Unauthorised account access.** Signing in as a member with a captured login and reading their profile is account takeover. The free reading of the public forum on the catalogue PC is the OSINT half.
- **Vishing, keyloggers and physical bypass.** You talked a code out of someone over the office line, clipped a hardware keylogger behind a keyboard, dusted and picked locks, and lifted a fingerprint to fool a reader.
- **Weighing evidence.** You told proof from hearsay, confirmed or discarded what you were told, read the board's three slots, and learned that a wrong or thin call carries a real penalty at the finale.

### For defenders

The night runs on ordinary human reflexes an attacker uses. The raffle works because people do not refuse a free draw and will scan an unknown QR code at a familiar desk. The portal gives up a whole profile from one login, and that login was a shared admin account. Members leak each other's whereabouts because gossip feels harmless. Courtesy, reciprocity and routine are the attack surface. The defences are the dull ones: multi-factor authentication so one captured password is not enough, never typing credentials into a page reached from a QR code, never sharing an admin login, and treating who-was-where as sensitive even among friends.

## Further Reading

- CyBOK Human Factors Knowledge Area, on usable security and social engineering.
- CyBOK Adversarial Behaviours Knowledge Area, on reconnaissance, OSINT and phishing.
- CyBOK Authentication, Authorisation & Accountability Knowledge Area, on weak and shared credentials and MFA.
- CyBOK Physical Layer and Telecommunications / Cyber-Physical Systems Security, on locks, readers and physical bypass.
