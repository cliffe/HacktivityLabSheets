---
title: "First Contact (Break Escape Mission 1)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "Play a browser-based infiltration mission to learn the basics of a security investigation: physical access, PIN and password locks, lockpicking, decoding Base64 and ROT13 in CyberChef, weighing evidence, and the choices an investigation forces. The server work has its own companion sheet."
overview: |
  A security investigation is a mix of physical and digital work. You walk a building, read what people leave lying around, open locks, and then move onto the network to pull evidence off a server. First Contact puts all of that into one mission.

  You play a SAFETYNET agent sent undercover into Viral Dynamics Media, a marketing firm that is a front for an ENTROPY cell running a disinformation campaign called Operation Shatter. Your handler, Agent HaX, guides you by phone. You gather evidence from desks and safes, decode notes the cell left behind, pick a lock or find a spare key, and then move on to the server room, where the technical work unlocks the evidence that lets you confront the operative and stop the attack. The server work has its own companion sheet, so you can play the rest spoiler-free.

  This sheet gets you started, explains the ideas behind each lock with small worked examples you can check by hand, and has a stage-by-stage set of hints for when you are stuck, from a gentle nudge up to a full recipe. Agent HaX hands out short in-game field guides as you reach each challenge; this sheet tells you how to get the ones for the office. There are moral choices and more than one ending; the hints help you understand what you hold, not which choice to make.
tags: ["base64", "rot13", "cyberchef", "lockpicking", "password-security", "physical-security", "break-escape"]
categories: ["safetynet"]
redirect_from:
  - /labs/introducing_attacks/m01-first-contact/
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/m01_first_contact"
cybok:
  - ka: "NS"
    topic: "Network Protocols and Vulnerability"
    keywords: ["common network attacks"]
  - ka: "SOIM"
    topic: "PENETRATION TESTING"
    keywords: ["PENETRATION TESTING - SOFTWARE TOOLS"]
  - ka: "OSV"
    topic: "Primitives for Isolation and Mediation"
    keywords: ["authentication and identification"]
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["user authentication"]
  - ka: "CPS"
    topic: "Physical Security"
    keywords: ["Physical access control"]
---

## Purpose {#purpose}

By the end of this lab you should be able to:

- gather evidence from a physical space and tell useful intelligence from background noise
- recognise weak authentication, and explain why reused dates, names and short PINs make locks and logins easy to break
- decode Base64 and ROT13 by hand and with CyberChef, and say why neither is a form of security
- describe how one operative fits into a wider network, and weigh up the choices a case like this forces

The game teaches by doing. The questions are in this sheet, after the game.

## How to Use This Sheet {#how-to-use}

1. Read **Getting Started** and do the short CyberChef warm-up. It takes a few minutes and saves you far more later.
2. Play. Skim **Concepts** as you reach each new idea, or come back to it when something in the game leaves you wanting more.
3. If you get stuck, go to **Stuck? Hints, Stage by Stage** and find the stage you are on. Each stage has a hint you can read straight away, then a stronger nudge and the full recipe hidden behind "Show" buttons. Open one at a time, and go back to the game after each: a lock you open on the first hint teaches you more than one you open with the recipe.
4. After the game, work through **After the Game: Questions and Exercises**.

The server steps (the hint stages and command-line exercises for the attack server) are in the linked companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/), so you can play the rest without them.

> Note: The server mission is generated for your game. The operative's server password and the flag values on the server are not the same as anyone else's, so this sheet never gives you one, only the way to find it. Physical PINs and passwords in the office are the same each game, but they are still things you work out in the game; this sheet says where each clue is, not what it reads.

## Getting Started {#getting-started}

You are a SAFETYNET field agent. SAFETYNET received a tip that Viral Dynamics Media, a social-media marketing company, is hosting an ENTROPY cell planning an attack called Operation Shatter. Your cover is an IT security contractor booked to audit the network. That cover gets you through the front door and into offices without a fight. Your job is to find out what Operation Shatter is, gather proof, and stop it. Agent HaX runs the operation from the end of a phone.

![The reception area at the start, with your agent standing in the room]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/00-starting-room.png)

![The main office, the first room to explore for clues]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/01-main-office-player.png)

You do not need to know Linux or cryptography before you start. The office teaches the basics, and Agent HaX hands you field guides as you reach each challenge.

