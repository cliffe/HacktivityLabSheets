---
title: "Full Disclosure (Break Escape Mission 10)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "Play the browser-based Season 1 finale: raid a Cold War bunker with a team, clone a card and pick a locker for a spare, dust a keypad to narrow a PIN and crack it, decode a Base64 margin note, read a door log against an alibi and a bench log to find the sleeper on your own team, and decide at the Architect's console what happens to the database and to him."
overview: |
  Tomb Gamma, a converted Cold War bunker under the Montana hills. At six o'clock the man behind ENTROPY's plan releases every weakness SAFETYNET ever catalogued to every city at once, with two cells given a head start at four. You go in with Task Force Null, take his systems one host at a time, and reach his console before the clock does. One of the team beside you is a sleeper, placed years ago, and you have to find them without naming the wrong person.

  You play Agent 0x00. You breach the perimeter, work down through a security office and a workshop, cut the power to a sealed gallery, take three servers across the bunker, read a door log against an alibi to name the sleeper, and argue the case with the Architect across three exchanges. At his console you decide what happens to the database he built, and what happens to him. There are six endings, including a clearly signposted way to join ENTROPY that ends the mission as a failure.

  This sheet gets you started, explains the ideas behind each lock and each piece of evidence with small worked examples you can check by hand, and has a stage-by-stage set of hints for when you are stuck, from a gentle nudge up to the exact steps. The work on the three servers has its own companion sheet. The choices and the ending are yours; the hints help you understand what you hold, not which choice to make.
tags: ["vulnerability-disclosure", "responsible-disclosure", "insider-threat", "audit-trail", "door-log", "rfid", "cloning", "lockpicking", "pin-cracking", "smudge-attack", "base64", "cyberchef", "ethics", "break-escape"]
categories: ["safetynet"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "advanced"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/m10_full_disclosure"
cybok:
  - ka: "AB"
    topic: "Characterisation of Adversaries"
    keywords: ["The insider threat", "Social engineering", "Supply chain attack"]
  - ka: "F"
    topic: "Definitions and Conceptual Models"
    keywords: ["Audit trail", "Encoding"]
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["User authentication", "Smart cards", "Personal identification number and memorable information"]
  - ka: "LR"
    topic: "Ethics"
    keywords: ["Vulnerability testing", "Vulnerability disclosure", "Responsible disclosure"]
  - ka: "SSL"
    topic: "Motivations for Secure Software Lifecycle"
    keywords: ["Customers don't apply patches", "Vulnerability response and disclosure"]
---

## Purpose {#purpose}

By the end of this lab you should be able to:

- explain what coordinated (responsible) disclosure is, what full disclosure is, and why the choice between them has a human cost either way
- read a door log against an alibi and say why a badge in a log names a card, not a person, and how a planted badge misleads an investigation
- describe how a card is cloned, how a picked locker gives up a spare, and how dusting a keypad narrows a PIN before a cracker finishes it
- recognise and decode a Base64 note, and say why an encoded note is not a protected one
- name a suspect carefully from evidence rather than instinct, and say what a wrong accusation costs an investigation
- weigh three outcomes for a database of weaknesses, and four outcomes for the man who built it, with each cost in view

The game teaches by doing. The questions are in this sheet, after the game.

## How to Use This Sheet {#how-to-use}

1. Read **Getting Started** and do the short CyberChef warm-up.
2. Play. Skim **Concepts** as you reach each new idea, or come back to it afterwards.
3. If you get stuck, go to **Stuck? Hints, Stage by Stage** and find the stage you are on. Each stage has a hint you can read straight away, then a stronger nudge and the exact steps hidden behind "Show" buttons. Open one at a time, and go back to the game after each.
4. After the game, work through **After the Game: Questions and Exercises**.

The work on the three servers is in the linked companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m10-full-disclosure-vm-technical-steps/), so you can play the rest of the mission without server spoilers.

> Note: The codes in the bunker are the same every game, but you still work them out from clues. This sheet says where each clue is and what shape the answer takes, never what it reads. The evidence you pull from the servers is generated for your game, and the companion sheet covers how to get it.

## Getting Started {#getting-started}

You are Agent 0x00, back with SAFETYNET for the last night of the season. Director Netherton runs the raid from a folding table at the gate with Task Force Null. Your handler, Agent HaX, is on the line to the end; the Architect trained her, and she has told you so. Mission 9 told you a sleeper is on tonight's team (the hunt runs unless Mission 9 ended with you taking the Recruiter's offer or double-crossing her, in which case the sleeper question is already settled for you). Your job is to get a foothold on the bunker's systems, work down to the core, find the sleeper, and reach the Architect before his release goes out.

You do not need any prior knowledge before you start. The one new decode (Base64) is taught in the warm-up and covered in **Concepts**; everything else reinforces skills from earlier missions.

1. \==action: Start the Break Escape mission **Full Disclosure**==.
2. \==action: Watch the briefing at the forward post, then close it==. Take the aside that follows; it opens the search for the sleeper.
3. \==action: Talk to Director Netherton== about Nightshade in the van, and make the tether choice.
4. \==action: Open your phone whenever you are unsure==. Agent HaX reads your progress and answers from where you are. Her hub shows at most five choices, and it changes as the night goes on. "Where are we?" tells you the next place to go, and "Field guide." gives the short guide for the server you are on, once that stage's console has been used, or the fingerprint guide once you have dusted the keypad.

The mission takes about 100 to 110 minutes. Your progress is kept between sessions.

![The forward post at the gate, with Director Netherton, the raid team and your agent standing among the vans]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/00-forward-post-raid-team.png)

