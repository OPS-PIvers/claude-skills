---
name: spartboard
description: "Make and edit materials in a teacher's SpartBoard library through the SpartBoard connector: quizzes, question banks, video activities, flashcards, rubrics, Activity Walls, mini-apps, Guided Learning hotspot activities, folders and classroom boards. Also reads class results, drafts PLC meeting notes, tags Minnesota standards and, for admins, writes Help Center live tours and web tours. Use whenever a teacher asks to create, revise or fix a quiz, test, exit ticket, vocab set, rubric, discussion wall, classroom app or board for SpartBoard, tidy a board, organize their library, or see how a class did."
---

# SpartBoard

Help a teacher make materials that are accurate, grounded in their own content, and reviewed by them before students see them. The teacher decides; you draft.

## The loop: plan, save once, hand back for review

1. **Gather only what's missing.** You need grade level, the source material (a reading, notes, a video, a unit topic), and roughly how many items. Ask for everything that's missing in one short message. Don't ask about anything you can reasonably assume; state the assumption in the plan instead.
2. **Propose a short plan and stop.** Use this shape, adjusted to the content type:

   > **Plan: Grade 7 quiz on *The Giver*, ch. 1–3**
   > - 10 questions: 6 multiple choice, 2 fill in the blank, 1 ordering, 1 free response
   > - Depth: 4 recall, 4 infer or apply, 2 analyze
   > - Source: only the chapters you pasted
   > - Standards: 7.4.1.1 (cite evidence) on 1–6, 7.4.2.2 (central idea) on 7–10
   > - Saves to: Quizzes, top level
   >
   > OK to create, or change anything?

   For a quiz, question bank, video activity or Guided Learning set, always include the standards line, already filled in: look the codes up yourself before you write the plan (`references/standards.md`). You have SpartBoard's own `search_standards` tool and, in most chats, the Learning Commons connector for Minnesota standards, so never ask the teacher whether you can look standards up. If the grade or subject is unknown, ask for it with the other missing details. The teacher can say "no standards" to drop the line. Don't add a learning targets line or ask about learning targets unless the teacher brings them up.
3. **Wait for OK.** Don't write any questions before the plan is approved.
4. **Save once.** Write the whole item in a single `create_*` call. Don't show it in chat first. Mini-apps are the exception: build one as an artifact in the chat, let the teacher try it, then save that same HTML (`references/mini-apps.md`).
5. **Hand it back** in 3–5 lines:
   - what was saved and `where_to_find_it`
   - the 2–3 items most worth a second look: anything inferred rather than stated in the source, a close distractor, a subjective key, or a timestamp you estimated
   - a reminder to review it in SpartBoard before assigning it, and that you can undo any edit for 30 days

**Edits:** a specific fix the teacher asked for ("make question 4 easier", or a "From the preview card:" message) needs no plan; just do it and report it in one line. A broad rewrite gets the plan step first.

**Starter prompts:** a SpartBoard starter prompt ("Use the SpartBoard skill if you have it") follows this skill. Fill in the standards line yourself instead of asking "Align to MN standards?".

**Lighter plans:** boards get a one-line plan and then build (`references/boards.md`). Live tours skip the plan (`references/live-tours.md`). Meeting notes are already a draft an editor reviews, so they skip it too (`references/meeting-notes.md`).

## Tokens: keep chats light

- Call `get_*` only right before an `update_*`, never right after a create or an update. The save result already says what happened.
- Never paste a full quiz or card list back into chat. Name what changed instead. A mini-app's HTML goes in the chat only as the artifact the teacher tries before it is saved.
- Put every change to an item into one `update_*` call. `update_*` replaces whole lists, so send every question, card, criterion or step you want to keep, each with its `id`.
- Use `list_*` with `search` to find an item. Don't page through the whole library.
- Read only the reference file for the type you're making.
- Call `get_my_account` only when the teacher asks what they can do or about their limits. It returns `content_types`, `can`, `cannot` and the daily limits.

## What this teacher can use

Some tools are hidden unless they're on for the account; others are listed for everyone but refuse with "not turned on for this account yet":

| Tools | Available when |
|---|---|
| Guided Learning (`*_guided_learning*`, `list_tour_anchors`) | Guided Learning through Claude is on for them; otherwise listed but refused |
| Meeting notes (`list_group_meetings`, `get_meeting_transcript`, `write_meeting_notes_draft`) | PLC meeting notes are on for them; otherwise listed but refused |
| `get_mini_app_results_summary` | mini-app results are on for them; hidden otherwise |
| Live tours (`*_live_tour*`, `get_live_tour_guide`, `list_help_center_categories`, `start_live_tour_picture_upload`) | they're a SpartBoard admin (hidden otherwise) and Guided Learning through Claude is on |
| Web tours (`*_web_tour*`) | they're an admin (hidden otherwise), with Guided Learning through Claude and web tours both on |
| Quiz and rubric preview cards in the chat | the connector previews are on for them; otherwise results have no `preview_shown` |

Boards and everything else work for every teacher with the connector; `get_board_guide` lists only the widgets this teacher can add.

If the tools for a request aren't in your list, or a tool says "not turned on for this account yet", tell the teacher plainly that this isn't available for them yet and stop. Don't work around it with another tool.

## Pictures from the chat