1. \==action: Start the Break Escape mission **First Contact**==.
2. \==action: Watch the briefing from Agent HaX==, then ==action: talk to Sarah at reception== to get your visitor badge and the main office key.
3. \==action: Unlock the main office and explore==. Read desks, bins, notice boards and filing cabinets. People leave more behind than they mean to. Your objectives panel (top left) lists the current task. The first time you walk into the main office, Agent HaX rings your phone once: tap **Answer** (or **Decline**, then use **Call back** in her thread). After that she works by text.
4. \==action: Open your phone whenever you are unsure==. Agent HaX offers hints and field guides as you go.

The mission takes about 75 to 90 minutes. In a 60-minute class, stop once you have the server room keycard and have opened Derek's storage safe (around the halfway mark), and resume next time. Your progress, evidence and unlocked rooms are kept between sessions.

### How to Play {#how-to-play}

You move with the arrow keys or by clicking. Click objects, people and doors to interact. Items you take go to the inventory bar at the bottom of the screen; documents and field guides you are handed open as readable pages you can reopen at any time.

Agent HaX's phone is your help system. Open it and you will see options that appear only once you have reached the thing they explain:

- Contextual hints, such as **[Derek's office is locked, how do I get in?]**, **[Lockpicking guidance]** and **[How do I decode these notes?]**. Each appears once you are in the right situation. More appear once you reach the server room; the companion sheet covers those.
- **[What now?]**, which is always there. Agent HaX answers with the next step for where you are in the mission, so try it first when you are not sure where to go.
- Field guides, the in-universe lab sheets. Each is offered by a phone message when you reach the relevant challenge, then handed over when you ask for it. The exact options are listed in the stages below.

> Tip: The locks in the office want an exact value. A PIN is four digits. A password is case-sensitive, with no extra spaces or words. If you are sure you decoded something correctly and the lock still refuses it, check what you actually typed.

> Tip: Copy codes with a document's copy control or with the mouse rather than retyping. One wrong character gives a wrong answer with no explanation.

> Warning: Each lock allows a limited number of tries before it stalls for a moment. Work the value out from the clue; do not guess digit by digit.

> Note: The office has working staff in it. Two of them, Fatima Begum (recruitment) and Graham Whitfield (finance), sit at their desks in the main office. Both are bystanders with no connection to ENTROPY and nothing to give you. You can talk to them and they politely brush you off. Once you have spoken to Kevin or Maya, each has one extra line of office gossip about Derek, which is colour rather than a clue you need. They also take short breaks at the water cooler and chat there; that is atmosphere, not evidence. Once you have been into the server room, Derek clears the floor: the next time you walk into the main office, Fatima says he is sending them home, and both walk out. That is Derek reacting to you, and you do not need to do anything about it. Do not knock them out. Agent HaX tells you to stand down, and the end credits list each one as a bystander you knocked out.

### Warm-up: Your First CyberChef Recipe {#warm-up}

Do this once you have found the CyberChef workstation (a laptop kept in Patricia's briefcase, in the former manager's office). It uses made-up data, not anything from the game.

1. \==action: Open CyberChef and clear the recipe== if anything is in it.
2. \==action: Type `Q2F0` into **Input**==.
3. \==action: Search for `base64` and double-click **From Base64**==. The output reads `Cat`.
4. \==action: Clear the input and type `Uryyb`==. From Base64 now gives nonsense. ==action: Remove From Base64 and add **ROT13** instead==. The output reads `Hello`.

You have just seen the two schemes Derek uses to hide notes. The next section explains how each one works.

## Concepts {#concepts}

You do not need to read all of this before you play. Use it when you reach each idea, and again when you answer the questions afterwards.

### Weak Authentication: PINs, Passwords and Reused Secrets {#weak-auth}

Most of the office locks are a PIN pad or a password box. The weakness is not the lock, it is the secret behind it. People reuse things they already remember: a birthday, an anniversary, the company name, the current year, a counting pattern like 1357. Once you know how someone thinks, their secrets become guessable.

| What you notice about a person | What to try on their locks |
| --- | --- |
| A circled date, an anniversary, a birthday | That date as four digits, in either order (day-month or month-day) |
| The company name everywhere | The company name, with or without a year |
| A "secure but easy to remember" note | A phrase turned into initials plus a digit |
| A counting pattern on a sticky note | The pattern itself |

The game also shows how one person keys a date: Derek writes dates month first, then day, so 7 November is `1107`.

The same habit shows up on the server later, which has its own companion sheet.

> Question: Kevin's workstation password is written on a sticky note as "this is a secure password but is quite easy 2 remember". Look at the first letters of that sentence. What kind of password is this, and why is writing the reminder next to the machine the real mistake?

### Encoding Is Not Security: Base64 {#base64}

**Base64** rewrites any data as plain printable text so it can travel through email, web pages and config files. It takes three bytes, cuts them into four groups of six bits, and writes each group as one of 64 symbols: `A` to `Z`, `a` to `z`, `0` to `9`, then `+` and `/`. The output uses only those characters, its length is a multiple of four, and it often ends in one or two `=` signs as padding.

A worked example, encoding `Cat`:

```
C        a        t
01000011 01100001 01110100      three bytes, 24 bits
010000 110110 000101 110100     regrouped into four 6-bit pieces
16     54     5      52         as numbers
Q      2      F      0          looked up in the Base64 alphabet
```

So `Cat` becomes `Q2F0`. A short string shows the padding: `1234` encodes to `MTIzNA==`. Anyone who recognises the alphabet can reverse it; there is no key and no secret. In CyberChef the **From Base64** operation does it. On a Linux shell, `base64 -d` does the same.

> Question: You find a note that reads `TWVldCBhdCB0aGUgc2VydmVyIHJvb20=`. Without decoding it, give two reasons you can be confident it is Base64. What single clue tells you it is not a form of encryption?

### Encoding Is Not Security: ROT13 {#rot13}

**ROT13** is a Caesar cipher with a fixed shift of 13. Each letter moves 13 places along the alphabet: `A` becomes `N`, `B` becomes `O`, and so on. Spaces, digits and punctuation are left alone, so word lengths and shape survive. Because 13 is half of 26, applying ROT13 a second time gets you back to the start, so the same operation encodes and decodes.

```
plain   D e r e k   i s   t h e   l e a k
ROT13   Q r e x r   v f   g u r   y r n y
```

So `Derek is the leak` becomes `Qrerx vf gur yrnx`. The giveaway is text that keeps its spacing and word lengths but reads as gibberish, with no `=` padding. In CyberChef, add the **ROT13** operation. On a shell, `tr 'A-Za-z' 'N-ZA-Mn-za-m'` does it.

> Note: How to tell the two apart quickly: letters, digits, `+`, `/` and a trailing `=` means Base64; normal spacing with scrambled letters and no `=` means a shift cipher like ROT13. Agent HaX's field guide covers this (see the decode stage below).

### One Node in a Network {#entropy-network}

The evidence you recover describes ENTROPY as a set of cells that do not know each other, each running its own operation, with a single unknown figure ("The Architect") holding the whole picture. Derek runs one cell. Stopping Operation Shatter stops this attack; it does not end ENTROPY. Keep that in mind when you reach the end: the mission closes one case and opens a larger one.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** last.

> Tip: Before you open any hint, ask yourself three questions. What is this clue made of, and what does its own description say? What shape does the lock or terminal want: a PIN, a word, a flag? And have I actually looked everywhere the last room offered?

### Before the First Lock {#hints-start}

**Where:** reception, at the start. **Goal:** get into the building and the main office.

![Sarah O'Brien at reception, who checks you in and hands over the main office key]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/04-sarah-reception-npc.png)

> Hint: You cannot get far without talking to the person at the desk. Who hands out keys in an office?

<details markdown="1">
<summary>Nudge</summary>

Talk to Sarah at reception. She gives you a visitor badge and the main office key. Both go to your inventory. Then take the key to the locked door to the north.

If you want the lie of the building first, the reception desk has a Building Directory and a sign-in log worth reading.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Talk to Sarah O'Brien at the reception desk== and accept the badge and key.
2. \==action: Walk to the north door and use the **Main Office Key**== to unlock the main office.

</details>

### The IT Room PIN {#hints-it-room}

**Where:** the IT room, east of the main office. **Lock wants:** four digits.

![The IT room keypad before any digits are entered]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/02-it-room-pin-keypad.png)

> Hint: Someone changed the code and left a message about it. Who looks after the IT room, and where would a reminder about a code live?

<details markdown="1">
<summary>Nudge</summary>

The Maintenance Checklist in the main office recycling bin points you at a voicemail. The reception desk phone has an unheard message from Kevin giving the new PIN out loud. Listen to it.

Kevin's out-of-office note, in his office off the west hallway, also has the code written down, if you would rather read it.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the Maintenance Checklist in the main office recycling bin== (it tells you to check the reception phone).
2. \==action: Play the voicemail on the reception desk phone== and note the IT room code.
3. \==action: Enter that code on the IT room keypad==.

</details>

### Meeting Kevin: Tools for the Job {#hints-kevin}

**Where:** the IT room. **Goal:** get the lockpick, the server room keycard and password advice. **Lock wants:** nothing, just the right choices.

![Kevin Park in the IT room, who hands over the lockpick and the server room keycard]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/03-it-room-kevin.png)

