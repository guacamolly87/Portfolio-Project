---
title: "Medopedia"
slug: "medopedia"
tagline: "Medical clarity for you and the ones you love."
cardDescription: "Evidence-based consumer health literacy app translating lab reports, medications, and caregiver needs."
coverImage: "assets/cover_medopedia.svg"
coverAlt: "Medopedia project cover"
summary: "Medopedia is a mobile health-literacy app designed to help patients and caregivers interpret lab results, connect symptoms with medications, and prepare questions for medical visits."
heroImage: "assets/medopedia/medopedia-hero.png"
heroAlt: "Medopedia mobile screens showing digital lab results, symptom tracking, and visit planning"
externalUrl: "https://www.figma.com/design/8IRLPbx3D8LccFokelLDNf/Molly_Griffin-ARTGR5300-2-Project-1?node-id=738-7158&t=wthMYgyK9xRz35pB-1"
role: "UX Designer & Researcher"
timeline: "7 weeks · Fall 2026"
tools: "Figma, FigJam, Google Forms, Google Meet, Otter.ai, Stark, Iconify, Storyset"
team: "Solo Independent Project"
---

## Challenge

Consumers often turn to digital search platforms to research symptoms, diagnoses, and medical treatment options. In fact, a recent Pew research study by Pasquini et al. (2026) reported that “about a third (36%) of Americans say they get health information from social media at least sometimes, and 22% say this about artificial intelligence (AI) chatbots,” although most of these individuals tend to be younger adults.

Insert image:
- `assets/medopedia-research-collage.png` — Making clinical evidence accessible: CHIS librarian framing and Pew Research benchmarks

Furthermore, “Most Americans come across conflicting health information. And when they do, 54% say it is at least somewhat difficult to know which information to trust” (Pasquini et al., 2026). To me, this presents a unique opportunity: to develop a free mobile application that provides unbiased, trustworthy medical information that is conveyed using plain, accessible language.

Insert image:
- `assets/medopedia-problem-statment.png` — Problem statement: patients and caregivers struggle to interpret dense medical reports and complex terminology, with three pillars for language, lab results, and causality.

<!-- theme: lavender -->

## Process

### Exploratory Research

The goals of my exploratory research included the following:

- Determine what platforms individuals use to seek health information online, as well as what does and does not work well when doing so.
- Test if my current assumptions are correct - do people know how to effectively evaluate health information online or lack confidence when approaching health care providers with questions?
- Collect stories from users about seeking health information online to assess which features should be prioritized when developing the Medopedia app.

**Figure 1.** Exploratory findings & affinity synthesis
Insert scrollable gallery with:
- `medopedia-exploratory-research.png` — Target participants, key findings, and participant quotes from exploratory interviews
- `medopedia-affinity-map.png` — Affinity mapping across authority, lab confusion, and side effects

