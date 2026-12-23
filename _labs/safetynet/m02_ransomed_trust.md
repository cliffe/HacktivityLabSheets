---
title: "Ransomed Trust (Break Escape Mission 2)"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "Play a browser-based crisis-response mission to learn how access works when the system that grants it is down: talk, borrow or pick your way through a hospital, deduce PINs from a lock that talks back, read a note hidden in ROT13, work out who inside held the door open, pull a hijacked device off the network before a patient pays for it, and decide how the wards recover."
overview: |
  A hospital's computers have been encrypted, and the system that issues every badge and door permission went down with them. Nobody in the building can grant you access to anything. Every door is now a person, a mechanical key, or a pick. Ransomed Trust asks you to work out which, one door at a time, while forty-seven patients are on backup power.

  You play a SAFETYNET agent booked in as an emergency security consultant at St. Catherine's Regional. That booking buys you a paper badge and nothing else. Your handler, Agent HaX, talks to you by phone. You win over a night receptionist for a key, earn the trust of the IT administrator who warned the board seven times, get past a security officer who has stopped believing your cover story, and open a store-room safe that someone left on a default code. Along the way you work out who inside the hospital helped the attackers. Late in the night the attacker reaches out of the network and into a ward, and you have three minutes to find what they are using. Then you choose how St. Catherine's recovers, what that costs, and what the world gets to read about it.

  This sheet gets you started, explains the ideas behind each lock with small worked examples you can check by hand, and has a stage-by-stage set of hints for when you are stuck, from a gentle nudge up to a full recipe. Agent HaX hands out short in-game field guides as you reach each challenge; this sheet tells you how to get them. The work on the hospital's backup server has its own companion sheet. There are moral choices and more than one ending, and every way of recovering has a cost the game shows you before you commit. The hints help you understand what you hold, not which choice to make.
tags: ["medical-devices", "network-isolation", "social-engineering", "lockpicking", "physical-security", "pin-codes", "information-leakage", "rot13", "cyberchef", "encoding", "ransomware", "incident-response", "insider-threat", "break-escape"]
categories: ["safetynet"]
redirect_from:
  - /labs/introducing_attacks/m02-ransomed-trust/
type: ["game-based-learning", "lab-sheet"]
difficulty: "beginner"
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/m02_ransomed_trust"
cybok:
  - ka: "MAT"
    topic: "Attacks and exploitation"
    keywords: ["Ransomware behavior", "Malware families"]
  - ka: "SS"
    topic: "Categories of Vulnerabilities"
    keywords: ["Supply chain compromise", "Backup systems", "File system security"]
  - ka: "SOIM"
    topic: "Security Operations and Incident Management"
    keywords: ["Incident Response", "Recovery procedures", "Ransomware response"]
  - ka: "F"
    topic: "Artifact Analysis"
    keywords: ["Encoding and alternative data formats"]
  - ka: "AC"
    topic: "Applied Cryptography"
    keywords: ["Encoding vs encryption", "ROT13", "Base64"]
  - ka: "HF"
    topic: "Human Factors"
    keywords: ["Social engineering", "Trust and vouching"]
  - ka: "CPS"
    topic: "Physical Security"
    keywords: ["Physical access control", "RFID access systems", "Lock bypass"]
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["Access control bypass", "Default and shared passwords", "Information leakage"]
---

## Purpose {#purpose}

By the end of this lab you should be able to:

- explain why a hospital can lose every badge reader at once, and what is left to open a door (people, mechanical keys, an offline reader, a pick)
- describe how a pretext and a vouching colleague work as credentials, and why trust is something an attacker can earn or spend
- explain how a pin-tumbler lock gives itself away to a patient lockpicker
- spot a default or reused secret (a date everyone remembers, a name plus a year, a note on a monitor) and say why it is weak
- show how a lock that reports "how close you got" leaks its code, and work through the deductions by hand
- recognise ROT13, Base64 and hex on sight, decode each, and say why none of them is a form of security
- say what a busy room teaches an attacker: staff who do not challenge a stranger, equipment and passes left lying about, and paper that fills the gap when the IT fails
- weigh up the choices the case forces, about the people you meet, the evidence you hold and how a hospital recovers

The game teaches by doing. The questions are in this sheet, after the game.

## How to Use This Sheet {#how-to-use}

1. Read **Getting Started** and do the short CyberChef warm-up. It takes a few minutes and saves you time later.
2. Play. Skim **Concepts** as you reach each new idea, or come back to it when something in the game leaves you wanting more.
3. If you get stuck, go to **Stuck? Hints, Stage by Stage** and find the stage you are on. Each stage has a hint you can read straight away, then a stronger **Nudge** and a full **Recipe** hidden behind "Show" buttons. Open one at a time, and go back to the game after each.
4. After the game, work through **After the Game: Questions and Exercises**.

The work on the hospital's backup server (the Kali Console, the Drop-Site Terminal and the flags) is in the linked companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/), so you can play the rest without it.

> Note: The server challenge is generated for your game. The flag values are not the same as anyone else's, so this sheet never gives you one. A few codes in the building are fixed, but each is something you work out from clues in the hospital. The hints and Nudges say where a clue is and what shape the answer takes. Only a **Recipe** walks through the whole stage step by step, so leave those closed until you have tried. Even a Recipe never prints a flag, password, PIN or code: it tells you where to find it.

## Getting Started {#getting-started}

You are a SAFETYNET field agent. ENTROPY's Ransomware Incorporated cell has encrypted St. Catherine's Regional Medical Centre. Forty-seven patients are on paper observations and generator power, the fuel runs out at 14:47, and the board votes on paying the ransom at 08:00. Dr. Sarah Kim, the hospital's CTO, called SAFETYNET in. She cannot authorise a single door, because the system that does that is behind the ransom screen with everything else. Agent HaX runs you by phone.

![The reception lobby at the start]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/00-starting-room.png)

![The Mission Brief, a pinned note card, at the start of the game]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/02-mission-brief.png)

You do not need any prior knowledge before you start. The field guides teach each idea as you reach it.

1. \==action: Start the Break Escape mission **Ransomed Trust**==.
2. \==action: Watch the briefing from Agent HaX and Director Netherton==, and ask any topics you want.
3. \==action: Find Bernie Nwosu on the night desk in reception== and get yourself signed in.
4. \==action: Open your phone whenever you are unsure==. Agent HaX offers hints and field guides as you go.

A first run takes about two hours, depending on how much you read and how much of the server work you do. In a 60-minute class, stop once you are standing in the server room (you will have the Server Room Keycard, and have got past the security officer), and resume next time. Your progress, evidence and unlocked rooms are kept between sessions.

### How to Play {#how-to-play}

You move with the arrow keys or by clicking. Click objects, people and doors to interact. Items you take go to the inventory bar at the bottom of the screen; documents and field guides you are handed open as readable pages you can reopen at any time. The offline keys from the Emergency Store safe go into inventory as a USB drive. A toast that arrives while you are talking to someone waits until the conversation closes.

Your kit at the start is the phone (Agent HaX), a **Lock Pick Kit** and the **SAFETYNET Field Kit**, which you plug in later in the server room. There is no badge that works on anything, which is the point of the mission.

Agent HaX's phone is your help system. Open it and you will see options that appear only once you have reached the thing they explain:

- Contextual hints, such as **[Where do I start?]**, **[Any tips for getting into the server room?]**, **[How do I get Gary to cooperate?]**, **[My booking's been pulled. What are my options?]** and **[I need the offline backup keys]**. There is always **[Remind me where we are.]** for a read of where you are.
- Field guides, the in-universe lab sheets. Choose **[Send me a field guide.]** and pick the one you want. The lockpicking guide is on offer from the start, the CyberChef guide after you have read a certain coded note, and the PIN oracle note once you find the device it explains. The exact options are listed in the stages below.

> Tip: Lock types in this hospital are few. A **key lock** opens with a key or a pick. A **PIN pad** wants four digits. A **password** box is case-sensitive, with no extra spaces. The **server room reader** wants a card that already exists, and nothing else will do.

> Warning: Walking past a problem is free, but hitting people is not. Anyone you knock out is recorded, it changes how some characters treat you, and it shows up in the debrief and credits. That includes the two night staff in the Night Handover room. No ending is a failure, but you should know what you are choosing.

### Who Is Around Tonight {#who-is-around}

Most of the hospital's people stay where the story needs them. Two night workers and Gary add a little life to the rooms you cross most. None of them holds a key, a card or a code, and none of their routines locks or unlocks anything, so you can ignore them and finish. The ward nurses are the exception in one respect: during the Ward 3 emergency they are the people who save, or fail to save, the patient. They are worth watching, because what they do and do not do is the awareness lesson of the mission.

| Who | Where | What they do |
| --- | --- | --- |
| Bernie Nwosu, Dr. Kim | Reception, the CTO Office | Stay at their posts |
| Sister Doyle, Nurse Raval | Patient Ward | Doyle stays by Bed 2; Raval walks a round of the beds. Both matter in Ghost's strike on Ward 3 (see the Ward 3 stage) |
| Val Okonkwo, the security officer | Main Corridor and the Security Office | Patrols near her checkpoint (see the Val stage) |
| Gary Whitlock | IT Department | Never leaves his chair. Sips from a cold mug at his desk |
| Ernesto Bautista, night porter | Night Handover room (east table) | Waits there for radio calls. Breaks at the boiler, the water cooler and the microwave |
| Hodan Warsame, night domestic | Night Handover room (centre table) | The same, and joins Ernesto at the boiler and the cooler |

Ernesto and Hodan (until late in the night, on some routes) get up about two seconds after you walk into the Night Handover room, meet at the boiler on the north wall and talk for about fifty seconds, then go back to their seats. After that they take a break every few minutes of game time, or sooner when you come out of Dr. Kim's office or arrive from the ward. A pass through the room is only a few seconds, so stay a moment if you want to hear them. They talk only to each other, and only when you are in the room.

### Warm-up: Your First CyberChef Recipe {#warm-up}

Do this once you have the **Ward Clerk's Laptop** (in the Night Handover room) or the **CyberChef Workstation** (in the server room). It uses made-up data, not anything from the game.

1. \==action: Open CyberChef and clear the recipe== if anything is in it.
2. \==action: Type `Fcner xrl` into **Input**==.
3. \==action: Search for `rot13` and double-click **ROT13**==. The output reads `Spare key`.
4. \==action: Clear the input and type `V2FyZCBsaW5r`==. ROT13 now gives nonsense. ==action: Remove ROT13 and add **From Base64**==. The output reads `Ward link`.
5. \==action: Clear the input and type `5369646520646f6f72`==. ==action: Remove From Base64 and add **From Hex**==. The output reads `Side door`.

You have just seen three ways of rewriting text so it is not obvious at a glance. The next section explains how to tell them apart.

## Concepts {#concepts}

You do not need to read all of this before you play. Use it when you reach each idea, and again when you answer the questions afterwards.

### When the Access System Is Down {#access}

Access control has two halves. **Authentication** asks who you are. **Authorisation** asks what you are allowed to do. A hospital's badge system does both, from a central server that knows every card and every door group. When ransomware encrypts that server, every reader keeps working as a piece of hardware but has nothing to ask. The doors do not open, and nobody can issue a new card.

What is left is older and simpler:

| What still works | How it opens a door | What it costs an attacker |
| --- | --- | --- |
| A mechanical override key | Whoever holds the key | Persuading the holder, or picking the lock |
| A reader on its own offline controller | A card that already exists | Taking or being given an existing card |
| A person standing at the door | Whatever they decide to believe | Giving them a reason, or a pass they trust |
| A keypad | Four digits | Finding or working out the digits |

In this mission the Crisis Protocol Notice in reception explains the position to staff. The notice is useful to you too: it tells you which door types will still respond, and so where your effort should go.

> Question: The server room reader is on a standalone offline controller, "UNAFFECTED" by the attack. That choice kept one door working. It also made one person's card the only way through that door. What does that do to the risk, and who does it fall on?

### Trust as a Credential {#trust}

A lot of what opens doors tonight is a person's belief. Three ideas are worth having words for.

**Pretext.** A story that explains why you should be here ("I am the consultant Dr. Kim called in"). A pretext works until somebody can check it, and tonight nobody can check anything. When the booking is later pulled from the visitor system, the story stops working, because now somebody can disprove it.

**Vouching.** Someone the gatekeeper already trusts says you are fine. It beats an anonymous phone call because the gatekeeper has met the voucher. The voucher puts their own name against yours, so they will only do it if they trust you.

**Rapport and leverage.** People give more to someone who treats them as a professional. They also respond to evidence that you have read their file. Both work because they rest on something real about the person you are talking to. Which you use, and what you do with what you learn, is your decision.

The hospital's own weakness here is a normal one. Everyone is exhausted, the systems that check people are gone, and the habit of being helpful is still there.

**Nobody asks.** Watch the two night staff in the Night Handover room. A stranger walks in, picks up the ward clerk's laptop and a blank contractor lanyard, and neither of them challenges you. Ernesto says "You with IT? Somebody ought to be", and takes whatever you answer on trust. This is the everyday version of tailgating and pretexting: people assume that anyone who is already inside belongs there, and loose equipment and spare passes are as good as a key. The overheard radio talk teaches a second point, that a name security is looking for becomes ordinary gossip within a minute.

> Question: Hodan says "Good. I clean floors. I don't do lists." Why is a member of staff who does not check a stranger's story a weakness, and what could the hospital have done so that she did not have to?

> Question: Val Okonkwo says "Tonight I am the access control system. Me, a torch and a radio." What does that sentence tell you about where the risk moves when automated checks disappear?

### Pin-Tumbler Locks and Lockpicking {#lockpicking}

Most of the key locks here are pin-tumbler locks. Inside the cylinder are stacks of pins of different lengths. The right key lifts each stack to exactly the height where the split between its two pins lines up with the edge of the plug (the **shear line**), so the plug can turn.

A pick works because no lock is made perfectly. When you put light turning pressure on the plug with a **tension wrench**, one pin stack carries more of the load than the rest. It **binds**. You lift that pin until it sets, the plug turns a hair, and a different pin binds. You repeat until every pin has set. Too much tension makes every pin bind at once and nothing moves; too little and the pins fall back.

The skill is feel. You are not forcing the lock, you are reading it. The in-game minigame lets you do the same by watching which pin is binding.

To learn more in game, open your phone and choose **[Send me a field guide.]** then **[The lockpicking guide.]**. It is on offer from the start.

> Question: The picking minigame goes wrong when you push too hard on the tension. What does too much tension do to the pins, and why does that mean a light touch opens locks faster?

### Defaults, Reused Secrets and Institutional Dates {#weak-secrets}

Most of the PIN pads and passwords here are weak because of what is behind them, not how they are built. People reuse what they already remember: a family name and a year, the organisation's name, the year the building opened. Organisations do the same. A safe is set to something everyone can remember, and then it is never changed.

| What you notice | What to try |
| --- | --- |
| A note on a monitor listing "embarrassing" passwords | Each one on the screen the note is stuck to |
| A code everyone could recite (an anniversary, a date on a wall) | That date as four digits |
| A diary entry reminding someone to change a code | The code written beside the reminder |
| Complaints about a code in an audit list or on a notice board | The thing the complaint says it is set to |

Shared and reused credentials are the same problem at scale. One password used across several systems means the weakest of them decides the strength of all of them.

> Question: A passage in an audit list says a safe's keypad has never been reset and that this has been flagged at three audits. Why do you think nobody fixed it, and what would a better process look like?

### A Lock That Talks Back {#oracle}

Some devices tell you more than "right" or "wrong". An **oracle** is any system whose answers leak information about a secret. In this mission an ENTROPY device called the PIN Cracker clamps onto a four-digit keypad and shows two numbers for each guess: how many digits are the right digit in the right place, and how many are right but in the wrong place. While you carry it, the keypad never locks you out. Without it, a keypad in this mission locks after five wrong codes (the pad shows LOCKED and closes), though opening it again gives you five more and your earlier guesses stay in its log.

You can see how powerful this is with a made-up safe. The secret is a four-digit code you do not know. Here are three guesses against a code of `5039`, with the lights you would see (green means right place, amber means right digit in the wrong place):

```
guess   green  amber
1234      1      0       the 3 is in the right place; 1, 2 and 4 are not in the code
5601      1      1       the 5 is in the right place; the 0 is in the code, wrongly placed
5890      1      2       the 5 is in the right place; the 9 and the 0 are in the code
```

From the first guess alone you can rule out the digits 1, 2 and 4 completely. After the third, only four codes out of ten thousand are consistent with everything you have seen: `1809`, `5038`, `5039` and `5084`. At most two more guesses finish it. You can check any of those four against the three rows above.

The lesson is general. A system that tells an attacker how close they got is leaking. A correct design says only "wrong", and locks out after a few tries.

To learn more in game, ask HaX for **[Send me a field guide.]** then **[The note on the PIN oracle.]** once you have found the device.

> Question: In the example, the first guess `1234` already removes three digits from the search. What is the best kind of first guess if you want to remove the most digits, and why?

### Encoding Is Not Security {#encoding}

Three schemes turn up in the field guides. None of them has a key, so none of them protects anything. They change the alphabet the data is written in.

**ROT13** is a Caesar cipher with a fixed shift of 13. Each letter moves 13 places: `A` becomes `N`, `B` becomes `O`. Spaces, digits and punctuation are left alone, so word lengths and shape survive. Because 13 is half of 26, running ROT13 twice gets you back to the start.

```
plain   N i g h t   h a n d o v e r
ROT13   A v t u g   u n a q b i r e
```

So `Night handover` becomes `Avtug unaqbire`. The giveaway is text that keeps normal spacing and word lengths but reads as gibberish, with no `=` padding.

**Base64** rewrites any data as printable text, using `A` to `Z`, `a` to `z`, `0` to `9`, `+` and `/`. It groups the bytes into blocks and writes each as one of 64 symbols, so its length is a multiple of four and it often ends in one or two `=` signs as padding.

```
plain     Ward link
Base64    V2FyZCBsaW5r
```

**Hexadecimal** writes each byte as two characters from `0` to `9` and `a` to `f`:

```
S  ->  53      i  ->  69      d  ->  64      e  ->  65
Side  ->  53696465
```

So `Side door` becomes `5369646520646f6f72`. Only digits and the letters `a` to `f`, in pairs, means hex.

| What you see | What it probably is | What to try |
| --- | --- | --- |
| Scrambled letters, normal word lengths, no `=` | ROT13 (a shift cipher) | ROT13 |
| Mixed-case letters, digits, `+` or `/`, maybe trailing `=` | Base64 | From Base64 |
| Only `0` to `9` and `a` to `f`, in pairs | Hex | From Hex |

To learn more in game, open your phone and choose **[Send me a field guide.]** then **[The CyberChef guide.]**. It appears once you have read a certain coded note.

> Question: You find a note that reads `U3BhcmUga2V5`. Without decoding it, give two reasons you can be sure it is Base64 and not a shift cipher.

### Insiders and the Paper Trail {#insider}

Somebody on the inside held the door open for the attack. Insiders are hard to find because they have a reason to be where they are. Tonight's clues are ordinary documents: a rota, a post log, a visitor book with a line struck through, a handover board, a security officer's notebook. None of them says "this is the person". Each says one small thing, and the answer comes from putting them next to each other.

The reasoning is one you can check yourself. List every person who could have done it. Cross off anyone one fact rules out. Look for the one fact that points at somebody, and ask whether a second, independent source agrees. Here that means a rota that does not list the person, and a post log that does. A name that fits a hunch but not a document is not a finding.

> Question: Two different people in the hospital call themselves "security" tonight. What kind of evidence separates them, and why does a badge number carry more weight than "he is not on the rota"?

### Devices on the Network {#devices}

Modern hospital equipment is networked. Infusion pumps, ventilators and monitors report to a central system, and some of them take commands from it. That helps the staff, and it gives an attacker who is already inside the network a route to the bedside. The attack on Ward 3 works this way: a device that should run at the rate on the patient's chart is told to run at a different one.

Three ideas let you reason about it.

**Isolation.** The fastest defence is to take the device off the network. A pulled network lead cuts the attacker's control, and a pump that loses its connection carries on with the settings it already has. That is a trade. You stop new commands, but anything already changed stays changed until a person fixes it by hand.

**An independent source of truth.** A bedside monitor that reads straight from the patient's leads is not on the network, so the attacker cannot touch what it says. A paper chart does the same job for the prescription. When the networked screens and the local ones disagree, believe the local ones, and the disagreement tells you which device to look at.

**An unlogged connection.** A network log is only useful if it is complete. A connection nobody can account for is where an attacker is likely to be.

> Question: Pulling the network lead from the wrong pump does not harm that patient, yet the game treats it as a cost. What does the wrong guess cost the ward, and why does a real hospital care about that as much as the pump itself?

### Ransomware, Backups and the Cost of Each Way Back {#ransomware}

Ransomware encrypts the data and sells you the key. A hospital's real options for getting back are few:

- **Pay**, which is usually the fastest, funds the attacker, and does not guarantee the attacker's software is gone from your systems.
- **Restore from backups**, which is only as good as the backup you can still trust. A backup taken after the attacker got in may carry their tooling with it. A **restore point** is a snapshot you have checked is clean.
- **Use an offline or air-gapped copy of the keys**, which the attacker could not reach, and which is slower.
- **Combine sources**, using one party's material to speed up another's.
- **Take the attacker's own keys**, if they offer them. They work, and they leave the attacker with a way back in.

Each option trades time, money, patient risk and who ends up with a way back into your network. The game does not rank them, but it does show you the cost of each route on the console before you confirm. Where it gives numbers, treat them as estimates. The point of the scene is that planning for this before the attack is cheaper than choosing between these options during it.

> Question: Gary Whitlock costed the fix at £85,000 and sent seven warnings. Where, in the list above, would that spend have changed which options you had on the night?

## Stuck? Hints, Stage by Stage {#hints}

Find the stage you are on. Read the hint, then go back and try. If you are still stuck, open **Nudge**. Open **Recipe** last.

> Tip: Before you open any hint, ask yourself three questions. What is this clue made of, and what does its own description say? What shape does the lock want: a key, a card, a word, four digits? And have I actually looked everywhere the last room offered?

### Before the First Lock: The Night Desk {#hints-start}

**Where:** reception, at the start. **Goal:** get signed in, and get a way into the IT department.

![Bernie Nwosu on the night desk, with the sign-in choices]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/04-bernie-key-npc.png)

