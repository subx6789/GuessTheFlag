# 🌍 Guess The Flag — SwiftUI Quiz Game

_A fast, fun, and beautifully animated flag guessing game built in SwiftUI — crafted as part of the **100 Days of SwiftUI Challenge**._

---

## 🚀 Overview

**Guess The Flag** is an engaging quiz game that challenges players to identify the correct country flag from three options.  
Built with **SwiftUI**, it demonstrates interactive state-driven design, view composition, animations, and alert-based game feedback — all in a clean, modern interface.

This project is part of my learning journey through [Paul Hudson’s 100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui), focusing on mastering the foundations of declarative UI and reactive data flow in iOS.

---

## 🎯 Game Concept

- You’re shown the name of a country.
- Three flags appear — only one is correct.
- Tap the right one to earn a point.
- After 8 rounds, your final score is displayed with an option to play again.

Simple, visual, and surprisingly addictive.

---

## 🧠 Features

- 🏁 **Dynamic Gameplay** — Flags shuffle every round with randomized correct answers.
- 💬 **Instant Feedback** — Alerts notify the player of correct or wrong guesses.
- 🔢 **Score Tracking** — Live score and question count displayed on screen.
- 🎨 **Radial Gradient Background** — Modern color blend that feels like a game show.
- 💫 **Smooth UI/UX** — Minimal clutter, clear hierarchy, and satisfying interaction flow.

---

## 🧩 Built With

- **Swift 6+**
- **SwiftUI**
- **Xcode 26**
- **iOS 26 SDK**

---

## 🧮 Core Game Logic

The main gameplay revolves around verifying the tapped flag and updating the score, question counter, and game state:

```swift
 func flagTapped(_ number: Int) {
     if number == correctAnswer {
         userScore += 1
         scoreTitle = "Correct ✅"
     } else {
         scoreTitle = "Wrong ❌ That’s the flag of \(countries[number])."
     }

     questionCount += 1

     if questionCount == maxQuestions {
         showingFinalScore = true
     } else {
         showingScore = true
     }
 }
```

The logic ensures a seamless flow between rounds, culminating in a final results alert when the max question count is reached.

---

## 🧭 App Structure

- `ContentView.swift` **—** Core view and game logic.

- **State Management —** `@State` properties handle score, questions, and user feedback dynamically.

- **View Composition —** Flags are generated using a simple `ForEach` loop with reusable `Button` views.

- **Alerts —** `Alert` views handle score updates and endgame results.

---

# Thank You
