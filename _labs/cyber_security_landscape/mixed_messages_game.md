---
title: "Mixed Messages (Break Escape)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A short browser-based escape room about encoding, encryption and hashing, with no experience needed. A private message turns up on a university's anonymous confessions page. Use CyberChef to read Base64 and hex that anyone can undo, see what a key changes, and test whether a hashed poster ID really hides who posted. Then decide what happens next. All simulated, no virtual machine."
overview: |
  It's Thursday evening and you are running the Digital Help drop-in in the School of Computing common room. Leah Costa, a second-year, comes in upset. A line she wrote in the Year 2 group chat, in the "secret code" she shares with her friend Sam, is up on the course's anonymous Confessions page. She thinks Sam posted it.

  The room teaches one idea by doing it: scrambled is not the same as secret. Encoding, such as Base64 or hex, only changes how text is written, so anyone can undo it without a key. Encryption needs the key. A hash can't be undone, but anyone can hash a guess and compare, so a hash of a username doesn't hide who you are.

  This sheet gets you started, gives a short route through the room, and has stage-by-stage hints for when you are stuck, from a gentle nudge up to the full steps. It never prints a code, password, key or decoded message from the room, and it never says who posted.
tags: ["encoding", "base64", "hex", "encryption", "aes", "hashing", "md5", "anonymity", "cyberchef", "break-escape", "game-based-learning"]
categories: ["cyber_security_landscape"]
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/crypto4_encoding_encryption"
cybok:
  - ka: "AC"
    topic: "Algorithms, Schemes and Protocols"
    keywords: ["Encoding vs Cryptography", "Advanced Encryption Standard (AES)", "Hash functions"]
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Privacy"]
---

## Purpose {#purpose}

By the end of this room you should be able to:

- tell encoding, encryption and hashing apart by what each one needs to be undone
- decode Base64 and hex in CyberChef, undo layers from the outside in, and decrypt AES when you are given the key and settings
- explain why a hash of something guessable, such as a username, can be matched by anyone with a list of guesses

## Getting Started {#getting-started}

You are a third-year Cyber Security student running the weekly Digital Help drop-in. Leah Costa is waiting at the drop-in table, and the post she is upset about is on the big **Confessions** screen on the wall. You start with a laptop that runs **CyberChef** (a free tool for working with data) and **your phone**.

1. \==action: Start the Break Escape scenario **Mixed Messages**==, and choose an avatar when asked.
2. \==action: Read the mission brief==, then tap Leah and listen to her.
3. \==action: Open your **Notes**== when she hands you the chat. That is where her screenshot goes.

A first run takes about 35 minutes, a little longer on a phone, so the whole room fits in a 60-minute class. Your progress is kept between sessions.

### How to Play {#how-to-play}

Tap or click the floor to walk, and tap or click people, doors and objects to use them. A short strip shows a few of the items you carry, and the **Bag** button opens them all, sorted into tabs. To use one, open it from either and choose an action. The **Objectives** list tells you what to do next. Password boxes have a **Captured passwords** button that lists the ones you have captured so far; it doesn't say which fits unless you turn on **Password hints** in **Menu > Display**.

The building runs south to north. The **foyer** is south of the **common room**, where you start. North of the common room is a corridor, and **Lab 3** is at its north end.

![The common room seen from above: Leah and the player stand by a table with a laptop on it. The Objectives list is at the top left, and the bar along the bottom holds Notes, the phone and the laptop]({{ site.baseurl }}/assets/images/cyber_security_landscape/mixed_messages_game/01-common-room.png)

> Tip: In CyberChef, search for an operation in the **Operations** list, then tap it to add it to the **Recipe**, or double-click it with a mouse. Put your text in **Input**; the result appears in **Output**.

> Tip: Long coded lines in your Notes have a **Copy** button. Tap it, tap CyberChef's Input box, and paste (Ctrl+V, or a long press and **Paste** on a phone).

> Tip: Do your decoding in the laptop's own CyberChef window, not in a new browser tab. Leah can only see what you do on the laptop, and that is what ticks your tasks.

> Tip: Stuck? Tap Leah and choose **I'm stuck. Any ideas?**, or open your phone and ask Sam **I'm stuck. Any tips?** Each time you ask, you get the next layer of help.