> Hint: No badge will open anything tonight, so the first lock is a person. Who has the key hook, and what would make her willing to use it?

<details markdown="1">
<summary>Nudge</summary>

Read the **Crisis Protocol Notice** and the **Reception Desk Visitor Log** before you talk to her. The notice explains why no card works. The log has your booking on it, with a line scored through in a different pen and no initials against the change. Note that, because it matters later.

Bernie Nwosu is the night coordinator, and she holds every mechanical override key on a hook behind the desk. She signs you in however you talk to her, but the **IT Department Override Key** is another matter. If you are curt or pushy with her, she keeps the key on her hook and you pick the IT door instead (it is an easy lock), or come back with Dr. Kim's signed badge (see the next stage) and she hands it over on Kim's name. If you first meet her after your booking has been pulled, she hands the key over anyway. Being straight with her gets you the key, and she remembers it. Later in the night you may need somebody to speak for you, and that is only possible for someone who trusts you.

**Learn it:** ==action: Read the visitor log slowly== and say who could have scored out your booking, given who has been behind the desk all night. Then ask Bernie.

**To learn more in game:** open your phone, choose **[Send me a field guide.]** then **[The lockpicking guide.]**. You can pick the IT door instead of asking for the key.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the Crisis Protocol Notice and the Reception Desk Visitor Log==.
2. \==action: Talk to Bernie Nwosu== and answer in your own way. She signs you into her log.
3. \==action: Take the IT Department Override Key== if she gives it. If she does not, pick the IT door or return with Kim's badge.
4. \==action: Head through the Ward Vestibule, the Ward Approach and the Patient Ward==, then along the Ward Link to the Main Corridor.

</details>

> Warning: Bernie may refuse the key if you were rude, and it is not a dead end (pick the door). The override key opens the IT department and nothing else. The server room is not on any key, and nobody can cut you a card.

### Dr. Kim and the Way Through the Hospital {#hints-kim}

**Where:** the Patient Ward, the Ward Link, the Main Corridor, then the Night Handover room and the CTO Office. **Goal:** find Dr. Sarah Kim, and learn what she can and cannot do (the task to see her is optional).

> Hint: Dr. Kim called you in. Find out what her authority is worth tonight, and look around the ward on the way.

<details markdown="1">
<summary>Nudge</summary>

From reception the route is east through the Ward Vestibule and Ward Approach, then north into the Patient Ward. Leave the ward by the west door to the Ward Link, go north up the Main Corridor, and north again into the Night Handover room. The doors off it are the Boardroom (west), the CTO Office (north) and the IT Department (east).

Dr. Kim cannot authorise you, but she signs your paper badge and points you at Gary. Ask her about anything still offline in the building. She will not tell you the Boardroom keypad code ("Security asked me to keep that room shut tonight"), but her eyes go to the **Dr. Kim's Desk Diary** on her desk, which has it. The Estates Audit Snag List (item 20) says the same: the CTO keeps the code in her diary. Sister Doyle in the ward is optional. She is also the first person you meet who is not asking you for anything. While you are there, read the notice pinned up by the nurses' station: you will want it again later.

Any red ransomware screen can be read. Reading one completes the optional task about identifying who you are up against.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Walk to the Patient Ward and talk to Sister Doyle== if you want to (optional).
2. \==action: Continue to the Night Handover room and enter the CTO Office==.
3. \==action: Talk to Dr. Kim==. She signs your badge.
4. \==action: Read any ransom screen== (for example the Infected Terminal in the IT Department, or the Reception Workstation).

</details>

> Warning: The Visitor Badge (Countersigned) Dr. Kim gives you proves a person vouched for you. No reader will honour it, but Bernie will: if she kept the IT key from you, choose the option about Kim's signature when you talk to her again.

### The Night Handover Room: Two Staff on a Break {#hints-staff-room}

**Where:** the Night Handover room, which you cross to reach IT, the CTO Office and the Boardroom. **Who:** Ernesto Bautista (night porter) and Hodan Warsame (night domestic). **Goal:** optional. Take the free equipment, read the board and the snag list, and notice what the two staff do and do not do.

> Hint: Two people are in the room and neither one stops you. Notice what you can pick up in front of them.

<details markdown="1">
<summary>Nudge: what they do and when</summary>

They start a break about two seconds after you come in, and again every few minutes. The boiler break lasts about fifty seconds, the cooler break about half a minute, and Ernesto sometimes goes to the microwave alone. Nothing opens because they are away from their seats. The clues in the room (the **Night Handover Board**, the **Estates Audit Snag List**, the **Ward Clerk's Laptop** and the **Wrapped Contractor Lanyard**) are free to take and read whether they are sitting or standing at the counter.

Their talk is the sort a night shift has, about lab runs on foot and a bed list on the back of a menu. It holds no code and no clue. Two things are worth hearing. Once Gary has handed over the card, the radio says security want a visitor, which is the booking being pulled (the Val stage explains why that matters). Once Val has cleared you, the radio says the visitor checks out, and Hodan asks "Checks out with who, though?". Each of these plays once, only if you are in the room.

If you talk to either of them, they take you for whoever you say you are.

Late in the night, on every route except offline-keys-only, you may see Hodan somewhere else. See the spoiler below. They know nothing about the override or the badges and they give you no item, code or task. Once your booking has been pulled, Hodan has something she noticed earlier in the night, if you think to ask her.

**Learn it:** ==action: Write down every object in the room you could walk out with== and who, if anyone, would have noticed. Hodan comments once when you take the laptop ("Clerk'll want that back. Just saying."), and that is all.

</details>

<details markdown="1">
<summary>Spoiler: Hodan on the ward</summary>

After the first patient in Bay B has died (paid, free keys or both key sets), the first time you are on the Patient Ward Hodan walks in from the ward hall carrying a bed pack, says "Bed pack for Bay B. Won't be long.", and walks out towards the Ward Approach. On the combined route that first death comes about half a minute after the restore aftermath. It happens once, only if you have not hurt her or the night staff and no Ward 3 emergency is live. From then she is no longer in the Night Handover room, and Ernesto and Hodan stop their exchanges there.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Walk into the Night Handover room and stay for a few seconds== to see the pair meet at the boiler.
2. \==action: Read the Night Handover Board and the Estates Audit Snag List==.
3. \==action: Take the Ward Clerk's Laptop and the Wrapped Contractor Lanyard== if you want them. The lanyard is one way past Val later.
4. \==action: Optionally talk to Ernesto and Hodan==.

</details>

> Warning: If you hit one of them, both stop their breaks, the one you hit turns on you whenever you are close in this room, and the credits record it. The Boardroom, IT and Dr. Kim's office are all off this room, so you cross it often.

### Gary Whitlock and the Server Room Card {#hints-gary}

**Where:** the IT Department, east of the Night Handover room. **Lock:** a key lock on the door (easy). **Goal:** get the **Server Room Keycard** from Gary.

![Choosing the override key for the IT Department door]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/09-it-door-key-lock.png)

