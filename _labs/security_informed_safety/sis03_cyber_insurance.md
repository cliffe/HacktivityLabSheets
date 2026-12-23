---
title: "SIS03 Cyber Insurance - Meridian Coverage Determination"
author: ["Z. Cliffe Schreuders", "Oleg Illiashenko"]
license: "CC BY-SA 4.0"
overview: |
  This scenario looks at a cyber-physical incident from the insurer's side. On Thursday 7 May 2026, seven weeks after a cyber attack switched off the safety trips at Albion Energy Storage's grid battery site (SIS02), you are on Meridian Cyber Insurance's claims team, deciding how to respond to Albion's £8.2 million claim. You will trace the forensic chain from a compromised printer to overheated battery cells, judge which of the security warranties Albion gave were breached and whether each breach mattered to the loss, weigh a state-sponsored attribution against the policy's act-of-war exclusion, and face the uncomfortable fact that Meridian renewed the policy knowing the work was late. The scenario shows how insurance works as a safety governance mechanism, and where it stops working.
description: |
  Assess a cyber insurance claim for a battery storage site where an attacker disabled the Safety Instrumented System and a hardwired emergency shutdown stopped the cells short of thermal runaway. Learn how cyber policies cover physical damage, how security warranties turn technical controls into coverage conditions, why a safety-constrained patch deferral is hard to judge, how evidence is lost when safety comes first, what intelligence attribution can and cannot prove, and how UK bodies divide the work (Ofgem and DESNZ jointly as competent authority under the NIS Regulations, the NCSC as the CSIRT, the FCA and PRA for the insurer). You will make, and defend, a coverage recommendation that has no clean answer.
cybok:
  - ka: "TGSIS"
    topic: "Language and Concept Alignment"
    keywords: ["VOCABULARY", "LEGAL TERMINOLOGY"]
  - ka: "TGSIS"
    topic: "Incident Response and Resilience"
    keywords: ["INCIDENT RESPONSE", "EVIDENCE COLLECTION"]
  - ka: "TGSIS"
    topic: "Requirements Reconciliation"
    keywords: ["SAFETY REQUIREMENT", "PATCHING"]
  - ka: "TGSIS"
    topic: "Patching of Systems with Safety Cases"
    keywords: ["PATCHING", "IEC 61511"]
  - ka: "TGSIS"
    topic: "Architecture"
    keywords: ["SEGMENTATION", "SAFETY INSTRUMENTED SYSTEM"]
  - ka: "TGSIS"
    topic: "Organisational Culture"
    keywords: ["RISK ACCEPTANCE", "SECURITY CULTURE"]
  - ka: "TGSIS"
    topic: "Tools and Standards"
    keywords: ["IEC 61511", "IEC 62443", "NCSC CAF", "LMA5567A"]
  - ka: "LR"
    topic: "Contract"
    keywords: ["encouraging security standards via contract", "warranties and their exclusion", "limitations of liability and exclusions of liability", "breach of contract and remedies", "effects of contract on non-contracting parties"]
  - ka: "LR"
    topic: "Public International Law"
    keywords: ["attributing action to a state under international law", "the law of armed conflict"]
  - ka: "LR"
    topic: "Introductory Principles of Legal Research"
    keywords: ["evidence and proof", "liability and courts"]
  - ka: "LR"
    topic: "Other Regulatory Matters"
    keywords: ["industry-specific regulations", "NIS Regulations 2018", "Insurance Act 2015"]
  - ka: "RMG"
    topic: "Risk governance"
    keywords: ["RISK TRANSFER", "RESIDUAL RISK", "RISK ACCEPTANCE"]
  - ka: "RMG"
    topic: "Risk assessment and management principles"
    keywords: ["Vulnerability management", "Risk assessment and management in cyber-physical systems and operational technology"]
  - ka: "F"
    topic: "Definitions and Conceptual Models"
    keywords: ["digital (forensic) trace", "CHAIN OF EVIDENCE"]
  - ka: "F"
    topic: "Main Memory Forensics"
    keywords: ["challenges of live forensics"]
  - ka: "F"
    topic: "Operating System Analysis"
    keywords: ["data acquisition", "TIMELINE ANALYSIS"]
  - ka: "SOIM"
    topic: "Human Factors: Incident Management"
    keywords: ["follow up: post incident activities"]
  - ka: "SOIM"
    topic: "Knowledge: Intelligence and Analysis"
    keywords: ["cyber-threat intelligence", "THREAT INTELLIGENCE SHARING"]
  - ka: "AB"
    topic: "Models"
    keywords: ["attribution"]
  - ka: "AB"
    topic: "Characterisation of Adversaries"
    keywords: ["state actors", "cyber-dependent organised crime"]
  - ka: "AB"
    topic: "Elements of a Malicious Operation"
    keywords: ["infection vectors", "specialised services", "SUPPLY CHAIN ATTACK"]
  - ka: "AAA"
    topic: "Authentication"
    keywords: ["user authentication", "PROVISIONING AND DEPROVISIONING"]
  - ka: "CPS"
    topic: "Cyber-Physical Systems Domains"
    keywords: ["industrial control systems", "electric power grids"]
  - ka: "CPS"
    topic: "Policy and Political Aspects"
    keywords: ["incentives and regulation", "CYBER-INSURANCE", "WAR EXCLUSION"]
