---
title: "Eldritch Hacker: The Lodge: Walkthrough"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A practical walkthrough for the harbour-town lodge mission: pick your role, find clues, hold each member up against the circle's key, run errands with care, make your accusations and end the rite."
overview: "A focused walkthrough with a getting-started guide and layered hints. It covers the four roles and their kits, the casebook and the three-line key, where clues come from, when members will take questions, errands, tools and locks, the tide, accusing, and the fight below. No concepts section and no exercises."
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

You are a SAFETYNET field agent at Members' Night, an open evening at the Athenaeum of Maritime Antiquities, a harbour-town society. A cult is hiding inside the club and holds a rite at high tide tonight. Five members are under suspicion. Find out who is dealing with the cult, beat them, then go below and stop the rite.

This walkthrough says what to do and where. It never names a culprit and never prints a code. Each new game deals its own, so you have to work them out.

## Purpose

By the end you should be able to:

- Get people to tell you things, and notice when you have pushed too hard.
- Tell what you found yourself from what you were only told.
- Make an accusation you can back up with evidence, knowing a wrong one has a cost.

## Getting Started

1. \==action: Launch **Eldritch Hacker: The Lodge** from your course or event and press **Start**==.
2. \==action: Answer **What do you bring?**== Your role decides your kit (see below).
3. \==action: Talk to your handler on the quay==. They explain the signs to look for and hand you the **key**. Your casebook opens with it after the chat closes.
4. \==action: Look around outside, then go north through the porch into the foyer==. The door bolts behind you.
5. \==action: Choose a lesson or not==: **[Talk me through the first few clues.]** or **[I'll work it out myself.]**. If you say no, you can ask later in the handler's thread with **[Show me how the clues work.]**. In the lesson, open the thread when you have found something and you will be asked whether it matches a line of the key.
6. \==action: Open the casebook== (the brown book in the kit strip along the bottom) and read the key slowly.
7. \==action: Say hello to the staff==: Gwen Pryce the steward, Kwame Mensah the barman and Siobhan Doyle the secretary. Then meet the five members. Siobhan works behind a card-locked door, so she may have to wait.

![Choosing a role: four kits, each with its own tools and technique notes]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/09-role-picker.png)

> Note: PINs and passwords change every game, so a friend's won't work. Password boxes have a **Captured passwords** button that lists the ones you have captured; pick from the clues which one fits. **Password hints** in **Menu > Display** marks it for you.

> Tip: Allow about an hour. Sixty minutes after the evening starts, last bell rings and the way below opens, ready or not.

### How to Play

- **Moving and talking.** Tap or click where you want to go. Walk up to a person or object to talk, examine or pick up. **Skip** (Space) moves on a line; **Skip all** (Shift+Space) runs to the next choice.
- **Doors.** Opening a door does not walk you through it. Tap it again, or tap a spot in the next room.
- **Bag.** A strip shows some of what you carry. The **Bag** button opens all of it, in tabs. Open an item and choose what to do with it.
- **Computers.** A PC opens as a desktop with apps. Closing an app takes you back to the desktop. **Add Postit** on a login screen saves a note.
- **Phone.** Your handler is on speed dial. The thread keeps earlier lines, so you can scroll back. You can ring people too.

### Ringing people

You can ring the guests and the barman from your in-game phone, as your handler texts early on. A call gets you no more than face to face would: no codes, items or doors. Anyone busy, or able to see you, won't pick up, and the game says why. If someone is annoyed, the short answer says what bothers them. Put it right in person.

Some replies stay grey until you've read their posts. That is open-source research (OSINT) before a pretext call (vishing). A guest may take down a post you mention, which is no sign of guilt. Your note stays in your casebook. Real targets delete things too, so save evidence when you find it.

### Your kit

| Role | Kit | Good at |
|---|---|---|
| Forensic examiner | Lock picks, fingerprint kit, PIN cracker | Luggage locks and other small locks, lifting prints, PINs, sessions people left open |
| Hacker | Two keyloggers, a drop box for a network socket, a pocket access point, extra hacking tools on the laptop | Catching passwords as people type them, badly set-up equipment |
| Con artist | Card copier, two blank raffle cards | Getting members to sign in for you, guessing passwords from what people say about themselves |
| Private Eye | Revolver, fingerprint kit | Reading a scene |

