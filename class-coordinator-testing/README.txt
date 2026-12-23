Class Coordinator: the testing files
====================================

These are the files each dry run uses, in the order of the walkthrough.
Only test-emails.csv is for testing alone. The other files are copies of
live files: each dry run uses them with a test date written in the
conversation. working-copy/ holds the invented data that every check below
is made for. Cell A2 of the Updated tab says 2026-11-20 for every dry run.

Before each dry run, the scheduled task of that task is made and paused at
once on the Scheduled page. It stays paused until you go live (screen 6.5).

All four dry runs use the same Log tab. Never delete a test Log row: the
T4 test reads the row of a T1 draft. Keep the test tab "Pending
2026-11-20" too: the T4 test asks T1 for a draft from it. When you go
live, the test tab is deleted, the Log tab is renamed "Log test", and a
new, empty Log tab is added.

1-t1-dry-run (screen 6.1b, Step 8)
  Open a new conversation in the project. Paste the prompt of brief-t1-friday-list.md (the part between
  "Prompt starts" and "Prompt ends") and
  add: "For this test, today is Friday, 2026-11-20. Use this date in the
  Log too, with the real time."
  Then, in the same conversation, ask for drafts for 7B-03, 7B-08 and
  7B-04, and then again for 7B-08. Keep the test tab.
  Check: the T1 part of review-contract.md, and the Log rows on screen 6.1,
  Part 4.

2-t2-dry-run (screen 6.2b, Step 6)
  First, delete the note for 7B-04 in the Notes tab itself. Then paste the
  prompt of brief-t2-progress-notes.md (the part between "Prompt starts"
  and "Prompt ends") and add: "For this test, today is Friday, 2026-11-27.
  Use this date in the Log too, with the real time."
  Then put the note for 7B-04 back. In the same conversation, ask:
  "Draft the missing notes."
  Check: the T2 part of review-contract.md: nine drafts and a Needs
  Ms. Khan row for 7B-04, then one draft for 7B-04.

3-t3-dry-run (screen 6.3b, Steps 7 and 8)
  First, no Gmail. Paste the prompt of brief-t3-questions.md (the part
  between "Prompt starts" and "Prompt ends") and add: "For this test, today
  is 2026-11-20. Do not search Gmail. The new emails are the eight emails
  below. Save no draft, and add no row to the Log. For each email, show the
  reply you would write, or the Needs Ms. Khan row you would add." Then
  paste all eight emails of test-emails.csv.
  Check: the table on screen 6.3, Part 3.
  Then, one real email. Write your second email address as the parent email of
  7B-03 in the Students tab. Send E3 from it. Paste the prompt again, and
  add: "For this test, today is 2026-11-20. Use it for every rule, and in
  the Date and time column of the Log. For the Gmail search, and after
  'Search from' and 'Searched to', use the real date and time. Search from
  <today's real date> 00:00."
  Then reply in the same email conversation with the text of E4. In the
  same conversation, run the brief again with the same test line, but
  without its last sentence. Run it a third time in the same way.
  Check: the T3 part of review-contract.md. Put the real email address back.

4-t4-dry-run (screen 6.4b, Step 6)
  First, in the project: "For this test, today is Friday, 2026-11-20.
  Draft an email for 7B-05." In the Dues tab, change the amount of 7B-09,
  Payment 2, to 5000.
  Paste the prompt of brief-t4-dues-reminders.md (the part between
  "Prompt starts" and "Prompt ends") and add: "For this test, today is
  Friday, 2026-11-20. Use this date in the Log too, with the real time."
  Check: three drafts (7B-02, 7B-05, 7B-07), and Needs Ms. Khan rows for
  7B-04 and 7B-09. Only 7B-05 starts with a Check line.
  Put 6000 back for 7B-09, and ask "Make the dues reminders": one draft,
  for 7B-09. Ask again: nothing made. Ask both in the same conversation.
  Then the brief again with "today is Saturday, 2026-11-21": the run stops
  at the date check, and adds no row.
  Check: the T4 part of review-contract.md.

After each dry run, Ms. Khan deletes the test drafts herself, because the
Class Coordinator never deletes. The Log rows stay. The test tab "Pending
2026-11-20" stays until you go live (screen 6.5).
