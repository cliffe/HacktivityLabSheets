---
title: "Brindle Street Payroll: AES Before the Cut-off (Break Escape)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short browser-based escape room about AES modes. Spot which lines of an encrypted pay file leaked under ECB with no key at all, open a pay run with AES in CBC mode and the right IV, and send it again with a fresh IV before the bank's cut-off. All simulated, no virtual machine."
overview: |
  It is Christmas Eve at Brindle Street Payroll, a small bureau that pays the staff of a bakery, a care home and a bus depot. This morning the director, Meera, sent the pay run with her old script. The bank refused it: the script used AES in ECB mode, and three lines of the care home batch gave themselves away. Joan, who runs payroll properly, is at the airport. You are the IT apprentice sent to sort it out.

  The room teaches AES modes by using them. You see why ECB leaks matching records to anyone who holds the file, key or no key. You decrypt in CBC mode and learn what the IV does and why it can sit on an open sheet. You encrypt again with an IV nobody has used, and you decide what happens to a key that has been lying in an open cabinet.

  This sheet gets you started, gives a short route through the room, explains the few ideas you need with made-up examples, and has stage-by-stage hints for when you are stuck, from a gentle nudge up to the full steps. It never prints a line number, key, IV, batch reference or upload check from the room.
tags: ["aes", "ecb", "cbc", "initialisation-vector", "block-cipher-modes", "key-management", "cyberchef", "break-escape", "game-based-learning"]
categories: ["cyber_security_landscape"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "intermediate"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/crypto3_aes_symmetric"
cybok:
  - ka: "AC"
    topic: "Algorithms, Schemes and Protocols"
    keywords: ["ADVANCED ENCRYPTION STANDARD (AES)", "ECB (ELECTRONIC CODE BOOK) BLOCK CIPHER MODE", "CBC (CIPHER BLOCK CHAINING) BLOCK CIPHER MODE", "INITIALISATION VECTOR (IV)"]
  - ka: "AC"
    topic: "Symmetric Cryptography"
    keywords: ["symmetric primitives", "symmetric encryption and authentication"]
  - ka: "AC"
    topic: "Cryptographic Implementation"
    keywords: ["Cryptographic Libraries", "ENCRYPTION - TOOLS", "Hexadecimal Encoding"]
---

## Purpose {#purpose}

By the end of this room you should be able to:

- explain why AES in ECB mode shows which blocks of a file are the same, to anyone who holds the file, with no key
- decrypt and encrypt with AES in CBC mode in CyberChef, and say what the IV does, why it need not be secret and why it must be new each time
- say why a key left lying around, or an old key nobody retired, puts every file made with it at risk, and why encryption alone does not show whether a file was changed

The theory behind AES, padding and the block modes is in the lab [Symmetric Encryption with AES](https://cliffe.github.io/HacktivityLabSheets/labs/cyber_security_landscape/6-symmetric-enc-aes/). Its section on [ECB and CBC](https://cliffe.github.io/HacktivityLabSheets/labs/cyber_security_landscape/6-symmetric-enc-aes/#ecb-and-cbc) goes with this room. You can play the room first and read it after.

## Getting Started {#getting-started}

You are the apprentice from the bureau's IT support firm. The bank has refused today's pay file, and Meera Chandra, the director, wants three things: tell the bank what leaked, get Joan's file open, get it sent. Callum Hughes, the payroll clerk, knows where Joan keeps things. Joan Ellery is at the airport and can only text. You start with a **Crypto Analysis Station** (CyberChef, a free tool for working with data; its window is headed **Crypto Workstation**) and **Your phone**.

1. \==action: Start the Break Escape scenario **Brindle Street Payroll: AES Before the Cut-off**==, and choose an avatar when asked.
2. \==action: Read the mission brief==, then the bank's text on your phone when it arrives.
3. \==action: Talk to Callum== at his desk on the payroll floor. He tells you where the refused file is, and he is your hint line.

A first run takes about 35 to 45 minutes. That is an estimate: it depends on how quickly you get on with CyberChef. Your progress is kept between sessions.

Nothing in the room is timed. Meera and the bank talk about a two o'clock cut-off, but no clock runs out, so take the time you need.

### How to Play {#how-to-play}

Tap or click the floor to walk, and tap or click people, doors and objects to use them. A short strip shows a few of the items you carry, and the **Bag** button opens them all, sorted into tabs. To use one, open it from either and choose an action. Papers you pick up also go into your **Notes**. The **Objectives** list at the top tells you what is still to do. Most tasks can be done in any order. Password boxes have a **Captured passwords** button that lists the ones you have captured so far; it doesn't say which fits unless you turn on **Password hints** in **Menu > Display**.

There are three rooms. You start on the **payroll floor**, with Callum, Joan's PC and Joan's send tool. The door to the north leads to the **records room**. The door on the right, to the east, leads to **Meera's office**, with her PC and the **payment portal laptop** on her desk.

> Tip: To ask Callum for help, tap him from the front of his desk. **I'm stuck.** gives a hint (if more than one step is open he asks which), and each time you ask about the same step you get the next layer. **Something's not working.** helps when CyberChef gives you junk or an error, or a check fails.

<!-- picture: Callum's talk with "I'm stuck." and "Something's not working." among the choices. -->

> Tip: Files and notes in the room have **Copy** buttons. Use them: you never need to type a key, an IV or a whole file by hand.

> Tip: In CyberChef, search for an operation in the **Operations** list, then tap it once to add it, or double-click it with a mouse. Paste into the **Input** box; the result appears in **Output**.

> Tip: On a phone, press and hold in a box to get **Paste**. With a mouse, click in the box and press Ctrl+V. Clear a box before you paste a new value into it: a second paste is added after the first, not in place of it. The bin icon clears Input; for the Key and IV boxes, select all and delete.

## The Route at a Glance {#route}

1. **Payroll floor:** talk to Callum. Read the bank's text and, about a minute in, Joan's texts.
2. **Meera's office:** read the bank's notice and the refused file on Meera's PC. Find the three lines that share an encrypted block, and report them on the incident form on the payment portal laptop.
3. **Meera's office:** Meera wants to send the file again with her old script. Decide what to tell her.
4. **Records room:** take Joan's key printout from the cabinet. **Payroll floor:** take Joan's IV sheet.
5. **Payroll floor:** decrypt the pay file on Joan's PC in CyberChef, and give Joan's send tool the batch reference from its first line.
6. **Meera's office:** encrypt the run again with an IV nobody has used, and pass the upload check on the payment portal laptop.
7. **Meera's office:** decide what happens to Joan's key, then wrap up with Meera.

Steps 2 and 4 can be done in either order. Step 6 opens once step 2 is done.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** or **Steps** last. Callum gives similar hints in game.

> Tip: Before you open any hint, ask yourself three questions. What does this lock want: line numbers, a reference or a check? What do I already hold: a file, a key, an IV? What did the last text or notice tell me?

### Getting Going {#hints-start}

**Goal:** find out what happened and where the refused file is. **Where:** the payroll floor, where you start.

> Hint: Callum and the bank's text between them tell you where to go first.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the bank's text== on your phone. It says how many lines leaked and where to name them.
2. \==action: Tap Callum== from the front of his desk and read his lines to the end.
3. \==action: Go through the door on the right== into Meera's office. Talk to her if you want the story from her side.

</details>

### The Leaked Lines {#hints-leak}

**Clue:** the bank's notice and the refused file, both on **Meera's PC**. **Lock:** the incident form on the **payment portal laptop** on Meera's desk. **Lock wants:** six digits: the three leaked line numbers, two digits each, smallest first.

> Hint: Forget keys for a minute. What could anyone who copied this file see, just by looking at it?

**What ECB leaks.** AES works on 16-byte blocks. In **ECB** mode each block is encrypted on its own with the same key, so the same 16 bytes in always give the same 16 bytes out. If two records are the same, their encrypted blocks are the same, and anyone holding the file can see that. They need no key to see it.

Here is a made-up example. These records, key and output are not in the room. Three 16-character pay records, typed one after another with no spaces between them:

```
Input (Raw):   ROBIN:1500:TAX1AWRENS:1500:TAX1AROBIN:1500:TAX1A
Key (Hex):     2b7e151628aed2a6abf7158809cf4f3c
Mode:          ECB

Output (Hex), split into 32-character blocks:
385d1d81a24337034ecdacd65d61336c   <- ROBIN:1500:TAX1A
cff501d129286090acafd3e90b561870   <- WRENS:1500:TAX1A
385d1d81a24337034ecdacd65d61336c   <- ROBIN:1500:TAX1A again: same block
a254be88e037ddd9d79fb6411c3f9df8   <- padding: the records fill three blocks exactly, so a whole block is added
```

WRENS has the same pay and tax code as ROBIN but a different name, so its block looks nothing like ROBIN's. Change anything inside a block and the whole block changes.

<details markdown="1">
<summary>Nudge</summary>

The refused file has one encrypted block per line, written as 32 hex characters, with the bank's line label at the end. Look for lines whose hex is exactly the same, all 32 characters. You are not decrypting anything here.

You can compare by eye, but on a phone the twelve lines don't all fit on the screen. CyberChef's **Sort** puts matching lines next to each other, and the line labels stay at the end of each line.

**Learn it:** ==action: Paste these four made-up lines into CyberChef's Input and add **Sort**==:

```
7cc281a13465b5e8c9b873f9ea6c0d13  line 01
475b87309723a40456e1005670fe7532  line 02
9d04e1f2b07a6c3358e2a1c4f60b7d19  line 03
475b87309723a40456e1005670fe7532  line 04
```

The two lines with the same block land together at the top of Output, and their labels show they are lines 02 and 04.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open Meera's PC== and read the bank's notice, then open the refused file.
2. \==action: Copy the whole refused file== with its Copy button.
3. \==action: Open your Crypto Analysis Station==, clear Input and paste the file into it.
4. \==action: Search **Sort** and add it==. Leave its delimiter on **Line feed**.
5. \==action: Make Output full size== with the button in its corner, and find the three lines that share the same 32 hex characters.
6. \==action: Read their line labels==, put the three numbers in order, smallest first, two digits each.
7. \==action: Tap the payment portal laptop== on Meera's desk and type the six digits into the incident form. The keypad is headed **Enter PIN**.

</details>

<!-- picture: CyberChef with Sort in the Recipe and the made-up four-line example from the Nudge in Input and Output, matching lines together. Not the room's file. -->

> Warning: Don't try to decrypt the refused file. Joan's key won't open it, because Meera's script used its own old key, built into the script. You don't need that key: the repeats show without one.

### Meera's Script {#hints-resend}

**Where:** Meera's office. **When:** once the incident form is done, close the payment portal laptop if it's still open. Meera then starts a talk with you. **Goal:** settle how the run is sent.

> Hint: What do you know now about how her script encrypts, and what is she proposing to do?

<details markdown="1">
<summary>Nudge</summary>

Ask **Why did it leak?** before you answer her, and set her answer beside what you saw in the refused file.

This is your call. Both answers finish the room, and the room tells you what each one led to. If you choose **Give me a minute.**, she asks again next time you talk to her, and she does nothing in the meantime.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read Meera's lines== when she starts the talk, and ask **Why did it leak?** if you like.
2. \==action: Choose what to tell her==.
3. \==action: Tap the payment portal laptop again== when you need it for a later stage.

</details>

> Question: Meera says her script is quicker than Joan's way and has "never failed before". What does each way of sending cost, and what does each protect against?

### Joan's Key and IV Sheet {#hints-key}

**Clue:** Joan's texts, about a minute after you start; Callum. **Where:** the records room, north of the payroll floor, and Joan's desk on the payroll floor. **Goal:** take Joan's key printout and her IV sheet.

> Hint: Joan keeps her key on paper. She texts you where.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read Joan's texts== on your phone. You can also ask her, or ask Callum **Where does Joan keep her key?**
2. \==action: Go north into the records room== and open the cabinet. Take the key printout.
3. \==action: Take the IV sheet== from Joan's desk on the payroll floor. It goes into your Notes.

</details>

> Note: The IV sheet sits on an open desk, and that is fine. An IV is not a secret. The key printout in an unlocked cabinet is a different matter, and Meera asks you about it at the end.

### Opening Joan's Pay Run {#hints-open}

**Clue:** the pay file on **Joan's PC**, the key printout and the IV sheet. **Tool:** CyberChef on your Crypto Analysis Station. **Lock:** Joan's send tool, beside her PC. **Lock wants:** the batch reference, from the first line of the decrypted run.

> Hint: You have the file, a key and a sheet of IVs. Which row of the sheet goes with this file?

**What CBC and the IV do.** In **CBC** mode each block is mixed with the encrypted block before it, before it is encrypted. The first block has no block before it, so it is mixed with the **IV** (initialisation vector), 16 bytes chosen at random. Decrypting needs the same key and the same IV. The key must stay secret. The IV need not: anyone can see it. It only has to be new and unpredictable each time.

If you decrypt with the right key but the wrong IV, only the first block comes out wrong. Each later block is undone using the encrypted block before it, which is in the file. Here is the made-up example from above, encrypted in CBC with one made-up IV and decrypted with another:

```
Key (Hex):          2b7e151628aed2a6abf7158809cf4f3c
IV used to encrypt: 0f1e2d3c4b5a69788796a5b4c3d2e1f0
IV used to decrypt: a1b2c3d4e5f60718293a4b5c6d7e8f90  (wrong)

Output (Raw), 16 characters at a time:
......_U......_!    <- first block scrambled
WRENS:1500:TAX1A    <- fine
ROBIN:1500:TAX1A    <- fine
```

Characters that can't be printed are shown here as dots. In CyberChef they appear as odd symbols.

<details markdown="1">
<summary>Nudge: which IV</summary>

Joan's last text says the file on her PC is the one she sent to the test gateway yesterday, with the IV she ticked. Find that row on the IV sheet. The unticked row is for later, when you encrypt again. Callum and Joan can both tell you which row goes with this file if you ask.

</details>

<details markdown="1">
<summary>Nudge: the output is nonsense, or an error</summary>

Leave every box in **AES Decrypt** as CyberChef sets it: Key **Hex**, IV **Hex**, Mode **CBC**, Input **Hex**, Output **Raw**. The pay file is already hex, so don't add **From Hex** or anything else before AES Decrypt.

**Unable to decrypt input with these parameters**, or junk all the way through, means the Key box is not on Hex or holds two values, the mode isn't CBC, or only part of the file was copied. **Invalid IV length** means the IV box is empty or short. If only the top line is scrambled and the rest reads fine, the key is right and the IV is wrong.

**Learn it:** ==action: Put AES Decrypt in the Recipe, with the made-up key and the wrong IV above, and paste this made-up file into Input==:

```
ced56f03f3c0176564584359d459f348d8882b3baea304f8043dad8cbe3e2d993077e6cd4f05d12ff22ad584b8bc5414c55f5e87813b88fe2764f780359a1f6a
```

Check that only the first 16 characters of Output are scrambled. Then ==action: paste the IV used to encrypt into the IV box instead== (clear it first) and watch the first record appear.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open Joan's PC== and open the pay file. If the first tap only walks you there, tap again.
2. \==action: Copy the whole pay file== with its Copy button.
3. \==action: Open your Crypto Analysis Station==, clear Input and paste the file. If Sort is still in the Recipe from the last stage, remove it.
4. \==action: Search **AES Decrypt** and add it==.
5. \==action: Copy the key from Joan's key printout== and paste it into the **Key** box. Leave the box on Hex.
6. \==action: Copy the IV from the row Joan ticked for yesterday's test gateway== and paste it into the **IV** box. Leave it on Hex.
7. \==action: Leave Mode on CBC, Input on Hex and Output on Raw==.
8. \==action: Read the first line of Output==. The batch reference is on it.
9. \==action: Tap Joan's send tool== beside her PC and type the batch reference. The box asks for a **Password**.

</details>

<!-- picture: AES Decrypt in CyberChef with its default settings showing (Key Hex, IV Hex, CBC, Input Hex, Output Raw), all boxes empty. No room values. -->

> Warning: Keep AES Decrypt and its result in CyberChef when you are done. The next stage puts AES Encrypt underneath it in the same recipe.

### Sending the Run {#hints-send}

**Clue:** the upload screen on the payment portal laptop, which opens once the leaked lines are reported; the IV sheet. **Tool:** CyberChef. **Lock:** the upload check on the payment portal laptop. **Lock wants:** the first six characters of your newly encrypted run.

> Hint: The bank wants CBC and an IV it has never seen.

**Why the IV must be new.** With the same key, the same IV and the same file, AES gives exactly the same output every time. Here is the made-up example encrypted twice in CBC with the same made-up key:

```
Same IV both times (0f1e2d3c4b5a69788796a5b4c3d2e1f0):
ced56f03f3c0176564584359d459f348 ...   first time
ced56f03f3c0176564584359d459f348 ...   second time: identical

New IV (a1b2c3d4e5f60718293a4b5c6d7e8f90):
ac0b81eec589980a9f6e02cf98768b57 ...   different from the first block on
```

Notice too that under CBC the two ROBIN records no longer give the same block. Reuse an IV and anyone who sees both files can tell they hold the same data. Joan's sheet has one row she never ticked, so nobody has seen a file made with it.

<details markdown="1">
<summary>Nudge</summary>

Encrypt the decrypted run again with the same key and the IV from the one row Joan never ticked. You don't need to copy anything between steps: add **AES Encrypt** under AES Decrypt in the same recipe, and the decrypted run flows straight into it.

If the upload check fails, look at which IV you used. Yesterday's row gives you exactly the file the bank has already seen. Leaving the IV box empty is no way round it: CyberChef stops with **Invalid IV length**.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Keep the recipe from the last stage==: the pay file in Input, AES Decrypt with Joan's key and yesterday's IV.
2. \==action: Search **AES Encrypt** and add it==, so it sits under AES Decrypt.
3. \==action: Paste the same key== into AES Encrypt's **Key** box (Hex).
4. \==action: Copy the IV from the one row Joan never ticked== and paste it into AES Encrypt's **IV** box (Hex).
5. \==action: Leave Mode on CBC, Input on Raw and Output on Hex==.
6. \==action: Read the first six characters of Output==.
7. \==action: Tap the payment portal laptop==, open the upload screen and type those six characters as Output shows them.

</details>

> Warning: The used rows on the IV sheet have Copy buttons too. Check the row before you copy.

### Joan's Key {#hints-key-choice}

**Where:** Meera's office, after the run is sent. **Goal:** decide what happens to Joan's key printout.

> Hint: Meera reminds you there are two keys: the old one built into her script, which the bank still accepts, and Joan's, which has sat on paper in an open cabinet.

<details markdown="1">
<summary>Nudge</summary>

Think about who could have read or copied that printout while it was in the cabinet, and what they could do with a copy. Think too about what it means that the bank still takes files made with the old script's key. All three answers finish the room. Meera's goodbye and the credits tell you what each one leaves behind.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Talk to Meera== and choose **About Joan's key.** if she doesn't raise it herself.
2. \==action: Choose what happens to the printout==. **Give me a minute.** leaves the choice for later.

</details>

> Question: If you shred the printout and ask the bank to retire both keys, what does that cost the bureau tomorrow, and what does it protect?

> Question: If the printout goes in Meera's safe and the key stays in use, what does that cost, and what does it protect?

> Question: If you leave it for Joan, what does that cost, and what does it protect?

### Wrapping Up {#hints-finale}

**Goal:** finish the job. **Where:** Meera's office.

> Hint: Meera tells you when her list is done. Once you wrap up, the job is over.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Choose **No, I'm done. Let's wrap up.**== when Meera asks. Choose **Give me a minute first.** if you want to try the optional experiment below before the end. When you are ready, talk to her again and choose **I'm ready to wrap up.**
2. \==action: Listen to Callum's recap==, choose **So what changes now?**, then after Meera's answer choose **Happy Christmas, Meera.**
3. \==action: Watch the credits==. They list what you did, what your choices led to, and five points worth remembering.

</details>

> Note: If Meera says Joan's send tool still wants the batch reference, go back to [Opening Joan's Pay Run](#hints-open). The job can't close without it.

### Optional: Change One Character {#hints-tamper}

**Where:** the payroll floor, after the run is sent. Callum offers this if you choose **Is there anything else worth seeing?** It earns nothing and is not on the task list.

> Hint: Change one hex character near the start of an encrypted file and decrypt it again. Does CyberChef complain?

<details markdown="1">
<summary>Nudge</summary>

Try it on the made-up example first. Remove **AES Encrypt** from the Recipe if it is still there. Here is the made-up CBC file from above with its second character changed from `e` to `f`, decrypted with the made-up key and the right IV:

```
Original file starts:  ced56f03...
Changed file starts:   cfd56f03...

Output (Raw), 16 characters at a time:
rex..!......'aE.    <- first block garbled
VRENS:1500:TAX1A    <- one character changed: W became V
ROBIN:1500:TAX1A    <- untouched
```

No error at all. CBC keeps the file private, but it can't tell you the file was changed. Someone could alter a figure, and the decrypt would never say so. That is why the bank's receipt mentions a separate signature check.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Remove **AES Encrypt** from the Recipe==, leaving AES Decrypt with Joan's key and yesterday's IV. Clear Input and paste Joan's pay file again.
2. \==action: Change one of the first 32 characters== to a different hex digit, 0 to 9 or a to f.
3. \==action: Look at Output==: no error, the first 16 characters garbled, and one character in the next 16 changed.

</details>

## What the Game Is Telling You {#error-messages}

| Message or symptom | Usual cause |
|---|---|
| "Incorrect PIN" on the incident form | Wrong lines, or the right lines in the wrong order. Two digits each, smallest first. You can reopen the form at once |
| Joan's key won't open the refused file | That file was made with the old key built into Meera's script. You don't need it: compare the lines instead |
| The first line of the decrypted run is scrambled, the rest reads fine | Right key, wrong IV. Use the row Joan ticked for yesterday's test gateway |
| **Unable to decrypt input with these parameters**, or junk all the way through | Key box not on Hex or holding two values, mode not CBC, or only part of the file copied |
| **Invalid IV length** | The IV box is empty or short. Copy one row's IV and paste it |
| The Key or IV box holds more than 32 characters | You pasted a second value after the first. CyberChef uses only the first IV and says nothing; a doubled key gives junk or **Unable to decrypt**. Clear the box, then paste once |
| "Incorrect password" at Joan's send tool | The batch reference was mistyped, or it came from a run decrypted with the wrong IV. Three tries, then reopen it; there is no lockout |
| The upload check fails | The IV was already used (yesterday's row gives the file the bank has already seen), or the run was decrypted with the wrong IV. Use the row Joan never ticked |
| The incident form is accepted, but Meera says nothing | The payment portal laptop is still open. Close it and she starts talking |
| A tap on Joan's PC only walks you there | Tap it again to open it |
| Meera says the job can't close yet | Joan's send tool still wants the batch reference |

## What You Did {#what-you-did}

- **The leaked lines:** ECB encrypts each 16-byte block on its own, so equal records gave equal blocks. You found them with no key, as anyone who copied the file could.
- **Meera's script:** it uses one built-in key in ECB mode, so equal records give equal blocks every time it runs.
- **Joan's pay run:** you decrypted in CBC with the key and the IV that went with the file. A wrong IV spoils only the first block.
- **The upload:** the same key, IV and file always give the same output, so you encrypted with an IV nobody had used.
- **Joan's key:** the IV can sit on an open sheet; the key can't. A key works for anyone who has a copy until it is retired.
- **The optional try:** CBC keeps a file private but does not show that it was changed. That needs a MAC or a signature.

For more on padding and the block modes, read [Symmetric Encryption with AES](https://cliffe.github.io/HacktivityLabSheets/labs/cyber_security_landscape/6-symmetric-enc-aes/#padding-and-block-cipher-modes).