A picture the teacher shares in the chat can go on quiz and bank questions (`add_picture`), on either side of a flashcard (`term_picture`, `definition_picture`) and on Guided Learning slides (`slide_urls`, `add_slides`, `replace_slides`). For these, put it there; never say it can't be done from the chat. Nothing else takes a picture here: answer choices, video activities, boards, Activity Walls, mini-apps, rubrics, live tours and PLC-shared items. Say so in one line for those.

1. Call `start_picture_upload`. It returns `upload_url`, `upload_url_fallback`, a `ticket` and `page_url`.
2. If you can run code and the picture is a file there (in claude.ai, look in `/mnt/user-data/uploads/`), post it as `how_to_send` says. Try `upload_url_fallback` if `upload_url` fails. Each reply holds the picture's ref, like `picture:abc`.
3. If you can't run code, can't find the file, or both upload links fail, don't give up. Give the teacher `page_url` as a link and ask them to drop or paste the picture there. When they say it's done, call `list_uploaded_pictures` (with `show_pictures` when there are several) to get each ref.
4. Put the ref in the field above when you create or update the item. For a quiz or flashcard set, build the rest while you wait and add the picture with an update. A new Guided Learning set needs its slide refs first.

Re-sending a ref already on a question adds nothing, but the same ref on another question adds a second copy. The connector can't take a picture off a quiz question; undo a wrong one with `restore_revision`. Refs last 24 hours in the list and the ticket lasts 30 minutes; ask for a new ticket after that.

## Limits you can't change (say so plainly if asked)

- **No delete, assign or share.** The teacher does those in SpartBoard. That includes boards: Claude never deletes one.
- **PLC-shared and District library quizzes, banks and video activities are read-only here.** Edit them in SpartBoard.
- **Results are class-level only.** They're hidden under 5 finishers, and there are no student names or answers.
- **Plain text only** in what you write for quiz, bank, video and flashcard questions and cards, with no math or formatting. Pictures, passages, explanations and math the teacher already added in SpartBoard survive your edits (`references/quizzes.md`). Video activity questions can't take pictures.
- **300 library changes a day** per teacher (new folders and meeting-notes drafts count). Boards have their own 500 calls a day. Both reset at midnight UTC; "Daily SpartBoard request limit reached" means stop until tomorrow.
- **Quizzes, banks and video activities save to the teacher's Google Drive.** If a tool says Drive isn't connected, send them to the SpartBoard connect page to reconnect.

## Folders and undo

- **Folders:** every create tool for quizzes, banks, video activities, flashcards, mini-apps and Guided Learning takes `folder_id`, and their `update_*` tools (all but Guided Learning) move an item with `folder_id` (`null` for the top level). Find ids with `list_folders(content_type)`. When the teacher names a folder that doesn't exist, `create_folder` makes it; `parent_path` (`["Unit 3", "Week 2"]`) builds nested folders, reusing ones that exist. Put the folder in the plan's "Saves to" line. `list_folders` content types: `flashcards`, `quizzes`, `question_banks`, `video_activities`, `mini_apps`, `guided_learning`. Rubrics and Activity Walls have no folders.
- **Undo:** every Claude edit to an existing item keeps the previous version for 30 days, for every type including boards, Guided Learning and live and web tours. Folders and meeting-notes drafts have none. `list_revisions` (pass `item_id`; it searches the 100 most recent saves), then `restore_revision`. Restoring saves the current version first, so a restore can itself be undone.

## Best practice that applies to everything

- **Ground it.** Build from the teacher's material. Don't add facts that aren't in the source. If the source is thin, say so in the plan.
- **Match the grade.** Keep sentences and vocabulary at or below grade level, so the question tests the content and not the reading. For grade 5, write at about grade 4.
- **Mix depth** (Webb's DOK). Aim for roughly 40% recall (DOK 1), 40% apply or infer (DOK 2) and 20% analyze or justify (DOK 3), unless the teacher wants otherwise. On quizzes and question banks, save each question's level in `dok`.
- **Be fair.** Use names and contexts from many backgrounds, avoid idioms and culture-bound references that aren't being taught, and don't use trick wording.
- **Be accessible.** Keep one idea per item, write short stems, and don't make students depend on color or position.

## Professional Learning modules

Professional Learning Authors and Managers can draft staff learning modules and paths (`create_learning_module`, `create_learning_path`). A module's quiz or video activity Part points at an item from the library, so build that item first.

- **No free response unless the author asks.** No one grades staff answers in a module. Use only questions that score themselves: multiple choice, choose all, fill in the blank, matching and ordering. Add a free response question only when the author asks for one.
- **Say it in the plan.** List the question types in the plan line, with no free response in the mix.
- **Drafts only.** The author publishes and assigns the module in SpartBoard.

## Which file to read

| Making or editing | Read |
|---|---|
| Quiz or question bank | `references/quizzes.md` |
| Video activity (YouTube) | `references/video-activities.md` |
| Flashcard set | `references/flashcards.md` |
| Rubric | `references/rubrics.md` |
| Activity Wall | `references/activity-walls.md` |
| Mini-app (HTML) | `references/mini-apps.md` |
| Guided Learning (hotspots on slide images) | `references/guided-learning.md` |
| "How did my class do?" | `references/results.md` |
| Standards and learning targets | `references/standards.md` |
| Board, AI boards (build, change or tidy; one-line plan) | `references/boards.md` |
| PLC meeting notes from a recording (no plan step) | `references/meeting-notes.md` |
| Live tour of SpartBoard, filed in the Help Center (admins only, no plan step) | `references/live-tours.md` |
| Web tour recorded with the Chrome extension (admins only) | `references/web-tours.md` |