> Hint: The server room reader only takes a card that already exists, and Gary Whitlock holds the only one. What does a man who has been ignored for six months want from the next person through his door?

<details markdown="1">
<summary>Nudge: getting in and getting the card</summary>

Use the override key on the door, or pick it. Gary hands over the card whichever way you approach him, so none of them is a dead end. Warmth and respect for his work get you the card plus more. A cold, transactional approach gets the card and nothing else. A blunt accusation makes him defensive, though he still hands it over. If you take the card by force, it drops with the spare lanyard. Whichever way you choose, you leave with the card.

Walking out without the card costs nothing and starts nothing. He is still there when you come back.

</details>

<details markdown="1">
<summary>Nudge: when the card changes hands</summary>

Getting the card is what burns your cover. If you stay talking after the card changes hands, his radio crackles: security control is asking about a visitor with no booking on record. Gary hears it, works it out and says "That'll be you, then." Agent HaX texts at once to say your booking has been pulled, and sends a second message when you walk into the Night Handover room. Nothing has gone wrong. This is the moment the mission changes shape: from here nobody can check you, so everybody can disprove you. The Val stage covers what to do about it.

</details>

<details markdown="1">
<summary>Nudge: the filing cabinet</summary>

The **IT Filing Cabinet** in the room is a key lock (easy). It holds **Gary's Email Archive**, **Dr. Kim's Reply** and a **CryptoSecure Recovery Services Document**. Gary lost the key years ago. The cabinet is worth opening, and Gary reacts to what is in it. If you put the seventh warning in front of him he treats you differently, whatever state he was in before.

**Learn it:** ==action: Open the picking minigame on the cabinet== and notice which pin binds first. Then read the lockpicking guide for why the order is not left to right.

</details>

<details markdown="1">
<summary>Nudge: Gary, his mug and the copier</summary>

Gary does not leave his chair all night. He sips from a cold mug on his desk and nothing else in the room moves him, so his view of the room and of anyone with a pick in their hands is the same as ever.

Once the conversation in which the keycard changes hands has closed, wait a few seconds. The photocopier by the wall runs, and a **Downtime Fault Log** lands on its tray. It is a blank form for wards to fill in by hand while the systems are down. It holds no code and no clue and you can leave it. It shows what staff do when the IT fails: they fall back on paper, and paper ends up on trays and desks. If Gary is knocked out before that conversation ends, the copier does not run.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Unlock the IT Department door== with the override key (or pick it).
2. \==action: Talk to Gary Whitlock== and ask about the server room.
3. \==action: Take the Server Room Keycard== when he gives it, or by whatever route you chose.
4. \==action: Optionally, pick the IT Filing Cabinet and read what is in it==.
5. \==action: Optionally, wait a few seconds after the card changes hands== and pick up the Downtime Fault Log from the photocopier tray.

</details>

> Warning: The reader logs every swipe, and the card has Gary's name on it. Gary will want your report to say how you came by it.

### Gary's Workstation and the Sticky Note {#hints-gary-pc}

**Where:** the IT Department. **Lock:** the password on **Gary's Workstation**. **Goal:** read his notes on the backup server.

> Hint: The password is not hidden. Somebody has written the likely candidates on a note and stuck it to the monitor.

<details markdown="1">
<summary>Nudge</summary>

Read **Gary's Password List**. It lists a short run of passwords he describes as embarrassing. They are built from the same sorts of facts as the codes in this hospital. One of them opens the workstation. Look at each and decide which would be the habit of a man who has used the same ones for four years.

**Learn it:** ==action: Before you type anything, rank the entries on the note== by how likely each is to be reused on a work machine. Then test your ranking.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read Gary's Password List==.
2. \==action: Try the entries on Gary's Workstation one at a time==, exactly as written.
3. \==action: Open the notes it holds and read them==. They are about the backup server; [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/) picks that up.

</details>

> Warning: The password box is case-sensitive, with no extra spaces. If an entry is rejected, check you copied it exactly before assuming it is wrong.

### Val Okonkwo and the Security Office {#hints-val}

**Where:** the Main Corridor, then the **Security Office** at its west end, then the Server Room beyond. **Lock:** a key lock on the Security Office door (easy), with Val Okonkwo standing in front of it. **Goal:** get through the Security Office.

> Hint: Whoever stands at that door decides if it opens tonight. A person can open it, a key can, a pick can. What does Val need to believe before she acts?

<details markdown="1">
<summary>Nudge: what changes once you hold the card</summary>

Before Gary's card changes hands, a plain first meeting with Val gives you different options: the consultant line gets a friendly answer and a pointer back to Gary's card, while an evasive answer gets a standoff. Once the card has changed hands, your booking is pulled from the visitor system. The challenge comes the first time you enter the Main Corridor after that, and she meets you with a very different question: security control says no consultant was ever booked. You hear it first from Gary's radio, then from HaX, and on your way back through the Night Handover room the porter and the domestic hear the same news over their radio. The challenge is not a failure of the mission, and none of the ways past her costs you the mission.

Ways past her:

- a real hospital pass, blank and without a name. One that Gary or Sister Doyle hands you themselves is checked by radio with them, and passes. Once your booking has been pulled, both have a line for it ("Someone's pulled my booking with security. I need something that holds up." for Gary, "Security think I was never booked in. I need a way back up that corridor." for Doyle). Gary needs you to have earned some goodwill and says no once if you have not, and Doyle only agrees if you have already shown real care for the patients. A contractor pass you simply picked up (the wrapped one in the Night Handover room, or Gary's from the floor) needs a story that fits it: Val asks what you are doing with an IT pass, and only "IT sent me for the server room reader. It's on its own controller." fits. A wrong story costs you goodwill, and she will not hear a second story for that pass. An agency pass (the Bank Staff Lanyard) that you take from Sister Doyle by force is refused
- somebody she trusts vouching for you: Bernie will put her own name against you, but only if she trusts you
- Dr. Kim's countersigned badge: Val radios Dr. Kim, who confirms her own signature. If Kim has been knocked out, Val gets static and cannot clear you
- earning it by how you have treated Val yourself, which takes a good deal of goodwill (picking her door in front of her costs you some of it)
- picking her door while she is walking away from it
- force, which Val will answer

Your choice of route is recorded and read back to you at the end.

</details>

<details markdown="1">
<summary>Nudge: picking near her</summary>

The Security Office is a key lock (easy). If Val sees the pick in your hands, she stops you. The first time she gives you a chance to explain, and she logs it. The second time she is much less forgiving.

**To learn more in game:** ask HaX **[My booking's been pulled. What are my options?]**.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Go to the Main Corridor and talk to Val Okonkwo==.
2. \==action: Show her a lanyard (with a story that fits it), ask Bernie to vouch, or pick the route you prefer==.
3. \==action: Walk through the Security Office to the west door==, the Server Room.

![Val Okonkwo at the Security Office checkpoint, with the response choices]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/14-val-checkpoint.png)

</details>

> Warning: If you start a fight with Val she stops talking to you for the rest of the night. The Security Office door can still be picked once she has walked away from it.

### The Supervisor's Wall Safe (Optional) {#hints-wall-safe}

**Where:** the Security Office, once you are through. **Lock:** the **Supervisor's Wall Safe**, a four-digit PIN. **Goal:** optional evidence about who ordered the drills.

> Hint: No note, rota or diary in the building gives this code, and Val does not have it. Something that reads a keypad back to you does.

<details markdown="1">
<summary>Nudge</summary>

This is the PIN Cracker's other target. Pick the **Sealed Equipment Case** behind the rack in the Server Room, take the cracker and bring it back here. Clamp it on and use the lights as in the emergency safe stage. Without the cracker, five wrong codes lock the pad (it closes; open it again for five more, and your earlier guesses are kept). With the cracker in your inventory the pad has no limit and shows the lights. HaX has an option for it (**[There's a keypad safe in Val's office. No code anywhere.]**) once you have seen it, until you use it, name the insider, open the safe or enter the fourth flag at the lockbox. Inside are a drill override form with one man's name on both overrides, and a stack of blank contractor passes.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Pick the Sealed Equipment Case and take the PIN Cracker==.
2. \==action: Return to the Security Office and clamp the cracker onto the wall safe==.
3. \==action: Read the Drill Override Authorisation==. It counts as insider evidence.

</details>

### The Server Room {#hints-server-room}

**Where:** the Server Room, west of the Security Office. **Goal:** get in and plug in your SAFETYNET Field Kit.

> Hint: This door wants Gary's card, not a key and not a pick. Inside, the **Spare Network Port** is the only connection in the building that reaches the backup server, and your **SAFETYNET Field Kit** plugs into it. That sets up the Kali Console and the **SAFETYNET Drop-Site Terminal**. The room also holds the CyberChef Workstation, the Hospital Recovery Console and a rack with a lockbox in it.

<details markdown="1">
<summary>Nudge</summary>

The Server Room card reader does not take a key and cannot be picked, so the way in is the keycard from Gary Whitlock in the earlier stages. Once you are inside, the one thing to do before anything else is plug the **SAFETYNET Field Kit** into the **Spare Network Port**. That is what puts the Kali Console and the Drop-Site Terminal in the room. Then look at the rest of the room: the Printed Note in the rack and the lockbox beside it each have a stage of their own below.

**To learn more in game:** the server work itself is in the companion sheet. This stage only gets you in and set up.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Use the Server Room Keycard on the reader==.
2. \==action: Walk in and plug the SAFETYNET Field Kit into the Spare Network Port==.
3. \==action: Look around the room== (the CyberChef Workstation, the Hospital Recovery Console, the rack, the Printed Note taped inside it and the **ENTROPY Lockbox**).

</details>

> Warning: The reader only responds to a card that already exists. If it refuses you, check the Server Room Keycard is in your inventory.

> Note: The server work has its own sheet, so you can play the rest spoiler-free and tackle the network yourself. Open [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/) when you want the hints for the backup server and its flags.

### The Printed Note in the Rack {#hints-decode}

**Where:** inside the rack door in the Server Room, with the CyberChef Workstation next to it. **Clue:** **Printed Note, Taped Inside the Rack**.

> Hint: The letters are wrong, but the word lengths and the spaces look right. Whoever wrote it was hiding it from a passing glance, not from you. Think about what simple cipher keeps word lengths.

<details markdown="1">
<summary>Nudge</summary>

CyberChef's **Magic** operation will not crack this one. A fixed shift of the whole alphabet is one of the oldest ciphers; the CyberChef guide lists its common names. The note is not a lock input. It tells you something about what the person who wrote it expects the hospital to do.

**To learn more in game:** open your phone, choose **[Send me a field guide.]** then **[The CyberChef guide.]**.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Take the CyberChef Workstation== from the Server Room.
2. \==action: Paste the note into **Input**==.
3. \==action: Add **ROT13**== (search for it) and read the output. Thirteen is the usual shift.

![The coded note from the rack decoded with ROT13 in CyberChef]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/16-cyberchef-rot13.png)

