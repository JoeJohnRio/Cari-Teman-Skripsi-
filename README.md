# Cari Teman

Cari Teman ("find a friend" in Indonesian) is the Android app I built for my final-year project at university, in 2020. It helps students find teammates for internships (PKL) and competitions (Lomba), and find places that take interns.

Students build a profile with their field of study, skills, hobbies and experience. They can search for other students or internship places, filter the results, recommend each other, form a team and message each other. An admin verifies new accounts.

The research from this project is published in Indonesian, with me as co-author: *Development of a Teammate Search System for Internships and Competitions*.

**Demo video:** [youtu.be/uTwJTYxsUEU](https://youtu.be/uTwJTYxsUEU)

<p>
  <img src="docs/home.jpg" width="250" alt="Home screen with internship, competition and internship place tabs, recently viewed places and recommended students">
  <img src="docs/profile.jpg" width="250" alt="Profile screen with recommendations, teams, friends and experience">
  <img src="docs/search.jpg" width="250" alt="Search results for internship candidates, with a filter">
</p>

## How it's built

- Kotlin, with the MVP pattern: each screen has its own presenter and view
- Dagger 2 for dependency injection
- Retrofit, OkHttp and RxJava 2 to call the REST API of the Laravel backend, [CariTemanBackend](https://github.com/JoeJohnRio/CariTemanBackend)
- Firebase Cloud Messaging for notifications and Firebase Storage for photos
- Glide for images

## Running it

Open the project in Android Studio and run it on a device or emulator (Android 5.0 or newer). The backend server from 2020 is no longer online, so the app can't log in or load data today. The demo video shows it working.