> Hint: Kevin is nervous and wants help. Offer to do the audit and see what he gives you.

<details markdown="1">
<summary>Nudge</summary>

Talk to Kevin and take him up on the audit. He offers a lockpick kit and his server room keycard, and a document with instructions for the lockpicks. Take the lockpick: the route to Derek's office needs it. If you only took the keycard, come back and choose **About those lockpicks...**.

Once you hold something from him, end that first chat and talk to him again: **I'd like to give you a preliminary security audit update** starts a short five-question audit. Pick the finding that matches what you have actually seen in the building. How well your answers match decides how much Kevin trusts you, and he will talk about how people here choose passwords once he does.

What Kevin says changes as you find more evidence, so come back to him later.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Talk to Kevin Park== and agree to run the security audit.
2. \==action: Choose **I'll take all of it**==: the lockpick kit, the keycard and the instructions.
3. \==action: Optionally end the chat, talk to him again and give him the preliminary audit update==, then ask him about password security to hear how staff here reuse dates and names.

</details>

### Into Derek's Office {#hints-derek-office}

**Where:** Derek's office, off the east hallway. **Lock:** a key lock on the door. **Two ways in, and both need the lockpick.**

![Derek's office door, with the choice of a key or switching to the lockpick]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/05-dereks-door-lock.png)

> Hint: A locked door with no key nearby has two answers in this building: find a spare key, or pick it. Where does a manager who was escorted out leave her things?

<details markdown="1">
<summary>Nudge: the spare key</summary>

The former manager, Patricia, left her briefcase in her office (off the west hallway). It has no key, so it only opens to the lockpick. Inside are Derek's office key, her investigation notes and the CyberChef workstation, so it is worth opening whichever way you get into Derek's office.

**Learn it:** ==action: Before you pick anything, read the labels on the lock panel== and say which part you are setting, which part is pushing back, and what the shear line is.

</details>

<details markdown="1">
<summary>Nudge: picking the lock</summary>

You do not need the key at all. The lockpick kit from Kevin opens Derek's door directly. The same kit opens Patricia's briefcase. Ask Agent HaX for the lockpicking field guide if you want the technique.

**To learn more in game:** when you pick up the lockpick, Agent HaX offers a guide. Open your phone and choose **[Send me the lockpicking field guide]**. It covers tension, finding the binding pin, and setting pins one at a time.

</details>

<details markdown="1">
<summary>Recipe</summary>

Either route works:

1. \==action: Pick Patricia's briefcase with the lockpick== and take Derek's office key, then use it on the door.
2. \==action: Or select the lockpick and use it on Derek's office door==, working one pin at a time with light tension.

</details>

> Warning: Picking is a feel for light tension, not force. If set pins keep dropping, you are using too little tension; if nothing moves, too much.

### Derek's Computer {#hints-derek-pc}

**Where:** inside Derek's office. **Lock wants:** a password.

![Inside Derek's office, with the computer, filing cabinet and safe in reach]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/06-dereks-office-player.png)

> Hint: Nothing on the screen gives the password away. What does Kevin say Derek uses in all his passwords, and where might someone throw away a card about it?

<details markdown="1">
<summary>Nudge</summary>

Kevin tells you Derek uses his birthday or anniversary in everything. One of the encoded notes on Derek's desk, once decoded (see [The Encoded Notes and CyberChef](#hints-decode)), is a password reminder that names the anniversary. An anniversary card in the break room recycling bin has the date circled, and the card itself says Derek keys dates month first, then day. Those four digits are the password here. This is the lesson of the mission in one object: reuse one memorable secret and it opens everything.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Find the anniversary card in the break room recycling bin== and read the circled date.
2. \==action: Enter it month first, then day,== as the password on Derek's computer.
3. \==action: Read all the files on it==: the framing report, the recovered email, the personal note about his safe, and the contingency plan.

</details>

### The Encoded Notes and CyberChef {#hints-decode}

**Where:** two notes on Derek's desk. **Clue:** one looks like random letters ending in `=`; the other reads as scrambled words.

![The CyberChef workstation with an empty input, ready for an encoded note]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/07-cyberchef-workstation-blank.png)

> Hint: These are not encrypted, only encoded. Look at the shape of each: one is Base64, one is a shift cipher. Both decode in seconds once you know which is which.

<details markdown="1">
<summary>Nudge</summary>

Encoded Note (1) ends in `=` and uses only letters and digits: that is Base64. Encoded Note (2) keeps normal word lengths but the letters are wrong: that is ROT13. You need the CyberChef workstation, a laptop in Patricia's briefcase. Decode each note and act on what it says: one reveals a safe code (and a username for later), the other confirms the computer and cabinet password.

**Learn it:** ==action: Decode the first word of the ROT13 note by hand== by shifting each letter back 13 places, then check it in CyberChef.

**To learn more in game:** once you have found the CyberChef laptop or read an encoded note, Agent HaX offers a decoding guide. Open your phone and choose **[Send me the CyberChef decoding guide]**. It covers telling Base64 from ROT13 and the exact recipe for each.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Take the CyberChef workstation from Patricia's briefcase== (you need the lockpick to open it).
2. \==action: Paste the Base64 note into Input and add **From Base64**==. Read the safe code it reveals.
3. \==action: Clear the recipe, paste the ROT13 note, and add **ROT13**==. Read the reminder it gives.
4. \==action: Use the values in the game== on the matching safe and the computer or cabinet.

</details>

> Warning: Enter the decoded value exactly. Do not tidy the case or add spaces; the lock compares the raw text.

### Derek's Cabinet and Safes {#hints-derek-storage}

**Where:** Derek's filing cabinet and personal safe (in his office), and his safe in the storage closet. **Locks want:** four digits each.

> Hint: You have already met all these codes, or the way to them: the decoded notes, the anniversary date, and a personal note on his computer.

<details markdown="1">
<summary>Nudge</summary>

The filing cabinet uses the anniversary date again. The storage closet safe uses the code from the decoded Base64 note. The personal safe against the back wall uses his birthday: a note in a desktop folder tells you so, and the date is marked on the Break Room Calendar. Key it the same way (month first, then day). Collect the operational documents inside: the casualty projections, the manifesto and the campaign materials are the key physical evidence, and the end credits record whether you secured them.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open the filing cabinet with the anniversary date== and take the three documents. Securing them is optional for finishing the mission, but the debrief and credits count what you took.
2. \==action: Open the storage closet safe with the decoded Base64 code== to get the server address, username and the password list.
3. \==action: Read the personal note on the computer, find Derek's birthday on the Break Room Calendar, then open the personal safe with it== for The Architect's letter.

</details>

### The Server Room {#hints-server-room}

**Where:** south from the IT room. **Lock:** an RFID card reader.

![Arriving at the server room through the IT room door]({{ site.baseurl }}/assets/images/safetynet/m01_first_contact/08-server-room-doorway.png)

> Hint: This door does not take a code. What did Kevin hand you that a card reader would want?

<details markdown="1">
<summary>Nudge</summary>

Use Kevin's server room keycard on the reader. Inside is the IT Audit Station, the workstation for the server work, and the SAFETYNET Drop-Site Terminal. The password list and server details come from Derek's storage safe, so collect them before you start the server work.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Use the **Server Room Keycard** on the RFID reader==.
2. \==action: Approach the IT Audit Station== to begin the technical stage.

</details>

> Note: The server work has its own sheet, so you can play the rest spoiler-free and tackle the box yourself. Open [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/) when you want the hints for getting in, finding the flags and escalating privileges.

### Opening the Archive and Reporting In {#hints-archive}

**Where:** the server room and your phone. **Goal:** unlock the ENTROPY archive and report Operation Shatter.

> Hint: The archive opens with a decryption key from the server work, not a PIN. Submit it where the archive asks.

<details markdown="1">
<summary>Nudge</summary>

Submit the decryption key at the ENTROPY Encrypted Archive to open it. Inside are three documents: the Architect's authorisation, the ENTROPY Network Architecture and the Operation Shatter Target Database. Reading the network architecture is the reveal that ENTROPY is far bigger than Derek. Then open your phone and choose **Shatter is fake emergency alerts to millions. They expect people to die.** in Agent HaX's thread to report it. You must report before she will take your debrief call.

The mission only closes once every server flag is in: the archive key, the two flags you submit at the SAFETYNET Drop-Site Terminal, and the launch code at the end. The companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/), covers finding them.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Submit the decryption key at the ENTROPY archive== and take the three documents.
2. \==action: Read the ENTROPY Network Architecture document== for the full picture.
3. \==action: Open your phone and report Operation Shatter to Agent HaX==.