![A conversation with Leah in the common room. Her words are at the bottom of the screen, above two replies to choose from: "I'm stuck. Any ideas?" and "Give me a minute."]({{ site.baseurl }}/assets/images/cyber_security_landscape/mixed_messages_game/02-ask-leah.png)

### How the Room Is Scored {#scoring}

The room has two endings. Both are complete and both can score 100. Leah asks you three questions on the way; a wrong answer changes what happens to Leah and Sam, and you hear about it at the end, but you can always answer again. If you leave part-way, before the foyer, you score less than 100.

## The Route at a Glance {#route}

1. **Common room:** talk to Leah and take her chat screenshot.
2. **Leah's line:** decode it on your laptop. Then tell Leah who could have read it.
3. **Sam's message:** decode both of Sam's lines and tell Leah whether anyone could read it.
4. **Leah's key:** read Sam's message with the key Leah lends you, then give it back.
5. **Lab 3 door**, north of the corridor: type the code from Leah's decoded line.
6. **Shared PC** in Lab 3: decode the technician's notice beside it and type the password.
7. **The poster ID:** hash usernames from the Lab 3 sign-in sheet and compare them with the poster ID. Then tell Leah whether the page is anonymous.
8. **Common room:** with Leah, put what you found to the person it points to, and choose what happens next.
9. **Foyer:** meet Leah and Sam.

You can do some of these in a different order. Leah always tells you what's next if you ask.

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** or **Steps** last. Leah and Sam give similar hints in the game.

> Tip: Before you open any hint, ask yourself three questions. Which characters does the text use? Does it need a key, or can anyone undo it? What shape does the lock want: a word, a code or a match?

### Meeting Leah {#hints-start}

**Goal:** hear Leah out and get the chat. **Where:** the drop-in table in the common room, where you start.

> Hint: Let her finish. She gives you something to work on.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Tap Leah== and read her lines.
2. \==action: Open your Notes== and find **the Year 2 chat screenshot**. It may not be the first page.
3. \==action: Read the Confessions screen== on the wall too, if you like. It shows the post and an "About" line about poster IDs. You need that later.
4. \==action: Reply to Sam== when the first text arrives. Sam is Leah's friend, and they are on your phone for the rest of the night. Dr Rashid, the course leader, is on your phone too.

</details>

> Tip: Your Notes are kept in the **Notepad**, which you can open from the **Bag**. If you can't see the chat, page through it.

### Leah's Line {#hints-leah-line}

**Clue:** Leah's line in the chat screenshot, the long one in the middle. **Tool:** CyberChef on your laptop. **Goal:** read it the way anyone in the year could.

> Hint: Look at which characters it uses, and how it ends.

**Encoding needs no key.** Base64 is a way of writing any bytes using only letters, digits, `+` and `/`, with `=` at the end as padding when needed. It is not secret: anyone can turn it back, with no key or password. Hex is the same idea with only `0` to `9` and `a` to `f`, two characters for each byte.

Here is a made-up example. It is not from the room.

```
Text     Meet me by the bike sheds at four.
Base64   TWVldCBtZSBieSB0aGUgYmlrZSBzaGVkcyBhdCBmb3VyLg==
```

<details markdown="1">
<summary>Nudge</summary>

A long run of letters and digits, mixed case, maybe a `+` or `/`, ending in `=` or `==`, is very likely Base64. CyberChef's **From Base64** turns it back into text.

**Learn it:** ==action: Paste the made-up Base64 above into CyberChef's Input and add **From Base64**==. Check you get the sentence about the bike sheds. Then try the same on Leah's line.

![CyberChef with From Base64 in the Recipe, the made-up Base64 line in Input, and the sentence about the bike sheds in Output]({{ site.baseurl }}/assets/images/cyber_security_landscape/mixed_messages_game/03-cyberchef-from-base64.png)

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Tap **Copy** beside Leah's line== in the chat screenshot.
2. \==action: Open your laptop and paste into CyberChef's Input==.
3. \==action: Search for **From Base64**, then tap it to add it, or double-click it with a mouse==.
4. \==action: Read the whole Output==. A right result is plain English. The first part matches what the Confessions page quotes; the rest is the part the page left out. Keep it: it matters at the Lab 3 door.

</details>

> Warning: Copy Leah's line, not the quoted text from the Confessions screen. The screen only shows part of it, and the task ticks only when you decode the whole line.