> Note: Wall displays and your phone show a story clock, in UTC, counting toward the head start at 04:00 and the release at 06:00. It steps forward with the raid as you clear each stage, and you cannot run it out. Handlers on the line use the same UTC clock: "our clock" is that raid clock.
>
> There is one real timer, and it starts late. When you finish on the Architect's host and HaX has spoken, a count appears in the corner of the screen for his first city, Seattle. It runs for a limited time, and HaX tells you how long when it starts. It pauses while you are in a conversation, and stops for good when you stop the release at his console. If it reaches zero, Seattle's list goes out and the night goes on without it. Anything you do elsewhere in the bunker uses up that time, so decide what is worth it.

> Tip: A natural stopping point for a 60-minute class is once you have cut the gallery's power and taken the release console and the hatch flags. The gallery, the core and the ending make a strong second session.

### How to Play {#how-to-play}

You move with the arrow keys or by clicking. Click objects, people and doors to interact. Items you take go into your inventory: a short strip shows a few, and the **Bag** button opens them all, sorted into tabs. Open an item from either and choose an action. Documents open as readable pages you can reopen. Password boxes have a **Captured passwords** button that lists the ones you have captured so far; it doesn't say which fits unless you turn on **Password hints** in **Menu > Display**.

Your kit is the phone (Agent HaX), a **Lock Pick Kit**, an **RFID Cloner**, a **Fingerprint Kit**, a **PIN Cracker (Kowalczyk's)** and a **CyberChef Workstation**.

The raid moves room by room: the forward post at the gate, down the blast tunnel to the security office, the stair down to the workshop and the power room, the server hall, across the gallery and into the core. Task Force Null moves with you.

Agent HaX's phone reads your progress. Her hub shows at most five choices, and she volunteers what the clues point at once you have them. The gallery jams her signal, so gather what you can before you go up.

> Tip: Clicking always walks or interacts. To fight, right-click or press **F** (or the Punch button) to punch, and hold **Q** (or the Block button) to block. Striking a member of your own team has a cost that shows in the credits.

> Tip: The locks want exact values. A PIN is four digits. Copy decoded text with the mouse rather than retyping it.

> Warning: Most of the team can be knocked out, and several gates have a quiet route that needs nobody. You never have to hit a teammate to finish. The stages note where a fight is avoidable. Hostile guards and the sleeper can knock you out too. If that happens you come round, and your handler says who finished the fight.

### Warm-up: Your First CyberChef Base64 Decode {#warm-up}

Do this once you are at the **CyberChef Workstation**. It uses made-up data, not anything from the game.

1. \==action: Open CyberChef and clear the recipe== if anything is in it.
2. \==action: Type `VGhlIGtldHRsZSBpcyBvbi4=` into **Input**==.
3. \==action: Search for `base64` and double-click **From Base64**==. The output reads `The kettle is on.`
4. \==action: Clear the input and type a word of your own==, add **To Base64**, and watch it turn into a block of mixed-case letters, digits and maybe `=` signs.

That block is the shape you are looking for when a note is encoded. The next section explains why encoding is not protection.

## Concepts {#concepts}

You do not need to read all of this before you play. Use it when you reach each idea, and again when you answer the questions afterwards.

### The Sleeper and the Door Log {#door-log}

A sleeper is an insider placed years ago, who holds a legitimate badge and a legitimate seat on the team. Nothing about their access looks wrong, so you cannot find them by looking for a break-in. What is left is the record the bunker keeps without meaning to.

A **door log** (an audit trail) is the record a reader keeps: a door, a time, and the badge that opened it. It names a **card**, not a person. A card can be lent, stolen or planted, so a badge in a log is a lead, not a verdict. You test it against an **alibi**: if the person whose badge opened a door was demonstrably somewhere else at that minute, the badge was not in their hand.

Here is the shape of the reasoning, with made-up names:

```
Door log:   02:10  core service door  badge: BRENNAN
Alibi:      Brennan was on the line with the handler at 02:10.
```

Both cannot be true of the same person at once. Either the alibi is wrong, or the badge was not Brennan's to use at 02:10. A planted badge is the classic way an insider throws the log at a colleague. The lesson is that a log narrows the field and names a card; a second source, an alibi or a bench log, is what turns a card into a person.

In the game three things point somewhere: the door log at the security office, the alibis you can check, and the bench log in the workshop. The door log and the bench log are the two you must have read before any accusation is on the table; HaX can then walk you through who was where. Your handler reminds you that the call is yours and that you do not have to make it.

| What you see in a log | What it probably means | What to try |
| --- | --- | --- |
| A badge at a door at a key minute | A card was used, not proof of who held it | Check whose badge it is against where that person was |
| A badge whose owner has a firm alibi | The badge was lent, stolen or planted | Treat the owner as pointed at, not guilty |
| A door opened with no badge in the log | A held-open door, a tailgate, or a reader off | Ask what else records that door |

> Question: The log names a badge at the core service door at a minute when that badge's owner was clearly elsewhere. Does that clear the owner, accuse them, or neither? Explain what you would check next.

### Naming a Suspect, and the Cost of a Wrong Name {#naming}

You can name the sleeper on the phone to HaX ("I know who WREN is.") or face to face, with a teammate who offers "You're WREN." as a line. Both routes appear only once you have read the door log and the bench log. A name you can support with the door log, an alibi and the bench log holds up. A name on instinct does not, and a wrong accusation has a cost: an officer is sent back, the real sleeper hears that you are looking, and the credits record it. Some wrong names also take that teammate's help away until you name the right person. A second wrong name closes the hunt: HaX will not pull anyone else off the line, and WREN stays unnamed. This is the difference between an investigation and a hunch, and the game makes you feel it.

> Question: What is the smallest set of evidence you would want before you named a colleague as a traitor on an open line, and why is instinct the worst of the things you could use?

### Physical Bypasses: Cards, Lockers and Keypads {#bypasses}

The bunker reuses the physical attacks from earlier missions, so most of this is recognition.

- **A cloned card.** A contractor's card (Imran Siddiqui's, in the workshop) opens the power room. Clone it the usual way: read, crack if needed, save, then emulate at the reader. If the owner will not stand for it, the spare card is in a fitter's locker.
- **A picked locker.** The Fitter's Locker, in the security office, is a key lock. The Lock Pick Kit opens it one pin at a time under light tension, and the spare power-room card is inside. The duty guard walks that floor and his sight cone is drawn on the ground, the same as the lock guard's at the gallery keypad: pick the locker while the cone is turned away from you. If he catches you mid-pick he gives one warning and you can back off with no harm; a second catch in his view turns him hostile.
- **A keypad and a smudge.** The outer lock at the east end of the gallery is a four-digit PIN. Dust the Keypad Face Plate with the Fingerprint Kit first: the keys the dust shows as used are the ones in the PIN, which cuts the number of combinations the **PIN Cracker (Kowalczyk's)** has to try. The cracker then finishes it. There are other ways through (a code card the lock guard carries, a deal with someone in the gallery, or a code Ghost can give on some runs), but the dust-and-crack route needs nobody's help. It does need the lock guard, Sione Fonoti, not to be watching: his sight cone is drawn on the floor, so you can see when the keypad is clear. The **Keypad Job Sheet** at the gallery's monitor post says the lock was reset to that night-shift card; it does not carry the code.

A dusted keypad is a real attack. A four-digit PIN has ten thousand combinations, but if the dust shows only four keys are ever pressed, the PIN uses those four digits, and the count drops sharply. If the dust shows four distinct keys, the PIN is some arrangement of those four: twenty-four orderings. The cracker walks that short list in seconds.

> Question: A keypad shows wear on exactly four keys, and you know the PIN is four digits. How many orderings are there, and how does that compare with the ten thousand a blind guess would face? What would a keypad have to do to stop this attack?

### Encoding Is Not Protection {#encoding}

A strip pinned beside the Casualty Sheet in the workshop (the **Margin Strip**) is written in **Base64**, the scheme Mission 2 taught. Base64 rewrites any data as printable text using `A`-`Z`, `a`-`z`, `0`-`9`, `+` and `/`, often ending in one or two `=` signs. It has no key, so it protects nothing; it only changes the alphabet the note is written in. One unbroken block of mixed-case letters and digits with no spaces is Base64, not English, and From Base64 reads it.

```
The kettle is on.   ->   VGhlIGtldHRsZSBpcyBvbi4=
```

What the strip says matters to the story, and you may find someone in the bunker who has something to say about it. Decode it yourself. The encoding does not hide it from anyone with a decoder.

> Question: Someone wrote a note in Base64 in a margin. Who might that have been meant to keep it from, and who could still read it? What would the writer have needed to actually protect it?

### Vulnerability Disclosure: The Database Choice {#disclosure}

At the core you decide what happens to the database of weaknesses SAFETYNET catalogued. The three options map onto a real debate in Cyber Security about how a flaw should be made known:

- **Secure it.** Lock the catalogue back in the vault. Operations keep running, and the hospitals and utilities that run the flaws stay unpatched because nobody has told their vendors.
- **Coordinated (responsible) disclosure.** Give the vendors the flaws first, with workarounds, so a fix can be built before the details are public. Two operations go dark, and a fix takes time, but the defenders get a head start.
- **Wipe both copies.** Destroy the catalogue. Nobody can use it, attacker or defender, and the record of what was known is gone, which has its own cost.

There is a fourth idea in the background, the one the Architect champions: **full disclosure**, releasing everything to everyone at once. His case is that vendors ignore quiet reports and only a public release forces a fix. The cost is that every attacker gets the flaws at the same moment as every defender. The mission is named for this argument, and the whole night is a working-through of it.

> Question: Coordinated disclosure gives vendors a head start; full disclosure gives everyone the flaw at once. Write the strongest one-sentence case for each, then say which you would choose for a flaw in a hospital system and why.

### The Endings and Their Cost {#endings}

The night ends with up to three decisions: what happens at his console, what happens to the database, and what happens to him. There is more than one ending. One is a failure by design, and the game warns you and offers a way back at every step towards it. None of the others is scored right or wrong. The game states the cost of each choice before you commit, and most of them ask you to confirm. The hints help you understand what each holds; they do not pick for you.

Stopping the release has its own cost. If the Architect's backdoor into other people's systems is still open when you stop him, its queue goes out at that moment. Closing it first at the release console in the server hall costs you nothing, and HaX tells you the backdoor is open if you ask what is still live.

The end for him depends on how well you argued in the three exchanges. The hints for the console stage cover what happens.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. The stages are in play order. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** last.

> Tip: Before you open any hint, ask yourself three questions. What is this clue made of, and what does its own description say? What shape does the lock or the character want? And have I checked what my phone says now, since HaX reads your progress and her answer changes through the night?

### Breach the Perimeter {#hints-breach}

**Where:** the forward post at the gate. **Goal:** take the briefing, make the tether choice, submit the first flag, and get through the blast door.

> Hint: Everything starts at Netherton's table. Take the briefing and the aside, answer his question about Nightshade, then start the field console by the gate.

![The gate console and the gate terminal on the right of the forward post, with your agent beside them]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/01-gate-console-and-terminal.png)