</details>

> Tip: In a 60-minute class, a natural stopping point is here, once the archive is open and the flags are in. The confrontation and ending are a tidy session on their own.

### The Finale: Confronting Derek and the Launch Device {#hints-finale}

**Where:** the break room, then the launch device. The confrontation only opens once you have read the ENTROPY Network Architecture document. What you choose is your decision, and these hints help you understand what you hold, not pick for you.

> Hint: Derek is in the break room. He will only engage once you have the full picture from the archive. When you talk to him, you are deciding how this ends.

<details markdown="1">
<summary>Nudge: the confrontation</summary>

Talk to Derek in the break room. If you have not read that document, he brushes you off; go back and finish the server work first. If you have already been into the server room, Agent HaX texts you after that first brush-off to say which file he is waiting for. Once you confront him, you can fight him, arrest him, ask him to work with you, expose him publicly or demand his surrender. Each path plays out differently in the room and reaches its own ending. Surrender works whatever you hold; what Derek says as he gives in depends on your evidence, such as the casualty projections and The Architect's letter from his personal safe. The debrief and credits reflect what you did and who you protected along the way.

A fight has a clock on it. If you choose to fight him, or hit him first once you have read the archive, Derek starts typing in his launch code and a **SENDING** bar fills over 60 seconds. Each hit on him stops it for 4 seconds. ==action: Knock him out before the bar fills== and the code never goes in. Have the launch code from the server work ready before you start.

