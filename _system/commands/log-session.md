---
description: Log a mentoring session end to end from a Zoom/Meet transcript (or Notion): cleaned transcript, sessions.md, public playback, private recap, homework draft, Notion playback page with examples from other learners, homework images, testimonial capture, site rebuild and preview
argument-hint: <mentee> <topic> [date] [transcript path, or paste the transcript after the command]
---

Log a session: $ARGUMENTS

Everything below is a draft until the user approves it. Nothing is sent to a mentee. The only thing this command writes outside the repo is the Notion playback page (step 6), and only after the playback is approved. No Zalo message is drafted (dropped 2026-10-26). Read `_system/rules/vi-voice.md` before writing any Vietnamese.

**Language and skills:** write private notes and everything the mentee reads in Vietnamese (decided 2026-10-11): body text in Vietnamese, section headings and professional terms in English, file names and front matter keys in English. Apply the Vietnamese skills in this order:

1. `vietnamese-voice-dictionary`: first, on the user's own words in `$ARGUMENTS` and chat when they look like speech-to-text errors. Ask once if a word is ambiguous. Do not run it on the mentee's words in the transcript (the cleaner handles those).
2. `vietnamese-transcript-cleaner`: on any Zoom/Meet transcript or caption file (step 3).
3. `vi-voice`: load before drafting the playback, the recap, and follow `_system/rules/vi-voice.md`.
4. `vietnamese-copy-polish`: last, on the playback (the text the mentee sees): diacritics, sentence length, filler, dashes, a clear next step. On private notes use it as a check only and do not restructure them.


## 1. Identify the session

Work out the mentee, the topic and the date (default today). Ask once if the mentee or topic is unclear. Find the session number from `mentees/<slug>/sessions.md`.

Also decide whether this is the **final session**: count the sessions in the coaching plan (`mentees/<slug>/plan/`) and compare with the session number. If it matches, say so, use `_template-programme-closeout.md` for the recap (not the plain session template) and run step 13. If the plan and the real programme differ, ask once. Read the previous recap's `Commitments & Next Steps` and keep every open item owned by Winnie: they go into this recap and the final report.

## 2. Get the source material (first match wins)

1. **Zoom Cloud (Zoom connector)**: when the user says a session just happened, look it up before asking for a file. Use the unified `search` tool with the `zoom_meeting` datasource (`search_meetings` is deprecated), or `recordings_list` for the date, matching on the mentee's name, the date and the calendar event; ask once if two meetings match. Then `get_recording_resource` with `types: transcript,summary,nextStep` (the transcript carries `display_name` per line, so use it for speaker labels) and `get_meeting_assets` for participants and recording status. Read only: do not download the recording file without asking, and report if the recording is still processing or has no transcript. Say in the transcript quality note that the source is the Zoom Cloud transcript and whether the speaker labels were present.
2. **Transcript file or pasted text** from Zoom or Meet (txt, vtt, srt, docx, or pasted into chat). Keep **one file per session** in `mentees/<slug>/transcripts/`, named `session-NN-YYYY-MM-DD.md` (private, never published). Save the cleaned version from step 3 there, not the raw `.vtt` or `.srt`, and do not leave a second copy beside it. If the user wants to keep the raw file, put it in `transcripts/raw/` with the same name. If the mentee's folder holds older names such as `Session N - Transcript - <Name>.md`, rename them to this pattern so all files match. Never overwrite or delete a file silently: if two files for the same session exist, say which one is wrong and ask first.
3. **Notion**: search the page "Coaching Program - <Full Name>" and open the matching session sub-page (notion-search, then notion-fetch).
4. **None of these exist**: ask the user for 3 to 5 bullets and work from those. Do not invent session content.

## 3. Clean and extract (private working notes, from the transcript)

Follow the `vietnamese-transcript-cleaner` conventions (run its `scripts/clean_subs.py` on `.vtt`/`.srt`, restore diacritics and punctuation, fix misheard terms from context, merge broken lines, label speakers from the source). Write the result to `transcripts/session-NN-YYYY-MM-DD.md` with front matter (`title`, `type: transcript`, `student`, `session_number`, `date`, `source`, `status`), a quality note, then Tóm tắt, Quyết định, Việc cần làm (table: task, owner, due) and the cleaned transcript. No paragraph over 120 words, mark unclear spots `[?]` and report their count, and say in the note that timestamps are the nearest source cue. Then pull out:

- topics covered and the mentee's key moments
- decisions made and what the mentee committed to do (action items, with owner and rough due date)
- the mentee's blockers, patterns and strengths shown
- anything Winnie promised during the session (to send, to show later, to explain), listed separately from the mentee's commitments
- anything the mentee said about Winnie's teaching (testimonial candidates). Never invent one; if there is none, say so
- anything reusable for class (WF-2 candidates), described generically with no names

Mark anything you are unsure of as `[to confirm]` rather than guessing.