Everyone has a phone and an **Attack laptop**. The laptop holds your technique notes (**Notebook**), what you have captured (**Catches**), what members put online (**People**), a password **Cracker**, **Networks** and a **Page maker** for the sign-in page behind a raffle card. To reach other machines it needs a network: \==action: open **Networks** and join the guest Wi-Fi==.

If your role lacks a tool, the lodge often has one. Gwen keeps a pick set at the front desk and there is a keylogger behind the bar. A fingerprint kit or a pocket access point can turn up in the cloakroom's unclaimed box. Doing a favour can earn you a tool too.

A wrong attack or a wrong pick never locks a way in. Read what it tells you and try again.

**Mythos tokens.** Every role starts with some, The Hacker starts with more, and you can find a few. They pay for the Mythos assistant, which works on some of the machines around the lodge and shows its price before you spend. You can always do the job by hand instead.

## The casebook and the key

The casebook's left page lists all five members, with **the key** underneath (scroll down for it). The tabs on the right open a **Person**, the **Counts** (how many of the five have each clue) and your **Quests**. Each member has five cards: where they were when the bell rang, two interests and two belongings.

The **key** has three lines. A member who matches any one whole line is in the circle:

1. Anyone with a small gold idol.
2. Anyone down at the quay steps and into the drowned bells, unless they hold a lifeboat medal.
3. Anyone with any three of: the quay steps, drowned bells, drowned towns, wave tattoo.

Only finds named in the key count. Everything else is just a fact about someone. A lifeboat medal cancels line two, not line three.

What you find yourself is certain. What someone tells you is **hearsay**: it is pencilled in with their name, marked **Unconfirmed**, and becomes **Confirmed** or **Wrong** when you check it. Working something out early, before you have found everything, is good play.

## Stakes

A tide gauge on your screen shows how strong the rite has become. It creeps up a little by itself; mostly your actions move it.

| What you do | Tide |
|---|---|
| Knock out an honest member | Rises most |
| Finish an errand for a cultist | Rises a lot |
| Lose a fight, fire a shot, or be seen fighting | Rises a little |
| Beat a cultist | Falls most |
| Finish an errand for an honest member | Falls |
| Finish a staff errand | Falls a little |
| Have proof before you fight a cultist | Falls a little more |

| Warning | Water | What it means |
|---|---|---|
| Wave | 2.5 ft | Trouble on the stairs. |
| Eye | 3.5 ft | A harder fight below. |
| Skull | 5 ft | Too late: the rite screen opens by itself. |

The gauge stops moving once you go below.

## How people treat you

Each member has an **Influence** bar. The fuller it is, the more they trust you. Small talk and good turns fill it. Pushing, prying and getting caught drain it.

- A choice marked **Not yet** needs more trust. **Ask anyway** or **Try anyway** tells you what you risk before you take it.
- Getting caught at a lock or a phone costs trust. The first time someone would see you pick, you are only warned. Later the game asks before you go ahead, and **Leave it** costs nothing.
- A member who turns cold gives you much less.

> Hint: Give back something that was theirs.

<details markdown="1">
<summary>Nudge: someone has gone cold</summary>

Look for lost property: something dropped, left on a bench or filed in the cloakroom.

</details>

<details markdown="1">
<summary>Recipe: warming someone up</summary>

1. \==action: Find something of theirs== that they have lost.
2. \==action: Drop it near them== and let them pick it up. This works once per person, one step.
3. The lost-property box in the cloakroom is for Gwen: filing an item there thaws Gwen only.

</details>

## The Route at a Glance

1. **Meet everyone.** Note who is friends with whom, and ask members if you can look out for anything.
2. **Find clues.** Posts, coats, bags, devices and the door log. Hold each member against all three lines of the key.
3. **Ask members about each other**, then check what they tell you.
4. **Accuse** those who match a line: punch them, choose **Accuse** and win the fight.
5. **Go below** and stop the rite.

