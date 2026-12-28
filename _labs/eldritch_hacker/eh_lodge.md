---
title: "Eldritch Hacker: The Lodge: Walkthrough"
author: ["Z. Cliffe Schreuders"]
license: "CC BY-SA 4.0"
description: "A practical walkthrough for the harbour-town lodge mission: how to work the room, run members' errands, read the casebook, keep people on side, prove who serves the circle from two signs on one card, and finish what waits below."
overview: "A focused walkthrough with a getting-started guide, a kit rundown, a route overview and stage-by-stage hints. It covers the social moves that open people up, the one signature trick each person has, members' errands and the Quests page, the casebook's four slots (Where, Online, Bag and Mail) and its two-signs key, what to do when a lead goes cold or the circle tidies up after a wrong call, and the fight at the end. No concepts section and no exercises; the ideas each step rests on appear as short boxes where they are needed."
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

You are a SAFETYNET field agent at Members' Night, an open evening at the Athenaeum of Maritime Antiquities, a harbour-town society of historians, oceanographers and collectors. Five members are under suspicion. The tide bell rang at 21:13 and the vestry door opened. Your job is to work the room, find out which of the five serve the circle, put them down, then go below and end the rite. Something called Dagon is waking down there, and a tide gauge on your screen shows how strong it has become.

This is the walkthrough. It tells you what to do, where, and how, with only the ideas you need at each step. It never names a culprit and never prints an answer: who serves the circle changes from game to game, and you prove it yourself from what you can see and read.

## Purpose

By the end you should be able to:

- Open people up with small talk, favours and the right question at the right time, and recognise when you have pushed too hard.
- Turn what you observe, read and are asked to fetch into signs on a casebook, and tell proof apart from hearsay.
- Make a confident accusation on two signs, understanding that a wrong call, or an errand done for a cultist, has a cost you will feel at the finale.

## Getting Started

You play a prospective member being shown around. You can walk anywhere that is open, talk to anyone, pick things up, examine objects and read records. Everything you confirm goes on your **casebook**. When you are sure, you knock the member down, then you go below.

1. \==action: Launch **Eldritch Hacker: The Lodge** from your course or event and press **Start**==.
2. \==action: Answer the call from your handler==. It rings as you start, down on the quay. He tells you why you're here (one or two of the five members are up to something), how the four columns in your casebook work, and the two-signs rule.
3. \==action: Take the quay steps up to the chapel door==. The door bolts behind you, so you are in for the night. Finish anything outside first.
4. \==action: Answer his second call, just after you go into the foyer==. If you miss it, call him back from his thread on your phone. He tells you what is really going on, what running errands and fighting people does to the tide, and about the last bell. Then he offers a lesson: **[Talk me through the first few clues.]** or **[I'll work it out myself.]**. In the lesson he texts you when a clue lands, and in his thread asks whether it shows the sign, for up to three clues (not about a member you have already settled). If you turn it down, you can ask later in his thread with **[Go on, then. Show me how the clues work.]**.
5. \==action: Open your casebook next==. It holds **The circle's signs** (the counting rule), **What the icons mean** (which kinds of find are signs), a card for each of the five members, and a Quests page. To open it, use the brown book at the top right, next to the menu. A short strip shows a few of the items you carry, and the **Bag** button opens them all, sorted into tabs. To use one, open it from either and choose an action: the phone holds your handler's thread (pick his name), and the tablet is your capture log.
6. \==action: Walk the foyer and say hello to the staff before you start on the members==. They set the scene and warm you up for the members.

![The lodge foyer on arrival]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/01-foyer.png)

> Note: Each new game deals its own cultists, PINs and passwords. Codes from an earlier game, or from a friend, won't work, so read them from the clues in front of you. Password boxes have a **Captured passwords** button that lists the ones you have captured so far; it doesn't say which fits unless you turn on **Password hints** in **Menu > Display**.

> Tip: Allow about an hour for a first run. The handler warns you that you have about an hour before the last bell, which opens the way below whether or not you have finished the case. Nothing is taken from you when it rings, but you go down with whatever you have proved so far. A good stopping point for a class is the moment you have two inked signs on each person you mean to name, and before you knock anyone down (see the route below).

### How to Play

> Tip: Three questions to ask before every move. Who would know or hold this? What is the smallest favour or question that gets it? What can I read or look at instead of asking?

- **Moving and talking.** Tap or click where you want to go. Walk up to a person or object and interact to talk, examine or pick up. In a face-to-face conversation, **Skip** (Space) moves on a line and **Skip all** (Shift+Space) runs to the next choice or the end. It stops for anything you have to act on.
- **Computers.** A PC opens as a desktop with its apps. Closing an app takes you back to that PC's desktop, not out into the room, so you can open the next app straight away. On a login screen, **Add Postit** saves a note and leaves you on the login screen to carry on signing in.
- **The casebook.** Open the board to see a card per member with four slots: **Where** (where they were when the bell rang), **Online** (who they are on the forum), **Bag** (what is in their bag) and **Mail** (what they did with the mail). A slot fills with ink when you confirm it with something you have seen or read. Something you were only told is pencilled in until you confirm it. A **sign** is a kind of find that counts towards the circle. The panel headed **The circle's signs** at the top of the board gives the rule: two signs put someone in the circle, three ruled out clears them. **What the icons mean** shows a star under each kind of find that is a sign; any other find is only a fact. A find on a card shows no star while the case is open, so compare it with the key yourself. The **Sign wanted** line in each slot section below says it in words.
- **No verdict buttons.** The cards carry no guilty or clear buttons in this mission. A footer on the board says that staff aren't suspects, and that to accuse a member you knock them out in a fight (see Accusing, below). Keep your own count of who has two signs.

![The casebook at the start: the circle's signs, and the key to what each icon means]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/07-casebook-board.png)

![Member cards with their four empty slots, and the footer note about accusing]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/08-casebook-cards.png)

