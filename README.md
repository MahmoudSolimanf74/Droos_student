# Droos · Student App (دروس — تطبيق الطالب)

The student side of a lessons platform: join your class with a code, read the lesson material, and take the quizzes your teacher publishes.

<p align="center">
  <img src="screenshot-03.jpg" width="300" alt="Sign in with Google" />
  <img src="screenshot-06.jpg" width="300" alt="Quiz question with timer" />
  <img src="screenshot-08.jpg" width="300" alt="Quiz result" />
</p>

## Features

- Sign in with a Google account
- Join a class with the code your teacher shares
- Lesson list per group, with the material attached to each lesson
- Interactive quizzes with a countdown timer and instant scoring
- Result screen with the score per question and the total
- Attendance and assignment tracking
- Full Arabic RTL interface

## Built with

| Area | Choice |
| :--- | :--- |
| Backend | Supabase (auth, database, storage) |
| Sign-in | `google_sign_in` |
| State | `flutter_bloc` + `equatable` |
| Routing | `go_router` |
| PDFs | `pdfrx`, `path_provider` |
| Networking | `dio` |
| Links | `app_links`, `protocol_handler` |
| UI | `google_fonts`, `intl`, `flutter_localizations` |

## The teacher app

Teachers create the groups, lessons and quizzes from [Droos_Mentor](https://github.com/MahmoudSolimanf74/Droos_Mentor).

## Run it

```bash
git clone https://github.com/MahmoudSolimanf74/Droos_student.git
cd Droos_student
flutter pub get
flutter run
```

You need your own Supabase project and a Google OAuth client for the platform you build for.

## Screenshots

| Dashboard | Lessons | Quiz in progress |
| :---: | :---: | :---: |
| <img src="screenshot-01.jpg" width="300" /> | <img src="screenshot-04.jpg" width="300" /> | <img src="screenshot-05.jpg" width="300" /> |

## Contact

Mahmoud Soliman · MahmoudSolimanf74@gmail.com
