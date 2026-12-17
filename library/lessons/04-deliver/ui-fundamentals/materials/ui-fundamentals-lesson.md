---
title: "UI Fundamentals"
subtitle: "Judging design decisions you didn't make"
type: lesson
program: standalone
tags: [ui-design, visual-hierarchy, typography, colour, spacing, design-tokens, components, design-systems, accessibility, wcag, gestalt, ux-laws, ai-workflow, critique]
level: junior
duration: "90 min"
date: 2026-09-09
draft: true
slides: "https://claude.ai/artifact/Lx2WEK3DKv3M8AVdkGxEx7"
previous-session: "Information Architecture Basics. Output: sitemap and process map, no screens yet."
next-session: "UI Foundations: Building in Figma. Builds the chosen concept with variables, auto layout and components."
programs: [ui-ux-fundamentals:06]
---

## Overview

Most UI lessons assume the student is starting from a blank artboard. Almost none of them are.

A working junior designer inherits nearly everything. The screens they are asked to judge were made by someone else, or by a machine. The components they build with were built by their manager. The colours and spacing were decided before they arrived. The one thing they are rarely doing is inventing, and the one thing every course teaches is inventing.

So this session is not about making a screen look good. It is about judging design decisions you did not make, and being able to say the reason out loud to a developer who is about to build it.

The gap this closes is not visual vocabulary. Students can produce screens. What they cannot do is choose between two of them, or explain why the one they chose is right, which means they cannot defend their work, cannot evaluate what an AI tool hands them, and cannot tell whether the component they inherited is well made or badly made. Framed in Norman's terms, generative tools have collapsed the Gulf of Execution almost to nothing. Producing a plausible, attractive screen now costs a sentence. They have done nothing at all for the Gulf of Evaluation. A designer can now generate three competent-looking options and has no criteria to choose between them.

The session teaches one instrument, a five-layer decision stack, and then points it at three different surfaces: screens the student did not make, the student's own concepts, and a component from a public component library. Same tool, three surfaces. That repetition is what makes it portable rather than a trick for checking screens.

**Where it sits in the series.** The previous session, Information Architecture Basics, leaves the student with a sitemap and a process map and no screens. This session turns one step of that process map into two or three concepts and uses the five layers to choose between them. The next session, UI Foundations: Building in Figma, builds the chosen concept with variables, auto layout and components, so the decisions made here arrive there already reasoned.

Two outputs leave the room. A decision sheet, which records what was chosen and why, and a token set, which is the spacing scale, type scale and colour roles of the student's own product theme, worked out by redrawing a real screen with that theme rather than invented in the abstract. The decision sheet is what makes the work defensible. The token set is the input to the first task of the Figma session.

---

> **Sync note, 2026-12-12.** One example slide added after Diagnose the error (profile screen: a fourth type size vs more spacing): 56 slides in the outline, timings unchanged.

> **Sync note, 2026-12-13.** Layer 4 rebuilt and lengthened to 20 minutes; two discussion points removed to match the deck; 89 minutes. The Layer 4 dev sentence has no slide any more and is kept here `[to confirm]`. Previous version: `_archive/ui-fundamentals-lesson-pre-colour-2026-12-13.md`.

> **Sync note, 2026-12-11 (e).** One real Grab example added per layer (five image slides, screenshots in `assets/real-grab/`): 55 slides, 85 minutes, one extra minute in each of the five layer blocks. Previous version: `_archive/ui-fundamentals-lesson-pre-grab-2026-12-11.md`.

> **Sync note, 2026-12-11 (d).** Two image slides added after the 8pt scale (size ladder, spacing variables in Figma), then one for radius variables: 50 slides, timings unchanged.

> **Sync note, 2026-12-11 (c).** One example slide added after Common region (order list: lines between rows vs spacing between groups): 47 slides, timings unchanged.

> **Sync note, 2026-12-11 (b).** Four discussion slides added to the deck: 80 minutes, 46 slides.
>
> **Sync note, 2026-12-11.** The 16-minute Practice block and the "Dev sentence 01" slide are removed, matching the deck: 70 minutes, 42 slides. The decision sheet was filled in that block, so where it is now filled is `[to confirm]`. Previous version: `_archive/ui-fundamentals-lesson-pre-remove-practice-2026-12-11.md`.
>
> **Sync note, 2026-12-09 (c).** Homework replaced: redraw a real reference screen with the student's own product theme (measure with five layers, redraw, name three forced changes). The old four-part homework (decision sheet, clean concept, token set from the concept, component question) is gone; the decision sheet is finished in the practice block. Previous version: `_archive/ui-fundamentals-lesson-pre-new-homework-2026-12-09.md`.
>
> **Sync note, 2026-12-09 (b).** The deck no longer has a separate "The split" slide; the opening concept choice is run verbally and its reasons are read back at "Back to the start". 44 slides. Previous version: `_archive/ui-fundamentals-lesson-pre-remove-split-2026-12-09.md`.
>
> **Sync note, 2026-12-09.** Content grounded in published evidence and real specimens: each layer now says what its evidence is and what it does not cover (sources in `research/ui-fundamentals-research.md`). No block or timing changed. Deck 2026-12-09: one slide added after Common region (real card form), so 45 slides; the Two outputs slide now shows the series map. Previous version: `_archive/ui-fundamentals-lesson-pre-real-evidence-2026-12-09.md`.