</details>

<details markdown="1">
<summary>Nudge: stopping the attack</summary>

After the confrontation the launch device ends up with you. On most paths Derek hands it over and it goes straight into your inventory; if he goes down in a fight, he drops it on the break room floor, so ==action: pick it up==. It is armed. The launch authorisation code from the server work aborts it. Enter that code and choose to abort, and Operation Shatter is dead. The device also offers a launch option; the game lets you make that choice, and the end credits and debrief record what followed. Launching does not stop the game, but it counts as SAFETYNET failing the operation.

If Derek filled the **SENDING** bar in a fight, a **SHATTER LAUNCH** countdown starts at five minutes. ==action: Deal with Derek, take the device and abort it with the code== before the clock reaches zero. You can also launch at once. The countdown stands still and reads **PAUSED** while you are on the Kali terminal or its VM Controls, the drop-site terminal or the launch device, or in another tab or window, so fetching the code does not cost you time on the clock. It carries on about two seconds after you come back.

If it runs out, the messages go out. That is a failure for SAFETYNET, not a game over: deal with Derek if he is still up, ==action: enter the code on the device anyway== for the prosecution, and report to Agent HaX. The debrief and credits still play.

**To learn more:** the launch code comes from the server work. The companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/), covers that stage if you do not have it yet.