## Stuck? Hints, Stage by Stage

### Working the room {#hints-room}

> Hint: Start with friendly talk. The staff see everyone come and go.

<details markdown="1">
<summary>Nudge</summary>

Staff are not suspects and give you no clues about members, but they know codes, keys and gossip.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Greet Gwen and Kwame==, and Siobhan once you can get into her office.
2. \==action: Make small talk with each member== until they open up.
3. \==action: Ask each member **Can I look out for anything for you tonight?**== and check the **Quests** tab.

</details>

### Where to find clues {#hints-where}

> Hint: Each card has somewhere to read it for yourself. Nobody has to tell you.

<details markdown="1">
<summary>Nudge</summary>

- **Interests:** posts on the members' portal.
- **Belongings:** coats on the cloakroom rail, and notes inside bags and cases.
- **Where they were:** the door log, or a note on a member's own device or cupboard.

</details>

For posts and sign-ins, see [Posts and sign-ins](#hints-online).

<details markdown="1">
<summary>Recipe: the door log</summary>

The door log shows **one** name. The other entries are then sealed, on every terminal, so pick the member you most need.

1. \==action: Read it at the vestry reader==, using a print lifted from a cup or glass that an enrolled person has touched.
2. Or \==action: read the office door log== with a staff card. There is a spare in the key safe. Read the notice board, and remember that people tell callers things.

</details>

<details markdown="1">
<summary>Recipe: devices and cupboards</summary>

Each member keeps a note of where they were: a calendar in the lectern cupboard, messages on a laptop, a draft post on a phone, location history on a tablet, photos on a phone. Phones want a PIN, and people use dates they care about. Some post those dates on Tidings, on the library catalogue PC. A fingerprint kit shows which keys get pressed.

</details>

### A trick for each person {#hints-tricks}

> Hint: Listen first. A trick usually appears after the right bit of small talk or the right find.

<details markdown="1">
<summary>Nudge</summary>

- **Members:** a trick mostly wins the right to **Ask about...** others. It does not hand you a clue card.
- **Staff:** a trick or favour can win a key, a card, a tool, or a way to one member.
- A choice marked **Not yet** needs more trust. **Try anyway** or **Ask anyway** can cost trust even when it works.
- A failed try is usually refused for the night and costs trust. It never shuts a person off for good: their errand and their bag still work.

</details>

<details markdown="1">
<summary>Recipe: members (the five openers)</summary>

- **Quayle:** ask what is in the cuff pocket.
- **Menon:** work through Kwame. If **Ask about...** is still grey, read the tab slip in the bar, ask Kwame **Anything here worth a closer look?**, then offer to put a whisky on Ravi's tab.
- **Oduya:** ask **How's the book trade?**, then say you collect sea charts and ask for a name to message.
- **Wrona:** ask to see the pipe tin.
- **Hargreaves:** pick up the cloakroom ticket, ask Gwen how the night is going, then use the ticket to fetch Mei Lin's bag.

</details>

<details markdown="1">
<summary>Recipe: staff</summary>

- **Siobhan's badge:** you need a card copier, and you must have tried the office door log. Ask whether it is a busy night for the office, then ask to borrow her card. If it works, save the copy. If she says no, she puts the badge away for good.
- **Gwen:** ask if she could do you a favour. The favours use technique notes you pick up by talking to staff, and can get you into the cloakroom or get you the spare office card. She does one favour per person, and asking for a second costs trust. She can also help you open things, make a raffle card and search lost property.
- **Kwame:** with the cover story technique note, tell him you are from the alarm firm to get his keylogger.

</details>

### Posts and sign-ins {#hints-online}

> Hint: Reading a post is not the same as noting it.

<details markdown="1">
<summary>Nudge</summary>

Open **People** on your attack laptop, or use the catalogue PC in the library. You will find the forum, Tidings and the members' portal. Read them without signing in. Press a dashed block marked **Note this** to keep what it says. A member's sign-in is a separate prize, for their profile and sometimes their own computer.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read each member's post on the members' portal== and note it. That is where you can read about their interests.
2. \==action: Read Tidings== for dates that some members care about.
3. To capture a sign-in by **phishing**, use a **raffle card**. Use your own blank, ask Gwen, or print one once your laptop is into the raffle printer. Put a member's name on it and \==action: leave it well inside their room==, never in a doorway. They scan it at the drum and your laptop catches what they type.
4. Or fit a **keylogger**. With one in your bag, \==action: tap a computer and choose **Fit the keylogger**==, if it is offered. It records what is typed there. Menon's AV laptop and the office PC have to be fitted while the owner is away. Tap again later to **Take the keylogger back**. The Hacker brings two, and other roles can get one in the lodge.
5. Or use a **pocket access point**. \==action: Hide it in a plant== where people sit with their phones, open it and copy the lodge's guest Wi-Fi, which is the only network in scope. Anyone who signs in on your copy gives you their login.
6. A **drop box** plugged into a wall socket lets your laptop into that part of the network.
7. \==action: Read **Catches** on your laptop==, then sign in on the members' portal PC in the foyer. The profile can tell you which device they keep.

</details>

<details markdown="1">
<summary>Recipe: using what people post</summary>

1. \==action: Press **Note this**== on a fact in someone's own posts, or in a mail left where guests can read it.
2. \==action: Talk to that person==. With some guests a new thing to say appears. Not everyone likes that you know.

In real life, strangers can use what you post to win your trust or guess your passwords. Check who can see your posts, and keep dates, plans and personal details to people you know.

</details>

### Bags and coats {#hints-bag}

> Hint: A bag's owner needs to be somewhere else for a minute.

<details markdown="1">
<summary>Nudge</summary>

The cloakroom is locked; once you are in, coats are in plain view. Bags and cases need their owner out of the way, and a key or picks.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Leave something of theirs well inside their room==. They go to put it away. Food from the fridge behind the bar also draws people off.
2. \==action: Open the bag== and read the note inside.
3. **Or break in.** Each member can be broken into once. A window says "You have time to look for one thing." Choose what to **Look for**. What you find is certain.

</details>

### Asking about each other {#hints-hearsay}

> Hint: Being friendly is not enough. First you need the right to ask.

<details markdown="1">
<summary>Nudge</summary>

**Ask about...** stays grey until a member opens up. It does so after a successful trick or "show me" request, after you finish their errand, or once you find the note in their bag or case. Posts, coats and the door log do not open it.

A member answers only a few questions, so choose who and what. You can ask about them as well. A question you have asked drops off the list. Every answer is hearsay.

![Asking a member about somebody else, with the number of answers they have left above the questions]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/10-member-questions.png)