- **The Quests page.** Members ask for errands. Each one is listed here with its steps. The page ticks a step from what the game has seen you do, so you do not need to report back for it to count; a finished step shows a tick. A step you finish fills a slot on that member's card. If both steps are done and you have not picked the item up, the row says where it is ("Both steps done. What was asked for is still in..."). When both steps are done and you hold it, the page says the errand is ready to hand over, and that you cannot take it back. Some errands only open once enough members trust you. If an errand shuts for good (you burned its source, you accused its owner, the case is over, or the story closed it), the steps you had not done are struck through with a dash and the row reads "Closed." When the story shut it, the row says why.
- **Phone calls.** Calls and the handler's thread keep the earlier lines on screen and scroll, so you can read back what was said. A call that needs a form from you pauses at the form and carries on when you close it.
- **The raffle cards.** The handler gives you raffle cards made out to each member. Drop a member's card well inside the room where they are sitting, near them, never in a doorway. They carry it to the drum by the front desk and scan it, and your capture log records their members'-portal login.
- **The capture log.** This is your tablet. Check it after a raffle card is scanned, or after you collect a keylogger. It lists the passwords and PINs the night has recorded, shown in full here (the end-of-night report masks them), so you can sign in as that member on the foyer portal PC and read how they appear online.
- **Goodwill.** The game calls it **Influence**. Every member has a mood towards you. Favours and small talk raise it; pushing, prying and getting caught lower it. More on this below, because it drives most of the mission.

> Warning: Starting a fight with a member counts as accusing them. The game asks you to confirm first. Do not swing at anyone you have not got two signs on.

### Your kit

You start with more than your phone and your casebook. Open the handler's thread and choose **[How does the kit work?]** for his own rundown of each tool, and **[Where do I start?]** for how to look. Here is the short version.

- **Lockpick.** Opens luggage locks and the lodge's few key locks. It will not work with the owner sitting right there, so get them to leave the room first (see the Bag stage).
- **Fingerprint kit (powder, brush, lifting tape).** Two jobs. Dust a PIN pad to see which keys get pressed and narrow a code. Lift a print from a glass or cup to open the vestry reader, which wants the print of someone who is enrolled (see the Where stage).
- **Card copier.** Saves the data from a staff badge so the copy can open what the badge opens. It only works on a badge its owner lets you copy, so it is a tool for a conversation more than for the foyer.
- **Two hardware keyloggers.** Clip one behind a desk keyboard while the owner is away. It records the password they type when they come back and unlock the screen; collect it and read the capture log. It is another way to a login if you would rather not use a raffle card (see Errands).
- **Raffle cards and the capture log.** Covered above: the raffle captures a login, the keyloggers capture a password, and both land on the capture log.

Other ways in turn up as you explore: PINs people build from dates (some members post theirs on Tidings, a site on the library catalogue PC), and the office key safe whose code the secretary set. The stages below point you at each as you need it.

## Stakes

A tide gauge sits on your screen once the briefing is done, marked in feet of water. The tide follows the rite: as the circle's rite goes on, the water rises and Dagon gets stronger. Beating a cultist breaks part of the rite, so the water drops. The gauge is read once, when you go below, and that sets how strong the last creature is. The rite screen names what made it harder. You can ask your handler about it at any time with **[How does the tide work?]**. The tide drifts up a little on its own, but what moves it is your calls. The casebook's Quests page also carries a **Below now** line that names how hard the finale is at the moment (Low water, Waking, Risen or Stands) and what made it harder.

- **Knock down an innocent** and the tide jumps. This is the biggest single rise.
- **Finish an errand for a cultist** (hand over what they asked for) and they unmask, the tide rises, and a figure you helped joins the rite below.
- **Finish an errand for an honest member** and the tide falls a little, they leave you a small edge for later, and the way below opens (see Going below).
- **Help the staff** and the tide falls a little.
- **Put down a cultist** and the water draws back, and there is one fewer voice at the rite. This lowers it more than anything else you can do.
- **Accuse someone and lose the fight** and the tide rises a little.

Three warnings sit on the gauge, and each one makes what waits below worse:

| Warning | Water | What it means |
|---|---|---|
| Wave | 2.5 ft | Robes on the vestry stair. |
| Eye | 3.5 ft | Dagon is awake below. |
| Skull | 5 ft | The rite has begun: the water is at the top of the gauge, and the way below opens. |

Pile up enough bad calls and what waits below gets worse; the last bell opens the way down whether you are ready or not. Weak information has a cost, so do not accuse people to fill the board.

## How people treat you

Each member has a mood shown as a small pip on their card and in their chat.

![A member's chat, with the Influence panel showing their mood and your goodwill]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/02-goodwill-chat.png)

| Pip | What it means |
|---|---|
| Friendly | Talking and helping as normal. |
| Wary | You pushed or were caught. They still talk, but give less. |
| Cold | They drop small talk and will not discuss their bag, and they give you nothing new. Giving back something they lost (drop it on the floor near them) and accusing them still work. |
| Burned | They tell you nothing more tonight, and the small talk and bag topics are gone too. Pushing them too far, again and again, puts them here. Their one friend hears why. |
| Wronged | You knocked them down and were wrong. They stop talking to you and their card shows a Wronged stamp. |

What moves it:

- Small talk and doing someone a good turn raise it. Each small-talk topic repays goodwill once only, and reloading the game does not reset that, so asking again gains nothing.
- A signature trick (see its stage below) is free if the person already trusts you enough. If not, they answer with **Not yet** and **Try anyway**, and the button says what you risk ("refused for the night, and trust drops"). Trying anyway costs goodwill even when it works, and costs more when it fails. A failed trick shuts that route for the night, and some people go and warn someone else: a failed try on one member can send them to Gwen, and a failed try through Kwame can reach Ravi Menon. One member's trick is an exception: it has no price and no **Try anyway**, as long as that member has not gone Cold. Weigh a trick before you try it.
- Asking for something sensitive before they trust you brings up **Not yet** and **Ask anyway**, with the same risk written on the button. Asking anyway is a gamble: if it fails you lose goodwill and that request stays shut for the evening; if it works you still pay some goodwill.
- Getting **caught** costs goodwill: using the lockpick where the owner can see you, waiting at their post until they come back, or getting into their phone while they are at their post. Each costs one step of goodwill, at most once a minute and twice a night per person. A **Seen** note says who saw you, what you were doing and what it cost, for example "saw you picking a lock. Influence -20.", and the number rises over their head. A repeat that costs nothing only says who saw you. Being seen in a room, or examining something openly, is not a catch.
- The first time someone would catch you with the lockpick, you only get a warning and it costs nothing. After that, if it would cost you goodwill, the game asks first: "... can see you. They'll stop you and trust you less. Try anyway?" **Leave it** costs nothing. **Try it** goes ahead, and if they are still watching you are caught.
- Friends talk. When a member turns Burned, the one friend they have cools a little towards you as well. It does not chain on to anyone else, and Kwame the barman stays out of it.
- Giving back a thing they lost, by dropping it on the floor near them, can thaw someone: once per person, one step, and only if they have cooled to Wary or Cold. It does not bring anyone back from Burned.
- A wrong accusation does not burn the person, it wrongs them: they go silent for the rest of the night and the tide comes in.

> Tip: Ask the easy questions first, and do favours before you ask for the hard thing. An errand finished for a cultist feeds the rite, so check the board before you hand anything over.

> Hint: A cold member still talks about the small things. Give them back something that was theirs.

<details markdown="1">
<summary>Nudge: someone has gone Cold</summary>

Look around the lodge for something that belongs to them: lost property in the cloakroom, a dropped item, something left on a bench. Dropping an item near its owner, so they pick it up, helps. Meanwhile the clue they would have given you usually has a second route through a document, a photo or a log.

</details>

<details markdown="1">
<summary>Recipe: thawing a Cold or Wary member</summary>

![The lost-property box, by the door in the cloakroom, after the fight there]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/05-lost-property.png)

