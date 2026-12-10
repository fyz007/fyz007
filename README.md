# Hi, I'm Aidan Dai

Computing Science student at the University of Alberta (expected April 2028), focused on robotics and embedded software.

- **Summer 2026:** AI Software Intern on a quadruped inspection robot in Guangzhou, China
- **Fall 2026:** built a campsite-lottery Android app with a team of seven (CMPUT 301)
- **Looking for:** robotics, embedded and software internships starting May 2027

## Featured work

### Quadruped robot inspection platform · Internship, Jun–Aug 2026
AI Software Intern at Zhangdong TurboMobile Technology, Guangzhou. The code belongs to the company, so there is no public repo.

`Python` `C++` `Jetson Orin NX` `MQTT (EMQX)` `Grounding DINO` `YOLO` `Vue 3 + TypeScript`

- Noticeably cut Grounding DINO false positives with a Python post-processing module the team enabled, using cross-class NMS, per-class score and area limits, and multi-frame voting. Also pinpointed why no single threshold could work: across 20+ frames, scissors scored 0.50–0.52 as "cigarette pack" but only 0.35–0.43 as scissors.
- Independently reworked the C++ announcement program (message queue, de-duplication, 20 s timeout, 3 priority levels) so the robot's detection alerts no longer cut off its spoken answers.
- Selected and integrated an M260C voice module on the Jetson: fixed dropouts from insufficient USB hub power, kept its device name stable across reboots, and deployed speech recognition with the robot SDK.
- Led the build of the initial Vue 3 + TypeScript front end (15 modules, 27 pages), which the team kept extending after the internship.

### [Utopia-campsite](https://github.com/CMPUT301F26utopia/Utopia-campsite) · CMPUT 301 team project, Fall 2026
An Android app for reserving campsites through a lottery: owners list campsites, campers join a waitlist, and winners are drawn once registration closes.

`Kotlin` `Jetpack Compose` `Firebase Firestore` `JUnit`

- Built the automatic lottery draw and its win and lose notifications ([PR #97](https://github.com/CMPUT301F26utopia/Utopia-campsite/pull/97), [PR #146](https://github.com/CMPUT301F26utopia/Utopia-campsite/pull/146)). The app has no server, so the draw runs on users' phones: a Firestore transaction makes sure each campsite is drawn only once, and only the phone that ran the draw sends the notifications, so nobody is told twice.
- Wrote 22 JUnit unit tests and 13 UI tests for the lottery, the campsite form checks and the campsite list; CI runs them on every pull request.
- Wrote the input checks behind the owner's register-campsite form ([PR #70](https://github.com/CMPUT301F26utopia/Utopia-campsite/pull/70)): required fields, number fields, and the registration and booking periods.
- Found and fixed 2 crashes: the owner's campsite list crashing on empty available dates, which 9 of 12 campsites had ([PR #159](https://github.com/CMPUT301F26utopia/Utopia-campsite/pull/159)), and the app crashing when rotated while it opens ([PR #202](https://github.com/CMPUT301F26utopia/Utopia-campsite/pull/202)).
- Created the first versions of the campsite summary row and details screen; wrote the project README, UML class diagram and CRC cards.

### [Autism Edmonton Learning Platform](https://github.com/fyz007/LimitlessMind) · natHacks / natIgnite 2026, 4th place
An accessible learning-platform prototype, built in a 40-hour team hackathon, that presents Autism Edmonton's lecture videos and resources to families affected by autism and ADHD. [Live site](https://limitless-mind-seven.vercel.app)

`Next.js` `React` `TypeScript` `Supabase`

- Implemented video and content pages, site-wide font sizing, read-aloud and a dyslexia-friendly mode.
- Fixed the Supabase login flow (SSR middleware and an auth callback route).

## Skills

- **Languages:** C/C++, Python, TypeScript/JavaScript, Kotlin, SQL
- **Robotics and embedded:** ROS, Jetson Orin NX, RK3588, MQTT (EMQX)
- **Computer vision:** YOLO, Grounding DINO, NMS and multi-frame filtering
- **Web and mobile:** Vue 3, React, Next.js, Jetpack Compose, Firebase, Supabase
- **Tools:** Git, Linux, GDB, Valgrind
- **Spoken:** English, Mandarin, Cantonese

## Contact

[aidan.dai05@gmail.com](mailto:aidan.dai05@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aidan-dai-32811638a)