### Judgement 1: Who Could Read It? {#hints-j1}

**Where:** Leah, once you have decoded her line. **Goal:** answer her question.

> Hint: What did you need to read her line? Who else has that?

<details markdown="1">
<summary>Nudge</summary>

Think about what you just did. Did you need a password, a key, or anything that only Leah and Sam have? Who could see the line in the first place?

A wrong answer has a cost: Leah acts on what you tell her. Then she corrects herself and asks again, so you can always put it right.

</details>

### Sam's Message {#hints-sam}

**Clue:** Sam's newest message, the two lines at the bottom of the chat screenshot. **Tool:** CyberChef. **Goal:** decide whether anyone could read it.

> Hint: Try it the same way as Leah's line. Both lines, one at a time.

<details markdown="1">
<summary>Nudge</summary>

Base64 is only a wrapper. Taking it off always gives you bytes, but those bytes are only readable text if readable text went in. If From Base64 gives you a jumble of odd symbols, something else is underneath: something that needs a key.

**Learn it: layers come off from the outside in.** Text can be wrapped more than once. Here is a made-up example: a short question written as hex, and then that hex written as Base64.

```
Wrapped     NTQ2NTYxMjA2MTc0MjA2NjY5NzY2NTNm
From Base64 54656120617420666976653f
From Hex    Tea at five?
```

==action: Paste the wrapped line into CyberChef and add **From Base64**==, then ==action: add **From Hex** below it==. Each operation takes off one layer, in the order they were put on, outermost first.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Copy Sam's first line and decode it with **From Base64**==. A right result is short and readable: a header saying who the message is for.
2. \==action: Clear Input, then copy Sam's second line and decode it the same way==. A right result here is a jumble of odd symbols with no readable sentence.
3. \==action: Talk to Leah== and answer her question about Sam's message.

</details>

### Judgement 2: Can Anyone Read Sam's Message? {#hints-j2}

**Where:** Leah, once you have decoded Sam's first line. **Goal:** answer her question.

> Hint: Leah's line came out as words. What came out of Sam's second line? And Leah says it opens fine on her phone.

<details markdown="1">
<summary>Nudge</summary>

Three things are possible. Encoded text reads back with no key. A hash can never be read back, by anyone. Encrypted text reads back only for someone with the key. Which fits a message that is junk to you, and readable on Leah's phone?

If you haven't decoded Sam's second line yet, choose **Hang on, let me try the second line.** and come back.

</details>

### Reading Sam's Message with Leah's Key {#hints-key}

**Clue:** **Leah's key** (it goes in your **Bag**) and Sam's second line. **Tool:** CyberChef. **Goal:** read what Sam wrote.

> Hint: First take off the wrapper you already know about. Then use the key on what is left.

**What AES needs.** AES is a cipher: it scrambles bytes with a key, and the same key unscrambles them. To decrypt, CyberChef's **AES Decrypt** needs four things to match the way the message was encrypted:

- the **key**, here 32 hex characters (128 bits)
- the **mode**, here CBC, which is CyberChef's default
- the **IV** (initialisation vector), a random starting value. It isn't secret; apps often send a fresh one with each message
- the **Input** format: Raw if you feed it bytes (for example, the output of From Base64), Hex if you feed it hex text. AES Decrypt starts on Hex, so after From Base64 you must change it

Here is a made-up example. None of it is from the room.

```
Key      00112233445566778899aabbccddeeff
IV       0f0e0d0c0b0a09080706050403020100
Base64   vhRlq4lXzc90IvSzi8Q1TTWDyLvexFXZICUGZbd1oyo=
Message  See you at the library at six.
```

<details markdown="1">
<summary>Nudge: the settings</summary>

Your recipe needs two operations: **From Base64** first, then **AES Decrypt**. In AES Decrypt, paste the key into **Key** and the IV into **IV**, leave both on Hex, and leave the mode on CBC. The one setting to change is **Input**, which should be Raw.

**Learn it:** ==action: Try the made-up example above first==. Build From Base64 then AES Decrypt, paste in the made-up key and IV, set Input to Raw, and check you get the line about the library.

</details>

<details markdown="1">
<summary>Nudge: the output is junk or an error</summary>