1. \==action: Find something that member lost==. Gwen Pryce the steward and Kwame the barman keep lost property; the cloakroom has the lost-property box. It is east of the foyer and locked: Gwen's brass key opens it (offer to mind her desk, or finish her errand on the Quests page, **Check the mail Gwen Pryce was sent about the cloakroom card system**), or use the lockpick. Gwen calls its door the cloak hatch.
2. \==action: Drop their own item on the floor where they will see it, near them==, and let them pick it up. That thaws them one step, once per person, and only while they are Wary or Cold. A Friendly owner is unchanged.
3. The lost-property box is different: it only takes items. Filing a lost item in it thaws Gwen alone, once, under the same conditions, and it uses the item up.
4. A thaw shows as a short narrator note and a warmer greeting. Burned does not come back; use another route for that clue.

</details>

## The Route at a Glance

1. **Meet everyone.** Talk to the five members and to the staff: Gwen Pryce the steward, Kwame Mensah the barman, and Siobhan Doyle the secretary. Eddie Tarrant, the odd-job man, is in the bar too, so say hello. Note who is friends with whom, and take the errands they offer.
2. **Fill the four slots.** Use the errands, the machines, the bags and what people tell you to fill **Where**, **Online**, **Bag** and **Mail** on each card. Every slot has more than one route, and every person has one signature trick that opens another (optional, and it costs goodwill if it fails).
3. **Read the counting rule.** The panel headed **The circle's signs** at the top of the board says two signs put someone in the circle, three ruled out clears them, and one sign proves nothing. **What the icons mean** stars the signs, and they are spelled out in the **Sign wanted** lines of the slot sections below.
4. **Confirm the hearsay.** Turn every pencilled line to ink by checking it against something you can read or see. The board strikes out anything a clue contradicts.
5. **Accuse.** Knock down the members who show two signs. Leave the rest alone. Three ruled out clears a member.
6. **Go below and end it.** The way down opens when you finish the errand of one honest member, when you unmask every cultist and then **Report in** to the handler, or when the last bell rings. It also opens if the tide reaches the skull. Then take the stair down and settle the rite at the tide gate.

## Stuck? Hints, Stage by Stage

> Tip: Before you open a hint, ask the three questions again. Which slot is this? What would carry it (a login, a photo, a record, a log, a bag)? What did the object's own description say it holds?

### Before the first clue: working the room {#hints-room}

**Where:** the foyer, bar, library, office, hall and terrace. **What you want:** one honest conversation with each person, a feel for who is friends with whom, and the errands they offer.

> Hint: The staff see everyone come and go. Warm them up before you lean on the members.

<details markdown="1">
<summary>Nudge</summary>

Gwen Pryce the steward and Kwame Mensah the barman see everything; Siobhan Doyle the secretary knows who holds what and who sets up which login. Ask people about themselves first; once they are chatting, they tell you about each other. Watch for friendships: pushing one member can cool a friend.

**Learn it:** this is **elicitation**, and it means giving people easy, friendly reasons to say what they know. Note how often a member volunteers something about *someone else*.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Say hello to Gwen, Kwame and Siobhan== before you approach the members.
2. \==action: Talk to each of the five members about themselves== until they offer small talk freely.
3. \==action: Note every friendship== a conversation mentions, so you know whose mood you put at risk.
4. \==action: Open the casebook's Quests page== and read what each person has asked you for.

</details>

> Warning: A member you push too far cools, and so can a friend of theirs, once. Do the easy talk first.

### If a fight starts {#hints-fight}

A fight can happen before you go below, as well as at the end. You can punch and block, and being knocked out does not wipe your progress.

> Hint: A fight is about timing. Watch the other side before you swing.

<details markdown="1">
<summary>Nudge</summary>

Block while a blow is being wound up, then hit back once it has landed. Do not just mash the attack. If you go down you can get up and try again, and whoever beat you does not heal.

</details>

<details markdown="1">
<summary>Recipe: fight, block and recover</summary>

1. \==action: Punch with **F** or right-click== (jab, jab, cross in a quick run). **E** also punches a hostile NPC.
2. \==action: Hold **Q** to block== when you see the wind-up, then let go and punch.
3. On a touch screen use the **Punch** and **Block** buttons at the bottom right. Press Esc, then **Controls**, to see them all.
4. If you are knocked out, \==action: press **Respawn**==. Your progress is kept and you wake nearby: in the foyer upstairs, or in the vestry once you have gone below. The one who beat you keeps the damage you did.
5. The knock-out card also offers **Story mode**, which lightens enemy damage, if the fights are getting in the way.
6. What it costs: losing a fight with a member you accused raises the tide a little.

