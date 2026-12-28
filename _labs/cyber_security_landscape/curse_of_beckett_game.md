---
title: "The Curse of Beckett (Break Escape)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short browser-based escape room about public-key cryptography, with no experience needed. Agree a shared key with Diffie-Hellman, lock a number with an RSA public key, read a message with a leaked private key, pick the real signature out of copies, and split a small RSA key into its primes to open the Mayor's safe. All simulated, no virtual machine."
overview: |
  You are locked in Beckett Town Hall. Tim and Julie, the council's two clerks, have cursed the town: while the hall stays locked, the villagers outside turn into llamas, and so will you. Mayor McFluffins is stuck in the square and can only text. Tim and Julie locked everything with keys they were careless with. Get to the Mayor's safe and read the counter-curse.

  The room teaches public-key cryptography by using it. Two people agree a shared key without ever sending it. A public key locks things and checks signatures, so it can go anywhere; a private key unlocks and signs, so it must never leave its owner. You see what happens when a private key is written down, why a copied signature fails, and why a public key is only safe while nobody can split it into its primes.

  This sheet gets you started, gives a short route through the room, and has stage-by-stage hints for when you are stuck, from a gentle nudge up to the full steps. Every number and key in the room changes from game to game, so the sheet uses made-up examples and prints no code, key or signature from the room.