- An error, or nothing readable: check Input is set to Raw, and that you pasted only Sam's **second** line. Both lines together won't decrypt.
- Only the start is junk and the rest reads fine: the IV is wrong or cut short. The IV only affects the first block of 16 bytes.
- All junk: the key is wrong or cut short. Check both went in whole: 32 characters each.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Clear CyberChef's Recipe and Input==.
2. \==action: Copy Sam's second line only, and paste it into Input==.
3. \==action: Add **From Base64**==.
4. \==action: Add **AES Decrypt** below it==.
5. \==action: Copy the key from Leah's key note into **Key**, and the IV into **IV**==. Leave both on Hex.
6. \==action: Set AES Decrypt's **Input** to Raw==. Leave Mode on CBC and Output on Raw.
7. \==action: Read the Output==. A right result is a short, plain message from Sam to Leah.
8. \==action: Talk to Leah== when she asks for her key back.

</details>

**Sharing a key another way.** Leah's key works because she and Sam swapped it without sending it through the chat. If the key had been in the year chat beside the message, anyone could have done what you just did. A key has to travel by a different route from the message: in person, or by a method built for the job.

> Warning: On a phone, the **Input** list in AES Decrypt can be fiddly. Check it really shows Raw before you read the Output. If it still shows Hex, open it again and pick Raw.

### The Lab 3 Door {#hints-door}

**Clue:** what you decoded from Leah's line. **Lock:** the door at the north end of the corridor. **Lock wants:** a short code.

> Hint: Leah sent Sam the code on Monday. Where did you see it tonight?

<details markdown="1">
<summary>Nudge</summary>

The Confessions page quoted only part of Leah's line. The part it left out is the useful bit. If you've closed CyberChef since, decode Leah's line again.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Decode Leah's line with **From Base64**== if it isn't still on screen.
2. \==action: Find the code in the part the page didn't quote==.
3. \==action: Tap the Lab 3 door and type the code exactly as written==, with its capitals.

</details>

### The Shared PC {#hints-pc}

**Clue:** the technician's notice beside the shared PC in Lab 3. **Lock:** the shared PC. **Lock wants:** a password.

> Hint: Count the different characters the long line on the notice uses.

<details markdown="1">
<summary>Nudge</summary>

If a run uses only `0` to `9` and `a` to `f`, and has an even number of characters, it is very likely hex: two characters for each byte. Hex is an encoding, like Base64. No key.

**Learn it:** in hex, `54` is the byte for capital T and `61` is small a. ==action: Paste `546561` into CyberChef and add **From Hex**== to check.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Tap the technician's notice== and **Copy** the long line.
2. \==action: Paste it into CyberChef's Input== on a clear Recipe.
3. \==action: Add **From Hex**==. A right result is a plain English sentence that gives the PC password.
4. \==action: Tap the shared PC and type the password exactly as shown==.
5. \==action: Read both files on the PC==.

</details>

> Warning: From Base64 on a hex line gives junk with no error. A tool that "works" may still be the wrong one; if the Output isn't readable, try another decoding.

### The Poster ID {#hints-poster}

**Clue:** the poster ID on the Confessions screen (also on the "post is live" page on the shared PC), the page's About example, and the **Lab 3 sign-in** sheet beside the PC. **Tool:** CyberChef. **Goal:** work out whose username made the poster ID.

> Hint: Can you turn the example ID back into the name? If not, what else could you do with a name?

**What a hash is.** A hash turns any text into a fixed-length value. MD5 always gives 32 hex characters. There is no key and no way back from the hash to the text. The same text always gives the same hash, though, so you can hash a guess and compare. If the guess was a username from a short list, matching takes seconds.

Here is a made-up example. These usernames are not in the room.

```
Username   MD5                                First 12
kpatel7    2bc78fb2a63ed3a878992ba9d1abb4ae   2bc78fb2a63e
mjones2    6a671289584c50b78ae09223b2c97883   6a671289584c
ahughes4   106fc0beb591c2e096123f3fa4b42dea   106fc0beb591
Kpatel7    (one capital changed)              5f02ab0aa6c2
```

<details markdown="1">
<summary>Nudge</summary>

The About line says every poster gets an ID made from their uni username. No key is mentioned, and the IDs are 12 characters of hex. That points to a hash with only the start shown.

Check the idea before you use it: hash the About example's username and see whether the start of the result matches the example ID. If it does, you know exactly how the page makes its IDs.

