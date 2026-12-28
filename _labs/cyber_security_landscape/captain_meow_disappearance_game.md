---
title: "Captain Meow Disappearance (Break Escape)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short browser-based escape room about passwords and hashes, with no experience needed. Lift a fingerprint, hash guesses in CyberChef until one matches a leaked MD5 password hash, and use what you find to rescue Captain Meow before the courier collects her. All simulated, no virtual machine."
overview: |
  Captain Meow, your sidekick and the internet's most famous cat, went into Bark & Co. Pet Foods tonight and didn't come out. Professor Bark wanted her for his cat-food advert and you said no. Mrs Moo on reception has rung you: a courier is booked to collect a "parcel" from the server room, and the booking came from her email.

  The room teaches what a hash is by using one. You can't undo a hash, but you can hash a guess and compare it with a leaked one. You see why one changed letter gives a completely different hash, why MD5 with no salt is a poor way to store passwords, and why a password made of things on your desk is easy to guess.

  This sheet gets you started, gives a short route through the room, and has stage-by-stage hints for when you are stuck, from a gentle nudge up to the full steps. It never says which word is the password (it changes from game to game) and prints no code, password or hash from the room.
tags: ["hashing", "md5", "password-storage", "password-cracking", "dictionary-attack", "salting", "cyberchef", "fingerprint-authentication", "break-escape", "game-based-learning"]
categories: ["cyber_security_landscape"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/crypto1_captain_meow"
cybok:
  - ka: "AC"
    topic: "Algorithms, Schemes and Protocols"
    keywords: ["Hash Functions", "MD5 Hash"]
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["Biometric authentication", "Fingerprint authentication"]
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Passwords"]
---

## Purpose {#purpose}

By the end of this room you should be able to:

- explain why a hash can't be undone, and how a password hash is cracked anyway by hashing guesses and comparing
- show that the same input always gives the same hash, and that one changed letter or a capital gives a completely different one
- say why unsalted MD5 is a poor way to store passwords, and why a password made of things you like is easy to guess

## Getting Started {#getting-started}

You are a detective, and Captain Meow is your sidekick. Tonight she went into Bark & Co. Pet Foods and didn't come home. Mrs Moo, the receptionist, is waiting for you in reception. You start with a **Crypto Workstation** (CyberChef, a free tool for working with data), a **Fingerprint Kit** and your phone.

1. \==action: Start the Break Escape scenario **Captain Meow Disappearance**==, and choose an avatar when asked.
2. \==action: Read the mission brief==, then listen to Mrs Moo. She tells you what happened and where to start.
3. \==action: Read her text== on your phone when it arrives. She is also your hint line.

A first run takes about 25 to 40 minutes, so the whole room fits in a 60-minute class. Your progress is kept between sessions.

### How to Play {#how-to-play}

Tap or click the floor to walk, and tap or click people, doors and objects to use them. A short strip shows a few of the items you carry, and the **Bag** button opens them all, sorted into tabs. To use one, open it from either and choose an action. The **Objectives** list at the top tells you what to do next. Password boxes have a **Captured passwords** button that lists the ones you have captured so far; it doesn't say which fits unless you turn on **Password hints** in **Menu > Display**.

The building runs south to north. **Reception** leads north into the **open-plan office**. The open-plan office has two doors on its north side: the left one is **Professor Bark's office**, the right one leads to **Raj's IT office**. The **server room** is north of Raj's office.

> Tip: Talk to Mrs Moo from the front of her desk. A tap on her from behind the back wall only walks you there.

> Tip: To ask Mrs Moo for help, open your phone and choose her messages. **I'm stuck. Any pointers?** gives a hint for the step you are on, **Can you tell me a bit more?** gives the next layer, and **Just tell me what to do.** gives the last one.

![Mrs Moo's messages on the phone: her first hint, with "Can you tell me a bit more?" and "(Close.)" as the replies]({{ site.baseurl }}/assets/images/cyber_security_landscape/captain_meow_disappearance_game/00-mrs-moo-hints.png)

> Tip: In CyberChef, search for an operation in the **Operations** list, then tap it to add it, or double-click it with a mouse. Type in the **Input** box; the answer appears in **Output**.

## The Route at a Glance {#route}

1. **Reception:** talk to Mrs Moo.
2. **Professor Bark's office door** (fingerprint reader): lift Bark's print and present it.
3. **Raj's IT office:** read Raj's notes and the old login list, then hash words from Bark's office in CyberChef until one matches Bark's row.
4. **Bark's laptop**, in his office: type the word that matched.
5. **Server room keypad**, north of Raj's office: type the code from the page open on the laptop.
6. **Server room:** find Captain Meow.
7. **Reception:** answer Mrs Moo's question about her email, then take Captain Meow home.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** or **Steps** last. Mrs Moo gives similar hints by text.

> Tip: Before you open any hint, ask yourself three questions. What does this lock want: a print, a word or a number? Who would have left it, and where? What did the notes nearby tell you?

### Talking to Mrs Moo {#hints-start}

**Goal:** hear Mrs Moo's story to the end. **Where:** reception, where you start.

> Hint: Let her finish. The next task appears once she has told you everything.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Tap Mrs Moo== from the front of her desk and read her lines to the end.
2. \==action: Read the courier's reply on her computer== if you want the detail. It has no code on it.
3. \==action: Check your Objectives==: **Get into Professor Bark's office** and **Match Bark's password hash** are now open. You can start with either.

</details>

> Warning: If you close the chat early, the tasks don't appear. Talk to her again and choose **What happened tonight?**

### Professor Bark's Office Door {#hints-office}

**Clue:** what Mrs Moo told you, and something of Bark's in the open-plan office. **Lock:** the fingerprint reader on the left-hand north door of the open-plan office. **Lock wants:** Bark's fingerprint.

> Hint: The door only opens to Bark's thumb. Where would he have left a print tonight?

<details markdown="1">
<summary>Nudge</summary>

Prints stay on smooth things people hold. Look on the desks in the open-plan office for something with Bark's name on it. Your fingerprint kit walks you through each step on screen: find the print, choose a powder, dust it, lift it and compare it.

When you sweep the torch, the print is the dotted patch. Hold the light over the middle of it: near the edge you get "Nothing there".

![The Fingerprint kit's Find step, with the torch held over a dotted oval patch and fine ridges showing in its light]({{ site.baseurl }}/assets/images/cyber_security_landscape/captain_meow_disappearance_game/01-torch-on-print.png)

**Learn it:** ==action: read the percentage on your lift== in the kit's last steps: it is never a perfect copy of the finger. A fingerprint reader takes a close match, because no two scans of a finger are ever exactly the same. Keep that in mind for the next stage, where only an exact match will do.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Find Bark's mug== on a desk in the open-plan office and tap it.
2. \==action: Choose **Dust for prints** and follow the kit's steps== to find, dust and lift the print, then **Log the print**.
3. \==action: Tap the left-hand north door== of the open-plan office and present the print you lifted.

</details>

### Matching Bark's Password Hash {#hints-hash}

**Clue:** **Raj's audit memo**, the sticky note on his **Old PC** and the **Old staff logins (MD5)** list, all in Raj's IT office; and the things in Bark's office. **Tool:** CyberChef on your Crypto Workstation. **Lock wants:** a word whose MD5 hash is exactly Bark's row.

> Hint: You can't turn a hash back into the password. What can you do with a guess?

**What a hash is.** A hash turns any text into a fixed-length value. MD5 always gives 32 characters, whether you type one letter or a whole sentence. There is no key and no way back from a hash to the text. You can hash a guess and compare, though: the same text gives the same hash every time, so if your guess makes the same hash as the stored one, your guess is the password.

Here is a made-up example. These words are not in the room.

```
Text                                        MD5
Turnip                                      043a46a48c1f62dd647c5b570c01fb4c
turnip                                      4886d623909345e6c2a038419fb9ded2
Turnips                                     ec00fa5ea4b44d960fed3ee80069f2c8
Turnip soup with crusty bread and butter    a2f04bf8da1683f4c576c61ef8bd33e2
```

One capital or one extra letter, and the whole hash changes. The long sentence still gives 32 characters.

<details markdown="1">
<summary>Nudge: what to hash</summary>

Raj's audit memo says Bark uses names written on things in his own office: one word, spelled as it is there. Go back into his office and read everything with writing on it, the pictures on the walls as well as the things on his desk. Some of them carry more than one name; hash each word on its own.

This is why a password made of things you like is easy to guess. Anyone who has seen your desk, your photos or your social media has a short list of likely words, and a short list is enough.

</details>

<details markdown="1">
<summary>Nudge: using CyberChef</summary>

Use CyberChef on your **Crypto Workstation**, not a copy opened in a new browser tab: the workstation is on the office network, so its checks go into Raj's audit log, and that log is what ticks the task.

Search for **MD5** in Operations and tap it to add it, or double-click it with a mouse. Type one word in Input. Compare the Output with Bark's row (**pbark**) in the login list. A miss normally gives no message, just a different hash. When you get it right, a **Crypto Workstation** message says "Match. That's pbark's row. Logged for the audit."

**Learn it:** ==action: Type `Turnip` into Input with MD5 in the Recipe== and check the Output against the table above. Then ==action: change the T to a small t== and watch the whole Output change.

![CyberChef in the Crypto Workstation, with MD5 in the Recipe, the made-up word Turnip in Input and its 32-character hash in Output]({{ site.baseurl }}/assets/images/cyber_security_landscape/captain_meow_disappearance_game/02-cyberchef-md5-turnip.png)

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read Raj's audit memo, the sticky note on his Old PC and the Old staff logins (MD5) list== in Raj's IT office.
2. \==action: Make a list of every name written on something in Bark's office==, one word per line, spelled with its capitals exactly as shown.
3. \==action: Open your Crypto Workstation==, search **MD5** and add it.
4. \==action: Type one word from your list into Input==, with no space or new line after it.
5. \==action: Compare the Output with Bark's row==. If it differs, clear Input and try the next word.
6. When the message says "Match. That's pbark's row.", \==action: note that word==. It is Bark's password.

</details>

**Why MD5 is a poor way to store passwords.** You just cracked a password without breaking anything. MD5 is very fast, so a computer can try billions of guesses a second against a stolen list, with no login screen to slow it down. Nothing random (a **salt**) was mixed in, so the hashes of common words are already in public lookup tables. MD5 is also broken in other ways and should not be used for security at all. Passwords should be stored with a slow hash made for the job, such as Argon2id, scrypt or bcrypt, with a different random salt for each account.

> Warning: Type each word exactly as it is written, capital first. If you get "No match. Capitals count: one changed letter gives a completely different hash. Type it exactly as written.", you have the right word in the wrong case. That message only shows once.

> Note: An empty Input still shows a hash: MD5 of nothing is `d41d8cd98f00b204e9800998ecf8427e`. If you see that, your Input box is empty.

### Bark's Laptop {#hints-laptop}

**Clue:** the word that matched Bark's row. **Lock:** the laptop on Bark's desk. **Lock wants:** his password.

> Hint: The laptop's login is pbark, the same name as the row you matched.

<details markdown="1">
<summary>Nudge</summary>

The laptop gives you three tries, then locks you out for five minutes. Do the hash check first and you need only one try. If you got into the laptop by guessing, you still need to match the hash on your Crypto Workstation: Raj needs that proof, and the task won't tick without it.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Tap the laptop== on Bark's desk.
2. \==action: Type the word that matched==, exactly as you hashed it, capital first.
3. \==action: Open the page that is still on the screen== and read it to the end. Scroll down, or add it to your Notepad to see all of it.

</details>

### The Server Room Keypad {#hints-server}

**Clue:** what you found on Bark's laptop. **Lock:** the keypad on the north door of Raj's IT office. **Lock wants:** a code.

> Hint: The courier needs a way into the server room. Who gave them one?

<details markdown="1">
<summary>Steps</summary>

1. \==action: Read the courier booking page== on Bark's laptop. It gives the door code.
2. \==action: Type that code at the server room keypad==.

</details>

### Finding Captain Meow {#hints-cat}

**Where:** the server room.

> Hint: Look between the racks.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Find **Captain Meow's carrier**== among the racks and tap it to take it.
2. \==action: Read your Objectives==: **Ask Mrs Moo how Bark used her email** and **Take Captain Meow home** are next.

</details>

### Mrs Moo's Email {#hints-email}

**Clue:** the **Old staff logins (MD5)** list. **Where:** reception. **Goal:** tell Mrs Moo how Bark sent the courier booking from her email.

> Hint: Look at Raj's list again, not only Bark's row.

<details markdown="1">
<summary>Nudge</summary>

With no salt, the same password always gives the same hash. So if two rows in a leaked list are the same, those two people have the same password, and anyone with the list can see it without cracking anything.

A wrong answer costs nothing. Mrs Moo explains why it doesn't fit and asks again.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Find the row in the list that matches Bark's==, character for character, and read whose it is.
2. \==action: Take Captain Meow back to Mrs Moo== at reception and talk to her.
3. \==action: Choose **Here she is. Cold, cross and safe.**== and answer her questions with what that row tells you.
4. \==action: Answer **So what do I do about it?**== You can also leave this one for later.

</details>

### Taking Captain Meow Home {#hints-finale}

**Goal:** finish the night. **Where:** reception.

> Hint: Mrs Moo asks if you are ready to go. Once you say yes, the night is over.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Choose **Yes. Time to take her home.**== when she asks. If you don't see the question, choose **Let's get her home.** first. **Not yet.** leaves the choice open for later.
2. \==action: Read her last line==, then watch the credits, which list what you did.

</details>

> Note: If you match Bark's row only after the laptop is open, Mrs Moo still asks you to do it before you leave. Raj needs the proof.

## What the Game Is Telling You {#error-messages}

| Message or symptom | Usual cause |
|---|---|
| The fingerprint kit's torch says "Nothing there" | The light is near the print, not on it. Centre it on the dotted patch |
| A hash in Output, but no message | Your guess is wrong. Misses are silent; try the next word |
| "No match. Capitals count: one changed letter gives a completely different hash. Type it exactly as written." | Right word, wrong capitals |
| A hash in Output before you have typed anything | Input is empty. That is the hash of nothing |
| You pasted Bark's hash into Input and Mrs Moo texts you | A hash can't be decoded. Hash guesses instead |
| You matched the row in a new browser tab and the task didn't tick | Only the Crypto Workstation writes to the audit log. Do the check there |
| "Incorrect password. 2 attempts remaining." at the laptop | Wrong word, or an extra space |
| "Incorrect password. Passwords are case-sensitive. 2 attempts remaining." | Right word, wrong capitals |
| The laptop is locked for five minutes | Three wrong tries. Match the hash first, then come back |
| The courier booking page stops mid-sentence | Scroll down, or add it to your Notepad |
| "Find Captain Meow first. Then we'll work out how he did it." when you ask Mrs Moo about the courier booking | Rescue the cat, then ask again |
| A tap on Mrs Moo only walks you | You are behind the reception wall. Go round to the front of her desk |

## What You Did {#what-you-did}

- **Bark's office:** you lifted a latent print and presented it. The reader took a close match; fingerprint readers always do.
- **The hash:** you hashed guesses with MD5 and compared them with a stolen hash. Only the exact word, capitals and all, gives the same hash.
- **The guesses:** the password was a word from Bark's own office. Things you like make short, easy word lists.
- **The laptop and the keypad:** one cracked password opened the next two locks.
- **Mrs Moo's email:** two identical rows meant two identical passwords, because the list had no salt.
- **The fix:** store passwords with a unique salt and a slow hash such as Argon2id or bcrypt, and use long passwords nobody could guess from your desk.