<details markdown="1">
<summary>Nudge</summary>

Close the briefing and take the aside that follows; it opens the search for the sleeper. Talk to Director Netherton about Nightshade in the van and make the tether choice. Then click the field console by the gate. That is what brings on the split line and Arakawa's call. Submit the first flag at the gate terminal. Once the table business is settled, the flag is in and Arakawa's call is done, your phone rings. ==action: Answer it==: the Director gives the order and the blast door unlocks. HaX confirms it with "The blast door's unlocked. Go on through."

**Learn it:** ==action: Click the field console before you submit the flag==. HaX nudges you back to it if you go to the terminal first, and the split line and Arakawa's call follow from it.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Close the briefing and take the aside==.
2. \==action: Talk to Netherton== and make the tether choice.
3. \==action: Click the field console by the gate==, read the **Maintenance Tag** hanging off the gate terminal's power lead (the companion uses it), then submit the first flag at the gate terminal.
4. \==action: Go through the blast door== once HaX says it is unlocked.

</details>

> Note: How to get the gate flag off the monitoring host is in the companion, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m10-full-disclosure-vm-technical-steps/).

> Tip: The **Field Console (Gate)** at the forward post is what you click to start the first server task. If you go to the Gate Terminal first, HaX nudges you back to the console. If the door stays shut after the flag, the table business or Arakawa's call is not finished yet; "Their monitoring first. Then we go." and "Netherton won't call it till the table's settled." are the game telling you which.