</details>

How to get that right from each member is under [A trick for each person](#hints-tricks).

### Errands {#hints-quests}

> Hint: Handing something over is your final word on that person. You cannot take it back.

<details markdown="1">
<summary>Nudge</summary>

Each member asks a favour in two parts: a small job around the lodge, which earns a tool, and one object to find. The **Quests** tab shows both from the start, with the reward beside the job, so you know what you get before you say yes. You can say no and change your mind later. Saying yes has a cost: the job leaves something behind in the lodge that you can see, until it is put right. Handing over the object without doing the job still counts, and you only miss the tool.

Finding the object is safe. Handing it over is a choice: it vouches for them. An honest member thanks you, the tide falls, and the way below opens. Helping a cultist raises the tide. Either way you get a card filled in.

Gwen and Kwame have errands too. They pay in codes, keys or tools and lower the tide a little.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Ask the member **Can I look out for anything for you tonight?**==
2. \==action: Search the lodge's containers==: the display case in the hall, the store in the foyer, the robing chest in the vestry, the unclaimed box in the cloakroom, the office desk drawer and Gwen's drawer. Some are locked: try keys, picks, or ask Gwen for a code.
3. \==action: Check the member's casebook page== before you hand anything over.
4. \==action: Choose **[Hand it over]** or **[Keep it for now]**==.

</details>

### Mail, passwords and the reset call {#hints-mail}

> Hint: Read everything first. A wrong answer is a chance to look again.

<details markdown="1">
<summary>Nudge</summary>

- Some logs ask you to flag a row. The **Mail link log** on the Front-desk PC has six rows to compare. A wrong flag there, or in the logs in the mail relay cabinet and on the Forum admin PC, says what was wrong and lets you try again.
- Gwen's hatch card errand needs you to have read the Mail link log. It does not need a flag.
- A member's messages sit behind a password or a PIN. See [Posts and sign-ins](#hints-online) and [Where to find clues](#hints-where).
- Professor Quayle's password can be reset by phone. No clue card depends on it.

</details>

<details markdown="1">
<summary>Recipe: passwords and PINs</summary>

1. At a password box, \==action: press **Captured passwords**== and pick the one that fits. Many members use one password in several places.
2. A PIN pad allows three tries, then shows **Locked out**. Your guesses are kept. Find a better date or a written note, then open the pad again.
3. Not every PIN is a date. For Wrona's tablet, look at its case.

</details>

<details markdown="1">
<summary>Recipe: the reset call</summary>

Siobhan will reset a password only for the account holder, ringing her on the desk line. So you ring as the Professor, and the helpdesk checks you with questions. This is vishing: phishing by voice.

1. \==action: Gather what you can about Quayle== before you ring.
2. \==action: Ring from the lodge desk phone== and answer the questions.
3. If you answer wrongly, the desk says what was wrong and you can try again.
4. Success opens her mail.

</details>

### When a lead has closed {#hints-out-of-reach}

> Hint: There is usually another way to the same thing.

<details markdown="1">
<summary>Nudge</summary>

Name what you are still missing: a fact about where someone was, something they like or carry, or the right to ask them. Then look for a different source. Another member may also know.

</details>

<details markdown="1">
<summary>Recipe</summary>

- **Door log used on somebody else:** find the note on the member's own device or cupboard, or ask another member.
- **Break-in used:** get the owner out of the way and open the bag, check the coats, or ask another member.
- **Questions used up:** each member has their own allowance, so ask someone else. Then check the answer yourself.
- **A member refused your trick:** find the note in their bag, or finish their errand.
- **Gwen or Kwame refused your trick:** go to that member's bag or errand.
- **Siobhan kept her badge:** use the vestry reader with a lifted print, or the spare card from the key safe.
- **PIN pad locked out:** come back with a better date or note.
- **Someone has gone cold:** return lost property. See [How people treat you](#how-people-treat-you).

</details>

### If a fight starts {#hints-fight}

> Hint: Watch for the wind-up before you swing.

<details markdown="1">
<summary>Recipe: fight, block and recover</summary>

1. \==action: Punch with **F** or right-click==. **E** also punches a hostile person.
2. \==action: Hold **Q** to block==, then let go and hit back. On a touch screen use **Punch** and **Block**.
3. If you are knocked out, \==action: press **Respawn**==. Your progress is kept. The card also offers **Story mode**, which lightens enemy damage.

</details>

<details markdown="1">
<summary>Spoiler: trouble before the finale</summary>

Something can come up out of the water before you ever go below, inside the lodge or out on the terrace. Members run for cover. Knock it down or keep clear; block the wind-up, then hit back.

</details>

### Accusing {#hints-accuse}

> Hint: One whole line of the key is enough. Part of a line is not. To accuse a member, punch them and choose **Accuse**.

<details markdown="1">
<summary>Nudge</summary>

Staff are not suspects. An accusation is made face to face. The game asks you to confirm: they will fight, and their errand is off either way. If they are innocent, you have beaten an honest person. The casebook's footer repeats how to do it, and so does your handler: **[How do I accuse someone?]**.

</details>

<details markdown="1">
<summary>Steps</summary>

1. \==action: Go through each member's page== against all three lines, and check whether a medal matters.
2. \==action: Check any pencilled line== you are relying on.
3. \==action: Accuse, and win the fight==.
4. \==action: Search them== once they are down. Tap once to walk over, again to search. The tide tells you whether you were right, and so does what they carry.
5. **Private Eye:** aiming the revolver at someone brings up **Fire here?** and names who will take it as an accusation. Nothing happens until you choose **Fire**. After that, everyone it named has been accused. Search whoever goes down.

</details>

### Going below {#hints-finale}

> Hint: What you did upstairs decides what you meet down here.

<details markdown="1">
<summary>Nudge: getting down</summary>

Once you have accused a member or finished an errand, you can ask your handler to go below whenever you like: **[Go below]**, then **[Yes. I'm going down.]**. The way also opens when last bell rings, or when the tide reaches the skull. Any cultist you have not unmasked will be waiting.

A rite screen shows the tide, with **Go below** and **Restart**. Restart loses everything you found and changes the suspects. Take the vestry stair down.

</details>

<details markdown="1">
<summary>Spoiler: what waits below</summary>

The thing below is Dagon. At low tide you face only his shadow; at full tide, all of him. Cultists you missed or helped stand with him, deep ones rise as the water climbs, and robed doormen may hold the foot of the stair (they do not follow you up).

</details>

<details markdown="1">
<summary>Spoiler: ending it</summary>

1. \==action: Block the heavy swings== and step out of the water ring before it lands.
2. \==action: Put the last enemy down==. Until then the tide gate reads **NOT ARMED**.
3. \==action: Go to the tide gate==, lift the flap and press the button. The game asks once more before it closes.

If you are knocked out you wake in the vestry, and the damage you did stays.

</details>

<details markdown="1">
<summary>Spoiler: how mistakes count</summary>

A mistake is an honest member you knocked down, a cultist you never caught, or a cultist whose errand you finished. With none, nobody is lost. With one, the evening costs that person. With two or three, each is named in the credits and the rite is usually harder. With four or more, the rite is already finished when you arrive: there is no fight and the night is lost.

</details>

The end screen gives a score out of 100 for calling each member right, stopping every cultist and winning the night. Errands do not count towards it.

## What the Tools and Locks Are Telling You

| What you see | What it means |
|---|---|
| **Not yet** | You need more trust. Make small talk or do a good turn. |
| **Ask about...** is grey | Get them to trust you, or find a clue in their own bag. |
| "... will answer 1 more." | Choose your last question with care. |
| "... has nothing more to tell you." | You have used your questions with them. |
| **Already known** at the door log | You have that fact, and your one pick is still free. |
| "Nothing here you don't already have." | Look somewhere else. |
| "About that favour..." from Gwen | You can go back to Gwen's offer. |
| "Turn to face them" | Your target is behind you. |
| **NOT ARMED** | Beat the last enemy first. |

## What You Did

- **Elicitation.** You got people to volunteer what they knew by being easy to talk to.
- **Pretexting.** Your cover, and stories such as a collector's enquiry, got you answers a stranger would not.
- **Phishing.** The raffle card is a QR code lure that collects a sign-in. In real life a message or code leads you to a copy of a page you trust.
- **Account, network and physical attacks.** Which ones you used depends on your role and what you found:
  - **Keylogger:** a small plug between keyboard and computer records passwords as they are typed.
  - **Rogue access point:** a copy of a trusted Wi-Fi network collects logins from people who join it.
  - **Drop box:** a device left in a network socket gives an outsider a way in.
  - **Card cloning:** a door card is read and copied, and the copy opens the same door.
  - **Fingerprint spoofing:** a print lifted from a glass is used to fool a reader.
  - **Lock picking:** a simple lock is opened without its key.
  - **PIN cracking:** weak or predictable PINs are found quickly.
- **Weighing evidence.** You separated what you saw from what you were told before acting on it.

### For defenders

Never type a password into a page reached from a QR code. Use multi-factor authentication, so one captured password is not enough, and a different password for each service. Do not make a PIN from a date you have posted online. Lock your screen and check behind the computer. Verify callers with something they cannot guess, keep badges out of strangers' reach, and be careful what you pass on about other people.

## Further Reading

- CyBOK Human Factors Knowledge Area, on usable security and social engineering.
- CyBOK Adversarial Behaviours Knowledge Area, on reconnaissance, OSINT and phishing.
- CyBOK Authentication, Authorisation & Accountability Knowledge Area, on weak and shared credentials and MFA.
- CyBOK Physical Layer and Telecommunications / Cyber-Physical Systems Security, on locks, readers and physical bypass.