**Learn it:** ==action: Hash `kpatel7` with **MD5**== and check it against the table. Then ==action: type a capital K== and watch every character change.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the Lab 3 sign-in sheet== and note the usernames.
2. \==action: Clear CyberChef's Recipe and add **MD5**==.
3. \==action: Type the About example's username into Input==, exactly as shown. Its first 12 characters should match the example ID. If they do, your method is right.
4. \==action: Type one username from the sign-in sheet==, lower case, with no space or new line after it.
5. \==action: Compare the first 12 characters of the Output with the poster ID==.
6. \==action: Clear Input and try the next username== until one matches.

</details>

> Warning: On a phone keyboard, check the first letter hasn't been capitalised and that no new line has crept in after the username. Either one gives a completely different hash.

> Note: The sign-in times narrow it down but don't settle it. The hash does.

### Judgement 3: Is the Page Anonymous? {#hints-j3}

**Where:** Leah, once you have matched the poster ID. **Goal:** answer her question.

> Hint: What did you need to trace the ID? Could anyone else do the same?

<details markdown="1">
<summary>Nudge</summary>

You didn't turn the ID back into a name, and nobody can. You also didn't need to. Who else could get a list of usernames and hash them?

Leah passes your answer on to Dr Rashid, the course leader, so it changes what happens to the page.

</details>

### Settling It {#hints-settle}

**Where:** the common room. **Goal:** put what you found to the person who posted, with Leah beside you.

> Hint: Nobody owns up until you've finished everything else. Ask Leah what's still missing.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Tap Leah and ask about the student who left Lab 3==. She names anything still to do, or says she's ready.
2. \==action: Tap the person your hash match points to==, in the common room.
3. \==action: Show them what you found==: the hash match and the sign-in sheet. Both are needed.
4. \==action: Choose what happens next==. There are two options: tell Dr Rashid, or the poster takes both posts down and says sorry to Leah and Sam themselves. **Give me a minute.** lets you think first.

</details>

The choice is yours. Both endings are complete and both score 100. Telling someone who can help, whether that is the course leader, a friend or the drop-in, is a good step on either route.

### Meeting in the Foyer {#hints-finale}

**Where:** the foyer, through the door at the south end of the common room. **Goal:** finish the night.

> Hint: Leah and Sam are waiting just inside.

<details markdown="1">
<summary>Steps</summary>

1. \==action: Walk to the bottom of the common room== and go through the south door. On a phone, the door can sit behind the item strip until you walk closer.
2. \==action: Talk to Leah and Sam== and read to the end.
3. \==action: Watch the credits==. They list what you did and what your answers led to.

</details>

> Note: If Leah says "Hang on" in the foyer, a step is still open. She tells you which one.

## What the Game Is Telling You {#error-messages}

| Message or symptom | Usual cause |
|---|---|
| CyberChef's Output is the same as Input | No operation in the Recipe yet. Tap an operation to add it, or double-click it with a mouse |
| From Base64 gives a jumble of odd symbols | Either the text isn't Base64 (try From Hex), or it's encrypted underneath |
| You decoded something right but the task didn't tick | You used a new browser tab. Do it again in the laptop's own window |
| AES Decrypt gives an error or nothing readable | Input isn't set to Raw, both of Sam's lines were pasted, or the key is cut short |
| Only the start of Sam's message is junk | The IV is wrong or cut short |
| A hash that matches nothing on the sheet | A capital letter, a space or a new line in Input |
| The Lab 3 door says the code is wrong | Check the capitals, and that you took the code from the part the page didn't quote |
| The person you question brushes you off | Something is still open. Ask Leah what's missing |
| Leah says "Hang on" in the foyer | A step is still open. She names it |

## What You Did {#what-you-did}

- **Leah's line:** you decoded Base64 with no key. Encoding hides nothing from anyone who can see it.
- **Sam's message:** the Base64 wrapper came off, and junk was left. That is encryption. Only the key opened it.
- **Leah's key:** a key, a mode, an IV and the right Input format. The key had travelled a different way from the message.
- **The shared PC:** hex is another encoding. No key.
- **The poster ID:** a hash can't be undone, but a hash of a username can be matched by hashing a list of usernames.
- **The fix:** IDs that can't be worked out from a username, such as random ones kept on the server.