### Get Below Ground {#hints-below}

**Where:** the blast tunnel and the security office. **Goal:** reach the security office, answer the duty handset and take the stair down.

> Hint: The inner door opens as you reach it. The duty handset rings; answer it. The **Take the call** task stays locked on your list until you are in the security office.

![The blast tunnel, with the guard post, the guard's green sight cone and your agent standing outside it]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/02-blast-tunnel-guard-post.png)

<details markdown="1">
<summary>Nudge</summary>

Walk down the blast tunnel. The inner door opens as you reach it, so you do not need to do anything at it, but keep out of the guard's green sight cone. In the security office, the duty handset rings. Answer it: the **Take the call** task stays locked on your list until you are in the room, and HaX opens the stair down after the call. While you are in here, look at the Monitoring Desk, the Fitter's Locker and the Records Cupboard. They belong to later stages, and the Records Cupboard has its own code.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Go down the blast tunnel==; the inner door opens on a clean approach.
2. \==action: Take the call on the duty handset in the security office==; HaX opens the stair down afterward.

> Note: On most runs the inner door opens as you reach it. If you agreed to use Agent 0x47 "Nightshade's" map for the way in and did not challenge his note for the inner door, that door is rigged: opening it trips a wire that sounds in the guardroom and warns the sleeper you are coming. HaX then points you to the **Guard Post Ladder** in the blast tunnel, which takes you up and round into the security office. To keep the quiet approach, go by Helena's plans instead, or put the discrepancy to Nightshade before you set out (his note calls the 1962 inner door plain steel with no interlock; the drawings show an interlock).

</details>

> Note: On most runs the inner door opens as you reach it. If you agreed to use Agent 0x47 "Nightshade's" map for the way in, check it against Helena's plans before you set out.

> Note: This is also where the sleeper hunt starts. The Monitoring Desk: Door Log is "locked to their desk's own login" until the gate flag is in, then it reads out to you. The hints for the hunt are under **Finding the Sleeper** below. The Fitter's Locker and the Records Cupboard are in this room too.

### Cut the Gallery's Power {#hints-cut}

**Where:** the workshop and the power room. **Lock:** the power room takes a contractor's card. **Goal:** cut the power to the gallery.

> Hint: The power room wants a contractor's card. Clone the contractor's in the workshop, talk him into it, or pick the Fitter's Locker in the security office for the spare.

![The power room, with the fitter beside the shutter isolator panel and its key switch]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/05-power-room-shutter-isolator.png)

<details markdown="1">
<summary>Nudge</summary>

Clone Imran's card the usual way (read, crack if needed, save, emulate at the reader), or talk him into opening it. If neither works for you, pick the Fitter's Locker back in the security office; the Spare Power-Room Card is inside. In the power room, the fitter Wendell cuts the power if you name the gallery shutter and tell him to cut it; if he will not, cut it by hand at the isolator on the wall by the old board. HaX gives that as one instruction: key first, then the breaker, and she says which breaker. Either way, HaX confirms the gallery shutter is down. After his cut he rings the hall and sends the next shift home.

The workshop also holds a Casualty Sheet and, pinned beside it, a Margin Strip that is Base64 (see **Optional Side Content** below). It is optional.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Clone Imran's card in the workshop, or pick the Fitter's Locker in the security office for the spare==.
2. \==action: Open the power room and tell Wendell to cut the gallery shutter==, or cut it by hand at the isolator: key first, then the third breaker from the left on the top row.

> Note: Who stands in the power room depends on Mission 4. By default it is the fitter, Wendell. If Voltage got away at the end of Mission 4, he is here instead, at his own switchgear, and the shutter stays live until he stands down. You can talk him down with the **Casualty Sheet** (he is the engineer who knows its figure is wrong), or, if you lifted his thumbprint from the **Bypass Panel** with the Fingerprint Kit, by naming it. Either way he isolates the shutter himself and goes out quietly. Knocking him down and cutting it by hand works too, at a cost in the credits.

</details>

> Warning: Knocking out whoever is in the power room still lets you cut the power by hand, but it has a cost in the credits. The locker route needs nobody.

> Note: Who stands in the power room depends on Mission 4. By default it is the fitter, Wendell. If Voltage got away at the end of Mission 4, he is here instead, at his own switchgear, and the shutter stays live until he stands down. The Recipe above covers him.

> Warning: If Voltage is in the power room, "Not yet." or a failed attempt to talk him round (an argument that loses him) makes him lift his handset and ring the gallery, then go quiet. Fonoti, the lock guard, says so when you first speak to him: the power room rang about you, and he is watching.

### Find the Release {#hints-release}

**Where:** the server hall. **Goal:** submit the release console flag and the hatch flag.

> Hint: Two flags here: the release console and the sealed hatch. The gallery stair opens once both are in and the power is cut. On some runs Ghost can open that stair for you; HaX can open it without them.

![The server hall, with your agent at the release console and a doctor and two patrolling guards in the room]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/06-server-hall-release-console.png)

<details markdown="1">
<summary>Nudge</summary>

Two things need doing here, in this order: look for what you can pick up, then submit the two flags. Look under the release console: the card tucked there opens the staging copy that the server work needs, and a duty sheet by the racks helps with the hatch. The console and the hatch each take one flag, and the gallery stair opens once both are in and the power is cut. Two guards watch the room, so if one challenges you, back off, or bring the raid team up and both stand down. The **Release Console: Share Controls** is a separate object from the Field Console. Read what each choice costs before you use it.

