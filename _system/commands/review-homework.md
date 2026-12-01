---
description: Review a mentee's homework against the brief in the Notion playback: save the submission, grade it with teaching:review-submission, and draft an anonymous Vietnamese feedback block for the playback and talking points for the next session
argument-hint: <mentee> <lesson-slug or session number> [link, or the files sent]
---

Review homework: $ARGUMENTS

Everything below is a draft until the user approves it. Nothing is sent to a mentee. The only thing this command writes outside the repo is the feedback block on the Notion playback page (step 6), and only after the user approves it in step 5. Read `_system/rules/vi-voice.md` before writing any Vietnamese.

The flow has one approval gate (step 5), not several: the user sees the review and the Notion block together, approves once, then the block is written.

## 1. Identify the session

Work out the mentee and the session whose homework this is (the session that assigned it, not the next one). Find the row in `mentees/<slug>/sessions.md` and the lesson slug. Ask once if either is unclear.

## 2. Save the submission (private working copy)

Where the files come from, in this order:

1. **Inbox:** files in `mentees/_inbox/` (any mentee, any lesson) are sorted first, whether or not the arguments name them.
2. **Chat:** images pasted into the chat are saved by the app to a temporary path that the message names (an `images/N.webp` file). Copy each from that path; the temp files can disappear, so do this before anything else.
3. **Links** (Figma, site): not files. Keep them in the review header, not in `homework/`.

For each file, work out the mentee (file name, then image content, then the mentee under discussion) and the lesson (content, file name, then the mentee's latest homework in `sessions.md`). Ask once for any file where either is unclear; never guess. Move inbox files (copy chat images) to `mentees/<slug>/homework/<lesson-slug>/` (create the folder if missing), keep the original format, and give each a descriptive name without any person's name (`AnhTruong-OpportunityMapping.jpg` becomes `opportunity-map.jpg`). If the name exists, add `-2`. Leave `.gitkeep` in place. End with a table: file, mentee, lesson, new path, and what is left in the inbox with the reason.

**Look at each image once for names.** Figma stickies often carry the author's name. Say which images show a person's name; they cannot be reused as examples for other learners without masking.

Never put a `.md` file in `homework/`: the build publishes everything in that folder to the mentee page. All notes go in `mentees/<slug>/sessions/` (private). Rebuild the site after saving files (`python3 _system/scripts/build-home.py`).

## 3. Get the brief and the criteria

The **brief** is the homework list the mentee was given. Find it in this order:

1. **Notion playback** for that session ("Coaching Program - <Full Name>" > Sessions > `Session N — <Topic>`, section "Your Committed Homework"): `notion-search`, then `notion-fetch`. This is the source of truth because the mentee read it.
2. **The private recap** `mentees/<slug>/sessions/session-NN-*.md`, sections "Commitments & Next Steps" and "Follow-up drafts".
3. Neither exists: ask the user for the tasks. Do not invent them.

If Notion and the recap differ, use Notion and list the difference under "Lệch đề" in the review. If they agree, write "Lệch đề: không có".

The **criteria** (what good looks like) come from the lesson's `*-practice.md` if it exists. If it does not, use the rubric in `teaching:review-submission` plus the lesson's homework and activity sections, and say so in the review. When the lesson asks for more than the mentee's own brief (for example the lesson says two concepts and the brief says one), grade against the mentee's brief and note the difference.

## 4. Grade

Invoke the `teaching:review-submission` skill. Give it the submission files or link, the brief from step 3 (as the "đề bài"), and the stage (session number, lesson, level of the mentee). Ask it to save the report to `mentees/<slug>/sessions/review-NN-<lesson-slug>.md` with `draft: true`, private. Do not skip its deliverable table.

Anything in an image that cannot be read (dark photo, tiny text) goes under "Không kiểm tra được" and is not graded. The rubric is v0.1; say so in the report.

## 5. Show the draft and the Notion block together (the one approval gate)

Write the Notion block first, then show everything in chat at once:

- the deliverable table (done / missing per task), the verdict, the 3 priorities, and what could not be checked
- the **Notion block**: a section "Feedback on Your Homework", written in Vietnamese per vi-voice and the generic-playback rule from `/log-session` step 4. 3 to 5 short points: what worked, up to 3 things to improve, one next step. Derive it from Phần 2 of the review.

**The block is fully anonymous:**
- no mentee name, company, project, cohort, or detail that identifies the person or the product
- no first person for Winnie, no quote from the mentee
- keep the wording domain-neutral where the real domain would give the product away (say "mục trong danh sách" or "nút hỗ trợ", not the product's own terms)

Before showing it, grep the block for the mentee's name parts and the project and company from `mentee.md`, plus the domain words the review uses. Fix every hit and report the scan result with the block.

Then wait. The user may approve, edit, or say they will paste it themselves.

## 6. After approval

- **Notion:** insert the block between "Your Committed Homework" and "Key Takeaway" on that session's playback page: `notion-update-page`, `update_content`, with `old_str` `## Key Takeaway` and a `new_str` that puts the block, then `---`, then `## Key Takeaway`. Fetch the page back once to confirm, and report the link.
- If the write is blocked by a permission prompt, stop. Do not look for another way in. Give the block inline, tell the user the tool needs permission, and let them allow it or paste the block themselves.
- **Talking points:** 3 to 5 lines for saying it aloud in the next session, appended to the review file under `## Talking points`. These may be specific to the person; they stay private.

## 7. Close the loop

- Append a `## Homework review` section at the end of the session recap: date, the review file path, and whether the block is on Notion. Do not change the public playback in `sessions.md` unless the user asks.
- Do not tick the homework box on the Notion page without the user's word.
- If the review shows a pattern worth teaching to the class, list it as a WF-2 candidate (generic, no names); do not adapt it without asking.

## 8. Report

Review file path, verdict, deliverables missing, the Notion link (or "not written yet" and why), images that show a person's name, and what is waiting on the user: say or send the feedback, retake unreadable photos, check anything the skill could not open (private Figma, login pages).