---

## Learning Objectives

By the end of this session, students will be able to:

1. **Explain** why an attractive screen is not evidence of a usable one, and name the research finding behind it
2. **Apply** five layers of visual decision-making in reading order: space, hierarchy, type, colour, component
3. **Say out loud**, in a developer's register, the reason behind a spacing, hierarchy, type, colour or component decision
4. **Name** the principle or law behind each layer, and say what it does and does not cover
5. **Identify** two commonly misapplied UX laws and explain why the usual application is wrong
6. **Derive** a token set (spacing scale, type scale, colour roles) by measuring a real reference screen with the five layers and redrawing it with their own product theme, and name what is still undefined
7. **Interrogate** an inherited component from a public component library: what decisions are baked into it, and whether those decisions hold up against the five layers
8. **Raise** a problem with an inherited component as a question rather than an accusation

---

## Success Check

- The student can look at a screen they have never seen and name, in order, which of the five layers is failing first.
- The reason a student gives for a decision would survive being repeated to a developer without the developer asking "says who?"
- The student chooses one of their own concepts and the decision sheet says why the other concepts lost, by layer, not by taste. `[to confirm]`: the lesson no longer has a block for this.
- The token set contains values the redrawn screen actually uses, every spacing value is on the 8pt scale, and at least one thing is named as still undefined. A token set that finds nothing missing has not been checked.
- When asked about a component from a public library that they find confusing, the student states which specific layers do not resolve, rather than saying it feels wrong.

---

## Materials Needed