</details>

<details markdown="1">
<summary>Spoiler: trouble before the finale</summary>

Two places can hold a fight long before you go below. Each is a fight with a single deep one, a sea creature that serves the rite.

- **The terrace.** Meet Eddie Tarrant in the bar and open the tablet case on the terrace, in either order. Once you have done both, the lamp goes out and Eddie turns out to be a deep one. If you open the case first, your handler texts you to find Eddie.
- **The cloakroom**, the first time you go in.

It is slow, it gives you a moment before it swings, and the door you came in by is behind you. Block the wind-up, then hit back. If it knocks you out you wake in the foyer, and it keeps the damage you did. Neither fight moves the tide or upsets a member, and neither tells you who is in the circle.

</details>

### Errands: the Quests page {#hints-quests}

**Where:** wherever the member who asked sits, and the room the errand names. **What you want:** both steps of an errand done, which fills slots on that member's card.

> Hint: An errand is also a way in. Its steps are the same moves you would make to find a clue, and finishing one fills a slot. Handing the finished item over is a separate choice, and it cannot be undone.

<details markdown="1">
<summary>Nudge: what each errand asks</summary>

Each member's errand is listed on the Quests page with two steps. Prof. Quayle wants her slides. Ravi Menon wants his stick out of his laptop bag (you need the sign-in for his laptop first). Delphine Oduya wants someone to trace who is sending sale notices in her name. Tomasz Wrona wants help getting into his tablet for tonight's high water; he left its case out on the terrace, by the bench. Mei Lin Hargreaves wants you to get into her locked phone, on charge on her library desk, and bring it to her. Gwen and Kwame each ask for something too (the hatch card mail, the till), and helping staff lowers the tide a little. Some errands pay off by opening that member's locked luggage. Reading the Quests page tells you what to do next.

**Learn it:** each errand is a **pretext** handed to you. The member gives you a reason to open their machine, bag or log, and an excuse for being there.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Take the errand by talking to the member==. Some only open once enough members trust you, so do the easy talk first.
2. \==action: Do both steps==, using the kit: a reset or login for a machine, the lockpick for a bag (with the owner out of the room), a keylogger for a password, a read of a log. The page ticks each step as you finish it, sometimes from a move you made for another reason: opening the lectern cupboard with the lockpick ticks "Open the lectern laptop". Where to start on three of them:
   - **Menon:** get the sign-in for his laptop. Drop his raffle card near him in the Great Hall and let him scan it, or clip a keylogger on the AV desk there while he is away. Then, with him out of the room, pick the lock on his laptop bag, also in the hall. The stick is inside.
   - **Oduya:** pick the lock on the relay cabinet by the guest PC in the foyer and read the mail relay panel inside. Her Quests row tells you what to find next.
   - **Wrona:** his tablet is in the bar and its case is on the terrace, by the bench. Pick the case, take the code card from inside, then unlock the tablet.
3. \==action: Check the casebook after each step== to see which slot filled. A row that has shut shows a dash on each step you had not done, so you know that route is gone.
4. \==action: Decide whether to hand the item over== only after you have looked at that member's card. The item is a reward for an honest member, and a help to a cultist.

</details>

> Warning: Handing the finished item to a cultist unmasks them and raises the tide. If you are not sure about a member, finish the steps (the slots still fill) and keep the item.

### A trick for each person {#hints-tricks}

**Where:** in conversation with each member and each member of staff, once you have chatted with them and found the item, note or record their story depends on. **What you want:** a second route to a fact, by telling the right story. A member's trick fills a fact on their own card; a staff trick fills a fact on a member's card or opens a log.

> Hint: Everyone here has one weak spot, and it is a story you tell, not a lock you pick. The option to try it appears in their chat once you know enough, and it is always optional.

<details markdown="1">
<summary>Nudge: the staff</summary>

Siobhan's trick is **badge cloning**: a badge is only data a reader checks, and a copy opens what the original opens. Look for what her badge opens, and for the reader that refuses you. Gwen's is **impersonation with a token**: something that looks like it belongs to someone else, handed over with confidence. Kwame's is a **deliberate false statement**, an elicitation technique: say something wrong about a regular, and a man proud of knowing his regulars will correct you with what he knows.

**Learn it:** in each case the target is a person's habit, not a machine. Ask yourself what would make a stranger's request feel routine.

</details>

<details markdown="1">
<summary>Nudge: the members</summary>

Oduya answers a **buyer pretext**: a collector she has never met, interested in what she sells. Wrona answers a **pretext from the harbour office**, and if it fails he goes to warn Gwen. Menon answers **quid pro quo**: do him a small favour first and he repays it. Quayle responds to **flattery**, praise for her own work. Hargreaves answers a **fellow-researcher pretext** built on what the library's loan register tells you. For Hargreaves and Quayle there are two routes, and taking one closes the other: the trick, or simply asking to see something (Quayle's cuff pocket, or Hargreaves's folder). Each trick fills one fact on that person's card. It may or may not be a sign, so read it like any other clue.

**Learn it:** pretexting works when your story matches what the person already expects. Find out what each person expects before you try.

</details>

<details markdown="1">
<summary>Steps: the staff</summary>

1. \==action: Try the locked door log terminal in the office== first. It refuses you, and that refusal is the cue.
2. \==action: Ask Siobhan whether it is a busy night for the office==. She mentions what her badge opens, and a new option appears to borrow it. The option needs the card copier from your kit, and it goes once the log is open.
3. \==action: Choose to borrow the badge==. If she trusts you she holds it out for the copier. If not, **Try anyway** is a gamble: she may give in, at a cost in goodwill, or clip the badge inside her cardigan, which ends the route. You can cancel the copy screen at no cost and ask again.
4. \==action: Pick up the cloakroom ticket in the foyer==, ask Gwen how the night is going, then tell her you are collecting the bag the ticket belongs to. It pays a fact on Delphine Oduya's card.
5. \==action: Take Ravi Menon's errand and read the bar tab slip in the bar==, then ask Kwame **Busy night?**. A new line lets you tell him something wrong about Ravi's bag, and he corrects you with the card he keeps on Ravi. If it fails, he rings Ravi and Ravi cools towards you.

