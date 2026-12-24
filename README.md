# Twitter Simulator

A Twitter-like social media desktop simulator built with Java, JavaFX, and MVC architecture, developed as an Advanced Programming course project at the University of Isfahan.

## Features

- User registration and authentication
- Create and manage posts
- Follow and unfollow users
- Like and interact with posts
- Profile views
- Report users and posts
- Desktop graphical user interface built with JavaFX

## Tech Stack

- Java (source/target 25, per `pom.xml`)
- JavaFX (controls, FXML, media)
- CSS
- Maven (wrapper included)
- JUnit 5 (tests)

## Architecture

The project follows the **Model-View-Controller (MVC)** architectural pattern:

- **Model**: data structures and business logic
- **View**: JavaFX user interface and CSS styling
- **Controller**: communication between the UI and application logic

## Screenshots

<img width="1598" height="752" alt="01" src="https://github.com/user-attachments/assets/812569d0-5933-4a3b-b86c-29b52b35277e" />
<img width="1586" height="752" alt="02" src="https://github.com/user-attachments/assets/cc10837e-31d3-4c82-963b-40145494be0b" />

## Getting Started

Prerequisites: JDK 25 (as configured in `pom.xml`).

```bash
git clone https://github.com/PooyaPrd/twitter-simulator.git
cd Twitter_Simulator
./mvnw clean javafx:run
```

On Windows, use `mvnw.cmd clean javafx:run` instead.

<!-- TODO: confirm Java 25 is intentional. If the course environment used an
     older JDK, lower maven.compiler source/target in pom.xml and update the
     prerequisite above. Also update the clone URL if the repo is renamed to
     twitter-simulator. -->

## Status

Course project, complete as a local desktop application. It deliberately does
not implement networking, client-server communication, databases, or
distributed-systems concepts — the focus is object-oriented design, software
architecture, and GUI development.

<!-- TODO: no license has been chosen for this repo yet. Add a LICENSE file
     and a License section here once decided. -->