**Source quality check.** Count the `[?]` marks yourself (grep, do not estimate) and put the real number in the note. If the source has a single speaker label for everyone, or many lines are only dots, say so at the top and tell the user which cues to check against the recording. Recurring mishearings (for example "siêu" for skill, "repor" for repo) go to the `vietnamese-voice-dictionary` as suggestions only, never auto-fixes, when the word is also a real word.

**Plan vs delivered.** Compare what was taught with the session's entry in the coaching plan and its Success Check. List what was not covered. If the user has said the change was intended, record it as a deliberate change and not as a failure; otherwise ask whether a catch-up session is needed. Do not assign the planned lesson slug blindly: if the lesson was barely taught, tell the user before step 5.

## 4. Draft the public playback

Write 2 to 3 plain sentences on what was covered and what the mentee did or will do next. Public-safe only: no company names, no third parties, no candid assessment or weaknesses, no scores, nothing from the private recap. Strengths-framed and neutral. Show the draft and wait for the user to approve or edit it.

**Keep every mentee-facing playback generic** (the `--playback` text, and the session page in the mentee's Notion Coaching Program hub): no first person for Winnie ("mình", "tôi"), no mentee name, address the mentee as "bạn" only where needed. Write "Buổi học có demo…", "sẽ được gửi riêng", "Hướng dẫn sẽ được gửi sau", not "Mình demo…" or "Mình sẽ gửi…". Winnie appears by name only in the ADPList "Questions Between Sessions" footer. Before/after examples are in `_system/rules/vi-voice.md`.

## 5. Run the log script (after playback approval)

`python3 _system/scripts/mentee.py log <mentee> --topic "<topic>" --date YYYY-MM-DD --playback "<approved text>" --build`

Add `--n N` to edit an existing session, `--status` if not Completed, and `--lesson <slug>` if the output says no lesson matched and the user names one. This creates the private recap from the template under `mentees/<slug>/sessions/`.

## 6. Create the Notion playback page (after playback approval)

Search Notion for the page "Coaching Program - <Full Name>", then fetch the mentee's previous session page and copy its structure. Create the new page next to the previous session page (the previous sessions sit under the hub's `Sessions` sub-page, so use that page as the parent), titled `Session N — <Topic>` with the number emoji icon. Sections: Date and Status line, Parts 1..N of what was covered, From Your Live Project — Concerns & Coaching, Areas to Keep Developing, Your Committed Homework (Before Session N+1) as checkboxes with examples from other learners under the matching items (see below), Key Takeaway (next session date), Materials for This Session (slides and recording per "Slides and recording links" below; use "sẽ được cập nhật sau" only when neither exists yet), Questions Between Sessions with the ADPList link. Follow the generic-playback rule in step 4: Vietnamese body, English headings, no mentee name, no first person for Winnie.

**Examples from other learners (inside Your Committed Homework, no separate section):** by default add 1 to 3 examples under the homework item they illustrate (for example an opportunity map under "Làm opportunity map", Crazy 8s and a concept sketch under "Vẽ một concept sketch"), each with one neutral line that says what to look at ("Ví dụ từ một learner khác: ..."). Skip only when no other mentee has homework for the lesson, and say so in the report. Take images from other mentees' `mentees/*/homework/<lesson-slug>/`, preferring neutral-named files (for example `opportunity-map.webp`) over `<Name>-...` files. View each image first (make a PNG preview with PIL, run without `-I` or PIL is not found). Use an image only if it shows no person name and no brand or company name; very wide or small images cannot be fully read, so flag them for Winnie. Never name the other mentee on the page. Copy each to the scratchpad as a neutral PNG (`example-<technique>.png`, converted from webp), call `notion-create-file-upload` with that filename, `curl -X POST <upload_url> -H "authorization: Bearer <token>" -F "file=@<path>"`, then embed with `<image source="file-upload://<id>" />` indented under the checkbox item via `notion-update-page` `update_content`. Fetch the page back to confirm the images render. Tell Winnie which images were used, which were skipped and why, and that the other mentees have not agreed to reuse (permission is hers to chase).

Fetch the page back once to confirm images render. Report the page link.

## 7. Fill the private recap

Fill the recap the script created from step 3, in Vietnamese per the Language note above: Session Summary, Topics Covered, Key Observations, Student Work Reviewed, Feedback Given, Commitments & Next Steps (homework and owners), My Notes as Trainer, Next Session Plan. Keep `draft: true`. Candid observations belong here, never in the playback. If the recap already exists (re-run or edit), check every quote in it against the transcript and flag any quote that does not appear there, instead of overwriting it.

## 8. Follow-up drafts (append to the recap under `## Follow-up drafts`)