**Learn it:** ==action: Decode the first word of the note by hand==, shifting each letter back 13 places, then check it in CyberChef.

</details>

> Warning: ROT13 is its own reverse. If the output still looks like nonsense, you have probably run it twice or on the wrong text.

### The ENTROPY Lockbox {#hints-lockbox}

**Where:** the rack in the Server Room. **Lock:** the **ENTROPY Lockbox**, bolted inside the rack. **Lock wants:** the fourth flag from the backup server. **Goal:** open it and see what ENTROPY left in it.

> Hint: The lockbox keypad wants a long code, not a PIN, and it is on no hospital asset list. The code is something you recover from the server, not something written on a note in the building.

<details markdown="1">
<summary>Nudge</summary>

The drop-site terminal takes only the first three flags. If you try the fourth there, it tells you the code is from Ghost's log and belongs to the lockbox in the rack. Enter it at the lockbox itself. Nothing in the hospital changes how it opens: it is the flag from the server work, and you can use it as soon as you have it, before or after you decide how the hospital recovers.

Inside are three things: **Ghost's Key Drive** (the attacker's own key set, one of the two pieces of the combined recovery), **Ghost's Operational Manifesto** (Ghost's own account of why this hospital) and an **Affiliate Handling Note** (how ENTROPY treats its inside contact). HaX texts you about what you find. If you have not yet chosen a recovery route, taking the key drive gets a text about pairing it with the offline keys (it can wait until Ward 3 is quiet). HaX also texts you a badge number from Ghost's log: at once if the Ward 3 strike is not coming, and otherwise a little while after the ward emergency is over. That later text is left out if you have already read the Night Security Post Log; the number is still yours. Opening the lockbox starts the Ward 3 strike a few seconds later, unless you have already paid or already used Ghost's keys (see that stage), so be ready to go to the ward.

**Learn it:** ==action: Read the Affiliate Handling Note slowly== and say what it tells you about how the attackers expected to deal with an outside responder, and which earlier moment in the night it explains.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Get the fourth flag from the server work== (see [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/)).
2. \==action: Enter it at the ENTROPY Lockbox in the rack==, not at the drop-site terminal.
3. \==action: Take Ghost's Key Drive and read the manifesto and the Affiliate Handling Note==.
4. \==action: Go to the Patient Ward at once== if the Ward 3 clock has started. It does not start if you have already paid or already used Ghost's keys.

</details>

> Warning: Opening the lockbox arms the Ward 3 strike a few seconds later, unless you have already paid or already used Ghost's keys, so do not open it with something half-finished that you cannot leave.

### Who Sold Ghost This Hospital: The Seller Thread {#hints-seller}

**Where:** the briefing, the Boardroom, your phone, and the second flag from the backup server. **Goal:** the aim **Who Sold Ghost This Hospital**, which starts as you arrive at the hospital. Its one task is **Find who sold Ghost the way in**.

> Hint: HaX does not know who sold Ghost this hospital, and asks you to find the proof. Somebody made out a bill for the way in. Where would an attacker keep it, and where would the people who sold it have written it down?

<details markdown="1">
<summary>Nudge</summary>

The briefing names the likely seller as a supplier of attack tools, but HaX asks for proof, not a guess. There are two documents to read and they say different things about the same deal. The printed proposal pinned up in the Boardroom (**Ransomware Incorporated Proposal**) is the seller's pitch, with a percentage cut. The first time you read it, HaX texts that the matching invoice should be on Ghost's server. The invoice is the bill itself, with a flat fee.

The invoice is not in the building. It comes from the backup server with the second flag: the item is **Ghost's Deployment Log and Invoice**, and HaX texts a few seconds after you submit that flag to say who sold Ghost the hospital. That completes the task.

The sales letter in **Dr. Kim's Safe** is a separate thing (see Optional Side Content). Reading it gets a different text from HaX.

**Learn it:** ==action: Put the proposal and the invoice side by side== and work out how one deal can be priced both ways. What does the seller get at each stage?

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Watch the briefing and ask HaX how they got in==, then take the job. The aim appears when you arrive.
2. \==action: Read the Ransomware Incorporated Proposal in the Boardroom== (optional, and it points you at the server).
3. \==action: Submit the second flag from the backup server at the drop-site== (see [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/) for the server work).
4. \==action: Read Ghost's Deployment Log and Invoice== from your inventory.

</details>

> Note: The aim is optional reading, not a gate. The press relay lists the invoice among the things it sends, and the debrief with HaX picks the seller up again, as the target of Mission 3.

### The Emergency Store Safe {#hints-safe}

**Where:** **Emergency Store**, off the east side of the Patient Ward. **Lock:** the **PIN-Locked Safe** (a four-digit PIN). **Goal:** the **Offline Keys**.

![The four-digit PIN keypad on the emergency store safe]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/06-safe-pin-pad.png)

> Hint: The code is something everyone in this building could recite. People have complained about it on notices and audit lists, and the hospital has written the clue on its own wall.

<details markdown="1">
<summary>Nudge: finding the code</summary>

Four places name the kind of code it is: the **Estates Audit Snag List** in the Night Handover room (read item 19), the **Nurse's Handwritten Note** in the Ward Approach, Sister Doyle if she trusts you, and Dr. Kim if you ask her about anything still offline. The **Hospital Founding Plaque** in reception holds the number they all point at. Enter it as four digits.

The same code opens **Dr. Kim's Safe**, which is optional.

**To learn more in game:** once the flag from the backup server's public files is in at the drop-site, HaX has **[I need the offline backup keys]**. The option goes once you have asked for the last step, **[Just tell me where.]**.

</details>

<details markdown="1">
<summary>Nudge: the other way in</summary>

If you cannot find the code, there is a second route. Behind the rack in the Server Room is a **Sealed Equipment Case** with a cheap four-pin lock. No key in the building fits it, so pick it (medium). Inside is the **PIN Cracker** and an **ENTROPY Asset Tag**. Clamp the cracker onto the safe's keypad and read the lights: greens are the right digit in the right slot, ambers are the right digit in the wrong slot. Four or five rows usually settle it.

**Learn it:** ==action: Write your first three guesses on paper before you try them== and predict the lights. If your prediction is wrong, work out which digit you misjudged. The example in the concepts section shows how few guesses are needed.

**To learn more in game:** once you have the cracker, ask HaX **[Send me a field guide.]** then **[The note on the PIN oracle.]**.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the Estates Audit Snag List and the Hospital Founding Plaque==.
2. \==action: Go to Emergency Store and enter the four-digit code on the PIN-Locked Safe==.
3. \==action: Take the Offline Keys==. They go into your inventory. If you open the safe again it says they are already there.

</details>

> Warning: A year on a photograph or a sticky note is not automatically the right one. Check that the clue is about this safe before you type.

### Who Let Them In? {#hints-insider}

**Where:** the Night Handover room, the Security Office, the Boardroom and Val's notebook. **Goal:** work out who inside the hospital helped the attackers, and name them when you can show why.

> Hint: Each document says one small thing. The answer is where two of them agree. Ghost's own records name a badge number, and a badge number is what rotas and post logs are built around.

<details markdown="1">
<summary>Nudge: the trail</summary>

Once your booking has been pulled, go back to Bernie and ask whether anyone has come through tonight who does not belong. Her **Reception Desk Visitor Log** also has a security entry nobody signed. Read the **Night Handover Board** in the Night Handover room: look at Friday's fire drill and who authorised it. Ask Val about drills, and take her notebook (**Val's Pocket Notebook**).

Two documents decide it. The **Night Rota** in the Security Office shows who is on the books for security and the badge number each carries. The **Night Security Post Log** shows who actually stood which post. The log is in the Boardroom. The Boardroom door is a four-digit keypad (medium), and Dr. Kim will not say the code, but her eyes go to her **Dr. Kim's Desk Diary**, and the Estates Audit Snag List says the same. If you try the keypad before you have the code, HaX sends a text, and the phone then offers **[Who'd have the boardroom code?]**.