**To learn more in game:** the server work for the flags is in [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m10-full-disclosure-vm-technical-steps/).

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Pick up the **Schedule Copy Sign-in Card** from under the release console==. Read it; its login opens the staging copy. How to use it is in the companion. The **Operator's Duty Sheet** by the racks is the second find, for the hatch.
2. \==action: Submit the flag at the release console==.
3. \==action: Submit the flag at the sealed hatch==.
4. \==action: Optionally use the **Release Console: Share Controls**== to close the backdoor or kill a head-start share. It is a separate object from the **Field Console (Kali)**, the hall's VM console. Some of these choices have consequences; open the spoiler below if you want to know before you pick.
5. \==action: If Ghost rings after the hatch flag, decide whether to take their help with the Gallery Stair==.

</details>

> Note: You pick up the **Schedule Copy Sign-in Card** here, tucked under the release console. How to use its login and take the server hall's two flags is in [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m10-full-disclosure-vm-technical-steps/). The staging schedule you read here names the cities and the head-start buyers.

> Note: Two guards watch the console rows here, and one challenges you on sight ("Hall's closed. Turn around."). If the raid team has come up into the hall behind you, you can wave them up and both guards stand down with no fight. Something you do at the release console can undo this later (see the spoiler below). Without the team, each guard warns you twice before it comes to blows: a first challenge, then a final warning, and the next time they catch you it is the fight. Each time you can back off, and the guard returns to patrol. Closing the chat on a warning with X still counts as being warned. Backing off buys a short grace period. It ends sooner if you leave the hall or touch a console on the row, and any sighting after it brings the next step, so if you come back, come back when the row is clear. A fight in the hall has a cost in the credits, so the team route is the clean one.

<details markdown="1">
<summary>Spoiler: what killing Zero Day's share at the console costs</summary>

Picking "Kill Zero Day's." stops that share, and ENTROPY traces the console session. Once you close HaX's chat, the hall guards are recalled: a guard you waved off with the team goes back on patrol and challenges you again. Warnings you have already had still count, so a guard who has warned you twice goes straight to the fight. Waving the team up no longer works: each guard refuses once, then the choice is gone, and you back off or fight. The **Release Schedule: Staging Copy** terminal shows the trace, and the Architect mentions it when you reach the core. If the night ends in the six o'clock scene, Netherton tells you there that Zero Day will come looking for you.

If both hall guards are down once the kill has landed, the guard at the gallery's monitor post is waiting for you when you are next in the gallery, and that meeting is a fight (unless you have already fought him). If you have blinded the gallery camera first, he leaves for the hall and it does not happen.

Killing the resale, or letting Zero Day's share run while you trace who gets it, does not bring the guards back.

</details>

> Note: On the Mission 2 route where you refused Ghost's deal, Ghost rings again after the hatch flag. They are not in the bunker: they can open the lock on the Gallery Stair, and opening it is the first trace of them anyone has. "Open it. I'll take your help." opens the stair. If you do not already hold their code or Fonoti's name from the first call, they also name the guard who carries the card. "No. HaX can open it without you." leaves the stair to HaX. If the ring is missed, press Call on Ghost's thread.

### Finding the Sleeper {#hints-sleeper}

**Where:** the security office, the workshop bench, and the team. **Goal:** gather the door log, the alibis and the bench log, and decide whether to name the sleeper.

> Hint: Three things point somewhere: the door log at the monitoring desk, the alibis you can check with the team, and the Bench Log: Outgoing in the workshop. A badge in a log names a card, not a person.

![The security office, with your agent at the monitoring desk where the door log is kept and a guard on watch]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/03-security-office-monitoring-desk.png)

<details markdown="1">
<summary>Nudge</summary>

Read the door log at the security office monitoring desk once the gate flag is in. It names a badge at the core's service door at a key minute. HaX's phone takes the sleeper topics one at a time: "The door log." first, then "Who signed for the case?" once you have read the Bench Log: Outgoing (the clipboard in the workshop), then "Who was where at ten past?", which gives the alibi. If you read the log while the phone was jammed, the sign-out topic waits on the door log. "I know who WREN is." is not offered until you have read both the door log and the bench log. Face to face, the line that puts the sign-out sheet to its signer also needs the sign-out read. HaX then reminds you the call is yours.

You can name the sleeper on the phone to HaX or face to face. Name them from the evidence, not from a face. A wrong name sends an officer back and warns the real sleeper. Some wrong names also take that teammate's help away; HaX offers to bring them back once you have named the right person, and only before the gallery stair. A second wrong name closes the hunt.

**Learn it:** ==action: Write down the badge the door log names, and the alibi that contradicts it==, before you decide. The gap between the two is the whole clue.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the door log at the security office monitoring desk==.
2. \==action: Read the Bench Log: Outgoing in the workshop==.
3. \==action: Check the named badge's owner against their alibi== with the team or your handler.
4. \==action: Name the sleeper with "I know who WREN is." on the phone, or "You're WREN." face to face== when the evidence supports it, or leave it. If you named the wrong person, you may name one more; a second wrong name ends the hunt.

</details>

![The workshop, with your agent beside the bench and its clipboard, and the contractor and a guard on the floor]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/04-workshop-bench-log.png)

<details markdown="1">
<summary>Recipe (spoiler, names the sleeper): who it is, and what happens if you fight</summary>

The sleeper is Kowalczyk. While the hunt is live she turns up in the security office, the workshop, the power room and the server hall as you clear them, and she starts out friendly. If you hit her she turns hostile and stays that way, and she can knock you out. Guarding with **Q** and fighting back works, but nothing in those rooms needs a fight. Once you name her, Quintero goes to detain her, unless Quintero is already down or out; then HaX says she is heading for the core.

</details>