tags: ["public-key-cryptography", "rsa", "diffie-hellman", "key-exchange", "digital-signatures", "private-keys", "factoring", "cyberchef", "break-escape", "game-based-learning"]
categories: ["cyber_security_landscape"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/crypto2_rsa_asymmetric"
cybok:
  - ka: "AC"
    topic: "Algorithms, Schemes and Protocols"
    keywords: ["CRYPTOGRAPHY - ASYMMETRIC - RSA", "DIFFIE-HELLMAN ALGORITHM"]
  - ka: "AC"
    topic: "Public-Key Cryptography"
    keywords: ["public-key encryption", "public-key signatures", "RSA MODULUS", "RSA PROBLEM"]
  - ka: "AC"
    topic: "Key Management"
    keywords: ["key generation"]
---

## Purpose {#purpose}

By the end of this room you should be able to:

- explain how two people agree a shared key in the open, and why someone listening can't work it out when the numbers are large
- say which key locks a message and which reads it, which key makes a signature and which checks it, and why a signature only fits the exact words that were signed
- show why a private key left lying about, or a public key small enough to split into its primes, undoes everything else

## Getting Started {#getting-started}

You are locked inside Beckett Town Hall. Tim and Julie, the council's two clerks, have put a curse on Beckett, and Mayor McFluffins is stuck outside in the square, texting you. You start with a **Crypto Analysis Station** (a laptop running CyberChef, a free tool for working with data; its window is headed **Crypto Workstation**) and your phone. A phone calculator, or pen and paper, helps with the sums.

1. \==action: Start the Break Escape scenario **The Curse of Beckett**==, and choose an avatar when asked.
2. \==action: Read the mission brief==, then open your phone and read the Mayor's texts. He tells you where to start.
3. \==action: Check your Objectives== at the top of the screen. Each task appears when the one before it is done.

A first run takes about 30 to 40 minutes, so the whole room fits in a 60-minute class. Your progress is kept between sessions.

### How to Play {#how-to-play}

Tap or click the floor to walk, and tap or click doors and objects to use them. A short strip shows a few of the items you carry, and the **Bag** button opens them all, sorted into tabs. To use one, open it from either and choose an action. Notes and files you open are saved to your **Notepad**, so you can read a number again while a keypad is open. Password boxes have a **Captured passwords** button that lists the ones you have captured so far; it doesn't say which fits unless you turn on **Password hints** in **Menu > Display**.

The hall has five rooms, and you open them in this order: the **foyer**, where you start, then the **office**, the **server room**, the **closet** and the **Mayor's office**. Each door opens with something you found or worked out in the room before it.

> Tip: To ask Mayor McFluffins for help, open your phone and choose his messages. He offers a hint for the step you are on (for example **I'm stuck on the briefcase.**). **Still stuck. How do I work it out?** gives the next layer, and **Just tell me what to do.** gives the last one. He explains the method and never gives you the answer.

![The Mayor's messages on the phone, with the choice I'm stuck on the briefcase under them]({{ site.baseurl }}/assets/images/cyber_security_landscape/curse_of_beckett_game/00-mayor-hints.png)

> Tip: In CyberChef, search for the operation, then tap it to add it, or double-click it with a mouse. Paste into the **Input** box; the answer appears in **Output**.

> Tip: The room writes "the remainder after dividing by" as **MOD**, and "to the power of" as **^**. Every remainder sum on a phone calculator works the same way. Work out the product, divide it by the number you are taking the remainder by, keep only the whole number, multiply that back, and take it away from the product. For example, the remainder of 1331 divided by 203: 1331 ÷ 203 = 6.55..., keep 6, 6 × 203 = 1218, and 1331 − 1218 = **113**.

## The Route at a Glance {#route}

1. **Foyer, Tim's briefcase:** work out the shared key Tim and Julie agreed. Inside is the office key.
2. **Office, server room keypad:** lock the Mayor's staff number with the door's public key.
3. **Server room, Julie's message:** read it in CyberChef with Tim's private key. It holds the closet code.
4. **Closet, key cabinet:** check three signatures in CyberChef against the Mayor's public key. The real one opens the cabinet, which holds the key to the Mayor's office.
5. **Mayor's office, the Mayor's safe:** split the door's public key into its two primes, rebuild its private key, and unlock a value. The safe holds the counter-curse.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** or **Steps** last. Mayor McFluffins gives similar hints by text.

> Tip: Before you open any hint, ask yourself three questions. What does this lock want: a number, a code or some letters? Whose key would open it, and is that key public or private? What did the file or note beside it say?

### Before the First Lock {#hints-start}

**Goal:** find what you need in the foyer. **Where:** the foyer, where you start.

> Hint: The Mayor tells you whose desk to look at first. Tim writes everything down.

![The foyer: two desks on each side, the briefcase by the bookcase at the back, and Julie's postcard on the board to its right]({{ site.baseurl }}/assets/images/cyber_security_landscape/curse_of_beckett_game/01-foyer.png)

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the Mayor's texts== on your phone to the end.
2. \==action: Find Tim's desk==: the one on the right with a note on it. Read the sticky note.
3. \==action: Tap Tim's computer== and open both files: **Town key exchange (Diffie-Hellman)** and **Chat with Julie**.
4. \==action: Find Julie's postcard==, pinned to the board at the back of the foyer, and read it.
5. \==action: Tap the briefcase== to see what it wants.

</details>

> Warning: Many things in the foyer are only scenery, and a tap on them just walks you there. If nothing opens, it is not a clue.

### Tim's Briefcase {#hints-briefcase}

**Clue:** Tim's sticky note, Julie's postcard and the two files on Tim's computer. **Lock:** the briefcase in the foyer. **Lock wants:** a number, the shared key.

> Hint: Tim and Julie both made the same key without ever sending it to each other. The chat on Tim's computer says how.

**Agreeing a key in the open (Diffie-Hellman).** Two people agree a prime *p* and a number *g* in public. Each picks a private number and keeps it. Each works out a public number, *g* to the power of their private number, remainder after dividing by *p*, and sends it openly. Then each takes the *other* person's public number to the power of their *own* private number, remainder by *p*. Both get the same answer: the shared key. Nobody ever sent it.

Here is a made-up example with numbers that are not in the room: *p* = 19 and *g* = 2. Ana's private number is 5 and Ben's is 7.

```
Ana's public number:  2^5 remainder 19  = 13      (sent openly)
Ben's public number:  2^7 remainder 19  = 14      (sent openly)

Ana works out Ben's public number to the power 5, one multiply at a time:
  14
  14 x 14 = 196   remainder 19 =  6
   6 x 14 =  84   remainder 19 =  8
   8 x 14 = 112   remainder 19 = 17
  17 x 14 = 238   remainder 19 = 10    <- shared key

Ben works out Ana's public number to the power 7 the same way, and also gets 10.
```

Someone listening hears 19, 2, 13 and 14. To get the shared key they need a private number, so they have to work out which power of 2 gives 13. With numbers this small you can just try every power. Real key exchange uses numbers hundreds of digits long (or elliptic curves), and no known method finds the power in any sensible time.

<details markdown="1">
<summary>Nudge</summary>

You are doing Tim's half of the sum, using Tim's private number. The chat says the shared key is "your private number on my public key, same sum". So you need two things: someone's **public** number and someone else's **private** number. One is on a postcard that anyone could read; the other is on a note that should never have been written.

Work it one multiply at a time and take the remainder after each multiply, as in the example. That keeps every number small enough for a phone calculator.

**Learn it:** ==action: Work out 13 to the power 7, remainder 19, by hand== (Ben's side of the example) and check that you also get 10.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Find *p* on Tim's computer==, in the key exchange file.
2. \==action: Write down Julie's public number== from her postcard, and Tim's private number from his sticky note.
3. Start with Julie's public number. \==action: Multiply your answer by Julie's number again, then take the remainder by *p*==.
4. \==action: Repeat step 3== until you have used Julie's number as many times as Tim's private number says. (If his number were 5, you would use Julie's number 5 times in all: the start plus four multiplies.)
5. \==action: Type the last remainder into the briefcase==.

</details>

> Warning: Take the remainder after every multiply, not only at the end. Use the numbers the right way round: Julie's number is the one you multiply by, and Tim's number says how many times.

### The Server Room Keypad {#hints-keypad}

**Clue:** the brass plate in the office, near the server room door, and the Mayor's old staff badge, in a desk drawer in the office. **Lock:** the keypad on the server room door. **Lock wants:** a number, the staff number locked with the door's public key.

> Hint: The plate tells you what the door wants: the Mayor's staff number, locked with the door's public key.

**Public and private keys.** In RSA, everyone has two keys. The **public key** is two numbers, *n* and *e*. It can go anywhere, because all it does is lock messages for its owner (and check its owner's signatures). The **private key** is a number *d* that goes with the same *n*. It unlocks those messages (and makes signatures), so it must never leave its owner. To lock a number *m*: *m* to the power *e*, remainder by *n*. To unlock: the locked number to the power *d*, remainder by *n*.

Anyone can lock a number with a public key. That is what it is for. Only the private key's holder can unlock it.

A made-up example (not the room's key): *n* = 203, *e* = 5. Lock the number 11:

```
  11
  11 x 11 =  121   remainder 203 = 121
 121 x 11 = 1331   remainder 203 = 113
 113 x 11 = 1243   remainder 203 =  25
  25 x 11 =  275   remainder 203 =  72    <- 11 locked with (203, 5)
```

<details markdown="1">
<summary>Nudge</summary>

You need a number to lock, and the Mayor's texts tell you which: his staff number, from his old badge in a desk drawer in the office. Then it is the same "multiply, take the remainder, repeat" as the briefcase, this time by *n*, using the staff number *e* times.

Opening the keypad hides the plate. Open the plate first so it is in your Notepad, or write *n* and *e* down.

**Learn it:** ==action: Lock the number 10 with the example key (203, 5) by hand==. You should get 124.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the brass plate== and note *n* and *e*.
2. \==action: Read the Mayor's badge== and note his staff number.
3. Start with the staff number. \==action: Multiply your answer by the staff number again, then take the remainder by *n*==.
4. \==action: Repeat step 3== until you have used the staff number *e* times.
5. \==action: Type the last remainder into the server room keypad==.

</details>

> Note: Read the keypad fitter's card in the server room afterwards. This plain kind of RSA always locks the same number the same way, so anyone with the plate could lock every staff number in turn and see which one you typed. Real RSA mixes random **padding** into every message before locking it, which stops that.

### Julie's Message {#hints-julie}

**Clue:** Julie's message, on the computer on the middle desk in the server room, and Tim's private key. **Tool:** CyberChef on your Crypto Analysis Station. **Lock:** the closet door. **Lock wants:** a code, which is in the message.

> Hint: Julie locked the message with Tim's public key. So what reads it?

**Why a written-down private key undoes everything.** Julie did her part right: she only needed Tim's public key, which anyone may have. Reading the message needs Tim's private key, and that is the one thing that must stay secret. Tim wrote his down, in two parts. Anyone who finds it can read every message ever sent to him, and the maths can't help. Look at the laminated **KEY POLICY** card on the server room wall.

These keys are far too big for a hand sum: CyberChef does the work.

<details markdown="1">
<summary>Nudge: finding the message and the key</summary>

Open Julie's message on the computer on the middle desk. Its window tells you who it is for, which key locked it, its format and its scheme. Then look around the server room for what Tim left behind. His key comes in two parts, and CyberChef needs the whole key.

</details>

<details markdown="1">
<summary>Nudge: using CyberChef</summary>

The message is in **Base64**, a way of writing binary data as letters and digits, so CyberChef first has to turn it back into raw bytes. Then the RSA operation that reads a locked message with a private key does the rest. The message's own window names the scheme; CyberChef's default for that operation already matches it.

Use the **Copy** button on each file in the game, then paste into CyberChef.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open your Crypto Analysis Station==.
2. \==action: Add **From Base64**==, then \==action: add **RSA Decrypt**== below it.
3. \==action: Copy Julie's message== with its Copy button and paste it into **Input**.
4. \==action: Delete everything already in the **RSA Private Key** box==.
5. \==action: Copy part 1 of Tim's key and paste it into the box==, then \==action: copy part 2 and paste it straight after part 1==. Both parts are on the server room wall, next to the policy card.
6. \==action: Leave the other settings alone== and read the code in **Output**.
7. \==action: Type that code into the closet door's keypad==.

</details>

> Warning: If the key box holds only part of Tim's key, CyberChef shows the error **Invalid PEM formatted message**. The key isn't whole yet. On a phone held sideways, fold **From Base64** (the small ^ on it) to see RSA Decrypt's key box.

### The Key Cabinet {#hints-cabinet}

**Clue:** the framed notice, the separate sheet with the order's signed words, the Mayor's public key on the closet computer, and signature slips A, B and C. **Tool:** CyberChef on your Crypto Analysis Station. **Lock:** the key cabinet in the closet. **Lock wants:** the first four characters of the real signature, in lower case.

> Hint: Only one slip was made for this order. Tim copied the others from the Mayor's old notices. The Mayor's public key can tell them apart.

**What a signature proves.** To sign, the signer hashes the exact words and transforms the hash with their **private** key. To check, anyone takes the signature, the words and the signer's **public** key: if the signature fits those words under that key, only the private key's holder could have made it, and the words haven't changed since. A real signature copied from a different message fails, because it was made for other words.

A made-up example with the toy key from earlier, (*n* = 203, *e* = 5), whose private number is *d* = 101. Say the hash of some words is 17. The owner signs: 17 to the power 101, remainder 203, gives 75. Anyone checks with the public key: 75 to the power 5, remainder 203.

```
  75
  75 x 75 = 5625   remainder 203 = 144
 144 x 75 = 10800  remainder 203 =  41
  41 x 75 = 3075   remainder 203 =  30
  30 x 75 = 2250   remainder 203 =  17    <- matches the hash: the signature checks out
```

If the words had been different, their hash would not be 17, and 75 would fail. Real signatures do the same with much bigger keys and a hash such as SHA-256.

<details markdown="1">
<summary>Nudge: which bits go where</summary>

You need four things: a slip (the signature), the Mayor's public key, the exact words that were signed and the right hash. The signed words are on their own sheet, separate from the framed notice; the framed notice says which hash was used. Copy each with the game's Copy button so not a character changes.

The slips are written in **hex**, so CyberChef first turns them back into raw bytes, then the RSA operation that checks a signature with a public key does the rest.

</details>

<details markdown="1">
<summary>Nudge: every slip fails</summary>

CyberChef's RSA Verify starts with **Message Digest Algorithm** set to SHA-1. These signatures were made with SHA-256, as the framed notice says, so with SHA-1 every slip says **Verification Failure**, including the real one. Change the setting.

![CyberChef in the game with From Hex folded, RSA Verify below it and Message Digest Algorithm set to SHA-256, before any key, message or signature is pasted in]({{ site.baseurl }}/assets/images/cyber_security_landscape/curse_of_beckett_game/02-cyberchef-rsa-verify.png)

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open your Crypto Analysis Station==, in the game. A check done in a new browser tab doesn't count for the cabinet.
2. \==action: Add **From Hex**==, then \==action: add **RSA Verify**== below it.
3. \==action: Delete everything already in the **RSA Public Key** box==, then \==action: copy the Mayor's public key== from the closet computer and paste it in.
4. \==action: Copy the signed words== from their sheet and paste them into **Message**.
5. \==action: Set **Message Digest Algorithm** to **SHA-256**==.
6. \==action: Copy slip A into **Input**== and read **Output**. Then try slip B, then slip C.
7. When the output says **Verified OK**, \==action: type the first four characters of that slip into the key cabinet==, in lower case.
8. \==action: Take the key from the cabinet== and use it on the Mayor's office door.

</details>

> Warning: The cabinet won't take anything until a check has passed in your station. Tapping it before then shows "First check the signatures in CyberChef on your laptop, inside the game." Guessing the three slips' first characters gets you nowhere.

> Tip: Stopping point for a 60-minute class: once the Mayor's office door is open, the last stage is hand sums only and can be finished next time. Your progress is kept.

### The Mayor's Safe {#hints-safe}

**Clue:** the safe terminal beside the safe, and the Worked Example paper on the Mayor's desk. **Lock:** the Mayor's safe. **Lock wants:** a code: the door's private number *d*, then a value unlocked with it, typed one after the other with no spaces.

> Hint: The terminal shows the server room door's public key again, and one value locked with it. You need the private key. It is built from the two primes inside *n*.

**Why small RSA keys break.** *n* is two primes multiplied together. Anyone who knows those two primes can work out the private number *d*, so a public key is only safe while nobody can split *n*. A two-digit *n* splits in a minute by trying small primes. Real RSA uses an *n* of 2048 bits or more, over 600 digits, and nobody knows how to split one of those in a lifetime.

The method, with the made-up key (*n* = 203, *e* = 5):

```
1. Split n: try 2, 3, 5, 7 ... until one goes in exactly.
     203 / 2, / 3, / 5 leave remainders;  203 / 7 = 29 exactly.   p = 7, q = 29

2. phi = (p - 1) x (q - 1) = 6 x 28 = 168

3. d = (phi + 1) / e  if that is a whole number; if not, try (2 x phi + 1) / e,
   then (3 x phi + 1) / e, and so on.
     169 / 5 = 33.8     no
     337 / 5 = 67.4     no
     505 / 5 = 101      yes,  d = 101

4. Unlock 72 (the number locked earlier): 72 to the power 101, remainder 203.
   Write 101 as powers of 2:  101 = 64 + 32 + 4 + 1
   Square again and again, remainder 203 each time:
     72^1  =  72
     72^2  = 109
     72^4  = 107
     72^8  =  81
     72^16 =  65
     72^32 = 165
     72^64 =  23
   Multiply the ones you need, remainder 203 each time:
     23 x 165 = 3795   remainder 203 = 141
    141 x 107 = 15087  remainder 203 =  65
     65 x  72 = 4680   remainder 203 =  11    <- back to 11
```

Squaring again and again like this is how real RSA software raises numbers to huge powers.

<details markdown="1">
<summary>Nudge</summary>

Read the terminal first, then the Worked Example on the desk. It walks through the same steps with a different key: split *n*, then phi, then *d*, then unlock the value by repeated squaring.

The safe's keypad shows how many digits it wants, for *d* and the unlocked value together. If your answer doesn't fill it exactly, check your working.

**Learn it:** ==action: Check your *d*==: *e* × *d* should leave a remainder of 1 when divided by phi. In the example, 5 × 101 = 505, and 505 = 3 × 168 + 1.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Note *n*, *e* and the locked value== from the safe terminal (scroll down if it says MORE BELOW).
2. \==action: Split *n*==: divide by 2, 3, 5, 7 and upwards until one goes in exactly. That prime and the answer are *p* and *q*.
3. \==action: Work out phi==: (*p* − 1) × (*q* − 1).
4. \==action: Work out *d*==: divide phi + 1 by *e*. Not a whole number? Try 2 × phi + 1, then 3 × phi + 1, and so on.
5. \==action: Write *d* as a sum of powers of 2== (1, 2, 4, 8, 16 and so on).
6. \==action: Square the locked value again and again==, remainder by *n* each time, up to the biggest power in your sum.
7. \==action: Multiply together the results for the powers in your sum==, remainder by *n* each time.
8. \==action: Type *d*, then that last remainder, into the safe==, with no spaces.

</details>

> Warning: The order matters: *d* first, then the unlocked value. And don't lock the value again with *e* by mistake: that gives a different number, not the one you want.

### The Counter-Curse {#hints-finale}

**Goal:** finish the night. **Where:** the Mayor's office.

> Hint: The note in the safe is the counter-curse, and the Mayor sends one last text. The credits start by themselves once you have closed both.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Take and read the note== in the safe.
2. \==action: Read the Mayor's last text== on your phone.
3. \==action: Close the note, the safe and the phone==, then wait a few seconds.
4. \==action: Watch the credits==, which list what you did.

</details>

## What the Game Is Telling You {#error-messages}

| Message or symptom | Usual cause |
|---|---|
| A tap only walks you somewhere | That object is scenery. Look for the ones the Mayor or a note names |
| A keypad says **Incorrect PIN** and how many attempts remain | A slip in a hand sum. Check you took the remainder after every multiply |
| A keypad says it **Needs** a number of digits | Your entry is too short. At the safe, type *d* and then the unlocked value |
| CyberChef shows **Invalid PEM formatted message** | The key in the box isn't whole yet. See the Recipe for Julie's message |
| You can't see RSA Decrypt's or RSA Verify's boxes on a phone | Fold the operation above it with its small ^ |
| Every slip says **Verification Failure** | Message Digest Algorithm is still SHA-1. Set it to SHA-256 |
| One slip says **Verified OK** | That is the real signature. Its first four characters open the cabinet |
| "First check the signatures in CyberChef on your laptop, inside the game." | No check has passed in your station yet, or you checked in a new tab |
| The cabinet says **Incorrect password** | Those aren't the first four characters of the slip that passed |
| It adds **Passwords are case-sensitive** | You typed capitals. Use lower case |
| The plate isn't on screen while the keypad is open | Open the plate first so it is in your Notepad |
| A new task appears and the total goes up | Tasks show one at a time. There are five in all |

## What You Did {#what-you-did}

- **The briefcase:** you built the shared key from Tim's private number and Julie's public one, as Diffie-Hellman does. Nobody ever sent it.
- **The server room door:** you locked a number with the door's public key. Anyone can; only the private key unlocks it. Real RSA adds random padding.
- **Julie's message:** you read it with Tim's private key, because he wrote it down. A leaked private key reads everything.
- **The key cabinet:** you checked three signatures with nothing but the Mayor's public key. A copied signature fails, because it only fits the words it was made for.
- **The safe:** you split a small *n* into its primes and rebuilt the private key. That is why real keys are 2048 bits or more.
- **The lesson:** a public key can go anywhere. A private key never leaves its owner.