[View exploratory research questions, interview transcripts, and key findings.](https://drive.google.com/drive/folders/1-54WZKmWwJ_Il70gDy8yqDIfgo3xL5xK?usp=drive_link)

### Competitive analysis
Furthermore, I audited four adjacent health and caregiving tools to spot gaps in plain-language translation and multi-user care:

| App | Strengths | Key Gaps for Medopedia |
| --- | --- | --- |
| **Carrot Care** | Lab upload/interpretation, critical-value flags, doctor questions, lifestyle prompts | No medication, symptom, or side-effect logging; no dual caregiver profile |
| **Medisafe** | Rx uploads, reminders, interaction checks, symptom & biometric logs | No lab interpretation, lifestyle survey, auto-generated questions, or dual caregiver profile |
| **Guava** | Meds, conditions, vitals, records, notes, auto-generated questions | No plain-language jargon/lab translation; dual caregiver profile requires a $78/yr plan |
| **ianacare** | Shared calendars, task delegation, care-recipient support | No lab upload/interpretation, med/side-effect tracking, or auto-generated questions |

**Figure 2.** Competitive analysis slides
Insert scrollable gallery with:
- `medopedia-competitive-1.png` — Carrot Care and Medisafe comparison
- `medopedia-competitive-2.png` — Guava and ianacare comparison

### Personas, IA & lo-fi iteration
I mapped five core user flows, focusing closely on how users navigate lab reports. From there, I developed 25 low-fidelity sketches and validated them with three participants in 25- to 30-minute sessions.

To ground the design in real patient needs, I developed user personas capturing the most common frustrations people face when reading medical information. These profiles guided every decision around plain language, navigation, and how lab results are presented.

**Figure 3.** Personas
Insert scrollable gallery with:
- `persona-marcus.png` — **Marcus Johnson, 56:** A proactive patient who wants clear explanations of his symptoms, labs, and medications.
- `persona-debra.png` — **Debra Taylor, 70:** A dual caregiver balancing her own health with care for her aging father.

**Figure 4.** Flows & lo-fi fixes
Insert scrollable gallery with:
- `medopedia-ia-screens.png` — Five core screens and information architecture breakdown
- `medopedia-user-flows.png` — Five core user flows and `/lab_report` decision logic
- `medopedia-sketches.png` — Early sketching and 25-concept exploration
- `medopedia-lofi-before-after-1.png` — Lo-fi before/after slide 1: moving the profile icon out of scroll/bottom-right
- `medopedia-lofi-before-after-2.png` — Lo-fi before/after slide 2: clickable medical terms, info icons, and medication popups

### Design system & accessibility
Built around SF Pro Rounded for warmth, clinical teal (`#03CAAF`) and purple (`#581C87`) tokens, a 4-column mobile grid (16px margin, 20px gutter), and Stark contrast verification (APCA `-68` on large headers).

**Figure 5.** Tokens & contrast audit
Insert scrollable gallery with:
- `medopedia-moodboard.png` — Mood board inspired by The Wild Beneath, pairing clinical teal and purple tones
- `medopedia-tokens.png` — Color palette, typography scale, and component tokens
- `medopedia-stark-audit.png` — Stark APCA contrast check

<!-- galleries: true -->
## Solution
<!-- theme: lavender -->

**How might we help patients and caregivers turn lab results, symptoms, and medication notes into clear action before medical visits?**

Validated across 4 hi-fi participants (17-minute average): **97.5/100 AVG SUS** (Grade A+), **100% task completion**, and SEQ scores (1–7) of **7** (Upload Labs), **7** (Add Questions to Planner), **6.25** (Switch Profiles), and **7** (Doctor Planner).

**Figure 6.** Hi-fi designs & testing
Insert scrollable gallery with:
- `medopedia-hifi-lab-testing.png` — High-fidelity lab usability testing flow and interactions
- `medopedia-hifi-lab-planner.png` — Color-coded TSH results, digital reports history, and doctor planner
- `medopedia-hifi-survey.png` — Test results including SUS scores, UEQ scores, and task completion

[Review high-fi research questions, interview transcripts, and key findings](https://drive.google.com/drive/folders/1oRQnQFwSV0SHtZ2Uj8ks5f3vaePd8o69?usp=sharing)

## Deployment
Access Prototypes:
- Combined autoplay walkthrough of `User-flow #1.MP4`, `User-flow #2a.MP4`, `User-flow 3.MP4`, and `User-flow #4.MP4` — User Flows #1–#4
- [Launch User Flow #1 (Upload Lab Results)](https://www.figma.com/proto/8IRLPbx3D8LccFokelLDNf/Molly_Griffin-ARTGR5300-2-Project-1?node-id=929-19593&viewport=148%2C1040%2C0.26&t=vJpOuXb6qsITkWrA-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=929%3A19593&show-proto-sidebar=1&page-id=)
- [Launch User Flow #2 (Add Symptoms/Questions)](https://www.figma.com/proto/8IRLPbx3D8LccFokelLDNf/Molly_Griffin-ARTGR5300-2-Project-1?node-id=889-4149&viewport=180%2C637%2C0.17&t=HgMYGFvPwxhmfPZa-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=889%3A4149&show-proto-sidebar=1&page-id=)
- [Launch User Flow #3 (Switch User Profile)](https://www.figma.com/proto/8IRLPbx3D8LccFokelLDNf/Molly_Griffin-ARTGR5300-2-Project-1?node-id=929-19238&viewport=74%2C695%2C0.29&t=Aq1bEKIn5fS3Anqu-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=929%3A19238&show-proto-sidebar=1&page-id=)
- [Launch User Flow #4 (Navigate Doctor Planner Tool)](https://www.figma.com/proto/8IRLPbx3D8LccFokelLDNf/Molly_Griffin-ARTGR5300-2-Project-1?node-id=929-20178&viewport=98%2C327%2C0.29&t=7hN26fSL9oAkhbLX-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=929%3A20178&show-proto-sidebar=1&page-id=)

[Open Slide Deck](https://drive.google.com/file/d/1bhGjQHWMtDziSN7t3JgDTKffOPQGYrAt/view?usp=sharing)

## Reflection
What worked best wasn't adding more health tracking—it was subtracting clinical friction. Translating jargon into scannable summaries and doctor-visit checklists bridged the gap between raw lab data and real-world care conversations. My biggest takeaway from testing was how quickly small signifiers matter for older or dual-role caregivers: the 6.25/7 SEQ dip on profile switching showed that even a clean layout breaks down when an action relies on icon memory alone. In the next pass, I'd pair an explicit "Change user" text label with clearer active-profile confirmation and re-run a brief moderated check with caregivers.

Available assets in `assets/medopedia/`:
- `medopedia-hero.png` — hero mockup
- `medopedia-problem-pillars.png` — problem statement pillars graphic
- `medopedia-research-collage.png` — research overview (without duplicate tool badges)
- `medopedia-exploratory-research.png` — exploratory research overview
- `medopedia-affinity-map.png` — affinity map
- `medopedia-competitive-1.png` — competitive analysis slide 1 (Carrot Care, Medisafe)
- `medopedia-competitive-2.png` — competitive analysis slide 2 (Guava, ianacare)
- `medopedia-hifi-lab-testing.png` — hi-fi designs & testing screens
- `medopedia-moodboard.png` - design inspiration for app
- `medopedia-hifi-survey.png` - test results (SUS, UEQ, task completion)
- `persona-marcus.png` — Marcus persona
- `persona-debra.png` — Debra persona
- `medopedia-user-flows.png` — user flows diagram
- `medopedia-sketches.png` — sketches overview
- `medopedia-lofi-before-after-1.png` — lo-fi before/after slide 1 (profile icon placement)
- `medopedia-lofi-before-after-2.png` — lo-fi before/after slide 2 (clickable terms & popups)
- `medopedia-tokens.png` — design system tokens
- `medopedia-stark-audit.png` — Stark APCA audit
- `medopedia-hifi-lab-planner.png` — hi-fi lab & planner screens

<!-- theme: lavender -->
<!-- features: true -->