</details>

<details markdown="1">
<summary>Steps: the members</summary>

1. \==action: Do Menon's small favour==: he mentions what he is missing and thinks it was handed in at the bar. Kwame's lost property under the bar opens once you have done his till errand. The till takes a four-digit PIN: read the cash-up slip in the bar and look for a year that matters to the business. The till's admin screen has a separate password. Kwame's printout carries only its hash, which your kit can crack. Do both. Give Ravi the item, then talk to him again for the thanks.
2. \==action: Read the loan register in the library and ask Hargreaves what she is studying==. A new line lets you pose as someone after the same book. Pick one route with her, not both.
3. \==action: Read Quayle's book in the library and ask her how long she has been chair==. A new line lets you praise the book. Pick one route with her, not both.
4. \==action: Ask Oduya how the book trade is, and find out where she sells==, from her or from what you read around the lodge. Then offer yourself as a collector. If she turns you down, the route is shut. A fake collector message that has already reached her makes her want more goodwill first.
5. \==action: Read the notice board in the foyer and ask Wrona what a harbour pilot does==. A new line lets you claim the harbour office sent you. A failed try ends the chat, and he walks over to warn Gwen.

</details>

> Warning: A Cold person never offers their trick, and a short supply of goodwill turns it into a **Try anyway** gamble (one member's trick has no such gamble). Do the small talk first.

### The Where slot: who was at the vestry door at 21:13 {#hints-where}

**Where:** the vestry reader's log, the secretary's office records, and members' own photos and recordings. **Sign wanted:** the member was on the vestry reader when the bell rang. Other places on the card (the Hall door, the library) are not signs.

> Hint: This slot holds exactly one answer per member. A place on their card that is not the vestry door is a clue too: it rules the door out.

<details markdown="1">
<summary>Nudge</summary>

The vestry reader logs which enrolled print opened the door, and when. You read that log inside the vestry, so you need an enrolled person's print to get to it, and people leave prints on what they drink from. The secretary's office keeps its own door log, which gives the same kind of answer without opening the vestry, and members who were nearby took photos or recorded the lecture; read the zoomed detail, and anything reflected in the glass of a framed notice. One member's account may leave out what another's photo shows, so cross-check. Ask members about each other too: a mention of a phone full of photos, a recording on a laptop or a bench on the terrace is a lead, and you can follow it up in person.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Open the vestry reader with a lifted print, then read its log inside==. Three prints work: Ravi Menon's coffee cup in the Great Hall, Harriet Quayle's sherry glass in the bar, and Siobhan Doyle's mug in her office. Lift one with the print kit and match it to a name. The visit is logged under that name, and its owner may remark on it.
2. \==action: Or read the door log in the secretary's office==, which needs a staff card. That log refuses a card that is not on its list; the staff trick in the tricks stage is another way in. If the office or its door log is shut, work the key safe: the notice board names the alarm company, and a call to Siobhan's desk line from the lodge phone, posing as them, is the way to the code.
3. \==action: Read what members recorded==: the AV laptop in the hall, and photos on a member's phone.
4. \==action: Confirm the slot on the board== before you count it. A member placed in the Great Hall or on the terrace was not at the door.

</details>

> Warning: Fill the Where slot by what the evidence says, not by where you expect someone to be.

### The Online slot: who is on the hidden Below board {#hints-online}

**Where:** the library catalogue PC for the public forum, the forum PC in the secretary's office, and the foyer portal PC for a member's own profile. **Sign wanted:** the member is on the hidden Below board. Other entries on the card (their own name on the public board, or no forum presence at all) are clues that rule it out.

> Hint: You do not need to ask a member for their password. There is a free reading, and there is a way to get them to hand a login over without knowing it.

<details markdown="1">
<summary>Nudge: reading the forum</summary>

The catalogue PC in the library shows the public forum for free: who posts, and under what name. For a member's own account, drop that member's raffle card well inside the room where they sit, near them, not in a doorway. They take it to the drum and scan it, your capture log records the login, and then you sign in as them on the foyer portal PC. The forum PC in the secretary's office is the other place to look: a member's captured login may work there too.

**Optional:** people reuse passwords. If you have already captured a member's portal login, think about where else that person signs in. Siobhan will tell you what the members' habits are, if you ask her.

**Learn it:** the raffle is **bait**. A free draw and a code to scan is a lure that harvests a login. Your cover as a prospective member is the pretext; the raffle is the hook.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the forum on the library catalogue PC==, and note who posts under what name.
2. \==action: For a member's own account, drop their raffle card near them==, wait for the scan, then read the capture log and sign in on the foyer portal PC. The profile shows whether they are on the Below board.
3. \==action: Try Ravi Menon's captured login on the forum PC== in the secretary's office. It opens that PC's logs. The door controller PC does not take members' accounts, so the same login is refused there.
4. \==action: Read the forum PC's sign-in list for the odd entry==. If it asks you to flag one, check it against what you have before you do. Your own attempts show in that list tagged **YOU** ("This is your own sign-in attempt."), and flagging one costs nothing.
5. \==action: Confirm the slot on the board== before you count it.

</details>

### The Bag slot: what is in the bag {#hints-bag}

**Where:** handbags, totes, briefcases, a duffel and a laptop bag around the hall, bar and library. **Sign wanted:** a Codex leaf in the bag. A hip flask or reading glasses are clues that rule it out.

> Hint: A bag is a lock with an owner. The owner has to be somewhere else for a minute.

<details markdown="1">
<summary>Nudge</summary>

Luggage locks give to the lockpick, but not with the owner sitting right there. Get them to leave the room, then pick the lock and read what is inside. If the bag is too much trouble, members will mention what they have seen in each other's bags. A mention is a lead and only pencil on the board, so go and look.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Get an owner to leave their room==: drop something of theirs (lost property, or a thing they left lying about) well inside, near them, and step back. They go to put it away, and the bag is yours for a minute. Food from the fridge behind Kwame's bar, put out near where people are sitting, draws the peckish off too.
2. \==action: Pick the luggage lock while they are gone== and read what is inside.
3. \==action: Check the cloakroom coat pockets==. The cloakroom is east of the foyer and locked. Gwen's brass key opens it (offer to mind her desk, or finish her errand on the Quests page, **Check the mail Gwen Pryce was sent about the cloakroom card system**), or use the lockpick. Prof. Quayle's, Delphine Oduya's and Mei Lin Hargreaves's coats are there, and what is in them can fill the Bag slot as well.
4. \==action: Confirm the slot on the board== before you count it.

</details>

### The Mail slot: what they did with the mail {#hints-mail}

**Where:** the mail client on a laptop, the mail relay panel by the guest PC in the foyer, the mail link log on the front-desk PC (on Gwen's counter), a member's phone, and a few printed or kept things in bags and cases. **Sign wanted:** the member followed the rite-moved link. Other entries (they did not open it, or they deleted it) are clues that rule it out.

> Hint: Someone sent a message about the rite. This slot is about who acted on it. Mail leaves traces in more places than a mailbox.

<details markdown="1">
<summary>Nudge: the logs and machines</summary>

The front-desk PC and the mail relay panel by the guest PC in the foyer keep logs of what the mail did (the panel is inside a locked cabinet, which gives to the lockpick; the forum PC in the office has the same relay log), and Prof. Quayle's mail client is in the lectern cupboard in the library, which gives to the lockpick. The errands from Gwen (the hatch card mail) and from Delphine Oduya (the fake notices) lead you to the first two. Be careful on a log that asks you to flag an entry: a wrong flag can burn it, and that route closes. The screen warns you first: "One try: a wrong flag locks this log." The slot has other routes, so one burn does not leave it stuck.

</details>

<details markdown="1">
<summary>Nudge: the second routes</summary>

Two members have a way to the Mail slot that needs no machine at all, and members will mention them if you ask about each other. Ravi Menon keeps a printed committee message in his flight case, in the hall. Tomasz Wrona keeps a spare thermos in his duffel, which sits near the bar. Both are locked luggage, so the owner has to be away when you pick them.

</details>

<details markdown="1">
<summary>Nudge: a password reset by phone</summary>

Prof. Quayle's errand asks for her password to be reset, and the reset runs through Siobhan's helpdesk, on the lodge desk phone line. You don't need the reset to read the mail client in her lectern cupboard. This is **vishing**: you phone as someone with a reason to ask, and the helpdesk verifies you by questions. The call stops at a form that asks for what the helpdesk wants to hear. You get three tries. After the second wrong answer the call warns you that the next one counts. A third wrong answer burns the account and the errand: the Quests row shuts with a line that begins "Siobhan flagged the account...". Gather what you can about Quayle before you ring.

</details>

<details markdown="1">
<summary>Nudge: a phone with a PIN</summary>

Mei Lin Hargreaves's phone sits on charge on her desk in the library. At your first meeting she says she always uses a date that matters to her for the PIN, and that she cannot remember which one. Find out which dates matter to her: people post them where they think nobody important is reading, and the handler said Tidings on the library catalogue PC is a place to start. The print kit can also narrow a code by showing which keys get pressed. Three wrong tries lock the PIN pad, so settle on a date before you type it.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the mail link log on the front-desk PC==, on Gwen's counter in the foyer. It is left signed in, so there is nothing to crack. If a flag is asked for, make sure the entry you flag is the odd one.
2. \==action: Pick the mail relay cabinet by the guest PC in the foyer and read the panel inside==, or read the same log on the forum PC in the office.
3. \==action: Pick the lectern cupboard in the library and read Prof. Quayle's mail client==. The helpdesk reset belongs to her errand, not to this step.
4. \==action: Use the second routes==: pick Menon's flight case in the hall for the printed message, or Wrona's duffel for the thermos, with the owner away.
5. \==action: Work Hargreaves's phone== by finding the date she means, and open it with the PIN pad.
6. \==action: Confirm the slot on the board== before you count it.

</details>

> Warning: A member who did not open the link, or deleted it, shows no sign on Mail. Read the entry as it stands.

### Hearsay: turning pencil to ink {#hints-hearsay}

**Where:** anywhere someone tells you about someone else. **What it is:** a pencilled line marked "Heard from &lt;name&gt;", or a lead that names a place to look.

> Hint: Pencil does not fill a slot. You can accuse on hearsay, but it is a gamble: confirm it with something you can read or look at first.

<details markdown="1">
<summary>Nudge</summary>

Ask the teller what they could have seen, then go and find the receipt, log, printout or photo that says the same. A confirming clue turns pencil to ink; a contradicting one is struck out by the board, which means someone was mistaken or lying. Most hearsay is right, but not all of it. When two accounts disagree, trust the evidence, not the louder voice. A lead is hearsay with an address: it says where something is, not what it shows.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. \==action: Read the pencilled line and note who it came from==. Hearsay is listed in the casebook under **What you were told**, marked **Unconfirmed** until it becomes **Confirmed** or **Wrong**.
2. \==action: Ask the teller what they saw==, then find the document, photo, log or bag that would show the same thing.
3. \==action: Confirm or contradict it==. The board inks a confirmed line and strikes a contradicted one by itself.

</details>

> Warning: A card filled only with pencil is not proven. Accusing on hearsay alone can be wrong, and a wrong accusation beats an honest person and brings the tide in.

### A lead has gone dead {#hints-out-of-reach}

**What it means:** a place, person or clue that used to give you a fact now gives you nothing. The casebook tells you in two ways. A slot marked **Gone quiet** (its card says "A source has gone quiet.") has lost one route and still has others. A slot marked **Out of reach** has lost every route, so stop looking for it and settle the card on the other slots.

> Hint: A dead lead closes one route, not usually the whole slot. Look for the same fact from a different clue type, a different place or a different person.

<details markdown="1">
<summary>Nudge</summary>

Four things close a route. A witness who goes Cold, or who refuses to show you something, closes their own route and no one else's. A log you burned with a wrong flag is shut. A trick that failed, or a reset call you got wrong three times, closes that person's route for the night, and a trick you used closes its rival (take the trick or the show-me route, not both). A fourth cause is a wrong call, which makes the circle tidy up: the narrator says "Someone has been at the evidence. Your board shows what was lost." You may also see "Someone has been at the evidence:" followed by a name and a slot, and "It may turn up elsewhere." One fact you had not yet found is lost at its place, and going back there shows you nothing new. A place whose facts you already hold tells you "Nothing here you don't already have." That means you are done there, not that it has failed. Find the fact another way. If a Cold member was your only lead, hand back something they lost (Gwen's items are meant for the lost-property box) to thaw them.

</details>

<details markdown="1">
<summary>Steps: finding another route</summary>

1. \==action: Work out which kind of dead end it is==: a member gone Cold or refusing, a log you burned, a place that was tidied up after a wrong call, or a place you have already emptied.
2. \==action: Try another clue type for the same slot==, or another place or person who holds the same fact.
3. \==action: Thaw a Cold member== by dropping their own lost item near them (once per person, one step). For Gwen, file it in the lost-property box (cloakroom, east of the foyer, locked).
4. If the circle tidied up after a wrong call, that fact is gone for tonight. Use a different route to it.

</details>

### Accusing: two signs on one card {#hints-accuse}

**Where:** to the member's face. **What it needs:** two inked signs on the card.

> Hint: The board never tells you who is guilty. The call is made by knocking the member down, and the game asks you to confirm first. One sign proves nothing.

<details markdown="1">
<summary>Nudge</summary>

A member is in the circle when two signs are inked on their card: the "Sign wanted" find from any two of the slot sections above. Any two will do, and you do not need more. If a card has one sign, you are not done: find another route, or leave that member alone. Three ruled out (three slots filled with a find that is not a sign) clears a member. Knocking down an innocent puts an honest person on the floor and brings the tide in.

**The Deduced stamp:** each game has a fixed number of signs across the whole board. Once every other card is full, a missing sign can only belong to one person. When the count leaves it nowhere else, the board stamps that person **Deduced**.

</details>

<details markdown="1">
<summary>Steps: making the calls</summary>

1. \==action: Open the casebook and read every card==. Count inked signs per member; ignore pencil.
2. \==action: For any member one sign short, work the missing route== using the stage above for that slot, or settle it by count if the board stamps a Deduced call.
3. \==action: Keep your own tally of who you think is in the circle==, who is clear, and who you have not decided. The board does not make the call for you.
4. \==action: Accuse in person==. Walk up and start the fight. The game asks you to confirm, and warns you that their errand is off either way.
5. \==action: Leave single-sign cards alone== rather than guessing, and check the Quests page before you commit.

</details>

> Warning: Every wrong accusation and every errand finished for a cultist raises the tide and makes what waits below worse. Do not accuse to fill the board.

### Going below: the rite at the tide gate {#hints-finale}

**Where:** through the vestry, down the stair, once the way below has opened. **What it needs:** put Dagon down, then close the tide gate.

> Hint: What you did upstairs decides what you meet down here. Fewer wrong calls, and fewer errands done for the circle, mean a weaker thing to face.

<details markdown="1">
<summary>Nudge: getting down</summary>

Your objectives show **Unmask every cultist, or do an errand for an honest member** from the start, and **Tell your handler you're ready to go below** once the way has opened. It opens four ways. First, the seal route: finish the errand of one honest member. Second, the last bell, an hour after the briefing. Third, with every cultist unmasked, choose **[Report in]** in the handler's thread (it appears once you have given a member the result of their errand, or a member has been revealed, beaten or wrongly knocked out). Fourth, the tide: if the water reaches the skull, the rite screen opens by itself and cannot be closed. With every cultist unmasked he says "That's every cultist unmasked. Say when and the rite starts." with **[Start the rite.]** or **[Not yet.]**. If you are short he says "That's not all of them. Keep at it.", and if the line is down, "The line's down. Try again."

Before the way opens you can also choose **[I'm ready to go below.]**. If it is too soon he says "Not yet. The way down opens once every cultist is unmasked, or once you've done an errand for an honest member." A wrong knock-out does not open the way.

Once it opens, a rite screen shows the tide and why it stands there, with a **Go below** button, and the handler says "Opening the way down. Go when you're ready, and not before." Under it is **Restart**, which asks first: "Start the evening again? Everything you found tonight is lost, and the suspects change." If an errand or the last bell opened the way, you can also close the screen and choose **[Go below]** in his thread later. The vestry and the stair unlock, and if Tomasz's errand paid off, the sea door opens too. Nothing flashes "complete" when the mission ends; that is on purpose, so finish up before you commit.

Going below counts your mistakes. A member you knocked down who was honest, a cultist you never caught, and a cultist whose errand you finished each count as one. Nobody else is counted, and one mistake never ends the night by itself.

| Mistakes | What it means |
|---|---|
| None | Nobody is lost. |
| One | The evening costs you that one person. The credits name them. |
| Two or three | Each of them is named in the credits, and the rite below is usually harder. |
| Four or more | The rite is already finished when you get there. There is no fight, and the night ends as lost. |

**Restart** on the rite screen is the way back before you go down.

If you reload the page after the way has opened, the rite screen stays shut so you can finish what you were doing. When you are ready, choose **[Go below]** in the handler's thread, or **[Report in]** if you got there by unmasking every cultist. The exception is the tide: once it has reached the skull, the screen comes back by itself.

</details>

<details markdown="1">
<summary>Nudge: the fight</summary>

![The undercroft below the lodge: Dagon at the centre with his health bar, a ring warning on the floor in front of him, and the tide gauge down the right edge]({{ site.baseurl }}/assets/images/eldritch_hacker/eh_lodge/06-finale.png)

You can block and strike. **F** or right-click punches (jab, jab, cross in a quick run), hold **Q** to block, and **E** punches a hostile NPC. On a touch screen use the Punch and Block buttons at the bottom right. Esc, then Controls, lists them all. Mashing the attack loses against the strongest form of Dagon, so time your blocks to his wind-ups and break off to hit.

Who you meet below depends on your calls:

- **Dagon** stands in the circle at the centre. With too few voices called, only his shadow comes up. He is stronger the higher the tide rose.
- **Dagon's rings.** He slams a ring of water around himself. There is a wind-up and the floor warns you; step out of the ring before it lands ("Get out of the ring, or hit back!").
- **Deep ones** rise from the water as the tide climbs or the rite is helped along. They are slow, heavy hitters with a long, readable wind-up.
- **Robed figures** stand for cultists you missed or helped.
- **Robed doormen** may hold the foot of the stair once the tide has passed the eye mark. They do not follow you up: step back into the vestry to catch your breath, and your health comes back out of combat.

</details>

<details markdown="1">
<summary>Steps: ending it</summary>

Below, your objectives read **Stop the rite**: **Go down to the undercroft (the vestry stair, or the sea door if you know of it)**, **Find the tide gate**, **Close the tide gate**.

1. \==action: Survive the rite==. Block his heavy swings, break off to strike, and step out of each ring before it lands.
2. \==action: Put Dagon down==. The tide gate reads "NOT ARMED" and will not answer while he stands.
3. \==action: Go to the tide gate and close it== once Dagon is down: lift the flap, then press the button.
4. The credits roll on a quiet note. Nothing flashes "complete": that is deliberate. They name each member, say how the errands you took on turned out, and tell you how anyone you wrongly knocked down is with you now.

</details>

> Warning: If you are knocked out, you respawn in the vestry and Dagon keeps the damage you had done, so you are not starting over. Retreating up the stair is safe; the doormen do not follow.

## What the Tools and Locks Are Telling You

| What you see or hear | What it usually means |
|---|---|
| "Not yet" when you ask for something | You have not earned it. Do a favour or make small talk, then ask again. |
| "Ask anyway" offered | A gamble. Success still costs goodwill; failure shuts that request for the night. |
| A pencilled "Heard from &lt;name&gt;" line | Hearsay. It does not fill a slot. Confirm it against something you can read or see. |
| A lead that names a place | Hearsay with an address. Go and look; what you find decides the slot. |
| A lead gives you nothing, or the board says "Nothing here you don't already have." | One route is closed (a witness went Cold or refused, a log burned, or the circle tidied up after a wrong call), or you already hold everything there. The slot has another route: try another clue type, place or person, or thaw a Cold member. |
| A slot says "Gone quiet" | One source for that fact has closed (a Cold witness, a failed trick, a burned log). Other routes remain. |
| A slot says "Out of reach" | Every route to that fact has closed. Settle the card on its other slots. |
| A Quests row has dashes on its steps | The errand shut (burned, accused, case over or closed by the story). Steps you had not done are struck through. |
| "Someone has been at the evidence…" | A wrong accusation warned the circle, and evidence you had not found is gone. Your board shows what was lost. |
| "Ready to hand over. You cannot take it back." | Both steps of an errand are done. Check the member's card before you decide. |
| A member's greeting turns curt | Their mood dropped to Wary or Cold. Ease off and look for a favour. |
| "About that favour..." in Gwen's choices | You told her "Never mind" earlier. Pick it to see her offers again. |
| "Turn to face them" when you punch | Your target is behind you. Turn towards them and try again. |
| A member stops giving you anything new | Cold. Drop their lost property near them to thaw them. Burned is final. A member you wrongly knocked down shows Wronged and stays silent. |
| "NOT ARMED" at the tide gate | Dagon is still standing. Put him down, then the gate will close. |

## What You Did

- **Elicitation and rapport.** You got people to volunteer what they knew by being easy to talk to and doing favours first, rather than interrogating.
- **Pretexting.** Your cover as a prospective member, and each errand you took on, was a pretext: a story that let you move around, open things and ask questions without being challenged.
- **A phishing lure and credential harvesting.** The raffle card was bait. A free draw and a code to scan is the everyday shape of a QR phishing lure, and it harvested a members'-portal login. The rite-moved message is a lure of the same kind.
- **Unauthorised account access.** Signing in as a member with a captured login and reading their profile is account takeover. Where the same password also opened the forum PC, that was password reuse: one captured login becomes two. A different password for each service stops it. The free reading of the public forum on the catalogue PC is the OSINT half.
- **Vishing, keyloggers and physical bypass.** You talked a helpdesk into a password reset over the phone, clipped a hardware keylogger behind a keyboard, dusted and picked locks, and lifted a fingerprint to fool a reader.
- **Signature tricks.** Each person had one weak spot: a badge you could clone (badge cloning), a favour that earned a favour (quid pro quo), praise (flattery), a buyer, researcher or harbour-office story (pretexting), a borrowed name (impersonation), and a wrong claim the barman could not leave uncorrected (a deliberate false statement, a kind of elicitation). A trick was free with someone who trusted you; forcing one cost goodwill, and a failed try sometimes sent a warning to someone else.
- **Weighing evidence.** You told proof from hearsay, confirmed or discarded what you were told, read the board's four slots, and learned that a wrong or thin call carries a real penalty at the finale.

### For defenders

The night runs on ordinary human reflexes an attacker uses. The raffle works because people do not refuse a free draw and will scan an unknown QR code at a familiar desk. The portal gives up a whole profile from one captured login, and the forum's admin login was shared. Members leak each other's whereabouts because gossip feels harmless. A message that says the rite has moved gets followed by whoever thinks it is meant for them. Courtesy, reciprocity and routine are the attack surface. The defences are the dull ones: multi-factor authentication so one captured password is not enough, never typing credentials into a page reached from a QR code, never sharing an admin login, not choosing a PIN from a date you have posted online, and treating who-was-where as sensitive even among friends. Badges can be copied, so a reader that checks only a card number is weak without a second factor, and a badge belongs on a lanyard that stays out of a stranger's reach. A helpdesk should verify a caller against something the caller cannot guess and lock the account after a few failures (the lodge desk does, after three). A favour from a stranger is a debt they plan to collect, and praise is a lever; verify requests, whoever is asking. Correcting a stranger's wrong claim about someone hands over the true version, so let it pass.

## Further Reading

- CyBOK Human Factors Knowledge Area, on usable security and social engineering.
- CyBOK Adversarial Behaviours Knowledge Area, on reconnaissance, OSINT and phishing.
- CyBOK Authentication, Authorisation & Accountability Knowledge Area, on weak and shared credentials and MFA.
- CyBOK Physical Layer and Telecommunications / Cyber-Physical Systems Security, on locks, readers and physical bypass.