> Warning: Naming the wrong person has a cost and cannot be taken back cleanly. A second wrong name closes the hunt for good. If the evidence does not point one way yet, you are allowed to leave it; the sleeper can also be dealt with at the core. If Mission 9 settled the question for you, the hunt does not run and these options never appear.

### Across the Gallery to the Core {#hints-gallery}

**Where:** the gallery. **Lock:** the core's four-digit outer lock, at the east end. **Goal:** open the outer lock and reach the core.

> Hint: The outer lock is four digits, and the gallery jams your handler. Several routes lead through it. Dust the keypad to see which keys are used and let the cracker finish, or get the night-shift card the lock guard carries.

![The gallery, with the lock party and the guards in the middle and the keypad on the right-hand wall]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/07-gallery-lock-party.png)

<details markdown="1">
<summary>Nudge</summary>

Dust the Keypad Face Plate with the Fingerprint Kit. The worn keys are the digits in the PIN, which cuts the cracker's work to a short list of orderings. Run the **PIN Cracker (Kowalczyk's)** on it. Once you have dusted it, HaX also offers a guide to dusting, lifting and comparing fingerprints: choose **[Field guide.]** and it arrives in your inventory. It says nothing about this keypad's code. The lock guard, Sione Fonoti, challenges you if his sight cone is on you at the keypad, so wait until the cone is clear. If he has already barked "Not my door" at you over the pad, he still challenges you if he sees you at it afterwards.

The **Keypad Job Sheet** at the gallery's monitor post says the lock was reset to the night-shift card the guard carries. It does not give the code. Fonoti carries the **Gallery Shift Code Card**, and Pieter Vos, the buyer waiting in the gallery, has a **Visitor's Code Card**. On some Mission 2 routes Ghost can also give you the outer lock's code on the first call. Decide what to do about the head-start share before you open the lock: a live share goes out the moment that lock opens.

Fonoti hands his card over only if you give him a reason, and the reason has to be true of your night. The Gallery Shift Rota from the Records Cupboard, a word from Ghost, or Victoria's sending you can each do it, and so can Vos having sold him out. With no reason, he says so and keeps the card. If the cracker is running inside his cone, "Shift change. Orders from upstairs." works once; push it, or pick the fight, and he turns hostile. While a head-start share is still live, Fonoti also tells you, the first time he speaks to you or challenges you, that something gets sent out when the lock opens. Take that as your last warning about the share.

Vos offers you his card in a deal labelled as the easiest way in: he walks, and his name stays off your report. You can refuse, or you can try to arrest him instead. While Fonoti is still up, the arrest option tells you Fonoti will fight you, and once you arrest Vos his offer is closed. If Zero Day's share is live (or traced) when you take his offer, Vos hands over the card and warns you that opening the lock brings his delivery now instead of at four. Victoria, if she is there, tells you at the first meeting that Vos is not coming and Zero Day gave her his slot. If you learned of his second buyer, the one he skims from, that knowledge opens the core door without a deal. With Zero Day's share live or traced, he warns you first and you choose "Let him go." or "Not yet." If Victoria Sterling is in the gallery and you trust her while Zero Day's share is still live, she opens the lock and sells the raid, and that share goes out as the door opens. Which of these you pick is up to you; the game tells you the cost of each as you go.

The stair into the gallery is signposted: if it stays shut, your objective and the door's own hint say which of the shutter, the release console and the hatch you are missing, and a toast tells you when it opens.

**Learn it:** ==action: Count the worn keys on the plate== before you run the cracker. Four worn keys means the PIN is an ordering of those four.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Dust the Keypad Face Plate== and note which keys are worn.
2. \==action: Wait until Fonoti's sight cone is clear, then run the PIN Cracker on the outer lock==; it tries the orderings of the worn digits.
3. \==action: Go through to the core== once it opens.

</details>

![The outer lock's PIN keypad with four empty digits, before anything is entered]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/08-gallery-outer-lock-keypad.png)

> Warning: The gallery jams HaX, so her hints stop until the outer lock is open. Texts and calls that would reach you in the gallery are held while the jam lasts and arrive once it clears, so a missing message is not a lost one. Gather the sleeper evidence and anything else you want before you go up. The head start is set for four on the story clock, and it actually goes the moment you open the outer lock. The release console in the server hall is your last chance to stop a live share before that.

### The Core: The Case and the Three Exchanges {#hints-core}

**Where:** the core. **Goal:** submit the last flag, hear the Architect out, and land points in the three exchanges.

> Hint: The Architect is waiting. Submit the core flag, then hear him out. The three exchanges are where you land the points that shape how the end can go.

![The core, with the Architect seated at his console]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/09-core-tesseract.png)

<details markdown="1">
<summary>Nudge</summary>

The Architect is waiting at the core. Talk to him once to hear what went out at four, then finish on his host at the core host terminal, the desk nearest the door you came in by (the field console beside it is the wrong one; he says so if you go there first, and that the Seattle count has not started). The server work is in the companion. Once the last flag is in and HaX has spoken, the Seattle count starts in the corner of the screen. His conversation reopens: he says he will wait, and the first ending warning sits on "Go on, then." and "Step away from the console first." Then the case, then three exchanges. One of those arguments needs the **Core Host: File Index** screen in the core. Points you land in the exchanges open more of the ending, so make your best argument. The count pauses while you talk.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Talk to the Architect once==, then \==action: read the **Core Access Code** envelope on the lower desk beside the field console== (the companion explains what it opens), and submit the core flag at the core host terminal (the desk nearest the door you came in by).
2. \==action: Read the **Core Host: File Index** screen== if you want the argument that uses it.
3. \==action: Hear the Architect's case==, then work through the three exchanges.

</details>

> Note: How to take the core host is in the companion, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m10-full-disclosure-vm-technical-steps/).

### The Console, the Database and His End {#hints-end}

**Where:** the Architect's console. **Goal:** decide what happens at the console, to the database, and to him. What you choose is your decision; only one ending is a failure, and it warns you first.

> Hint: Three decisions in a row: the console, the database, and his end. **Concepts** lays out what each option costs. The game states the cost before you commit.