The badge number you compare against comes from Ghost's operational log. The fourth flag from the backup server is the code for the **ENTROPY Lockbox** in the rack, and HaX texts you the badge number after it opens (if the Ward 3 strike follows, only a little while after the ward is safe, and not at all if you have already read the post log, when the number shows in your phone choice instead), so you cannot finish this stage until the server work gets that far.

**Learn it:** ==action: Make a list of every name and number== you have found, and cross off anyone a document rules out. Then ask which document would be hardest for the person to have faked.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the Night Handover Board==, then take Val's Pocket Notebook from Val.
2. \==action: Read the Night Rota in the Security Office==. It lists Val and her badge, and a note in biro at the bottom says someone is still missing from it, although Estates have been asked.
3. \==action: Open the Boardroom keypad with the code in Dr. Kim's Desk Diary==, and read the Night Security Post Log. It names the badge standing the comms post.
4. \==action: Match that badge to the number in Ghost's log==, which HaX texts you after the ENTROPY Lockbox opens (after the Ward 3 emergency, if there is one, unless you have already read the post log). Then check the rota: the person on the post is not on it.
5. \==action: Open your phone and choose "I know whose badge ... is."== (it appears once the number is found), pick the name (it appears once you have met the person or read the rota or Val's notebook), then give the reason that the badge matches the one on the Night Security Post Log. Or go to the Boardroom and put it to him in person. That option needs the badge number and the Night Security Post Log; the rota or the drill form from Val's wall safe is not enough. Once you hold the badge number and have read the post log, the first time you walk into the Boardroom he opens the conversation himself.

</details>

> Warning: On the phone, HaX only pushes back on a wrong name or a weak reason, and it costs nothing. Accusing someone to their face is different. Put it to Val, Dr. Kim or Gary without a document behind it and it is recorded as a wrong suspect. Dr. Kim, Gary and Val each end the conversation. If you never name the insider, they find you at the Emergency Comms Relay and walk out past you.

### Ghost Reaches the Ward: Ward 3 {#hints-ward3}

**Where:** the Patient Ward (Ward 3), and one other room. **When:** a few seconds after the **ENTROPY Lockbox** in the rack opens on the fourth flag (the drop-site takes only the first three), unless you have already paid or already used Ghost's keys. **Goal:** find the device Ghost has taken and get it off the network before the three-minute clock on screen runs out.

> Hint: Ghost has just shown they can reach the bedside. The lights in the ward have gone to emergency power and a clock labelled WARD 3 PUMP is running. Which device on that ward is on the network, and which one is hurting somebody?

<details markdown="1">
<summary>Nudge</summary>

Do not wait. Ghost's text says three minutes and HaX says Ward 3, now. Sister Doyle and Nurse Raval are busy and a patient is dropping, and neither of them can see why.

Use the same habit as the rest of the mission: look for sources Ghost cannot change. The **Ward 3 Device Register** by the nurses' station lists every device on the ward network and what it delivers. Each patient has a **paper chart** saying what they should be on, and the bedside monitor at the worst-looking bed reads from the patient's own leads and is not networked. Put the three together and one patient's numbers are wrong for a reason a drug can explain.

Taking a pump off the network means pulling its lead. The pump keeps running on whatever settings it already has, so the lead is not the end of it: someone has to put the setting back by hand. Doyle does that once she is free. If you pull the wrong pump you have tied her up with a healthy patient, and the right one waits.

There is also a second way in. In the IT Department, the **Comms Cabinet** has a lead on one port that Gary never logged. Cutting that stops Ghost reaching any ward device at all, but a pump already set wrong stays wrong until somebody finds it.

If you are stuck, ask HaX **[Ghost says one of the Ward 3 pumps is theirs. Where do I look?]**.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Go to the Patient Ward at once==. The clock is 180 seconds.
2. \==action: Read the Ward 3 Device Register==. Bed 2 is on noradrenaline (it holds blood pressure up), Bed 3 on heparin, Bed 4 is the ventilator, Bed 5 a PCA pump.
3. \==action: Read the Bed 2 Bedside Monitor and the Bed 2 paper chart==. The local monitor shows blood pressure 84/48 and falling, against 118/70 on the chart. A pump pushing the noradrenaline rate down would do exactly that.
4. \==action: Interact with the Bed 2 Pump Dock and choose "Pull the lead"==. Doyle resets the pump by hand about eight seconds later, and Mrs Hargreaves stabilises.
5. If you pulled the Bed 3 pump first by mistake, Doyle is stuck silencing its alarm for about 45 seconds and takes about 8 more to reach Bed 2. Pull Bed 2's lead straight away and watch the clock.
6. Alternative: \==action: Go to the IT Department, open the Comms Cabinet and pull the Port 17 Lead== (the grey, unlabelled one). Ghost loses every ward device, but the Bed 2 pump is still on Ghost's rate. Go back to the ward and point Doyle at the Bed 2 pump dock (it reads 0.02 where 0.2 is prescribed), or the nurses find it by hand after about 60 seconds.
7. If the clock runs out, Mrs Hargreaves arrests. The crash team revive her about fifteen seconds later, and she is critical for the rest of the night. The credits record it. About a minute after the ward settles, the estates team restore the lights.

</details>

<details markdown="1">
<summary>Spoiler: what happens to Mrs Hargreaves afterwards</summary>

On the offline-keys-only route, if she arrested on Ward 3 and you read the console's warning about her before you chose, she can die about twenty seconds after Bed 4's window closes. When she does, a **Drawn Curtain** appears at Bed 2 ("The curtain's drawn round Mrs Hargreaves. Her family's inside."), and it is still there after a reload. Sister Doyle says Mrs Hargreaves has died if you are on the ward. Ms Chen in Bed 5, if you talk to her after that and Mr Pryce is still alive, says Mrs Hargreaves was talking to her at midnight. The Bay B deaths on the paid, free-keys and combined routes are told by Doyle's barks, with no Drawn Curtain object at Bed 2. On the combined route the first of those deaths comes about half a minute after the restore aftermath.

</details>

> Warning: While the ward emergency is live, the Recovery Console will not accept a restore and the press relay is on hold. The credits record the outcome as found and isolated, cut at the source, or patient arrested (with or without a revival).

### The Planted Network Device and Ghost's Offer {#hints-ghost}

**Where:** the IT Department (the device), then the Hospital Recovery Console. **Goal:** hear what Ghost wants, and decide whether to take it.

> Hint: A small gadget in the IT Department is not hospital equipment, and somebody has been trying to reach you through it. You can ignore it. Nothing forces you to listen, but you will not know what Ghost is offering.

<details markdown="1">
<summary>Nudge</summary>

Pick up the device in the IT Department and Ghost starts talking to you on its text screen. If you take it late, Ghost greets you with "You found it at last. I've been sending you messages for a while."

Ghost reaches you in several places. After the second flag a text arrives about nine seconds later, and after the third about sixteen seconds later, each of which you can open from your phone or the device. At the Hospital Recovery Console, the first time you touch it once you hold a verified restore manifest, a narrator line says "The recovery console rings. Ghost is calling.", then the terms play as a video call. Ghost's second pitch is the decision and its cost: send the board papers and Gary's warnings from the comms relay, and the keys leave Ghost a way back in. You can answer on the spot or say you need time. If you said you needed time, the next touch of the console asks again. After you choose how to recover, Ghost texts once more. On the paid route Ghost signs off with "That's all from me." On the other routes the sign-off is "Go and see to your ward." The offer is free keys in return for a promise to publish tonight's evidence. Whatever you say is remembered at the Emergency Comms Relay. Accepting the offer does not spare Ward 3 until those keys are used.

The offer does not come during the Ward 3 emergency. It waits until the ward is safe.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Pick up the Planted Network Device in the IT Department== and read what Ghost sends.
2. \==action: Open the Hospital Recovery Console== once you hold the restore manifest. The narrator says the console is ringing, then Ghost's video call starts.
3. \==action: Listen to the terms all the way through==. If you close early it replays next time.
4. \==action: Accept, refuse, or say you need time==. Accepting unlocks Ghost's keys as a fourth recovery option and the screen answers "Connection held open." Refusing ends with "Then you'll pay me, or you'll do it slowly. Either way the ward waits.", and the screen cuts to black.

</details>

> Warning: Accepting Ghost's offer is a promise. The Emergency Comms Relay checks whether you keep it.

### The Recovery Console {#hints-recovery}

**Where:** the **Hospital Recovery Console** in the Server Room. **Goal:** choose how St. Catherine's recovers.

![The Hospital Recovery Console in the server room]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/30-recovery-console-decision.png)

> Hint: The console shows what it still needs for each option. Read the list before you choose, and think about what each option costs, not only how fast it is.

<details markdown="1">
<summary>Nudge</summary>

The console lists three slots: the **Verified restore manifest**, the **Offline keys** and the **Attacker's key drive**, each shown as loaded or missing. It will not restore anything without the manifest, which is the restore point it can trust and comes from the server work. The offline keys come from the Emergency Store safe. The attacker's key drive is in the **ENTROPY Lockbox** inside the rack, which opens on the fourth flag from the server work. The free-keys tile stays marked as having no keys offered until you accept Ghost's offer.

Pick a route and the console shows what it costs before you confirm, so read the bullets before you commit. In short:

- **Pay the ransom.** The console tile is **Tell Dr Kim to pay**. The quickest, about 30 minutes, and it needs only the manifest. It costs £150,000, which pays for ENTROPY's next attack on another hospital, and Ghost walks away with no trail. Decryption goes host by host and Bay B's monitors come back last. The console expects one death. Paying also closes any unused Emergency Store safe tasks with **Aim closed**.
- **Offline keys only.** Eight more hours on paper observations and nothing paid. The console expects three to five deaths (four to five if Bed 2 has arrested). That is a long time for forty-seven patients. Bed 4 needs somebody on the ventilator bag, and if Bed 2 arrested on Ward 3, Sister Doyle warns that she will not last that long.
- **Both key sets.** About four hours, nothing paid, and it needs the offline keys and the attacker's key drive together. The console expects two deaths in Bay B.
- **Ghost's keys.** The console tile is **Transmitted Keys (the Deal)** once the offer is accepted. Under an hour and free, but only if you took Ghost's offer. Ghost keeps a way into the network, the keys cannot be checked, and you owe them a publication. The console expects one death.

Refusing to pay is whichever of the other routes you can actually reach. A short while after you decide, Ghost texts to say they want a word about it (about 12 seconds after a payment, about 36 seconds after any other route). If you accepted the offer and then paid, that paid text says so. Open the text to hear them out. About a minute later the wards report in. Sister Doyle says what the choice did to Bay B if you are on the ward (nobody speaks if you have knocked her out), and the ops board in the ward changes. On the combined route the first Bay B death comes about half a minute after that. After you choose, keep an eye on your phone: if the ward needs you, HaX tells you. HaX will not say which option is right.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open the Hospital Recovery Console== and read each slot.
2. \==action: Check the slots show what you hold== (the manifest, the offline keys and the attacker's key drive). There is nothing to load by hand.
3. \==action: Pick a route and read its cost bullets==, then confirm or back out.
4. \==action: Check your phone and the ward== afterwards if HaX says someone needs you.

</details>

> Warning: The console refuses to restore with "No verified restore manifest" until you hold one. During a Ward 3 emergency it also says "Restore is on hold until Ward 3 is safe. The pump is on Ward 3, Bed 2." Deal with the ward and try again. Open the companion sheet if you are stuck on the manifest.

> Note: What the console needs from the server work (the manifest and the other key material) is covered in the companion sheet, [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/).

### The Emergency Comms Relay and the Debrief {#hints-finale}

**Where:** the **Emergency Comms Relay** in the Boardroom. **Goal:** the last decision, and the debrief with HaX. What you choose is your decision.

![The HQ debrief with Agent HaX after reporting in]({{ site.baseurl }}/assets/images/safetynet/m02_ransomed_trust/32-hq-debrief.png)

> Hint: The terminal in the Boardroom decides what the public gets to read about tonight. It stays locked until the server work has given you both Ghost's deployment log (the second flag) and the lockbox code (the fourth). After that it holds while Ward 3 has an emergency, until the hospital has chosen how to recover, and for about a minute after the choice while the wards report in. Each hold shows INCIDENT STATEMENT ON HOLD and says why. The Boardroom door itself is a four-digit keypad. You may already have opened it for the post log. If you have not, someone in the building keeps a note of it. If you are lost, ask HaX **[Remind me where we are.]**

<details markdown="1">
<summary>Nudge</summary>

You can transmit everything or keep it internal. The relay lists the base bundle as bullets. If you found optional evidence, one **Also loaded:** line names the invoice, the manifesto, or the insider if you named them publicly. The relay needs the second flag as well as the fourth. The terminal asks you to confirm either choice and lets you back out first. If you have not yet named the insider, expect to meet them here: as soon as you close the relay they step between you and the door, and that scene ends the mission. If you used Ghost's keys and then keep the evidence in, Ghost re-encrypts the pharmacy system. Afterwards, HaX debriefs you in person at headquarters. HaX reads back Ward 3, then the cost of the route. After that you can ask about ENTROPY's structure. HaX then reads back the insider, and what happened to St. Catherine's. Then you choose the remaining questions (who Ghost was, the link to ENTROPY, the phone call that pulled your booking, and the PIN Cracker if you found it, which brings in a hardware specialist). Asked about ENTROPY's structure, HaX says ENTROPY works in cells, Ghost runs Ransomware Incorporated, and the cell leaders answer to The Architect. Near the end HaX comes back to the seller of the way in, and the invoice and the sales letter from Dr. Kim's safe, if you found them, carry into Mission 3.

If optional tasks are still open when you close the relay after naming the insider, or when the debrief reaches its end, a box titled **Before the mission ends** lists them and asks "End the mission now, or keep going?", with the buttons **Keep going** and **End the mission now**. On a walk-out, the relay close waits for that scene first. At the terminal, Keep going leaves you on the same confirm screen, so you can go and finish something and come back. At the end of the debrief, Keep going leaves the credits waiting: the objectives panel shows an **End the mission** button, and the credits start by themselves once nothing optional is open. Nothing is lost by choosing Keep going, and you can reload and still end it later.

One optional task appears late: **Tell Val what you found**. Once Val's booking trouble is behind you and you have either owned the backup server or named the insider, she has a new option ("I said I'd tell you what I found."). It is worth a moment of goodwill, but the **Before the mission ends** box does not list it. If you answered **[Deal.]** when Val asked you to report back, you may hear "You said you'd tell me. Go on." as you pass along the Main Corridor.

</details>

<details markdown="1">
<summary>Spoiler: the moral threads</summary>

Several decisions run through the night, and each shows up in the ending:

- **Gary.** Whether you promise to protect his record, and whether Dr. Kim's signed statement or the board's email about him come into it. Kim's statement completes the optional task **Make sure Gary doesn't take the blame for this**. The toast for that note waits until the conversation closes. If you never raise it, the board's account stands.
- **Dr. Kim and the board vote.** What you tell her to do about the ransom is remembered and read back against what you do at the console.
- **Ward 3.** Whether you find the pump in time, by which route, and who you tie up on the way. The credits record it as found and isolated, cut at the source, patient arrested, or cut before they used it.
- **The recovery console.** Time, money, patient risk and who keeps a way in all pull in different directions, and the console shows each cost before you confirm. Ghost's offer, if you take it, comes with a promise you can keep or break at the terminal.
- **The insider.** You can arrest them quietly, name them publicly (only offered before the relay decision has gone), hand them to SAFETYNET or fight them. If you never name them, they confront you at the terminal and walk out. You can also accuse the wrong person.
- **Civilians and staff.** You can knock out Bernie, Dr. Kim, Gary, Val, the nurses, the night porter, the night domestic or a patient. The debrief and credits record each. HaX tells you at once if you hit one of the night staff. They stay hostile in that room until knocked out, and neither takes a break again.
- **Exposure.** Whether the hospital's failures reach the public, and whether Gary's warnings do.

None of these is scored right or wrong by the game. They change who is safe at the end, what gets said in public, and what SAFETYNET walks away with.

The ending reads your choices back. The credits count the patients who died, and the count depends on the route:

| Route | Deaths in the credits |
| --- | --- |
| Pay the ransom, or Ghost's keys | 1 (one of the two patients in Bay B) |
| Both key sets | 2 (both in Bay B) |
| Offline keys only | 3, 4 or 5, depending on whether Bed 4 is bagged in time and whether Bed 2 is lost as well |

The credits also say what happened on Ward 3, who you named as the insider, whether you published, and whether Ghost's promise was kept.

</details>

After you decide, ==action: finish anything you still want to read, then take the debrief with HaX==.

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Get the Boardroom door open==. It is a four-digit keypad. If you have not already, find the note someone in the building keeps of it.
2. \==action: Check you have finished the server work for the second and fourth flags== (see [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/)). The relay stays locked until both are submitted.
3. \==action: Use the Emergency Comms Relay terminal==. If it says INCIDENT STATEMENT ON HOLD, read why: Ward 3 may still have an emergency, or the hospital may not yet have chosen how to recover, or the wards may still be reporting in after your choice. Deal with that and come back.
4. \==action: Read what the relay lists== and choose to transmit everything or keep it internal. Confirm, or back out and think again first.
5. \==action: Deal with the insider== if you have not named them. When you close the relay they step between you and the door, and that scene ends the mission.
6. \==action: If a **Before the mission ends** box appears, choose Keep going or End the mission now==. Keep going lets you finish optional tasks first.
7. \==action: Take the debrief with HaX at headquarters== and choose the questions you want answered. The credits follow.

</details>

### What the Tools and Locks Are Telling You {#error-messages}

| You see | It usually means |
| --- | --- |
| The IT department door does not open | You need the IT Department Override Key (Bernie keeps it back if you were rude; show her Kim's signed badge), or pick it |
| The Security Office door does not open | Val has not opened it. Pass her, or pick it while she is walking away from it |
| The server room reader refuses | You do not hold the Server Room Keycard. No key or pick works on that door |
| Gary's Workstation rejects the password | An entry is mistyped or in the wrong case. Copy it exactly as it is written on the note |
| The PIN-Locked Safe in Emergency Store rejects a code | The clue you used is about something else. Check the audit list and the plaque |
| The PIN Cracker shows amber but no green | The right digit is in the wrong slot. Move it |
| CyberChef output is still gibberish after ROT13 | The text is not ROT13, or you ran it twice. Check the shape against the table |
| Val says "Stay where you are" | Your cover has been pulled. Show her a pass, have Bernie vouch, or find another way |
| Val will not talk to you | You went for her. Pick the Security Office door once she walks away |
| Gary says "Get out" | You accused him. A seventh warning from his cabinet can still bring him round |
| The console says "No verified restore manifest" | You have not recovered one yet. It comes from the server work |
| The console says the offline keys are not loaded | The Emergency Store safe is still shut |
| Ernesto or Hodan will not talk and one chases you in the Night Handover room | You hit one of them. They stay hostile in that room and neither takes a break again |
| Nobody is at the boiler and you hear nothing | Both are between breaks, sitting at their tables. Breaks come every few minutes, and you hear them only while you are in the room |
| A box titled "Before the mission ends" appears | Optional tasks are still open. End the mission now, or Keep going and use the End the mission button on the objectives panel later |
| The console says "Restore is on hold until Ward 3 is safe" | The Ward 3 emergency is still live. Find and isolate the pump, then come back |
| The Emergency Comms Relay says INCIDENT STATEMENT ON HOLD | Ward 3 is in an emergency, or you have not yet chosen how to recover. It opens once the ward is stable and the choice is made |
| A pump dock only shows "nothing wrong with it" | The strike has not started. A pump is only on Ghost's rate during the three minutes |
| The Emergency Comms Relay will not open | The server work is not finished, or you have not yet chosen a recovery option |

## Optional Side Content {#optional}

None of these is needed to finish. Each adds evidence or context.

<details markdown="1">
<summary>Dr. Kim's Safe</summary>

A small safe in the CTO Office, set into the wall behind a framed certificate. It uses the same kind of code as the one in Emergency Store. Inside is a sales letter from a security firm, dated in September, that offered the hospital a survey of its exposure. Reading it prompts a text from HaX. The seller's invoice is not here: it comes with the second flag from the backup server.

</details>

<details markdown="1">
<summary>Handing Dr. Kim the offline keys</summary>

Once you hold the Offline Keys, Dr. Kim has an option to take them from you. She says she now has something to put in front of the board besides a cheque. It is optional and does not change which recovery options open. The keys themselves sit in your inventory.

</details>

<details markdown="1">
<summary>Val's notebook and the fire drill</summary>

Val has been logging an unscheduled fire drill and a man nobody can place for weeks. If you ask about drills and treat her as a colleague rather than a gate, she gives you the pages. They help with the insider stage.

</details>

<details markdown="1">
<summary>The ward and its patients</summary>

Sister Doyle, Nurse Raval, Mr Pryce in Bed 4, Mrs Hargreaves in Bed 2 and Ms Chen in Bed 5 each have a short conversation. There are paper charts, a Manual BP Cuff and the Bed 4 Ventilator Panel. None of it is needed to finish, but it shows what the outage is costing. Late on, the same ward is where Ghost's strike lands, so what you learn here is useful there.

</details>

<details markdown="1">
<summary>The night staff and the Downtime Fault Log</summary>

Ernesto and Hodan in the Night Handover room each have a short conversation about the paper night, and Gary's photocopier prints a blank Downtime Fault Log once the keycard has changed hands. None of it is needed. Together they show how a hospital with no IT works by radio, legs and paper, and what that does to checking people.

</details>

<details markdown="1">
<summary>The appointment card on the chairs</summary>

An outpatient left a card on the chairs in the Ward Vestibule. It is a small thing, and Bernie's note on the back says how it ended.

</details>

<details markdown="1">
<summary>The Planted Network Device</summary>

A compact wireless bridge in the IT Department that is not hospital equipment. It puts you in touch with the person behind the attack, and it is the way Ghost's offer reaches you. See the Planted Network Device stage above.

</details>

## Try It on the Command Line (Optional) {#command-line}

These short exercises let you practise the decoding and deduction techniques safely, with your own data, not anything from the game. Use any current Linux distribution with `base64`, `tr`, `xxd` and `python3` available.

### Encoding by hand and by tool {#cli-encoding}

\==action: Encode and decode Base64, ROT13 and hex==:

```bash
printf 'Ward link' | base64
printf 'V2FyZCBsaW5r' | base64 -d; echo
printf 'Night handover' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
printf 'Avtug unaqbire' | tr 'A-Za-z' 'N-ZA-Mn-za-m'
printf 'Side door' | xxd -p
printf '5369646520646f6f72\n' | xxd -r -p; echo
```

> Question: Run the ROT13 command on its own output. Why do you get the original text back? What does that tell you about using ROT13 to protect anything?

### Peeling a layered encoding {#cli-layered}

\==action: Wrap one scheme in another, then undo it in the right order==:

```bash
printf 'Night handover' | tr 'A-Za-z' 'N-ZA-Mn-za-m' | base64
printf 'QXZ0dWcgdW5hcWJpcmU=' | base64 -d | tr 'A-Za-z' 'N-ZA-Mn-za-m'; echo
```

> Question: The encode pipeline runs ROT13 then Base64. The decode pipeline runs `base64 -d` then ROT13. Why is the decode the reverse order?

### Scoring guesses like the PIN Cracker {#cli-oracle}

\==action: Save this as `oracle.py` and run it with `python3 oracle.py`==. It scores each guess against a secret you choose, then shows how many four-digit codes are still possible.

```python
import itertools
from collections import Counter

def feedback(secret, guess):
    in_place = sum(a == b for a, b in zip(secret, guess))
    shared = sum((Counter(secret) & Counter(guess)).values())
    return in_place, shared - in_place

secret = "5039"   # pick your own four digits
candidates = ["".join(p) for p in itertools.product("0123456789", repeat=4)]
for guess in ["1234", "5601", "5890"]:
    result = feedback(secret, guess)
    candidates = [c for c in candidates if feedback(c, guess) == result]
    print(guess, result, len(candidates), "left")
print(candidates)
```

With the secret above, the script prints 1372, 151 and 4 as the numbers left, then lists the four codes from the concepts section. Change the secret and the guesses.

> Question: Replace the guesses with `0000`, `1111` and `2222`. How many codes are left after each guess, and which guess told you the most? Why?

## After the Game: Questions and Exercises {#after-the-game}

Work through these after you finish. Use your own run: the server challenge was generated for you, and your ending may differ from a classmate's.

### 1. Access Control When the System Fails {#q-access}

> Question: Describe the four things that still opened doors at St. Catherine's once the access system was down (a mechanical key, an offline reader, a person, a keypad). For each, say who could have misused it and what the hospital could do to limit that.

> Question: You cleared Val Okonkwo by one route out of several. What did that route require of you, and what would have stopped an attacker using the same route?

> Action: Write a half-page business-continuity note for a hospital whose access system is encrypted. It should cover how doors are opened safely, who can authorise a manual override, how overrides are logged, and one control that would have caught the struck-through booking sooner. Map each point to something you saw in the game.

### 2. Secrets, Oracles and Encoding {#q-secrets}

> Question: Gary's sticky note, the safe that was never reset and the boardroom code in a desk diary all failed in the same way. What is the common weakness, and what single change would have helped most?

> Question: The PIN Cracker needed only a handful of guesses to find a four-digit code. What did it tell you each time that a plain keypad would not, and how would you design a keypad so that it could not be used like this?

> Question: Whoever wrote the note in the rack used ROT13 to hide it from a passing glance. When is that enough, and when is it not? What would you need to add to make the note actually secret?

> Action: Take a sentence of your own. ROT13 it, then Base64 the result. Swap with a classmate and race to recover each other's sentence. Note which clue told you the order to undo them in.

### 3. The Backup Server {#q-server}

> Question: Gary's notes say the backup server held every clinical backup, ran a tampered release of its software from 2010, and used a shared admin login that had never been changed. For each of those three weaknesses, say what a defender could have changed and roughly what it would have cost.

> Question: The hospital ran a trojaned release for fourteen years after a clean one was available. This is a supply-chain problem. How would a team find out that something they had installed was compromised, and what practices reduce the risk of installing it in the first place?

> Question: The same server was reachable from the one network segment you were patched into. What does that tell you about how a hospital should place the system that holds its recovery data?

> Action: List five systems you use regularly (your laptop, a phone, a router, a cloud account, a game). For each, write down where its version number can be found and how you would know if an update was tampered with. Note which ones you could not answer for.

### 4. People, Evidence and Choices {#q-choices}

> Question: Gary warned the board seven times and was told to stop escalating. What did you decide to do about his record, and what did you know when you decided? Would you choose differently on a second run?

> Question: At the recovery console the options traded time, money, patient risk and who kept a way into the network. Which did you choose, what did you weigh most, and which number on the screen did you trust least?

> Question: The pay option was the fastest. Why might it still have been the most expensive choice, and who paid? Name two others who bore a cost on the other routes.

> Question: Ghost's manifesto argued that St. Catherine's was chosen because its paper trail was immaculate. How should that change the way a hospital treats a warning it has decided not to act on?

> Question: You could have knocked out Bernie, Val, Gary or a nurse to save time. What did the game record when you did (or what would it have recorded), and what does that cost model say about real operations?

> Question: On Ward 3 you could pull a pump's network lead, but the pump kept running on whatever settings it had. What does that tell you about when to isolate a device and when to fix it, and why did a nurse have to finish the job by hand?

> Action: Write a short debrief of your own run, as if to Agent HaX. State the ending you reached, who was protected or harmed, what evidence you secured and what you left behind, and one thing you would do differently in a real investigation.

## Further Reading {#further-reading}

- The SAFETYNET field guides handed out in this mission, published online: [Lockpicking](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/lockpicking/), [Encoding and Decoding with CyberChef](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/encoding-and-decoding-with-cyberchef/) and [Information Leakage and the PIN Oracle](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/information-leakage-and-the-pin-oracle/).
- The companion [VM Technical Steps](https://cliffe.github.io/HacktivityLabSheets/labs/safetynet/m02-ransomed-trust-vm-technical-steps/) sheet, for the work on the hospital's backup server.
- The CyberChef documentation and wiki, and its Magic operation for recognising unknown encodings.
- National Cyber Security Centre guidance on mitigating ransomware and on planning an incident response, for how real organisations prepare for a night like this one.
- The Cyber Security Body of Knowledge (CyBOK) chapters on Malware and Attack Technology, on Security Operations and Incident Management, on Human Factors, on Physical Layer Security and on Applied Cryptography.