categories: ["security_informed_safety"]
tags: ["security-informed-safety", "cyber-insurance", "energy", "battery-storage", "warranties", "act-of-war-exclusion", "forensics", "safety-case", "nis-regulations", "break-escape"]
type: ["game-based-learning", "lab-sheet"]
source: "https://github.com/cliffe/BreakEscape/tree/main/scenarios/sis03_cyber_insurance"
---

## Introduction {#introduction-key-concepts}

This lab puts you on the insurer's side of a cyber-physical incident. Albion Energy Storage runs a grid battery site. In March 2026 attackers got into its control systems, a hardwired emergency shutdown stopped the charging before thermal runaway, and seven weeks later Albion's £8.2 million claim is on your desk.

You will decide what Meridian Cyber Insurance should do about it. Most of the decisions can be argued more than one way, and you are expected to argue them.

The concepts in play, each with a short section under [Concepts](#security-informed-safety-core-concepts):

- From cyber event to covered loss: what the policy insures, and what has to be shown
- Security warranties and the Insurance Act 2015
- Patching a certified safety system
- Evidence against safety
- Intelligence attribution and the act-of-war exclusion
- Settlement, disclosure and third parties

> Note: Meridian, Albion and the people in the game are fictional. The [Information Pack](/HacktivityLabSheets/labs/security_informed_safety/sis03-cyber-insurance-information-pack/) covers the insurer, the policy and the response, and the [SIS02 Information Pack](/HacktivityLabSheets/labs/security_informed_safety/sis02-energy-information-pack/) covers what happened at Albion. You don't need either to play.

## How to Use This Sheet {#how-to-use}

1. Read **Getting Started** and try the warm-up.
2. Play. Skim **Concepts** as you reach each new idea.
3. If you are not sure what to do next, check the objectives list and talk to the people you meet. If you are still stuck, go to [Stuck? Hints, Stage by Stage](#hints) and find your stage. Each stage starts with a light hint, and the stronger nudge and full recipe stay closed until you open them.
4. After the game, work through [Reflection and Exercises](#reflection-and-exercises).

## Getting Started {#getting-started}

### Background and Mission {#background-and-mission}

On the night of Friday 20 to Saturday 21 March 2026, attackers inside Albion's network fed the operators false battery temperatures and tampered with the safety protection for Battery Hall 1. A SCADA engineer read an analogue gauge that the attacker could not touch, and the emergency shutdown was pressed at about 06:34. Nobody was hurt. The site was offline until 2 May.

Albion filed its claim on 5 May. It is now Thursday 7 May. You are on Meridian's claims team in London, working to your Claims Manager, Eleanor Vance.

### What You Will Do {#what-you-will-do}

You will:

- read the policy, Albion's incident notification and the loss adjuster's report
- check the technical causal chain on the Forensic Data Platform
- review forensic exhibits, an NCSC assessment and Meridian's own underwriting file
- mark four warranties, then defend or change each mark in discussion with Eleanor
- decide what to do about the act-of-war exclusion
- complete the Coverage Decision Form and go through your reasoning in a debrief

Three other people are contacts on your claims phone: James Whitworth, Albion's General Manager, who is arguing his company's case; Simon Hartley, the independent loss adjuster; and Robert Ngata, who led the threat assessment at the National Cyber Security Centre (NCSC).

### What You're Aiming For {#what-youre-aiming-for}

By the end you should be able to explain:

1. **The causal chain**, and which links rest on direct evidence
2. **Each warranty position**, with the argument on each side
3. **The act-of-war question**: what the intelligence shows, what it does not, and what the clause asks for
4. **Meridian's own position**: what it knew at renewal and what that does to its choices now
5. **Your recommendation**, and the strongest argument against it

### Starting the Game {#playing-the-scenario}

You need no insurance or legal background. The people and documents explain what you need.

1. ==action: Start the Break Escape mission **Meridian Cyber Insurance: Coverage Determination**==.
2. ==action: Listen to Eleanor's briefing==.
3. ==action: Open the objectives list and keep an eye on it==.

Allow about an hour. A team that stops to argue the warranties will take longer.

### How to Play {#how-to-play}

The game is a top-down 2D scenario. Move with the arrow keys or by clicking, and click people and objects to use them. There are two rooms: the claims office, where you start, and the locked Evidence Archive through the door to the north. Messages from your phone contacts appear on screen; open the phone at the bottom to reply or to start a conversation.

> Tip: Documents and slips you are given go into your **Notes**. If someone says they have written something down for you, look there.

> Tip: People have more to say after something changes. Go back to Eleanor when you finish a piece of work, and message the others after you read their material.

> Warning: Your warranty checklist, your act-of-war decision and the Coverage Decision Form record what you decided at the time. Read what you are about to submit.

### Warm-up: A Small Claim {#warm-up}

This uses made-up data, not anything from the game.

A cold store is insured against damage from cyber events. The policy says: "Remote access to the refrigeration controller shall require multi-factor authentication." For two months it did not. An attacker who had stolen a password logged in remotely and raised the temperature setpoint, and £40,000 of stock spoiled. A week later the owner switched multi-factor authentication on.

==action: Write one sentence for each==:

1. Was the term broken when the loss happened?
2. Does switching authentication on afterwards bring the lost stock back into cover?
3. Would anything change if the attacker had walked in and turned the dial by hand instead?

<details markdown="1">
<summary>Nudge</summary>

Read the two Insurance Act rules under [Security warranties](#warranties). One is about timing. The other is about what kind of loss the term was there to prevent.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Yes. The loss happened while the requirement was not met.
2. No. Remedying a breach restores cover for later losses. It does not reach back to a loss that happened during the breach.
3. A term about remote access is aimed at remote attacks. The owner could try to show that lacking it could not have increased the risk of someone turning the dial by hand, which is the section 11 argument.

</details>

## Concepts {#security-informed-safety-core-concepts}

### The Big Picture {#big-picture}

SIS01 and SIS02 asked whether a safety argument still holds when someone is trying to defeat it. SIS03 asks what happens afterwards, when the same evidence is used to build an insurance argument about who pays. An engineer, an underwriter and a lawyer can mean different things by "breach", "cause", "confidence" and "accepted risk".

### CyBOK Security-Informed Safety Topics Covered {#cybok-security-informed-safety-topics-covered}

- **Language and Concept Alignment**: what "breach", "cause", "confidence" and "accepted risk" mean to an engineer, an underwriter and a lawyer
- **Incident Response and Resilience**: how decisions made on the morning of an attack shape the evidence and the claim weeks later
- **Requirements Reconciliation**: patching against recertification, and preserving evidence against making a plant safe
- **Patching of Systems with Safety Cases** *(core focus)*: a deferred firmware update on a certified SIS, and what counts as a compensating control
- **Architecture**: IT/OT segmentation, and IT shared with a neighbouring company
- **Organisational Culture**: who accepts a risk, who reviews it, and what an insurer does with what it knows
- **Tools and Standards**: IEC 61511, IEC 62443, the NCSC Cyber Assessment Framework, LMA5567A and the Insurance Act 2015

### From Cyber Event to Covered Loss {#from-cyber-event-to-covered-loss}

A traditional property policy may or may not respond when a cyber attack breaks equipment. Meridian's policy covers it affirmatively: it names physical loss or damage arising directly from a cyber event. That puts the claim inside the insuring clause in principle, provided the chain from the cyber event to the damage can be shown. It does not settle how much is paid.

Made-up example: an attacker changes a greenhouse's vent controller, the vents stay shut and a crop dies. The insurer needs more than "there was malware on the office PC". It needs the steps that connect the intrusion to the controller, the controller to the vents and the vents to the crop, and it needs to know which steps are shown by records and which are inferred.

Albion's claim has five parts:

| Part of the claim | Amount |
|---|---|
| Incident response and forensics | £1.1M |
| Business interruption | £0.9M |
| Physical damage (battery modules, Racks A1 to A4) | £5.0M |
| Revalidation and recommissioning | £0.8M |
| Trent Water, Albion's neighbour (provisional) | £400K |

Some of these are disputed, for instance whether every module had to be replaced, and whether some of the new firmware work leaves Albion better off than before (lawyers call that betterment).

> Question: An intrusion is proven and damage is proven. What else do you need before the first caused the second?

To learn more in the game, message Simon Hartley and choose **[Evidence gaps in the forensic investigation]**.

### Security Warranties and the Insurance Act 2015 {#warranties}

Meridian insured Albion on condition that Albion kept certain controls. A warranty turns a security control into a financial condition. Four are in dispute:

| Warranty | Subject |
|---|---|
| W-03 | Patch management |
| W-07 | IT/OT network segmentation |
| W-09 | Access control |
| W-12 | Security at managed service providers (Albion's is CastleTech) |

The exact wording is in the policy binder. Read it there, because the arguments turn on it.

Two rules from the Insurance Act 2015 matter:

- **Section 10**: breaking a warranty no longer ends the policy. Cover is suspended while the breach is unremedied, and returns for losses after it is put right.
- **Section 11**: where a term is aimed at reducing a particular kind of loss, the insurer cannot rely on the breach if the policyholder shows that it could not have increased the risk of the loss that actually happened.

The Act's proportionate remedies, such as paying a percentage, sit in a different part, about a policyholder who did not present the risk fairly when the policy was placed.

An insurer can also lose the right to rely on a breach by its own conduct, for example by renewing the policy while knowing about it. This is called waiver, and whether it has happened depends on what was known and what was done.

> Question: A term requires a working smoke detector. The detector is broken and the building floods. Which section helps the policyholder, and what would they have to show?

To learn more in the game, message James Whitworth and ask about the IT-to-OT remediation delay.

### Patching a Certified Safety System {#patching}

A fix that is routine on a laptop can be a safety change on an SIS. Albion's SIS controller is certified under IEC 61511, so updating its firmware meant recertifying it: eight weeks and £180,000, with the automatic trip out of service and staff doing rounds of the battery halls every four hours instead. Albion deferred the update in September 2024, to be reviewed in March 2025.

A compensating control is something done instead of the fix that lowers the same risk. To count, it has to exist, to reach the thing at risk, and to be checked. Made-up example: a water works cannot patch a dosing controller, so it "relies on the security team's monitoring". If that team's contract covers only office computers, the sentence in the risk register describes nothing.

> Question: Who should be able to defer a security patch on a safety system, and what should force them to look at the decision again?

To learn more in the game, message James Whitworth, answer his opening question with any of the choices, then choose **[The deferred SIS patch]**.

### Evidence Against Safety {#evidence}

Insurers want evidence before accepting a causal chain. Making a plant safe can destroy it. An emergency shutdown, a restart or pulling a cable all change what is left to examine. The policy's cooperation clause asks Albion to "preserve all forensic evidence before restoring, rebuilding, or reimaging any affected system", and nobody sensible would hold back a shutdown to capture that evidence first.

> Question: Name one piece of evidence that exists only while a system is running. What would you accept in its place?

To learn more in the game, message Simon Hartley and choose **[Evidence gaps in the forensic investigation]**.

### Attribution and the Act-of-War Exclusion {#attribution}

Many cyber policies exclude war and some state-backed operations. Meridian's exclusion follows a Lloyd's Market Association model clause, LMA5567A. It looks first to attribution by a government, and for a state operation outside war it asks for a major detrimental impact on a state. The policy binder gives the clause in short. Eleanor's claims note, attached to the NCSC brief, sets out both tests: who attributes the attack, and whether it had a major detrimental impact on a state.

The NCSC assesses, with moderate to high confidence, that a state-sponsored group carried out the later stages of the attack after buying access from a criminal broker. That is a technical assessment. The UK Government has made no attribution, and the NCSC does not advise insurers on coverage.

Intelligence confidence and legal proof answer different questions. An analyst says how likely something is, so that people can act in time. A tribunal asks whether the party relying on an exclusion has proved that its conditions are met.

> Question: A friend says, "The NCSC is fairly sure it was a state, so it's excluded." What has been skipped?

To learn more in the game, message Robert Ngata after you have read the NCSC brief.

### Settlement, Disclosure and Third Parties {#settlement}

A coverage recommendation can pay in full, offer a settlement below the claim, or decline. A settlement is a negotiated figure reflecting the risk each side would run by arguing the point out.

Albion is an operator of essential services under the NIS Regulations 2018. It notified its competent authority, Ofgem (acting jointly with DESNZ), at 07:00 on the morning of the attack, and told the NCSC, the UK's computer security incident response team. Meridian answers to the FCA and PRA for how it handles claims and holds reserves. A regulator, a response team, an insurer and a neighbouring company each want information from Albion, for different reasons and with different powers.

Trent Water shared a file server, printers and a CastleTech service account with Albion. It did not share the control network.

> Question: Albion's solicitor wants to say as little as the law allows. Who loses if she gets her way, and who is protected?

## Stuck? Hints, Stage by Stage {#hints}

> Tip: Ask yourself three things first. What does the objectives list say? Have I opened everything in this room? Has Eleanor or a phone contact got a new option since I last spoke to them?

### Stage 1: Open the Claim {#stage-1}

**Where:** claims office.

> Hint: Eleanor has things for you to read before anything else.

<details markdown="1">
<summary>Nudge</summary>

Ask her where to start. The documents are on the desks.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Talk to Eleanor. **[Brief me on the incident]** and **[Where do we start?]** set you going.
2. Read the **Albion Policy Binder**: insuring clause, warranty schedule and war exclusion.
3. Read Whitworth's incident notification.

</details>

### Stage 2: Trace the Causal Chain {#stage-2}

**Where:** the Forensic Data Platform terminal, claims office.

> Hint: The confirm button will not press until you have looked at the log that matters most.

<details markdown="1">
<summary>Nudge</summary>

Read the **Attack Timeline** tab, then check it against the other tabs. Ask which events gave the attacker a way in, and which one changed what stood between a hot battery rack and harm.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Open the terminal and read the **Attack Timeline**.
2. Open the **SIS Engineering Log**. The jump server, historian, implant and SOC tabs fill in the rest.
3. Press the button that confirms the causal chain.
4. Talk to Eleanor and choose **[We've traced the causal chain]**. She asks which step took the safety protection away. Answer from what you read. She gives you an access slip afterwards.

</details>

### Stage 3: Get into the Evidence Archive {#stage-3}

**Where:** the door to the north.

> Hint: Eleanor has written something down for you.

<details markdown="1">
<summary>Nudge</summary>

Look in your Notes.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Open your Notes and read the access slip.
2. Use the code on it at the archive door. If you have lost track of it, open your Notes again; Eleanor's **[Remind me of the Evidence Archive access code]** points you to the slip.

</details>

### Stage 4: Exhibits and Checklist {#stage-4}

**Where:** the Evidence Archive and the Claims Management System terminal, then the **Warranty Compliance Checklist** in the claims office.

> Hint: Read all three exhibits, and Meridian's own underwriting file, before you mark anything.

<details markdown="1">
<summary>Nudge</summary>

For each warranty, put two things side by side: the words in the policy binder and what the evidence shows was in place on 21 March. The checklist has a **Hint** button on each row if you want a pointer.

The underwriting file is in a locked cabinet in the archive. Eleanor's access slip says where its code is recorded.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Read Exhibit A (IT forensics), Exhibit B (OT forensics) and Exhibit C (warranty evidence).
2. Go to the Claims Management System terminal and look in **Policy Info** for the cabinet's reference code.
3. Open the **Underwriting File Cabinet** and read the underwriting file, including the renewal memo. Ask yourself what it does to W-07.
4. Open the checklist. Mark W-03, W-07, W-09 and W-12 as compliant, arguable or breached.
5. Submit. Feedback is held back until you have talked through all four.

</details>

### Stage 5: Defend Your Marks {#stage-5}

**Where:** Eleanor, claims office.

> Hint: She will put one awkward fact against each mark. You may hold your position or change it.

<details markdown="1">
<summary>Nudge</summary>

Choose **[Let's go through my warranty marks]**. Take the warranties in any order, over as many visits as you like. Messaging Whitworth first gives you Albion's side.

</details>

<details markdown="1">
<summary>Recipe</summary>

Go through all four. These are starting points for both sides; pick the ones you can support from the documents.

| Warranty | Against Albion | For Albion |
|---|---|---|
| W-07 | The remediation deadline had passed and IT could still reach OT | Meridian renewed after its review; an extension request was open; the extent to which the gap caused this loss |
| W-03 | The control relied on did not reach the SIS; the review was missed; the attack used the unpatched weakness, which had been left open for eighteen months | Recertification would have removed automatic protection for weeks; the attacker got to the weakness through other gaps |
| W-09 | A long-departed contractor's account opened the session that reached the engineering workstation | The attacker was already inside and held other credentials |
| W-12 | A CastleTech account had wide administrative rights and its monitoring left out OT | The failure is CastleTech's, which may point to recovery from CastleTech instead |

After each scene, set your final mark. When all four are done, open the checklist again to read the notes on your first marks.

</details>

### Stage 6: The Loss and the Intelligence {#stage-6}

**Where:** claims office, phone and Evidence Archive.

> Hint: You have not yet read everything that bears on the decision.

<details markdown="1">
<summary>Nudge</summary>

There are two things to read: Hartley's loss report and the NCSC brief.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Read Hartley's loss adjustment report on Eleanor's desk, then message him with your questions.
2. Read the **NCSC Attribution Brief** in the archive, then message Robert Ngata. You don't need him to make your decision, but reading the brief adds a Trent Water objective. To complete it, choose the Trent Water option in your chat with him, then ask one of the follow-up questions.

</details>

### Stage 7: The Act-of-War Exclusion {#stage-7}

**Where:** Eleanor. This is decided in conversation, not on the form.

> Hint: She will push back once on whatever you choose.

<details markdown="1">
<summary>Nudge</summary>

Read the NCSC brief and the exclusion's wording first. Then ask to decide it.

</details>

<details markdown="1">
<summary>Recipe</summary>

Choose **[Let's decide the act-of-war exclusion]**. You have three positions.

| Position | For | Against |
|---|---|---|
| Invoke | The intelligence points to a state; capacity providers may expect Meridian to use its exclusions | No government has attributed the attack; Meridian would have to prove the clause is met, probably in a dispute |
| Preserve | Keeps the right open if an attribution follows | Leaves Albion uncertain about its cover |
| Waive | Gives certainty, and matches the evidence as it stands today | Cannot be taken back if a government attributes the attack later |

</details>

### Stage 8: The Coverage Decision Form {#stage-8}

**Where:** Eleanor hands you the form.

> Hint: If she will not give it to you yet, she will say what is still outstanding.

<details markdown="1">
<summary>Nudge</summary>

The warranty conversations and the act-of-war decision must come first. Read Hartley's loss report too: section 1 of the form rests on it. The form has three sections and cannot be changed once submitted.

</details>

<details markdown="1">
<summary>Recipe</summary>

1. Choose **[I'm ready to make the coverage decision]**.
2. Section 1, coverage position: **A1** pays the £8.2M claim in full, **A2** offers a settlement of about £6.1M, **A3** refuses the claim.
3. Section 2, what Meridian advises on sharing its forensic findings with the NCSC: full or restricted. Albion's NIS duties to Ofgem apply either way.
4. Section 3, Trent Water: take it into scope or refer it out.

Arguments to weigh:

| Choice | For | Against |
|---|---|---|
| A1 | Meridian renewed knowing about W-07; there may be a good answer to each breach | Pays in full despite breaches Meridian may be able to rely on; a large loss to defend to syndicates and reinsurers |
| A2 | Both sides face real litigation risk; some heads of loss are contestable | Could look like using a policyholder's need for money to get a discount |
| A3 | Section 10 suspends cover while a warranty breach is unremedied | Waiver and section 11 arguments; high litigation risk; a commercial relationship and reputation at stake |
| Full disclosure | Other operators can protect themselves sooner | Albion's legal position may suffer, and Meridian's file with it |
| Restricted disclosure | Protects legal privilege and accuracy | Warnings reach others later |
| Trent Water in scope | It was exposed through systems it shared with Albion; reserving early is prudent | It is a third party with a provisional figure and a disputed route to liability |
| Trent Water referred out | Keeps a separate question separate | The exposure does not go away, and may be under-reserved |

</details>

### Stage 9: The Debrief {#stage-9}

**Where:** Eleanor.

> Hint: She asks you to give reasons. Have them ready.

<details markdown="1">
<summary>Nudge</summary>

Think about what follows from your coverage position, why any warranty mark moved, and what would change your mind on the war exclusion.

</details>

<details markdown="1">
<summary>Recipe</summary>

After you submit, Whitworth, Robert Ngata and Hartley text their answers. Read them, then go to Eleanor.

Choose **[I'm ready.]** when you are, or **[Give me a minute.]** to go back and re-read. Answer from the documents, then finish the debrief to reach the end of the mission.

</details>

### What You Are Seeing {#symptoms}

| What happens | What it usually means |
|---|---|
| The causal chain button will not press | You have not yet looked at the log that matters most (see Stage 2) |
| The archive door asks for a code | Eleanor's access slip, after you confirm the chain and tell her |
| The cabinet asks for a code | Your access slip says where that code is recorded |
| The checklist says it is submitted but shows no notes | Talk all four warranties through with Eleanor first |
| Eleanor will not go through your marks | Read the underwriting file in the archive cabinet first |
| No option to discuss the act of war | Finish the four warranty conversations |
| Eleanor will not hand over the form | Finish the four warranty conversations and the act-of-war decision |

## Reflection and Exercises {#reflection-and-exercises}

Work through these after you have finished. Use your own run. Other players will have decided differently.

### Look Back at Your Own Decisions {#reflect-0-your-run}

> Question: R1. Write down your first mark and your final mark for each of the four warranties. For each one that moved, what moved it: a new fact, a better argument, or pressure from the person asking? For each that stayed, what would have moved it?

> Question: R2. The NCSC gives a confidence level. The exclusion asks whether conditions are met. Explain your act-of-war position to someone who thinks these are the same question.

> Question: R3. You could not simply knock a percentage off the claim for a warranty breach. Using sections 10 and 11 and the part of the Act on fair presentation, explain why, and say whether you think the law should allow it.

> Question: R4. List everyone who wanted information from Albion. For each, could they require it, or only ask? What did your advice on sharing the forensic findings assume about that?

> Question: R5. Suppose insurers enforced patching warranties strictly, every time. What would a site with a certified safety system do the next time a patch meant switching automatic protection off for eight weeks? Is that the outcome you want?

### Team Discussion {#team-discussion}

> Tip: Split the roles: one person argues Albion's case, one Meridian's claims position, one the loss adjuster and one the underwriter who renewed the policy. Swap and repeat.

> Question: T1. Compare your coverage positions. Find the single fact or judgement on which you most disagree. Is there evidence that would settle it, or is it a question of values?

> Question: T2. Meridian reviewed Albion in November 2025 and renewed with a higher premium. Did it share responsibility for what happened in March? What should an insurer do when it knows a safety-relevant control is late?

> Question: T3. As a group, agree one sentence Meridian would be willing to have read out in public explaining its decision to the neighbours of the battery site. What did you have to leave out to agree it?

### 1. Risk Management {#reflect-1-risk-management}

> Question: Q1. Whitworth signed the SIS patch deferral in September 2024, and its March 2025 review never happened. Was the original decision reasonable? What should the review have checked, and who owned making it happen?

> Question: Q2. Albion relied on controls that did not cover the SIS, or were still being put in place. Is a control that is planned or misdirected a control at all? What does that do to the risk Albion thought it had accepted?

> Question: Q3. Read the renewal memo. From a risk-transfer point of view, what risk did Meridian accept at renewal, and did it price it?

> Question: Q4. Trent Water shared IT with Albion, and nobody had assessed that arrangement. Who should have owned that risk: Albion, Trent Water or CastleTech?

> Question: Q4b. On W-12 you chose between treating CastleTech's monitoring as Albion's breach, as grounds to recover from CastleTech, or both. Which did you pick, and what does subrogation give Meridian that a breach finding does not?

> Question: Q4c. You put Trent Water in scope or referred it out. What fact would make you change that call?

> Action: **E1. Risk register entry.** Rewrite Albion's register entry for the deferred SIS firmware update as it should have been in September 2024: the risk as cause, event and consequence; the owner; likelihood and impact before and after the compensating controls; each control with an owner and a date; and a review trigger that would have fired before March 2026.

> Action: **E2. Moral hazard.** In no more than 300 words, explain how insurance can weaken or strengthen a policyholder's incentive to invest in security, using one example from Albion and one from Meridian's own conduct.

### 2. Incident Response and Evidence {#reflect-2-incident-response-and-evidence}

> Question: Q5. Using the Forensic Data Platform and Exhibits A and B, list each link in the causal chain and mark whether it rests on direct evidence or on reconstruction. Where is the chain weakest?

> Question: Q6. The falsified values in the battery management registers were overwritten at the emergency shutdown. Should anyone have captured them first? What may a cooperation clause ask for, and what should it not ask when people are at risk?

> Question: Q6b. Did the patching failure cause the loss, or is it only a convenient reason to cut the claim? What in the evidence decides that, given Albion's view that the attackers were already inside on ALB-SRV-02?

> Question: Q7. The SIS keeps no log. How was the change to its thresholds timed and traced, and what would the investigation have been left with if that engineering workstation had been rebuilt before it was imaged?

> Question: Q8. Albion notified Ofgem at 07:00, told the NCSC and NESO, and told Meridian at 07:49. What did each of those four need to know, and why do the notifications go to different bodies?

> Action: **E3. Evidence preservation plan.** Write a one-page plan for an OT site that says what to capture, in what order and by whom after an emergency shutdown, without delaying any safety action. Include the PLCs, the SIS, the engineering workstations, the historian and the jump server.

> Action: **E4. Two timelines.** Build a timeline of the incident from the first foothold to the claim on 5 May 2026, then a timeline of the policy (inception, renewal review, deadline, extension request, renewal, incident, claim). Mark where the two meet.

### 3. Security-Informed Safety and the Coverage Decision {#reflect-3-security-informed-safety-and-the-coverage-decision}

> Question: Q9. The attacker used the weakness that the W-03 patch closes, and reached it through the W-07 gaps. Is W-03 a separate causal breach, or W-07 by another name? Argue both sides.

> Question: Q10. Whitworth questions whether an authenticated protocol would have stopped an attacker sitting on the engineering workstation. If he is right, where should the real safety barrier have been?

> Question: Q11. Hartley treats the six-week outage as caused by the incident, because a tampered safety system must be recertified whether or not it was ever patched. Meridian could argue that part of that time was owed anyway. Who has the better argument, and what evidence would settle it?

> Question: Q11b. Hartley says the battery racks were overcharged. Open the charging records under Historian Data on the forensic platform. Which of those records could the attacker have altered, and which would you rely on? What do they leave unsettled about the £5 million of module damage?

> Question: Q11c. In September 2024 Albion could have patched and run for eight weeks with rounds of the halls, gas monitors and no fast charging. Compare that with the eighteen months the weakness stayed open. What would you have wanted to know before signing either option?

> Question: Q12. What would change for your act-of-war position if the UK Government attributed the attack next month? What would not change?

> Question: Q13. From the NCSC brief (and Robert Ngata, if you messaged him), the NCSC wants the forensic indicators shared quickly so that other operators can be warned. What did you advise, and what does that trade between Albion's legal position and other operators' safety?

> Question: Q14. Hartley sets out what the three coverage positions mean in money and leaves the choice to you. Set out Meridian's best argument on W-07 and Albion's best answer, including what Meridian knew at renewal. Why might both sides prefer to settle, and who might object if they do?

> Question: Q15. Albion's hardwired emergency shutdown worked and its programmable SIS was defeated. What does that say about the independence argument in Albion's safety case, and should an insurer reward the barrier that held or penalise the one that failed?

> Action: **E5. Claim, argument, evidence.** Take CLAIM-INS-003 (patch management with a safety constraint) from the information pack. Rewrite it as a short Goal Structuring Notation (GSN) fragment: the claim, the argument, the evidence Albion would need, and one defeater taken from the Albion incident.

> Action: **E6. Coverage memo.** Write the memo Eleanor would send to Meridian's syndicates, in no more than 500 words, recommending your coverage position. Cover the insuring clause, each warranty with its causation argument, the act-of-war exclusion, Meridian's knowledge at renewal and the Trent Water claim. End with the strongest argument against your own recommendation.

> Action: **E7. Better warranties.** Rewrite W-03 and W-07 so that they work as safety controls during the policy year, not only as grounds to reduce a claim afterwards. Say how Meridian would check compliance, and what a policyholder should do when keeping the warranty would mean taking a safety function out of service.

---

## Further Reading {#additional-resources}

- The [**Information Pack**](/HacktivityLabSheets/labs/security_informed_safety/sis03-cyber-insurance-information-pack/) for the policy, warranty schedule, claims (CLAIM-INS-001 to 009), response chain and regulatory frameworks
- The [**SIS02 Information Pack**](/HacktivityLabSheets/labs/security_informed_safety/sis02-energy-information-pack/) for what happened at Albion
- The **Insurance Act 2015**, Parts 2 to 4 (fair presentation, warranties and fraudulent claims)
- The **Lloyd's Market Association** state-backed cyber operation exclusion clauses (LMA5564 to LMA5567)
- **IEC 61511** on modifying a safety instrumented system, and **IEC 62443** for zones and conduits
- The **NCSC Cyber Assessment Framework**, and the NCSC's guidance on cyber insurance
- The **GSN Community Standard** for Goal Structuring Notation, used in exercise E5