<details markdown="1">
<summary>Nudge</summary>

At the console you stop the release or take the key. Before "Stop it.", HaX names anything still open: the backdoor in the hall, or WREN still unnamed. If the sleeper is still free, a red lamp lights over the service door and she comes through it for the key at that moment, and you either fight her yourself or call Quintero, who takes her at the cost of a hurt shoulder. Each choice says which it is before you pick. Closing that choice with X leaves her at the key; HaX texts you to talk to the Architect again. Netherton then puts the database choice to you: secure it, coordinated disclosure, or wipe both copies, each with the cost named in **Concepts**. Wiping both ends the night there. If you choose either of the others, his end follows: arrest, surrender, lethal force as he reaches for the key, or shooting him where he stands or sits. The closing scene follows: six o'clock, or a hearing, or the Citadel.

</details>

<details markdown="1">
<summary>Spoiler: the way to join, and the failure ending</summary>

Joining ENTROPY is a real, signposted ending. It takes deliberate picks at the console (asking how it works, taking the key, then a final confirmation), each with a warning and a way back, and nothing else leads to it. The credits mark it MISSION FAILED. You will not reach it by accident; every step asks you to confirm.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Finish anything you want to read or submit== before you go to the Architect's console. The decisions play through once they start.
2. \==action: Go to the Architect's console== and talk to him. HaX names anything still open: the backdoor in the hall, or WREN still unnamed.
3. \==action: Choose whether to stop the release or take the key==. Stopping it stops the Seattle count. If the sleeper is still free, she comes through the service door for the key: fight her yourself or call Quintero.
4. \==action: Answer Netherton on the database==: secure it, coordinated disclosure, or wipe both copies. Wiping both ends the night there.
5. \==action: Decide his end== if the night goes on: arrest, surrender, lethal force as he reaches for the key, or shooting him where he stands or sits.
6. The closing scene follows.

The end for him depends on how well you argued. If you landed enough points in the three exchanges, he stands with empty hands and you choose between arrest and talking him into surrender. If you did not, he stays seated, and when you tell him he is under arrest he reaches for a second key under the console that would seal and purge the room. A ten-second count shows on screen, and HaX tells you to keep your gun on him and not to stand down until she says the purge is off. That happens after a few seconds. Hold fire and he is arrested. Fire before she says it is off and it is lethal force; fire after "Purge is off." and, with his hands empty, it is an execution, which the game treats as a separate ending.

</details>

> Warning: The console decisions play through once started. Finish anything you want to read or submit before you commit. The first warning is at his "I'll wait"; later ending picks still warn, except one timed moment. Stopping the release stops the Seattle count. Walking away from the console without stopping it does not. HaX names open work before "Stop it." If you answer "Not yet. I want to finish something." at that first warning, HaX tells you once that the clock is still running.

### The Closing Scene {#hints-closing}

**Where:** the closing scene after your decisions. **Goal:** see the night out.

> Hint: The ending you chose sets the closing scene. Let it play; the credits follow and list what you did.

<details markdown="1">
<summary>Nudge</summary>

You do not need to do anything here. The ending you chose at the console sets the scene: six o'clock, or a hearing, or the Citadel. Talk to the Director and anyone on the short list if you want to hear what they have to say, then let the scene close. The credits follow and list what you did across the season.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Finish anything you still want to do==.
2. \==action: Let the closing scene play==, then close it.
3. \==action: Watch the credits==, which list your choices across the season.

![The closing scene at the forward post a few minutes before six, with the Director and a short list of people to speak to]({{ site.baseurl }}/assets/images/safetynet/m10_full_disclosure/10-forward-post-before-six.png)

</details>

## What the Tools and Locks Are Telling You {#error-messages}

| You see | It usually means |
| --- | --- |
| The blast door stays shut after the gate flag | The table business or Arakawa's call is not finished; check the objectives and your phone |
| The power room reader refuses the card | Emulate the saved contractor card, or use the spare from the fitter's locker |
| The fitter's locker will not pick | Keep light tension and work one pin at a time, as in earlier missions |
| The outer lock cracker runs long | Dust the plate first so the cracker only tries the worn digits |
| The lock guard challenges you at the keypad | His sight cone was on you; wait until it is clear |
| The door log says "Locked to their desk's own login" | The gate flag is not in yet |
| The gallery stair stays shut | The two server-hall flags are not both in yet, or the power is not cut; the door's hint and your objective name which. On the refused Ghost route, Ghost's second call can open it, or HaX can |
| Fonoti will not give up the card | Nothing you have shown him gives him a reason; find the rota, a word from someone he trusts, or another way through |
| The Keypad Job Sheet has no code | The lock was reset to the night-shift card the guard carries; dust the plate, get that card, or use another route |
| Vos's offer is gone | You tried to arrest him; the offer closes for good, so use another route to the lock |
| A live head-start share went as the outer lock opened | The share goes when the lock opens, not when the story clock hits four; stop it at the release console first |
| A teammate has turned hostile and knocked you out | They turn on you after your first punch and stay hostile; guard with Q or avoid the fight, and note that your handler says who finished it |
| A count shows in the corner of the screen | Seattle's release timer, started by the last flag; it stops when you stop the release at his console |
| A Base64 note reads as nonsense after decoding | Check you copied the whole block, with no stray spaces or line breaks |
| HaX stops answering in the gallery | She jams there by design; gather what you need before you go up |
| The game says you named the wrong person | The door log names a card, not a person; check the badge against an alibi and the bench log. A second wrong name closes the hunt |
| No accusation option appears | You have not read both the door log and the bench log, Mission 9 settled the question, or two wrong names already closed the hunt |
| A teammate's help stays withdrawn | You named them wrongly; name the right person, then use the option to bring them back before the gallery stair |

## Optional Side Content {#optional}

None of these is needed to finish. Each adds evidence or context.

<details markdown="1">
<summary>The margin note and the bench terminal</summary>

