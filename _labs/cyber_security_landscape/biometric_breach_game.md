---
title: "Biometric Breach (Break Escape)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "Play a browser-based investigation at a research facility where fingerprint readers guard the way in: lift prints with a forensics kit, match them to staff cards, read worn keys on a keypad, follow the logs to an insider, and recover a stolen prototype before it leaves the building. Learn how fingerprint authentication and physical access controls fail, and how to defend them. All simulated, no virtual machine."
overview: |
  It is 03:50 at a biometrics research facility. The Project Sentinel prototype has gone from the Director's cabinet, and the night guard, Sarah Mensah, thinks it is still in the building. Its doors are locked with fingerprint readers, keys and a keypad. You have a forensics kit that lifts prints and holds the staff enrolment cards, a lockpick, and a phone with Sarah's number in it.

  The lab teaches fingerprint authentication from the attacker's side and the defender's side: why a reader checks a print and not a person, how a latent print is found, developed, lifted and compared, why the quality of a copy matters, what a change to a reader's enrolment means, and how worn keys on a keypad shrink a code. Along the way you read access logs and key registers to work out who the insider is. Every weakness you use is paired with the control that would have stopped it.

  This sheet gets you started, explains the ideas behind each lock with small worked examples you can check by hand, and has stage-by-stage hints for when you are stuck, from a gentle nudge up to the full steps. Codes and keys are not printed: the point is to find them in the game.