- **The student's sitemap and process map from Information Architecture Basics**, with one main flow chosen and one key step picked (the step where the user has to act or decide).
- **Two or three low-fidelity concepts for that step**, one screen each, drawn in grey bars and simple shapes with no real copy. They must differ in structure, not only in colour. Done before the session.
- **A public component library** (for example GOV.UK Design System, Material, Carbon) for Layer 5. The student has no design system of their own yet, so the library stands in for the system they would inherit. They pick one component from it that they find confusing and bring the confusion, not a resolution.
- **Three concepts from the mentee** (from the previous lesson's practice): two to three concepts for the main flow, brought to the session. No prepared screens are needed from the instructor.
- **A contrast checking tool.** Any of them. The habit matters more than the tool.
- **The food delivery tracking screen**, prepared at a teachable level of wrongness, used for every worked example on the slides. It is needed in eight versions: the original, five progressively corrected states (one per layer), a heavily blurred version and a desaturated version. Built once as one file with variants, not eight separate screens.
- **The schematic specimen kit**, a small set of reusable abstracted UI parts (grey bars for text, geometric shapes for controls) used for every principle diagram. See the Visual language section of the slide outline for the drawing rules.

- **Real specimens**, open-licence screens and photos in `assets/real-*/` (GOV.UK components and patterns, hands on real phones), each with its licence in `assets/SOURCES.md`. Use them for the question "which layer fails first?", never as proof of a rule.
- **Diagrams**, in `assets/diagrams/`: `decision-stack.html` (the five layers and their questions), `contrast-flowchart.html` (which ratio an element needs), `series-map.html` (where this session sits and what leaves the room).
- An AI tool, for the critical-thinking beat only. It is used here as something to be checked, not as something to produce with.

---

## Pre-Class Preparation

1. **Review the process map.** Pick the main flow and the one key step, and write one sentence on what the user has to do at that step. That sentence is the job that Layer 2 is checked against.
2. **Draw two or three concepts for that step.** Low fidelity, one screen each, structurally different. Do not polish: a polished concept is one the student will defend by taste.
3. **Bring the confusing component.** One component from a public library that confuses them. Ask them not to work out why beforehand.

---

## Session Plan

| # | Block | Topic | Duration |
|---|---|---|---|
| 1 | Open | Which concept, and why? | 5 min |
| 2 | Frame | You can make it. You cannot judge it. | 7 min |
| 3 | Layer 1 | Space and layout, then discussion | 14 min |
| 4 | Layer 2 | Hierarchy, and two laws you will hear quoted wrongly | 11 min |
| 5 | Layer 3 | Type | 8 min |
| 6 | Layer 4 | Colour: basics for UI, combinations, palette, checks | 20 min |
| 7 | Reveal | Why the prettiest one won | 5 min |
| 8 | Layer 5 | Components, and the one you inherited, with discussion | 15 min |
| 9 | Wrap | Two outputs, and where they go | 4 min |

89 minutes scripted into a 90 minute slot. Five teaching layers, one reveal and two discussion points.

**Discussion points** (2 to 3 minutes each, no right answer; each slide is titled "Activity", the topic names below are for the instructor):

- Tìm mãi mới thấy — Màn hình nào bạn dùng mỗi ngày mà vẫn phải tìm một lúc mới thấy thứ mình cần?
- Mai phải giao rồi — Component của team khó hiểu mà mai phải giao. Bạn dùng nó hay làm cái mới?

If short of time, hide the first.

> **Why the layers run in this order.** Reading order, not importance order. Grouping registers before hierarchy, hierarchy before type, type before colour emphasis, and the component is the last thing a person consciously identifies. Teaching in the order a screen is actually read means a student can check their work by looking rather than by remembering a list. It also runs from the most structural decision to the most local, so the expensive mistakes get caught first.

> **Why the reveal sits at minute 57 and not at minute 5.** The Aesthetic-Usability Effect only lands if the student has already been caught by it. They pick the prettiest screen in the opening, spend forty minutes learning four layers, and only then find out what happened to them at the start. Named up front it is a fact they nod at. Named after four layers it is an explanation of their own behaviour, and it recontextualises everything they have just learned. Do not move it earlier.

> **Facilitation note on the opening.** The mentee brings two or three concepts of their own and picks one by instinct. The instructor picks a different one and gives a reason too. Both reasons rest on feeling, so neither can be argued with, and that is the point. Do not correct either reason yet. The mentee's concepts must be real, not generated, which keeps the session's assumption that no screen has been generated for them.

> **Facilitation note on Layer 5.** This is the layer most likely to overrun, and it is the one worth overrunning for. It is also the only layer with a political dimension, because the student is being taught to evaluate their manager's work. Read the guardrail out loud rather than assuming it is obvious.

> **There is no design system in this version, and that is the default case.** The student has concepts, not production screens, so Layer 5 runs on a component from a public library, and the token work is a derivation rather than an audit: pull the spacing, sizes and colours actually present in the chosen concept and write down the system it already implies. Where the student has a team system they can use, point Layer 5 at that instead and make the token step an audit.

---

## Core Content

### Open · Which Concept, and Why?

Ask the mentee to lay out their two or three concepts and pick the one they would build. One sentence for the reason, no more.

Then pick a different concept yourself and give your reason in one sentence. Do not discuss either reason. Both will be some version of "it feels cleaner" or "it looks more modern", and neither can be tested.

Name what just happened in one line, then leave it: two people made a choice, both have a reason, and neither reason can settle it. The mentee's pick and yours stay on the table and are revisited in the Reveal and in the practice.

---

### Frame · You Can Make It. You Cannot Judge It.

Two gulfs sit between a person and a system. The Gulf of Execution is the distance between wanting something and doing it. The Gulf of Evaluation is the distance between what the system shows and understanding what it means.

Normally these are talked about as problems the user has. Turn them on the designer instead.

Making a screen used to be the hard part. It took tool skill, time and craft, and the reason a junior could not produce senior work was mostly that they could not physically make it yet. That gulf has closed. Generative tools produce plausible, attractive, competently spaced screens from a sentence. Execution is close to free.

The evaluation gulf has not moved at all. Nothing about the last few years made it easier to look at three screens and know which one is right.

So the value moved. It used to sit in making, because making was scarce. It now sits in judging, because judging is what is left scarce. This is uncomfortable framing for someone whose job title says designer and whose day is spent producing, and it should be said plainly rather than softened: producing is no longer the thing you are paid for.

Judging requires criteria you can name. That is what the rest of the session is.

**The dev thread.** Every layer today ends with a sentence you could say to a developer. Not a design rationale, a sentence. The test of whether a student understands a layer is not whether they can apply it, it is whether they can say why in a register that a person who does not care about design will accept. Most junior designers lose arguments they were right about because they only had "it looks better" available.

---

### Layer 1 · Space and Layout

**The question this layer answers:** what belongs with what?

Most junior screens fail here, and almost nobody diagnoses it here, because a grouping failure presents as a vague feeling that the screen is messy.

**Proximity.** Elements placed near each other are perceived as related, whether or not they are. This is not a preference, it is how vision works before conscious attention arrives. Which means spacing is not decoration, it is the first piece of meaning on the screen, and it gets read before any of the words do.

**Common region.** A shared boundary beats proximity when the two compete. Two items far apart inside the same card read as more related than two items close together on either side of a card edge. This is the one juniors have almost never heard of, and it explains a specific recurring mistake: reaching for a divider line or a border when the actual problem was that the spacing was wrong. Borders are a strong tool. Reached for to fix a spacing problem, they add a second grouping signal that argues with the first one.

**The 8pt scale.** Every gap is a multiple of 8. That is the whole rule. Its value is not aesthetic, it is that it converts a question with infinite answers into a question with a small number of answers. "Is this 24 or 25?" stops being a question a person can have an opinion about, which means it stops being a thing to argue with a developer about, which is most of the point.

**Where the 8 comes from, and what it is not.** Android's layout guide specifies an 8dp grid for layout, components and spacing, with a 4dp grid for smaller parts such as icons and type. Carbon's spacing tokens are steps of 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96 and 160px, and spacing-03 is 8px. GOV.UK does not use 8 at all: its scale moves in steps of 5px (0, 5, 10, 15, 20, 25, 30, 40, 50, 60). Apple's guidelines state no spacing grid, only a 44 × 44pt minimum tap target. So 8 is a convention, not a law, and the transferable rule is: pick one scale, write it down, use only its values. Do not tell students that design systems agree on 8.

**Worked example.** On the tracking screen, the order status and the estimated time belong together and are usually not spaced as though they do, while the courier's name sits close enough to the order contents to read as part of them. Fix the grouping and the screen stops feeling busy without a single element being removed.

**Evidence, and its limit.** Palmer (1992) showed that elements inside a shared boundary are perceived as a group, which is why common region beats proximity. NN/g's article on proximity is a principle with examples and says it presents no controlled data. NN/g's white-space article describes a 15-field form regrouped into three sections of four to six fields as easier to complete, but as a qualitative comparison with no completion rates. We found no published study that measures spacing alone on comprehension or completion time, so do not quote numbers for this layer.

**Real specimen.** The GOV.UK card details pattern (`assets/real-layer-5-components/govuk-enter-card-details.jpg`): every label sits closer to its own field and hint than to the previous field. Ask the student what tells them that "Expiry date", its hint and its two boxes are one group, and have them point at it before naming the principle. The GOV.UK radios component (`assets/real-layer-1-space/govuk-radios-default.png`) groups with space and a shared question, not with divider lines.

> **The sentence you say to a dev:** "Those two are in the same group, so the gap is 8. The next group starts at 24. It's the scale, not my preference."

---

### Layer 2 · Hierarchy

**The question this layer answers:** what gets read first?

Hierarchy is not "make the important thing bigger." There are four levers, and size is only the most obvious one: size, weight, colour and space. A screen where everything is the same size can still have perfect hierarchy if the other three are doing work, and a screen with five type sizes can have none.

The failure to watch for is a screen where two elements are both trying to be primary. Not too many sizes: two firsts. There can only be one thing that gets read first, and if a student cannot say which element that is on their own screen, the screen does not have hierarchy, it has variety.

**Von Restorff, the isolation effect.** The item that differs from its neighbours is the one that gets remembered and noticed. Practical consequence, and it is the one juniors resist: emphasis is a fixed budget. Every additional emphasised element on a screen makes every other emphasised element weaker. Three primary buttons is zero primary buttons.

*Evidence level.* Von Restorff's 1933 finding is about memory for items in a learned list. "Three primary buttons is zero primary buttons" is practitioner experience, not a measured result: we found no controlled study of multiple primary buttons diluting each other. Teach it as the working rule it is, and say so if a student or a developer challenges it.

**F-pattern scanning.** Readers scanning text-heavy pages with weak cues often trace an F: a sweep across the top, a shorter sweep lower down, then down the left edge. NN/g found this with eye tracking in 2006 (heatmaps from about 45 to 47 people) and states its own limits: the F is rarely clean, it describes content areas rather than navigation, and good headings, bold and lists prevent it. Another common pattern, the layer-cake, has the eye stopping mainly on headings. What matters for a junior is the implication rather than the shape: the first two words of a heading do more work than the rest of the heading, and content placed below a heading nobody reads is content that does not exist.

**Worked example, and this is the one that matters.** On the tracking screen, the map is almost always the largest, most colourful element. It is also, according to the actual job, the least useful thing on the screen. The job is *"let me stop fearing it's not coming."* What answers that fear is the status and the promise that the app will tell them when something changes. What does not answer it is a map of a motorbike moving, which mostly gives someone something to stare at while continuing to worry.

**Evidence, and its limit.** "The map is the least useful element" is an argument from the job, not a research finding. We found no published study or design write-up that compares status-first with map-first for GrabFood, ShopeeFood, Be, Gojek or DoorDash, and no Vietnam-specific case study. Two sources give context. Hu, Dietvorst and Gaertig (Management Science, forthcoming; summarised by Chicago Booth Review, January 2025) tested a simulated food-delivery app with online participants: customers were more satisfied with a time range than a single arrival time, unless the range was too wide to be useful. Just Eat Takeaway's 2023 redesign of order tracking (company blog, no metrics) replaced a live map that was nearly unusable with enlarged system fonts and split the screen into about three sections. Neither shows that the map should not lead, so present them as context for the job argument, not as proof. Real tracking screens from apps the student uses can be shown in the room from the student's own phone, labelled as an observation.

So the junior version leads with the map because the map is the most attractive element, and attractiveness is what they had available as a criterion. The evidence says lead with reassurance. This is the whole session in one screen, and it is worth sitting on for a minute.

#### Two laws you will hear quoted wrongly

Worth three minutes, because students will hear both of these used as arguments and need to know when the argument is invalid.

**Hick's Law** describes reaction time when choosing among simple, unfamiliar, roughly equally likely options. It does not describe someone scanning a well-labelled, well-grouped menu, because that person is not evaluating every item in turn. Using it to argue that navigation must have fewer than five items is the standard misuse. A categorised list of twenty routinely beats an ungrouped list of eight. Grouping and labelling beat item-count reduction.

**Miller's Law** is misapplied almost universally. Miller measured immediate memory span, how many items a person can hold in mind, and the paper was substantially about chunking rather than about limits. It says nothing about how many links a navigation bar can have, because those items are on screen being read, not being memorised. Recognition, not recall.

The point of teaching this is not trivia. It is that a rule has a scope, and the skill is checking whether the rule applies before invoking it. A designer who quotes a law that does not apply loses the argument and some credibility with it.

> **The sentence you say to a dev:** "The status is the primary. If it can't be the biggest element, it has to be the highest contrast one. It can't be neither."

---

### Layer 3 · Type

**The question this layer answers:** how does the reading order stay readable?

Layer 3 has no named law behind it, and saying so is worth doing rather than glossing over. Not every design decision has a psychology paper underneath it. Some of it is craft with conventions, and pretending otherwise teaches students to reach for a citation they do not have, which is a habit that will embarrass them in front of an engineer.

**Three sizes and two weights beat nine of each.** A junior screen typically has six or seven type sizes, most of which differ by two pixels and therefore communicate nothing at all. A difference the eye cannot reliably detect is not a hierarchy signal, it is noise with extra maintenance cost.

**A scale, not a set of fonts.** The decision is the ratio between steps, and then everything on the screen takes a value from that scale. Same logic as the 8pt grid: the aim is to remove opinion from the decision.

**Line height and measure.** Line height belongs to the size, not to the block, so it should live in the scale rather than be adjusted per instance. Measure, the characters per line, has more effect on whether a paragraph gets read than the typeface choice does, and juniors adjust the typeface.

*What the sources say.* Butterick recommends 45 to 90 characters per line including spaces. Bringhurst gives 45 to 75, with 66 as the ideal, for a single column in print. Both are expert conventions, not experiments. Lab studies of line length on screen point in different directions for comprehension, reading speed and preference, and we have not read the primary papers, so do not quote a figure from them. WCAG 2.2 SC 1.4.12 requires content to keep working when a user sets line height to 1.5 times the font size, paragraph spacing to 2 times, letter spacing to 0.12 and word spacing to 0.16. That is a test for user overrides, not a recommended line height.

**A scale can have many points. A screen uses a few.** GOV.UK's type scale has seven points on large screens (16, 19, 24, 27, 36, 48 and 80px, with 80 reserved for exceptional use) and removed sizes of 14px and below on accessibility grounds. Carbon's productive set runs from 12 to 54px. A screen built on either still shows three or four of those points. The rule "three sizes and two weights" is about what one screen uses, not how long the scale is.

**No law behind the ratio.** Tim Brown's 2011 article presented the modular scale as a tool and later said no single ratio is better and that he tweaks by eye. We found no study showing that scale ratios improve readability. Layer 3 is craft convention, as said above.

**The diagnostic.** If a student needs a fourth size to make something stand out, the problem is almost never in the type. It is that Layer 2 has not been resolved and they are trying to fix a hierarchy problem with a type solution.

> **The sentence you say to a dev:** "Three sizes, two weights, and every one of them is on the scale. If I need a fourth size, something upstream is wrong and I should fix that instead."

---

### Layer 4 · Colour

**The question this layer answers:** what is the one thing to do here?

**From graphic design to UI.** Much of what a graphic designer knows about colour still applies. The difference is that on a screen colour also has to say what to do next, and keep meaning the same thing across screens and states.

**Three axes.** Hue is which colour, saturation is how vivid, lightness is how light or dark. One brand hue at several lightness levels gives tinted backgrounds, the primary button and dark text. HSL lightness is not perceived lightness: yellow and blue at the same L do not look equally bright.

**Lightness decides legibility.** The WCAG contrast ratio is computed from the relative luminance of two colours, not from their hue. Red on green is opposite hues and about 1.1:1.

**Complementary and analogous.** Opposite hues vibrate as text on background; use one as the primary and the other as one small accent. Neighbouring hues make a calm family and are poor at telling two states apart; separate states by lightness and add an icon or label.

**Building a UI palette.** Neutrals first (text, surfaces, borders), then one brand hue in several lightness steps, then semantic pairs (success, warning, error, info), each a light surface with dark text. The number of steps varies between systems. Turning these into variables belongs to UI Foundations: Building in Figma.

**Proportion.** 60-30-10 is a rule of thumb borrowed from interior and graphic design, not a UX research finding. The point is that most of a screen stays neutral.

**Roles, not palettes.** A colour on a screen is not a colour, it is a job: brand, neutral, success, warning, error, and the surface and text values that carry them. The junior version of this layer is picking a palette that looks nice. The working version is assigning meaning, and then never using a meaning-carrying colour for anything else. The moment error red is also the primary button, the screen has lost the ability to say error.

**Von Restorff again, which is why this layer is short.** Colour is the strongest emphasis lever, which makes it the easiest to spend badly. If the primary action is not the only saturated element on the screen, it is not the primary action.

**Contrast, taught as one rule and a tool.** WCAG 2.2 AA: 4.5:1 for body text, 3:1 for large text and for the non-text parts that carry meaning. Check it, do not estimate it. This layer teaches one rule and the habit of running the tool, not accessibility as a topic. That deserves its own session and does not fit in ten minutes.

**The numbers behind the rule.** WCAG 2.2 AA: SC 1.4.3 requires 4.5:1 for normal text and 3:1 for large text, meaning at least 24px, or 18.5px bold. SC 1.4.11 requires 3:1 against adjacent colours for the parts of a control, and for graphics, that a person needs in order to identify them. Ratios are not rounded: 4.499:1 fails. Use `assets/diagrams/contrast-flowchart.html` to walk a student through which ratio an element needs. The measure is still debated: critics say the WCAG 2 formula does not match perceived contrast, and APCA is proposed as an alternative, but its place in WCAG 3 is undecided and independent validation was not found. The WCAG 2 ratio remains the standard test today.

**Why it is worth a hard gate.** The WebAIM Million survey of February 2026 found low-contrast text on 83.9% of the home pages of the top million sites (79.1% in 2025). That is an automated test of home pages only, and automated tools catch part of WCAG, but it shows how rarely this gets checked.

**Colour must not be the only cue.** Show a list of orders whose status is a coloured dot, then the same list through a red-green simulation (computed with the Machado et al. 2009 model; a simulation, not a user test). WCAG 2.2 SC 1.4.1 says colour cannot be the only way to show information, an action or an error. Red-green colour deficiency affects about 8% of men of European descent and about 0.4% of women, with lower rates in some other populations. GOV.UK's error summary shows a non-colour cue in practice: a hidden "Error:" prefix for screen readers and the same word in the page title (`assets/real-layer-4-colour/govuk-error-summary-default.png`).

**The blur and desaturate tests, and their scope.** NN/g and others recommend blurring or greyscaling a screen: whatever still stands out is the hierarchy. The test checks hierarchy and grouping only. It does not check legibility or contrast, and we found no study validating it, so describe it as a quick check, not a measurement.

The reason it is a hard gate rather than a guideline is worth one sentence: it is the only decision on this screen that has a correct answer, and a junior arguing from a measured number rather than a preference is in a different conversation entirely.

**Worked example.** The tracking screen's status text is frequently mid-grey on white, which fails, and nobody notices because it fails by a small margin and the screen looks calm. Calm and unreadable are easy to confuse.

> **The sentence you say to a dev:** "Red is our error role. If we use it for the primary button we lose the ability to show an error on this screen."

---

### Reveal · Why the Prettiest One Won

Go back to the opening. Ask the room which screen they picked and why, then read out one of the original sentences.

**Kurosu and Kashimura, Hitachi Design Center, 1995.** Participants rated 26 variations of an ATM interface on both aesthetic appeal and ease of use, before using any of them. The correlation between rated appeal and *perceived* ease of use was strong, and the correlations with the inherent usability factors were negligible. Tractinsky (CHI 1997) repeated the study in Israel with Hebrew versions and found the same relationship, with a difference in strength across cultures that did not go in the direction he predicted. Tractinsky, Katz and Ikar (2000) measured perceptions before and after people used a working application and found the correlation held after use. All of it is self-reported ratings, not task performance, and it does not show that beauty causes the ratings.

*Do not quote a headcount.* NN/g reports 252 participants and another summary reports 156 students. The 26 layouts are consistent across sources. Read the 1995 paper before stating the number of participants, or say only "26 layouts".

People believe attractive things work better. So do designers. So did everyone in this room forty-five minutes ago.

Two consequences, and the second one is the one that is rarely taught.

**For users, this is real and useful.** Attractive design buys tolerance. People forgive small friction in something that looks good, and that is a genuine competitive advantage. It has a ceiling: serious usability problems break through the goodwill regardless of how good the thing looks.

**For designers, it is a trap.** Attractiveness hides problems from the person evaluating. In a usability test, participants struggle through a task and then praise the visuals, and the real defect never gets named.

*Evidence level.* NN/g says the effect can mask usability issues in testing and make them harder to find. That is a practitioner observation, not a controlled finding: we found no peer-reviewed study measuring attractive designs hiding task failures. One student thesis (Cornell, N = 69) did not reproduce the beauty-to-usability link, and suggested simplicity may drive perceived usability. Teach the masking as a hypothesis the room can test on its own concepts, not as a settled result.

Now the part that connects to the whole session. Attractiveness only works as a signal when attractiveness is scarce. Generative tools raised the aesthetic floor for everybody, so nearly everything now looks fine, so looking fine stopped discriminating between options. A designer whose only evaluation tool was taste has, in the last few years, quietly lost their only evaluation tool.

The concept you chose at the start belongs to this zone too: it looked fine, so it passed on feeling alone. If a tool had drawn it, the criteria would be the same. The source never mattered.

---

### Layer 5 · Components, and the One You Inherited

**The question this layer answers:** why does this thing exist, and when should I not use it?

This is the heaviest layer and the one closest to the student's daily frustration.

**Jakob's Law.** People spend most of their time on other products, so they prefer yours to work like the ones they already know. Familiarity is not a lack of ambition. A novel component costs the user learning time, and that cost has to be paid for by a benefit the designer can name.

*Evidence level.* Nielsen says he formulated the law in 2000 and restated it in a 2023 essay. His main example is search: a visible search box, near the top, ideally on the right. It claims consistency with conventions, not that conventions are always right, and it has no effect size.

**A component is inherited reasoning.** Every component encodes decisions somebody already made and, ideally, defended: which states exist, minimum sizes, spacing, focus behaviour, what happens at the smallest breakpoint. Using it is not a constraint on creativity, it is the reuse of thinking. A student who understands this stops experiencing the design system as a cage.

**A real case: why GOV.UK stopped using `type="number"`.** In 2020 the GOV.UK Design System team changed its numeric inputs from `type="number"` to `type="text" inputmode="numeric" pattern="[0-9]*"` (Laakso, GDS blog, 24 February 2020). The reasons: a screen reader reported the field as unlabelled, Dragon dictation could not fill it, Chrome silently discarded typed letters, and Chrome showed incremented values in exponential notation. The evidence was bug reports and browser tests, not participant data. The point for students is that a component's odd-looking choice usually has a findable reason, and that the reason can be asked about. The same team's date pattern uses three separate fields and says a calendar picker must never be the only way to enter a date (`assets/real-layer-5-components/govuk-date-input-default.png`). Its character-count component was tested with 17 users and one thought the highlighted text meant a spelling mistake: small, qualitative, and worth showing as how a component earns its states (`assets/real-layer-5-components/govuk-character-count-default.png`).

**States are the part juniors skip.** Default, hover, focus, active, disabled, loading, error, empty. A component defined only in its default state is a picture, not a component, and the missing states become a developer's improvisation, which means the designer stopped making the decisions partway through.

**Tesler's Law, the conservation of complexity.** Complexity in a system cannot be removed, only relocated. Either the user absorbs it or the system does. This is the most useful law in the session for the developer and BA conversation, because it converts a taste argument into an allocation question. "I think this should be simpler" invites disagreement. "This complexity has to live somewhere, and right now it lives with the user; can it live with us instead?" invites a decision. Engineers respond to the second framing because it is the framing they already use.

*Evidence level.* Larry Tesler formulated it at Xerox PARC in the mid-1980s. His own explanation appears in an interview in Dan Saffer's *Designing for Interaction* (2010). The argument that an engineer should spend an extra week to save millions of users a minute each is Tesler's reasoning, not data. Bruce Tognazzini disagrees in part: once a tool is simplified, people take on more complex tasks. Present it as a design principle.

#### The hard case: what if the component is actually bad?

*A real component to practise on.* If the student has no confusing component of their own, use the GOV.UK date input and its published history above: all five layers can be run on it, and the reason for its structure is on record.

Often it is. A confused student cannot tell which of two things is true: the component is well-reasoned and they have not learned to read it, or the component is genuinely sloppy and their confusion is accurate information.

That is the Gulf of Evaluation again, one level up. They cannot judge the screen, and they cannot judge the system that made the screen.

The answer is neither "trust the system" nor "critique the system." **Run the same five layers on the component itself.** Space: is the internal spacing on the scale? Hierarchy: is there one clear primary? Type: is it drawing from the same scale as everything else? Colour: do the roles hold, does it pass contrast in every state? Component: are all the states defined, and can anyone say what it is for?

If the decisions resolve, the gap is the student's and it is a learning problem, which is good news. If two of them do not resolve, the gap is the component's, and the student now has specific language instead of a vague feeling.

This is the third surface the same instrument has been pointed at today, and that is the point: it works on things you did not make, on things you did make, and on the system that made both.

> **The guardrail, and say it out loud.** Ask, do not indict. The output of this is a question, not a verdict: *"I ran our button against these five checks and the internal spacing and the disabled state don't resolve for me. Can you walk me through the reasoning?"* That question makes a junior look careful. The same observation delivered as "our design system is broken" makes them look like a problem, and it will be remembered longer than whether they were right. A junior who is right and unemployable has not won anything.

> **The sentence you say to a dev:** "Our button already handles disabled and loading. If I make a new one, we maintain two of them forever."

---

### Close · Two Outputs, and Where They Go

**The decision sheet.** One row per decision: what changed, which layer, which rule or law, and the sentence you would say to a developer. This is what makes the work defensible later, and it is the thing a critique session can actually critique. A revised screen shows what you did. The sheet shows why, and only the why can be argued with productively.

**The token set.** Not an invented palette. The spacing scale, type scale and colour roles of the student's product theme as used on the redrawn reference screen, written down, with whatever is still undefined named. Most designs carry an accidental system nobody has written down, and the person who writes it down becomes useful in a way that is disproportionate to the effort.

Both outputs feed forward. The token set is the input to the first task of the Figma session, where it becomes variables, and later to any prototyping work, where it is what stops a generative tool inventing its own system on every screen. The decision sheet is the input to any critique, where the question stops being "do you like it?" and becomes "does the stated reason hold?"

**The one thing to carry out of the room.** You will spend most of your career judging work you did not make. The five layers are not a checklist for making screens. They are how you form an opinion you can defend in a meeting, and being able to do that at all is rarer than it should be.

---

## AI in Practice

### 🤖 Try this with AI

> *"Here is a concept screen from a project I am working on. Assess it against five things, in this order: spacing and grouping, visual hierarchy, type scale, colour roles and contrast, and component consistency. For each one, tell me what decision was made, whether it holds up, and what you would say to a developer to justify it."*

### 🧠 Critical thinking

Take one claim the tool made about contrast and check it with a contrast tool. It will frequently assert that a pair passes AA when it does not, and it will assert it in exactly the same confident register it uses for everything else.

This is the point, and it generalises past contrast. An AI tool produces rationale, and rationale is not reasoning. It is text shaped like reasoning, generated after the fact, with no measurement behind it unless a measurement happened. Anything checkable should be checked. Anything not checkable should be held more loosely than the tool's tone invites.

Which returns to the frame the session opened with: the tool closed the execution gap and did nothing for the evaluation gap. Its confidence is not evidence, and treating it as evidence is the same mistake as treating attractiveness as evidence.

### ✍️ Prompt engineering tip

Ask for the assessment in a fixed order and a fixed structure. An open request produces a list of impressions weighted toward whatever is most visually obvious, which is the same bias the session is trying to correct.

---

## Assignments

Redraw and retheme. The student learns how a real product arranges layout and applies UI by measuring one of its screens, then redrawing it with their own product theme. The redraw is for study only: it is not used as-is in the student's product and is not published, unless the source is an open design system with a licence and the source is credited. About 2 to 3 hours.

1. **Choose a reference screen.** A real screen of the same task type as the student's product, not necessarily the same industry. Take a screenshot, note the source, and write one sentence about the job the screen does for the user. This sentence comes before any drawing, so the student does not copy the layout together with someone else's reasoning.
2. **Measure it with the five layers.** One row per layer with real numbers: gaps measured and whether they sit on a scale, the primary element and how it stands out, number of type sizes and weights, the role each colour plays and the contrast of the secondary text, which components are standard ones. Measure first, draw later.
3. **Redraw it with the student's theme.** Keep the grouping and hierarchy of the original and replace the tokens with the product's: colour roles, typeface, spacing scale. Every spacing value goes on the 8pt scale, type is three sizes and two weights at most, and every colour has a role. Write the theme tokens as a table and name at least one thing still undefined. Use the token set template in `assets/layer-4-colour/token-audit-template.svg` as the layout.
4. **Name three places the theme forced a different decision.** For example a brand colour that fails contrast where the original used grey, or a wider typeface that breaks lines differently. For each: what the original did, what the student changed, which layer, and why. This is where the student sees a layout decision depend on a token.
5. **Write two sentences for a developer** about the two layers the reference did best, each stating a constraint or a cost, with no "looks".

The decision sheet is not part of the homework; where it is filled is `[to confirm]`.

---

## Close · Where This Goes Next

The lesson sits between two others in the series.

- **Before: Information Architecture Basics.** Supplies the sitemap and process map, and with them the main flow and the key step the concepts are drawn for.


- **After: UI Foundations: Building in Figma.** The chosen concept, still rough, is the screen that session builds and cleans up (the student fixes the first layer that did not hold, per the decision sheet, while building). The token set from the homework becomes its variables (task 1), and the reasons recorded in the decision sheet are why those values were chosen. The Figma session teaches how to build, this one teaches why each value was chosen, so the Figma session does not re-teach the 8pt scale or type scale.

Two further continuations, once the concept exists:

- **Toward prototyping.** The token set is the input. The five layers become the correction checklist for anything a generative tool produces, which is the difference between prompting until something looks right and knowing when it is.
- **Toward critique.** The decision sheet is the input. A critique against stated reasons is a different exercise from a critique against taste, and considerably more useful to both people in the room.

Adjacent material already in the library: `library/guides/how-to-give-design-critique` for the critique protocol, `library/frameworks/framework-nielsen-usability-heuristics.md` for the full set of heuristics this session pulls two from, and `03-develop/design-system` for Atomic Design, which owns the component taxonomy this session deliberately stops short of.

---

## Further Resources

**The anchor finding**
- The Aesthetic-Usability Effect, NN/g: https://www.nngroup.com/articles/aesthetic-usability-effect/

- Apparent Usability vs. Inherent Usability, Kurosu and Kashimura, CHI 1995: https://chi1995.chistatic.hosting.acm.org/proceedings/shortppr/mk_bdy.htm
- What is beautiful is usable, Tractinsky, Katz and Ikar, 2000: https://academic.oup.com/iwc/article-abstract/13/2/127/898608

**Layers 1 to 4**
- Intro to the 8-Point Grid System: https://builttoadapt.io/intro-to-the-8-point-grid-system-d2573cde8632
- Building a Visual Language, Airbnb: https://airbnb.design/building-a-visual-language/
- UI Design in Practice: Colors: https://uxmisfit.com/2019/05/21/ui-design-in-practice-colors/
- Colorable, contrast checking: https://colorable.jxnblk.com/

- The WebAIM Million: https://webaim.org/projects/million/
- WCAG 2.2, Contrast (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- WCAG 2.2, Non-text Contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- GOV.UK Design System, spacing and type scale: https://design-system.service.gov.uk/styles/spacing and https://design-system.service.gov.uk/styles/type-scale
- Carbon spacing: https://carbondesignsystem.com/guidelines/spacing/overview/
- NN/g, F-shaped pattern: https://www.nngroup.com/articles/F-shaped-pattern-reading-web-content/
- Progressive Disclosure, NN/g: https://www.nngroup.com/articles/progressive-disclosure/

**Layer 5**
- Mobbin, mobile pattern reference: https://mobbin.design/patterns
- Nielsen's 10 heuristics applied to UI: https://aelaschool.com/en/interactiondesign/10-usability-heuristics-ui-design/
- Responsive data tables, a worked component problem: https://medium.com/appnroll-publication/5-practical-solutions-to-make-responsive-data-tables-ff031c48b122

**The laws, and their limits**
- Laws of UX, reference set: https://lawsofux.com/

- Why the GOV.UK Design System team changed the input type for numbers: https://technology.blog.gov.uk/2020/02/24/why-the-gov-uk-design-system-team-changed-the-input-type-for-numbers/
- Jakob's Law, Nielsen: https://jakobnielsenphd.substack.com/p/jakobs-law
- Hick's Law, original framing: https://en.wikipedia.org/wiki/Hick%27s_law
- The 7±2 myth: https://uxmyths.com/post/931925744/myth-23-choices-should-always-be-limited-to-seven
- Your navigation menu doesn't need Miller's rule: https://stephaniewalter.design/blog/your-menu-doesnt-need-millers-7-plus-minus-2-rule/