</details>

<details markdown="1">
<summary>Spoiler: the moral threads</summary>

Two decisions run through the mission and show up in the ending:

- **Kevin.** Derek's contingency plan frames Kevin for the breach. Once you have read it, talk to Kevin again: in his conversation you can warn him, leave the evidence for investigators to clear him, or report what the planted files say. Doing nothing is also a choice, and it is settled at the debrief. The forensic details on the planted files (a flagged header mismatch, two sessions at once, a marketing manager filing IT reports) show the frame is Derek's work. Agent HaX will tell you the logs were filed by Derek if you go to accuse Kevin. If you want her view before you decide, choose **Derek's framing Kevin. What do I do?** in her thread; it is there once you have read the contingency plan, until you have asked it or settled Kevin's case.
- **Civilians.** Sarah, Kevin, Maya and the two staff in the main office, Fatima Begum and Graham Whitfield, are not ENTROPY. You can knock Sarah and Kevin out to take their items (and Maya too, though she carries nothing), but the end credits record it, and Maya is the informant whose intelligence you lose if she goes down. Fatima and Graham carry nothing you need, so knocking them out gains you nothing. Agent HaX tells you to stand down, the staff stop using the water cooler, and the end credits list them as bystanders you knocked out.

None of these are scored as right or wrong by the game; they change who is safe at the end.