The Margin Strip pinned beside the Casualty Sheet in the workshop is Base64. Decode it at the CyberChef Workstation: it is the Architect's analyst correcting his casualty figure, and it carries the password for the Bench Terminal: Casualty Model, which holds her corrected model. Once you have read the model, Dr Abena Asante in the server hall has a line about it ("You left your corrected figures on the bench terminal."), and you can use it with the Architect. Having Imran explain the sheet to you is enough to open the casualty-sheet lines with Asante, Voltage and the Architect, as reading the sheet is. After Wendell cuts the shutter she may also say he rang the hall and her shift has gone home. If you completed Mission 2, HaX nudges you to recognise the Base64 shape.

</details>

<details markdown="1">
<summary>The records cupboard</summary>

The Records Cupboard in the security office is a four-digit PIN lock. The **Keypad Reset Slip** on the floor beside it carries the code. Vector, in the security office, can hand you the cupboard code as a note, and on some Mission 2 routes Ghost can give it on the duty-handset call. You can also use the cracker. Inside are a Gallery Shift Rota, which tells you who carries the outer lock's code card, and an Alarm Log.

</details>

## Try It on the Command Line (Optional) {#command-line}

These short exercises use your own data, not anything from the game. Use any current Linux distribution with `base64`, or any Python install.

### Decode and encode Base64 {#cli-base64}

\==action: Encode a sentence, then decode it back==:

```bash
printf 'The kettle is on.' | base64
printf 'VGhlIGtldHRsZSBpcyBvbi4=' | base64 -d; echo
```

> Question: Base64 has no key. Name one scheme that does protect the note, and say what the recipient needs that an attacker does not.

### How much a smudge narrows a PIN {#cli-pin}

\==action: Count the orderings of four known digits, and compare with a blind search==:

```python
import itertools
digits = "0369"                      # the four worn keys, made up
orderings = list(itertools.permutations(digits))
print(len(orderings), "orderings to try")   # 24
print(10 ** 4, "for a blind four-digit guess")  # 10000
```

> Question: If the dust showed only three worn keys for a four-digit PIN, one digit repeats. Does that make the search larger or smaller than the four-distinct-keys case, and why?

## After the Game: Questions and Exercises {#after-the-game}

Work through these after you finish. Use your own run: your choices and your ending may differ from a classmate's.

### 1. The Insider and the Audit Trail {#q-insider}

> Question: You found the sleeper from a door log and an alibi, not from a login or a confession. Explain why the log narrowed the field but could not, on its own, name a person. What was your second source?

> Question: The sleeper held a legitimate badge and seat for years. What kind of control catches a placed insider that no amount of perimeter security will, and why is it harder to run than a firewall?

> Action: Write a six-line door log for an imaginary site and a minute at which something happened, including one planted badge with an alibi that clears its owner. Swap with a classmate and have them name who was really at the door and why.

### 2. Physical Bypasses {#q-bypass}

> Question: The outer lock fell to a dusted plate and a cracker. Walk through why the dust cut the work so sharply, and name two things a keypad could do to defeat the attack.

> Question: Three different things opened the power room: a clone, a picked locker and a conversation. What does having three routes to one door say about how the bunker was actually secured, versus how it was meant to be?

> Action: Write a short physical-security review of the bunker covering card readers, the keypads, the lockers and one control that would catch a cloned card in use. Map each point to something you did.

### 3. Encoding and Disclosure {#q-disclosure}

> Question: The margin note was Base64, not encrypted. Explain the difference to a non-technical colleague and say what the writer should have used to keep the note private.

> Question: You chose what happened to the database. Lay out the case for securing it, for coordinated disclosure, and for wiping it, and say which you chose and what it cost. Where does the Architect's full-disclosure argument fit, and why did you reject or accept it?

> Action: Pick a real flaw class (for example, a bug in a hospital device). Write a one-page disclosure plan: who you would tell, in what order, with how long before going public, and the single hardest trade-off in your plan.

### 4. People and Choices {#q-choices}

> Question: In the gallery you could take a deal, argue your way past the guard, dust the keypad, or arrest the buyer. What did each route cost, and who bore it? Would a real investigator be allowed to make that trade?

> Question: Did you name anyone as the sleeper, and on what evidence? If you got it wrong, what did it cost, including a second wrong name, and what would you check first next time?

> Question: You decided what happened to the Architect. What did you weigh, and what did you not know that you would have wanted to? Was the ending you reached the one you set out to reach?

> Action: Write a short debrief of your own run, as if to Agent HaX. State the ending you reached, what happened to the database and to him, whether the sleeper was named, and one thing you would do differently.

### 5. The Servers {#q-servers}

These questions are about the work you did on the three servers. The steps are in the companion sheet; the questions here do not need them.

> Question: You took three hosts, one at a time, across the bunker. Why does taking the monitoring host first make the two behind it easier, and what does that say about how a defender should place a monitoring system?

> Question: Each server you took opened a door or a stage in the raid. Why did the operation need both the physical work and the server work, and what could neither do on its own?

> Action: Write a one-page note for whoever rebuilds this network, listing what each host exposed and the control that would have closed it. Map each point to a flag you submitted.

## Further Reading {#further-reading}

- The companion [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m10-full-disclosure-vm-technical-steps/) for the work on the three servers.
- Guides for techniques this mission reuses: [RFID Cloning](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/rfid-cloning/), [Lockpicking](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/lockpicking/) and [Encoding and Decoding with CyberChef](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/encoding-and-decoding-with-cyberchef/).
- The Cyber Security Body of Knowledge (CyBOK) chapters on Adversarial Behaviours, Forensics, Authentication, Authorisation and Accountability, the Law and Regulation chapter on disclosure, and the Secure Software Lifecycle chapter.
- For the disclosure debate: coordinated vulnerability disclosure guidance (for example, ISO/IEC 29147 and the CERT/CC guide), and the historical full-disclosure arguments.