- **Homework**: one clear task, expected output, due date, and the lesson or template it relates to. If the lesson has a homework section, reuse it rather than inventing a new task.
- **Learning log** (`teaching:learning-loop` skill): a draft entry of three lines for the mentee in Vietnamese: what they did, feedback they got (quote the recap's Feedback Given), what they will change. Add one reflection question from the session, such as "feedback nào hôm nay làm bạn đổi cách nghĩ?". Draft only; the mentee writes the final answer.
- **Next-session seed**: 3 bullets for `/prep` to pick up (open questions, what to check on the homework, what to teach next). Put the same bullets in the recap's Next Session Plan.

## 9. Testimonial capture

If step 3 found feedback about Winnie's teaching, apply the testimonial capture rule in CLAUDE.md in this same response: add it to `showcase/testimonials.md` (permission: not yet confirmed unless the user says otherwise) and to the mentee's own record. Tell the user it was added.

## 10. Homework files the user sends

When the user sends homework images or files, copy them to `mentees/<slug>/homework/<lesson-slug>/` (create the folder if missing) with a descriptive name and no mentee name, for example `design-process.webp`, `evaluate-current-experience.webp`. Note if a file carries a person's name, since it cannot be reused as an example without masking. Rebuild the site afterwards.

**Homework image check (every run, even when the user sent nothing).** List `mentees/<slug>/homework/<lesson-slug>/` for the lesson of this session and of the previous two sessions. An empty or missing folder means no images were received, which is not the same as a missing upload: the mentee may not have submitted homework. Say which folders are empty and ask the user once whether images exist somewhere (chat, Notion, the Zoom meeting chat) or none were submitted. If none were submitted, record that in the recap and the Notion tracker and do not ask again. Do not mark the homework as done on the Notion page without images or the user's word. If homework from an earlier session has just arrived and has no review yet, say so and suggest `/review-homework <mentee> <session>`; do not review it here. After copying, open the built mentee page (`docs/mentees/<slug>.html`) and confirm every `<img src>` resolves to a file under `docs/assets/`.

## 11. Report

The build prints a "Mentee health check". Pull out the lines for this mentee (rerun `python3 _system/scripts/build-home.py` and filter by name if the first build's output was cut) and say what is still open (missing playback, slides, dates, baseline). Then report:

- lesson link and slides found (the user should drop a deck named `Session N - ...` into the mentee's `slides/` folder if none)
- the private recap path and the follow-up drafts, ready to review
- WF-2 candidates, if any, as a short list (do not adapt them without asking)
- the Notion page link, and what is still waiting on the user: add deck and recording links to the Notion page (step 11b), check the example images, anything Winnie promised in the session, and the open Winnie items carried over from the previous recap
- `[?]` cues worth checking against the recording, and the plan-vs-delivered result

## 11b. Slides and recording links (when the deck is ready, often after the session)

Do this when the user says the deck is updated, or on a re-run when the Notion Materials line still says "sẽ được cập nhật sau".

- **Slides:** the deck lives in `mentees/<slug>/slides/` as `Session N - <Topic>.pdf` and is picked up by the site on rebuild (Slides tab). For Notion, search Drive (`search_files`, `title contains 'Session N - <Topic>'`) and reuse the Drive **folder** link the previous session pages use (same parent folder, visibility UNLISTED), so the Notion link stays one stable link. Do not change sharing without asking.
- **Recording:** use `recordings_list` for the session date (`from`, `to`) and build the link from `share_url` plus `?pwd=<recording_play_passcode>`. Do not use `play_url` from `get_meeting_assets`: it is a different link and carries no passcode. The short human passcode (like "WY6.=*7R" on the session 2 page) is not exposed by the connector: say so, tell Winnie to open the link in a private window to confirm it works, and add "Passcode: ..." only if she sends it.
- Update the Notion page with `update_content` (replace the two "sẽ được cập nhật sau" lines with `[Slides](...)` and `[Recording](...)`), then fetch it back once.
- **Site playback:** the site has no slot for a recording link. Append one generic sentence to the row's playback in `sessions.md` ("Slides và recording của buổi học đã có trên trang Notion của buổi."), rebuild, and check that `docs/assets/mentees/<slug>/slides/` holds the deck and the health check no longer says "no slides".
- Nothing is committed or pushed until Winnie says so.

## 12. Preview (when asked, or after a site change)

Run `python3 _system/scripts/build-home.py`, then start the `docs` entry from `.claude/launch.json` (port 3002). If it answers 404, serve the folder yourself with `python3 -m http.server <port> --directory docs` on a free port, open `/mentees/<slug>.html`, and tell the user which port is running and that it stays up until stopped.

## 13. Final session only

If this was the programme's final session, follow the close-out rule in CLAUDE.md (close-out template, baseline vs reassessment, testimonial capture) and set `status: "completed"` and `end:` in `mentees/<slug>/mentee.md`, and fill the Post-training column of `mentees/<slug>/assessment.md` from the reassessment (numbers only; the reassessment is optional, so leave it blank if there is none). If no baseline is on file, flag that explicitly.