</details>

After you decide, ==action: finish the launch device==. If you abort, Agent HaX rings you with a short stay-put call (if you have already reported, it offers **Debrief now**); if you launch, she sends a text. You need to have reported Operation Shatter before the debrief (see the archive stage). If you report after using the device, she offers it straight away: choose **I'm ready now.**, or **Give me a minute.** to finish up first. Otherwise ==action: open her thread and choose **Operation Shatter resolved, I'm ready for debrief**== (after a launch the option reads **It went through. I'm ready to report.**). That starts the debrief, and the mission ends when the debrief is over. If you still have optional objectives open, the game first asks whether to end the mission now or keep going; if you keep going, the option stays in her thread.

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the ENTROPY Network Architecture document== from the opened archive, if you have not already. Derek will not engage until you have.
2. \==action: Go to the break room and talk to Derek Lawson==. Choose how to resolve it: fight, arrest, try to recruit him, expose him publicly or demand his surrender. Each hands you the ENTROPY Launch Device (if you knock him out, pick it up from the floor).
3. \==action: Open the launch device== and enter the launch authorisation code from the server work. Choose to abort.
4. \==action: Answer Agent HaX's call or text== once the abort is confirmed. If you have not yet reported Operation Shatter, do that in her thread first.
5. \==action: Choose to head in for the debrief== when you have finished in the office. The credits follow it.

</details>

### What the Tools and Locks Are Telling You {#error-messages}

| You see | It usually means |
| --- | --- |
| "Incorrect" on a PIN or password lock | The value is not exact, or you have the wrong clue for this lock |
| A lock stalls after several tries | You are guessing; work the value out from its clue and wait a moment |
| Maya only offers "Not here. I'll come to your office." | She is away from her office, on a short walk; talk to her again once she is back at her desk |
| Derek brushes you off in the break room | You have not read the ENTROPY Network Architecture document yet; finish the server work first. Once you have been in the server room, Agent HaX texts you what is missing |
| Agent HaX has no debrief option | You have not reported Operation Shatter yet, or have not finished the launch device |
| The mission will not close after the debrief | A server flag is still missing. The ending needs all four: the archive key, the two flags for the SAFETYNET Drop-Site Terminal, and the launch code. Check your objectives |
| CyberChef output is gibberish | You used the wrong recipe: Base64 text through ROT13, or the reverse |
| A decoded value is rejected by a lock | You tidied the case or added a space; re-enter it exactly as decoded |

## Optional Side Content {#optional}

None of these are needed to finish. Each adds evidence or context.

<details markdown="1">
<summary>The main office filing cabinet</summary>

A whiteboard in the main office hints at the code ("think election year"). Opening the cabinet gives you Viral Dynamics's own strategy document, which shows the company's influence business is legal on paper and chilling in practice.

</details>

<details markdown="1">
<summary>Patricia's briefcase: the notes inside</summary>

Besides Derek's office key and the CyberChef workstation, the briefcase holds Patricia's investigation notes, her own note on the encoding methods, and her reconstruction of how ENTROPY infiltrated the company over eighteen months. It is the clearest single account of the back story.

</details>

<details markdown="1">
<summary>Kevin's office</summary>

Kevin's own workstation is in his office off the west hallway, with a sticky note beside the password. His out-of-office note is there too. The files on his machine are part of the frame-up that the moral-threads spoiler describes.

</details>

<details markdown="1">
<summary>Kevin's paper log in the IT room</summary>

Kevin keeps a paper **IT Incident Log** in the IT room, near the IT Monitoring Station. ==action: Take it==: it is his own record of the server room problems he has flagged, and it counts towards the full set of evidence at the debrief. Read it from your inventory whenever you like.

After you have been in the server room, the door log on the IT Monitoring Station is wiped and shows no entries. That is part of the story, not a fault. Kevin's paper log still has the night entries.

</details>

<details markdown="1">
<summary>Maya, the informant</summary>

Maya in her office is the person who tipped off SAFETYNET; the unsent draft of her tip is still open on her monitor. Talking to her fills in Patricia's story and Derek's behaviour, and Agent HaX asks you to protect her identity. Her notes are extra evidence.

Maya is not always at her desk. After your first conversation with her, she may leave her office for a short walk to the water cooler in the main office, and come back. If you find her away from her office, she will not discuss Derek in the open. Choose **Not here. I'll come to your office.**, then talk to her again once she is back at her desk. If she is not there yet, check another room for a minute and return.

</details>

## Try It on the Command Line (Optional) {#command-line}

The server stage already happens on a real shell, and its attack exercises are in the [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/) sheet. These short exercises let you practise the decoding safely on your own machine or a lab VM, with your own data, not anything from the game. Use any current Linux distribution with `base64` and `tr` available.

### Encoding by hand and by tool {#cli-encoding}

\==action: Encode and decode Base64, and run ROT13 both ways==:

```bash
printf 'server room' | base64
printf 'c2VydmVyIHJvb20=' | base64 -d; echo
printf 'Derek is the leak' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
printf 'Qrerx vf gur yrnx' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

> Question: Run the ROT13 command on its own output. Why do you get the original text back? What does that tell you about using ROT13 to protect anything?

## After the Game: Questions and Exercises {#after-the-game}

Work through these after you finish. Use your own run: the server values were generated for you, and your ending may differ from a classmate's.

### 1. Authentication and Weak Secrets {#q-auth}

> Question: List every lock and login you opened in the office. For each, say what the secret was based on (a date, a name, a pattern). Which was the hardest to work out, and why?

> Question: Derek reused one anniversary date for his computer and his filing cabinet, and his birthday for his personal safe. Explain the risk of reusing one memorable secret, using what happened in the game as the example.

> Question: Kevin's "secure but easy to remember" password was an initialism with a digit. Is that a good scheme on its own? What one thing made it insecure here, and how would you fix it without making it unmemorable?

> Action: Write a one-page password policy for a small office that would have stopped the attacks in this mission. Cover what people may not use, how reminders should be stored, and one technical control (such as a lockout or multi-factor authentication). Explain how each rule maps to something you exploited in the game.

### 2. Encoding Versus Encryption {#q-encoding}

> Question: Derek hid notes in Base64 and ROT13. Neither needed a key to read. Explain, to a non-technical colleague, the difference between hiding data and protecting it.

> Question: You decoded a note and the value still failed the lock until you entered it exactly. What does that tell you about how the lock checks the value, and why does the same care matter when you type a password into any login?

> Action: Take a sentence of your own. Encode it in Base64, then run that through ROT13. Swap the result with a classmate and race to recover each other's sentence. Note which clue told you the order to undo them in.

### 3. Attacking the Server {#q-server}

> Question: What made the server attack possible, and what could a defender have changed to stop it? The companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/), has reflection questions on the server work.

### 4. People, Evidence and Choices {#q-choices}

> Question: The evidence on Kevin's computer looked damning, but the forensic markers showed it was planted. What were those markers, and what general lesson do they teach about trusting a log or an email at face value?

> Question: What did you decide to do about Kevin, and what did you know when you decided? If you played it again, would you choose differently?

> Question: You could have knocked out Sarah, Kevin, Maya or the staff in the main office to save time. What did the game record when a civilian went down, and what did you lose if that was Maya? What does that cost model say about real operations?

> Question: The ENTROPY network architecture document showed Derek is one node of many. How did reading that change how you felt about the ending you chose? What does stopping one cell actually achieve?

> Action: Write a short debrief of your own run, as if to Agent HaX. State the ending you reached, who was protected or harmed, what evidence you secured, and one thing you would do differently in a real investigation.

## Further Reading {#further-reading}

- The SAFETYNET field guides handed out in this mission, published online: [Encoding and Decoding with CyberChef](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/encoding-and-decoding-with-cyberchef/) and [Lockpicking](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/lockpicking/).
- The companion [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m01-first-contact-vm-technical-steps/) sheet, for the server work.
- The CyberChef documentation and wiki, and its Magic operation for recognising unknown encodings.
- The Cyber Security Body of Knowledge (CyBOK) chapters on Authentication, Authorisation and Accountability, and on Security Operations and Incident Management (Penetration Testing).
