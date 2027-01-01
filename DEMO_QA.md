# NoteNest Project 2 — VSR & Live Q&A
XU LUYU · A214002 · SDG 4 Quality Education

## VSR script (simple English, 2:45–3:00 maximum)

Practise with a working device and Firebase before recording. Replace any example with your real result. Prepare one flashcard, one task, and a Firebase test post in advance. Do not record a claim about a feature unless you demonstrate it successfully.

| Time | On-screen action | What to say |
|---|---|---|
| 0:00–0:20 | Login, Home | Hello, my name is Xu Luyu, A214002. This is NoteNest, my Project 2. My SDG is Quality Education. Students often have problems organizing notes and study time. This app helps them study more effectively. |
| 0:20–0:43 | Add Note, My Notes, Detail, edit | I kept the main features from Project 1. I can create a note, choose its category and priority, and edit it. Room Database saves the note on my phone, so it stays available even without internet. |
| 0:43–1:00 | Planner, Timer, Summary, Profile | The planner tracks my completed tasks. The focus timer counts my study time. Study Summary shows my progress, and Profile allows me to set my daily goal. |
| 1:00–1:23 | Flashcards, Shake Review (physical phone or emulator motion input) | Here is a flashcard. The new Shake Review screen uses the phone's accelerometer. It reads movement on three axes. When I gently shake the phone, the answer changes. The normal button works too. |
| 1:23–1:47 | Book Finder: search and save | I use Retrofit to connect to the Open Library REST API. When I search for computer science, the app displays real book titles, authors and publication years. I can save a book reference into My Notes. |
| 1:47–2:17 | Study Community: publish/refresh; Firebase console shows same document | This is my cloud feature. Firebase Firestore stores community study tips. I enter a study tip, accept sharing and publish it. The app confirms the server response. Other connected users can read it. My private notes stay on my device. |
| 2:17–2:47 | Android Studio: BookApi.kt, MotionSensor.kt and NoteDao.kt, then DB Inspector | This Retrofit interface uses a GET request. In MotionSensor, SensorManager reads X, Y and Z. It calculates total acceleration and uses a threshold to detect a shake. Room uses a DAO to insert and query data. ViewModel updates the screen and keeps the data state. |
| 2:47–2:56 | Return Home | NoteNest now supports local data, online learning resources, hardware sensors and cloud sharing. These improvements support better study habits and SDG 4. Thank you. |

Tip: use screen recording or mirror a real Android phone; show actual search results, actual sensor readings, Room rows and Firestore document. Trim wait time. Keep under 3 minutes.

## Live Q&A — simple English and Chinese explanation

**1. What is the purpose of your app?**  
My app helps students organize notes, tasks and revision. It supports SDG 4, Quality Education.  
中文：帮助学生管理学习资料、任务和复习。

**2. What is Room?**  
Room is a local database library. It saves notes, study tasks and flashcards on the phone, even when there is no internet.

**3. Where do you insert data into Room?**  
In NoteDao.kt, the insert function uses @Insert. NoteViewModel calls NoteRepository, and the repository calls the DAO.  
Show: addNote in NoteViewModel.kt → insert in NoteRepository.kt → @Insert suspend fun insert(note: Note) in NoteDao.kt.

**4. What is an Entity and PrimaryKey?**  
An Entity represents a table. The primary key uniquely identifies each record. Here Room creates the note ID automatically.

**5. What does Flow do?**  
Flow sends updated lists from the database. When a note changes, the ViewModel receives the new list, and Compose updates the screen.

**6. Why do you use Firebase Firestore?**  
Firestore lets students share study tips through the cloud. Other connected users can see the tips. My private Room notes are not uploaded automatically.

**7. What is the difference between Room and Firebase?**  
Room is local and works offline. Firestore is a cloud database and can share information across devices. Our screen uses a server read to confirm the latest data.

**8. How do you protect Firestore data?**  
Firebase uses anonymous authentication to give the app an ID. Security rules require authentication and allow only the owner to delete their own tip. The local demo password is not a production account.

**9. What is a REST API?**  
It is a way for an app to request data from a web server using HTTP. My app uses the Open Library API to find books.

**10. Why Retrofit?**  
Retrofit sends the GET request and converts the JSON response into Kotlin objects. It makes API requests simpler.

**11. How do you handle internet errors?**  
I display loading and error messages. If the network fails, Room still works offline. Users can retry the search or refresh.

**12. What sensor do you use?**  
I use the accelerometer. It measures acceleration on the X, Y and Z axes.

**13. How do you detect a shake?**  
I calculate the total acceleration using the square root of X squared plus Y squared plus Z squared. If the value exceeds 16 metres per second squared, it can change the answer. A one-second delay and reset threshold prevent repeated triggers.

**14. Why unregister the sensor?**  
I unregister the sensor when I leave the screen or pause the app. This saves power and avoids unnecessary readings.

**15. What is ViewModel?**  
ViewModel keeps UI state away from the screen code. It holds note lists, API results and cloud status and survives configuration changes like rotation.

**16. How do you calculate your data?**  
Task completion is completed tasks divided by total tasks times 100. Focus goal progress is focused seconds divided by goal minutes times 60, then times 100. I check for zero tasks to avoid division by zero.

**17. What happens if you close and open the application?**  
Room notes, tasks and flashcards stay on the phone. I sign in again. The remaining countdown resets, while daily focus seconds and goal are saved.

**18. Is the login secure?**  
This is a single-user classroom login. It checks a fixed sample ID and password locally, and does not store the password. A real app should use proper authentication.

## Four live code edits to practise (restore after demo)

| Requirement | File | Example edit and verification |
|---|---|---|
| Room | NoteDao.kt | Change SELECT * FROM notes ORDER BY id DESC to ORDER BY id ASC. Rebuild; newly created notes appear after older ones. |
| REST API | BookApi.kt | Change limit: Int = 12 to 5. Rebuild; search again and verify at most five returned results. |
| Sensor | MotionSensor.kt | Change SHAKE_THRESHOLD = 16.0f to 18.0f. Rebuild; UI threshold updates and stronger movement is needed. |
| ViewModel | MainActivity.kt, NoteViewModel.kt | Explain task completion getter and zero check. Example change the timer duration: change both the initial and reset 25 * 60 expressions in NoteViewModel.kt, then change 1500 and labels "25 min"/"25 minutes" in MainActivity.kt to match (e.g. 60s). |
| Firestore | StudyToolsViewModel.kt | Change .limit(30) to .limit(5) in loadPosts(); rebuild and refresh to show at most five recent posts. |

## If teacher asks what YOU changed
I continued my original NoteNest design. I added a Book Finder using a live API, a Shake Review using the accelerometer, and a Study Community using Firestore. I kept Room and the original personal study features.