tags: ["biometrics", "fingerprint-authentication", "fingerprint-forensics", "latent-prints", "presentation-attack", "liveness-detection", "enrolment", "physical-security", "keypad-residue", "pin-codes", "lockpicking", "key-control", "insider-threat", "incident-response", "break-escape", "game-based-learning"]
categories: ["cyber_security_landscape"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "intermediate"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/biometric_breach"
cybok:
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["Biometric authentication", "Fingerprint analysis", "Identity verification"]
  - ka: "F"
    topic: "Artifact Analysis"
    keywords: ["Digital forensics", "Evidence collection", "Fingerprint forensics", "Fingerprint lifting"]
  - ka: "SOIM"
    topic: "Security Operations & Incident Management"
    keywords: ["Incident response", "Security monitoring", "Access control investigation"]
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Physical security bypass"]
  - ka: "CPS"
    topic: "Physical Security"
    keywords: ["Lockpicking", "Physical access control", "Lock bypass", "Keypad residue"]
---

## Purpose {#purpose}

By the end of this lab you should be able to:

- explain why a fingerprint reader can be fooled by a copied print, and what liveness detection and a second factor add
- describe the steps of lifting a latent print (find, powder, dust, lift, compare) and why the powder and a light touch change the quality of the lift
- classify a fingerprint as a loop, a whorl or an arch, and explain why the class alone cannot tell two people apart
- explain what a match threshold is, and why a higher-security reader asks for a cleaner print
- work out how much a keypad's worn keys and a partial written code reduce the number of codes left to try
- read an access log and a key register as evidence, and say why a change to a reader's enrolment is a security event
- propose controls for each weakness the mission uses: enrolment auditing, key control, keypad hygiene and layered authentication

## How to Use This Sheet {#how-to-use}

Play the mission first and come back here when you want to. The [Concepts](#concepts) section explains the idea behind each lock; you can read it before you play or when you reach each one. The [hints](#hints) are layered: read the visible hint, go back to the game and try, and open **Nudge** only if you are still stuck. Open **Steps** last.

The codes and keys in the game are not printed anywhere on this sheet. Where a stage needs a code, the hints show you how to work it out.

## Getting Started {#getting-started}

You are an investigator called in at 03:50. Project Sentinel, a prototype fingerprint scanner, has gone from the Director's cabinet. The night guard, Sarah Mensah, rang it in and is watching the loading-dock gate, the only way to get it out of the building. You start in reception with a **Fingerprint Kit**, a **Lockpick** and your **Phone**.

1. \==action: Start the Break Escape scenario **Biometric Breach**==, and choose an avatar when asked.
2. \==action: Read the two texts from Sarah== on your phone when they arrive.
3. \==action: Look around reception== before you touch a door: read the notices on the wall and the desk, and examine the reception computer and the nameplate.
4. \==action: Open your phone and message Sarah whenever you are unsure==. "I'm stuck." gives you a hint for the stage you are on, one layer at a time.

A first run takes about 40 to 60 minutes; the fingerprint kit takes a few tries to get the hang of. In a 60-minute class, a good stopping point is once you are inside the Storage Closet. Your progress is kept between sessions.

### How to Play {#how-to-play}

You move with the arrow keys or by clicking. Click objects, doors and readers to interact with them. Items you pick up go into your inventory: a short strip shows a few, and the **Bag** button opens them all, sorted into tabs. Open an item from either and choose an action. The **Objectives** panel lists your open tasks.

The building runs south to north. **Reception** leads to the **Main Office**. North of the Main Office are the **Biometrics Lab** and the **Analysis Lab**. The **Director's Office** is beyond the Biometrics Lab, with the **Storage Closet** beyond that. The **Server Room** is beyond the Analysis Lab. The **Facility Map** in reception shows the same layout.

> Tip: When you click something that carries a fingerprint, your kit opens on it. Choose **Dust for prints** to lift the print, or **Use normally** to use the object as you normally would (read it, open it, present a print to it). You will need **Use normally** on objects that both carry a print and are locked.

> Tip: Click the **Fingerprint Kit** in your inventory to see every print you have lifted, with its quality and whether you have identified it. **Search Room for Fingerprints** lights up the surfaces in the room worth dusting.

> Tip: A locked fingerprint door or safe shows you your lifted prints. Pick one to present. The reader tells you whether it was accepted, too poor a copy, or someone else's print, and how good a copy it needed.

### Warm-up: name a pattern {#warm-up}

Before you dust anything, look at your own fingertips. Press a fingertip on a cold glass or a phone screen and look at the mark at an angle under a light. Find the **core** (the centre of the pattern) and any **deltas** (small triangles where ridges flowing three ways meet). Count the deltas. One delta means a loop, two mean a whorl, none means an arch. Check your answer against the table in [Fingerprint patterns](#patterns). Most people have more than one pattern across their ten fingers.

## Concepts {#concepts}

You do not need to read all of this before you play. The examples use made-up values so you can follow the reasoning without it giving anything away in the game.

### What a fingerprint reader checks {#readers}

A fingerprint reader stores a **template** of each enrolled person's print: the pattern and the positions of ridge endings and splits. When a finger touches the glass, the reader builds a template from what it sees and scores how closely it matches. If the score is over the reader's **threshold**, the door opens.

The reader checks the print. It does not know whose hand it is on. A print copied from a surface the person touched, made into a mould and pressed on the glass, can be enough. In 2013 the Chaos Computer Club unlocked an iPhone 5s Touch ID with a fingerprint photographed from a glass surface. This is called a **presentation attack**.

The defences:

- **Liveness detection** checks for signs of a living finger: pulse, skin conductivity, sweat pores, or how the skin deforms under pressure.
- **A second factor** (a PIN, a card) means a copied print alone opens nothing.
- **Supervision**: a reader at a staffed desk, or watched by a camera, is harder to fool than one in an empty corridor at night.

A fingerprint is also not a secret. You leave it on everything you touch, and unlike a password you cannot change it once it is copied.

> Question: A password that leaks can be changed. What can an organisation do when an employee's fingerprint has been copied, and what does that tell you about where fingerprints belong in an authentication design?

### Latent prints and how to lift them {#lifting}

A **latent print** is the invisible mark left by sweat and skin oils. Your kit lifts one in five steps, the same order a crime scene examiner uses:

| Step | What you do | What goes wrong |
|---|---|---|
| Find | Sweep a torch low across the surface; the residue catches the light | A straight reflection is not a print; look for a patch of curved ridges |
| Powder | Pick a powder that contrasts with the surface | The wrong powder still works, but the lift is fainter |
| Dust | Brush lightly over the print until enough ridge detail shows | Over-brushing fills the furrows between ridges and blurs the detail |
| Lift | Press tape over the print, rub the bubbles out, peel and mount it | Bubbles leave gaps in the lift |
| Compare | Name the pattern, then match it to a reference card | Matching on pattern alone can pick the wrong person |

The kit offers three powders. Read each jar's label and the surface line at the top of the kit:

| Surface | Powder |
|---|---|
| Pale, smooth (a mug, a glazed tile) | Black granular |
| Dark or shiny (a computer, a screen) | Silver (aluminium) |
| Textured plastic | Magnetic black, with the wand |

Go by the surface line at the top of the kit, not by what you think the object is made of.

The kit scores each lift as a percentage. The score rises with how clear the ridges are, how well the powder contrasts with the surface, and how well the tape was pressed down. Here is a made-up worked example, using the kit's own sum: quality = 0.25 + 0.75 x clarity x contrast x tape.

```
Clean dusting, right powder, tape pressed flat:
  0.25 + 0.75 x 0.80 x 1.00 x 1.00 = 0.85   (85%, Excellent)

Same dusting, wrong powder (contrast 0.85):
  0.25 + 0.75 x 0.80 x 0.85 x 1.00 = 0.76   (76%, Good)
```

The kit shows "Lift would score about ...%" while you dust, so you can stop at the right moment. If a lift is not good enough, click the surface again and choose **Dust again**: the kit keeps your best lift.

**Learn it:** ==action: Work out the second line of the example yourself== before you trust it, then use the same sum to say why changing only the powder can drop a lift below a reader that needs 80%.

### Fingerprint patterns {#patterns}

Every print falls into one of three classes:

| Pattern | What the ridges do | Deltas | How common |
|---|---|---|---|
| Loop | Enter and leave on the same side | 1 | About 60 to 65% |
| Whorl | Circle round a centre | 2 | About 30 to 35% |
| Arch | Rise like a hill and run out the other side | 0 | About 5% |

The class narrows down whose print it could be. It cannot prove it: two people with loops share the same class. Examiners then compare **minutiae**, the points where a ridge ends or splits, and judge the whole comparison. In England and Wales the old fixed standard of 16 matching points was dropped in 2001.

In the kit's compare step you name the pattern first, then pick the reference card that matches. On the harder surfaces in this mission, one of the wrong cards has the same pattern as your lift, so you have to compare the marked ridge endings and splits, not just the shape.

> Question: Only about 5% of prints are arches. If a lift is an arch and two of the four suspects have arches, how much has the pattern alone told you?

### Thresholds and enrolment {#thresholds}

Each reader has a **match threshold**: the share of ridge detail it needs to see. A low threshold lets more people in by mistake (false accepts). A high one turns away more real staff with a dry or smudged finger (false rejects). Readers guarding more valuable things set the bar higher. In this mission, the readers further into the building ask for a cleaner copy than the first door does. When a reader refuses a lift as a partial read, it tells you the percentage it needed.

**Enrolment** is the step where a person's template is stored in the reader. Whoever controls enrolment controls who the reader lets in. An admin account that changes the enrolled print on a safe in the middle of the night does not need to fool the reader at all: it rewrites the list. That makes enrolment changes some of the most important events to log, alert on and review.

> Question: Who should be able to change a reader's enrolment, and what should happen automatically when they do?

### Keypads and worn keys {#keypads}

A keypad used every day for months picks up grease and wear on the keys of its code. Dust it and only those keys show residue. That tells you **which digits** the code uses, but not their order.

The numbers show why this matters. A made-up five-digit code with every digit different:

```
No information:                    10 x 10 x 10 x 10 x 10 = 100,000 codes
Dust shows the 5 digits used:      5 x 4 x 3 x 2 x 1      = 120 codes
Plus a card with 3 places filled:  2 x 1                  = 2 codes
```

Worked example (made up, not the game's code): a card reads `3 _ 8 _ 1`, and dusting shows the keys 1, 3, 4, 6 and 8 are worn. The digits not on the card are 4 and 6. They fill the two gaps in one of two orders: `34861` or `36841`.

Keypads usually lock you out after a few wrong tries, so narrowing the list down first matters. The defences are to clean or replace keypads, change codes, use scrambling keypads that move the digits about, and never write a code down, even part of one.

**Learn it:** ==action: Count how many codes would be left== if the card had only one place filled instead of three.

### Key control {#key-control}

The mission has two kinds of mechanical lock. Some take a key or a lockpick. Some have no keyway a pick can work, so only the right key opens them. The weak point then is not the lock but where its keys are kept. A spare key in a safe is only as safe as the safe, and a key register only helps if someone reads it.

> Question: Several people hold keys to a sensitive room. How would you know whose key was used, and when?

### Insider threat and reading the logs {#insider}

The building records a lot: a security log of unusual access, a reader enrolment log, a key register, camera logins and maintenance records. On its own each line looks ordinary. Put side by side, the times and names tell one story. Investigators build a **timeline**: list every timed event, sort it, and look for a person or account that keeps turning up just before something goes wrong. A clean background check does not rule anyone out; past links, access beyond what the job needs and unusual hours are what to look for.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Steps** last. Sarah gives similar hints on your phone if you message her "I'm stuck.".

> Tip: Before you open any hint, ask yourself three questions. Whose print, key or code does this lock want? Where in the building would that person have left it? And what did the lock's own description and the nearby notes tell you?

### The Main Office Door {#hints-stage-1}

**Clue:** the notices and nameplate in reception. **Lock:** the fingerprint reader on the Main Office door, north of reception. **Lock wants:** one person's fingerprint.

> Hint: The notices in reception say whose print the first door takes. Where would that person's fingers have been tonight?

<details markdown="1">
<summary>Nudge</summary>

Read the **Biometric Security Notice**: it names the person this door is enrolled to. The **Desk Nameplate** confirms who works at the reception desk. People leave prints on the things they type on.

**Learn it:** ==action: Before you pick a powder, read the surface line at the top of the kit== and match it to the table in [Latent prints and how to lift them](#lifting).

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Click the **Reception Computer**== and choose **Dust for prints**.
2. \==action: Find the print with the torch==, choose the powder for a dark shiny surface, dust lightly, lift and mount it.
3. \==action: Name the pattern and match the card== named on the Biometric Security Notice.
4. \==action: Click the Main Office door== and present that lift.

</details>

> Warning: If the reader says "No match", you lifted the right surface but presented a different lift, or matched the wrong card. Check the lift's name in your kit.

### The Biometrics Lab Door {#hints-stage-2}

**Clue:** the **Team Information** sheet in the Main Office. **Lock:** the reader on the Biometrics Lab door. **Lock wants:** a researcher's print, and a cleaner lift than the first door.

> Hint: Who is allowed through the lab door, and which of them was working at a computer in this office?

<details markdown="1">
<summary>Nudge</summary>

The **Team Information** sheet says the lab door is for research staff, and lists who that is. One computer in the Main Office was being used by a researcher. Its keyboard carries more than one person's print, and on the compare step one wrong card has the same pattern as yours. Look past the pattern to the marked ridge endings and splits.

If the reader says "Partial read", the lift was the right person but not clean enough. Dust the surface again with a lighter touch, or with the right powder.

**Learn it:** ==action: Before you choose a card, count the deltas on your lift== and say which class it is.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read **Team Information**== to see who counts as research staff.
2. \==action: Dust the **Lab Computer**== and lift the print.
3. \==action: Match it carefully== against the researcher's card, using the minutiae.
4. \==action: Present it at the Biometrics Lab door==. If it is a partial read, dust again for a cleaner lift.

</details>

### The Director's Office {#hints-stage-3}

**Clue:** something in the Main Office. **Lock:** the Director's Office door, north of the Biometrics Lab. **Lock wants:** a key, or a picked lock.

> Hint: This door has a keyhole, not a reader.

<details markdown="1">
<summary>Nudge</summary>

There is a spare key for this door lying in the Main Office; its tag says which door it is for. If you would rather practise, the lock can also be picked with your **Lockpick**. Read the **Access Log** and the **Fingerprint Comparison Report** in the Biometrics Lab on your way through: they matter later.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Pick up the **Director's Office Key**== in the Main Office.
2. \==action: Use it on the Director's Office door==, or pick the lock.

</details>

### The Storage Closet Keypad {#hints-stage-4}

**Clue:** the **Director's Emergency Card**, in the Director's Office. **Lock:** the keypad on the Storage Closet door, north of the Director's Office. **Lock wants:** a code, every digit different.

> Hint: The card has gaps, and the keypad has been used many times. What could each tell you that the other cannot?

<details markdown="1">
<summary>Nudge</summary>

The card gives some of the digits in their places, with two torn out. The keypad shows a **DUST KEYPAD** button because you carry the kit. Dusting greys out every key the code does not use. The two worn digits that are not on the card go in the two gaps, in one of two orders.

**Learn it:** ==action: Write the card out with blanks, list the dusted digits, and cross off the ones the card already has==, as in the worked example in [Keypads and worn keys](#keypads).

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the **Director's Emergency Card**==.
2. \==action: Open the closet keypad and press **DUST KEYPAD**==.
3. \==action: Put the two worn digits not on the card into the two gaps== and try that code.
4. If it is refused, \==action: swap the two digits round== and try again.

</details>

> Warning: The keypad only allows a few wrong tries. Work the code out on paper before you type.

### The Wall Safe {#hints-stage-5}

**Clue:** the **Scribbled Note** in the Storage Closet. **Lock:** the **Wall Safe**, a fingerprint safe. **Lock wants:** one person's print, and a clean copy.

> Hint: The note says whose print this safe was set to. Where would that person's finger have been most recently?

<details markdown="1">
<summary>Nudge: getting the print</summary>

A reader keeps a trace of the last finger pressed on its glass. The safe's own sensor carries the print you need, alongside other people's. Dust the safe, and on the compare step take care: there are more cards than usual and one wrong card shares the pattern. This safe needs a clean copy; if the lift is below its threshold, dust again.

**Learn it:** ==action: Look at the quality of your lift in the kit== and compare it with the percentage the reader asks for.

</details>

<details markdown="1">
<summary>Nudge: the safe keeps opening the kit</summary>

The Wall Safe both carries a print and takes one, so clicking it opens your kit. Choose **Use normally** to reach the reader instead, then present the lift you took from the sensor glass.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the **Scribbled Note**==.
2. \==action: Click the **Wall Safe**, choose **Dust for prints**==, and lift the print from the sensor. The kit's surface line says pale and glossy here, so use black.
3. \==action: Match it to the card of the person the clues point to==.
4. \==action: Click the Wall Safe again, choose **Use normally**==, and present that lift (if the reader opens straight away, just present the lift).
5. \==action: Take what is inside==, including the **Cabinet Key** and the **Escape Plan**.

</details>

> Warning: The safe's sensor glass carries more than one person's print. If the reader says "No match", you matched the wrong card. If it says "Partial read", the copy needs to be cleaner.

### The Director's Cabinet {#hints-stage-6}

**Clue:** what you took from the Wall Safe. **Lock:** the **Secure Cabinet Safe** in the Director's Office. **Lock wants:** its own key; it cannot be picked.

> Hint: Someone signed the cabinet key out tonight and locked it away.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Take the **Cabinet Key** from the Wall Safe==.
2. \==action: Use it on the **Secure Cabinet Safe**== in the Director's Office.
3. \==action: Take the contents and read the **Empty Prototype Case**== and **Project Investors**.

</details>

### The Server Room {#hints-stage-7}

**Clue:** the **Security Tablet** in the Main Office. **Lock:** the Server Room door, north of the Analysis Lab. **Lock wants:** its own key; it cannot be picked.

> Hint: The tablet says the server room door is back on an ordinary key, and where the spare is kept.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Take the **Server Room Key** from the Director's cabinet==.
2. \==action: Walk to the Analysis Lab==, through the Main Office, past the **Fingerprint Analysis Station**.
3. \==action: Use the key on the Server Room door==.

</details>

### Finding the Prototype {#hints-stage-8}

**Clue:** the **Empty Prototype Case**. **Lock:** something in the Server Room. **Lock wants:** a print you already hold.

> Hint: The empty case records where the tracker last pinged. Which room has the thing it describes?

<details markdown="1">
<summary>Nudge</summary>

The case says the tracker last pinged beside a piece of equipment fitted on a certain date. The **Maintenance Log** in the Analysis Lab says what was fitted on that date and where. In that room, look for something that has no business being there, next to that equipment.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the **Maintenance Log**== and match its date to the case.
2. \==action: Find the **Suspicious Case**== beside the **Cooling Unit** in the Server Room.
3. \==action: Present the lift you used on the Wall Safe==.
4. \==action: Take both the **Project Sentinel Prototype** and the **Copied Research Data**==. Read the **Buyer Details** too.

</details>

> Warning: The objective needs both items. If you take only the prototype, open the case again for the data.

### Getting Out {#hints-finale}

**Goal:** carry both items out of the server room.

> Hint: Walk out the way you came in, then check your phone.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Step out of the Server Room into the Analysis Lab== with both items.
2. \==action: Read Sarah's message==, which opens by itself. Reply and read her answer, then close the phone. The credits follow a few seconds later. If you closed it early, open her messages and finish the conversation.

</details>

## What the Game Is Telling You {#error-messages}

| Message or symptom | Usual cause |
|---|---|
| "No match. This reader is enrolled to someone else." | Wrong person's print. Identify the lift against the cards, or lift a different surface |
| "Partial read. This reader needs ...%" | Right person, poor copy. Dust again with a lighter touch or the right powder |
| "This reader needs a fingerprint. You haven't lifted any prints yet." | Lift a print first |
| Clicking the Wall Safe opens the fingerprint kit | The safe carries a print too. Choose **Use normally** to reach its reader |
| "This lock has no keyway a pick can work" | This lock needs its own key; look for where it is kept |
| "Dust shows the code uses: ... It does not show the order." | You have the digits; the order comes from another clue |
| Lift button locked at a percentage | Brush more of the print before lifting |
| "Powder is building up ... blur the lines" | You are over-brushing. Use Puff, then brush lightly |

## Optional Side Content {#optional}

<details markdown="1">
<summary>Who did it? (spoiler)</summary>

The mission names the insider at the end, but you can work it out first. Build a timeline from the **Security Log**, the **Access Log**, the **Security Camera Log** (the camera log is inside the Secure Data Safe in the Server Room), the **Fingerprint Comparison Report**, **Project Investors** and the **Director's Calendar**. Ask: whose account changed the data safe's enrolment, who signed the cabinet key out, whose credentials deleted the camera footage, and who had a past link to an investor.

</details>

<details markdown="1">
<summary>The Secure Data Safe (spoiler)</summary>

The Server Room also holds a **Secure Data Safe**. Its screen says its enrolment changed in the night. The same print that opens the Suspicious Case opens it, and inside are the original research archive and the camera log. It is not needed to finish, but it shows what an enrolment change does: the safe now lets in the person who changed it, and not the staff it was meant for.

</details>

<details markdown="1">
<summary>The Server Terminal</summary>

The Server Room also has a **Server Terminal**. It is not needed to finish.

</details>

<details markdown="1">
<summary>The Fingerprint Analysis Station</summary>

The workstation in the Analysis Lab shows the prints you have collected, with their quality and pattern. Use it to check which lifts you have before you go into the Server Room.

</details>

## After the Game: Questions and Exercises {#after-the-game}

### 1. Fingerprints as Authentication {#q-fingerprints}

> Question: Every door you opened with a print, you opened without the person being there. Which single control would have stopped you at the most doors, and what would it cost the staff each day?

> Question: The readers further into the building wanted a cleaner print. Why does raising the threshold not stop a presentation attack, and what does it change?

> Action: Write a one-page recommendation for the facility on its fingerprint readers: where to keep them, where to add a second factor, and where to add liveness detection. Justify each choice.

### 2. Enrolment and Insider Access {#q-enrolment}

> Question: An admin account changed the enrolled print on the data safe at 02:16. What would a good alert on that event have looked like, and who should have received it?

> Question: The insider passed every background check. What controls would limit the harm a trusted person can do, without treating everyone as a suspect?

> Action: Build the timeline of the night from the logs you found, as a table of time, event, source and person or account. Mark the first point at which an alert could have stopped the theft.

### 3. Physical Controls {#q-physical}

> Question: The closet keypad gave away its digits through wear, and the emergency card gave away most of their order. Which of the two was the bigger mistake, and why?

> Question: The server room key and the cabinet key were each kept inside another locked thing. What is good and bad about chaining keys this way?

> Action: Draw the chain of locks you went through, from reception to the Suspicious Case. For each link, write the weakness you used and one control that would have broken the chain there.

## Further Reading {#further-reading}

- Chaos Computer Club, "Chaos Computer Club breaks Apple TouchID" (2013).
- ISO/IEC 30107-3, *Biometric presentation attack detection: testing and reporting*.
- NCSC, "Biometrics" guidance in the *Device Security Guidance*.
- CyBOK Authentication, Authorisation and Accountability Knowledge Area; CyBOK Forensics Knowledge Area.
- Forensic Science Regulator, *Fingerprint Comparison* codes of practice (England and Wales).
