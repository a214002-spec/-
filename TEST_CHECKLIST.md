# Manual acceptance test checklist
Run on your own Android Studio and real Firebase project before submitting. Mark Pass/Fail based on real observations.

| ID | Action | Expected result | Result |
|---|---|---|---|
| T01 | Sync and build debug APK | Gradle sync and build succeed | Not tested here |
| T02 | Wrong password; correct demo login | Error then Home | Pending |
| T03 | Add, edit, search, filter, delete a note | Correct note list; Room table updates | Pending |
| T04 | Add two tasks, complete one | 50% completion; task data in Room | Pending |
| T05 | Add flashcard, reveal answer, close/relaunch and log in | Card remains, answer can be revealed | Pending |
| T06 | Start focus timer then navigate to Summary | Timer continues in foreground; focus seconds increase | Pending |
| T07 | Pause or background then check timer | No background counting; can resume | Pending |
| T08 | Set a new profile goal; force stop and reopen | Goal persists | Pending |
| T09 | Turn off internet, open My Notes | Saved Room records remain accessible | Pending |
| T10 | Online: Book Finder, search computer science | Live public results; title/author/year | API endpoint separately returned 12; app pending |
| T11 | Save a returned reference | A Reading resources note appears; Room row persists | Pending |
| T12 | Search with internet disconnected | Loading ends and an error appears; local data still usable | Pending |
| T13 | Open Shake Review after creating flashcard, gently move phone | Real axis values change; threshold crossing increments Detected and toggles answer | Pending |
| T14 | Disable sensor switch; navigate away and back | Sensor pauses/unregisters; manual answer works | Pending |
| T15 | No Firebase JSON: open cloud screen | Setup message and disabled cloud actions | Pending |
| T16 | Real Firebase setup, publish safe tip | Confirmed server write; document exists in study_tips | Pending |
| T17 | Refresh on same/another installation | New tip appears from server | Pending |
| T18 | Other installation tries to delete owner's tip | No delete control; security rule denies unauthorized deletion | Pending |
| T19 | Owner deletes their own tip | Firestore document removed and row vanishes | Pending |
| T20 | Save community tip to My Notes | Room insert succeeds, visible offline | Pending |
| T21 | All seven videos, repository and screenshots populated | Portfolio navigation and every link work | Pending |
