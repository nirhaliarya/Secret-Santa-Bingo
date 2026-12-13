# 🎅 Secret Santa Bingo

🎄 **12 Friends. 12 Secrets. One Very Merry Mystery!**

Secret Santa Bingo is a festive and interactive guessing game made for a group of 12 friends. Predict who got whom in Secret Santa, wait for the organizer to reveal the actual pairings, and discover who is the ultimate Secret Santa detective! 🏆

---

## ✨ Features

- 🎁 **12 Players** – Play with a predefined group of 12 friends.
- 🔍 **Guessing Game** – Predict who each person got for Secret Santa.
- 📊 **Progress Tracking** – Track the number of submitted guesses.
- 🔒 **Locked Submissions** – Lock guesses once submitted.
- 🎅 **Organizer Dashboard** – PIN-protected organizer controls.
- 🎉 **Results Reveal** – Reveal the actual Secret Santa pairings.
- 🏆 **Leaderboard** – Automatically rank players based on correct guesses.
- 📋 **Individual Scorecards** – Compare each player's guesses with the actual pairings.
- ❄️ **Falling Snow Animation** – Enjoy a festive snowfall effect.
- ⭐ **Glowing Christmas Star** – A decorative animated ASCII star.
- 🧝 **Animated Elf** – A little shovel-wielding elf brings Christmas magic.
- 🎊 **Confetti Effects** – Celebrate the winners!
- 🌙 **Dark Mode Support** – Light and dark themes.
- 📱 **Responsive Design** – Designed for mobile and desktop.
- ✨ **Motion Toggle** – Turn animations on or off.

---

## 🎮 How to Play

1. Open the game.
2. Click **LET'S PLAY!**
3. Select your name from the list.
4. Guess who each of the 12 players got for Secret Santa.
5. Complete all your guesses.
6. Click **LOCK IN MY GUESSES!**
7. Wait for everyone to submit their predictions.
8. The organizer enters the actual Secret Santa pairings.
9. The organizer reveals the results.
10. Check the leaderboard and discover the winner!

---

## 🛠️ Built With

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage
- Google Fonts

---

## 🚀 Getting Started

No installation or additional dependencies are required!

### Run Locally

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open the project folder.

3. Open `index.html` in your web browser.

That's it! You're ready to play! 🎄

Alternatively, run a local server:

```bash
python -m http.server 8000
```

Visit:

`http://localhost:8000`

---

## 📁 Project Structure

```text
Secret-Santa-Bingo/
│
└── index.html
```

The entire game is contained in a single HTML file, including the CSS styling and JavaScript functionality.

---

## 🎨 Customization

Want to add your own group of friends?

Find the `NAMES` array in the JavaScript section of `index.html`:

```javascript
const NAMES = [
    "Adarsh",
    "Arushi",
    "Arya",
    "Brahma",
    "Himanshu",
    "Manan",
    "Nirav",
    "Purva",
    "Sanskriti",
    "Siddhant",
    "Swaraj",
    "Yukta"
];
```

Replace the names with your own group of friends!

**Note:** The current game logic is designed for 12 players.

---

## 💾 Data Storage

- Game progress is saved using browser `localStorage`.
- Guesses and actual pairings persist in the browser.
- Organizer PIN information is stored locally as a hash.
- No backend or external database is required.

**Note:** Game data does not automatically synchronize between different devices or browsers.

---

## 🔐 Organizer Controls

The organizer can:

- Set an organizer PIN.
- Enter actual Secret Santa pairings.
- Lock or reopen guessing submissions.
- Reveal the final results.
- Reset the game.
- Change the organizer PIN.

---

## ❤️ Made With

Friendship, Christmas magic, and a suspicious amount of curiosity.

**Have fun, and may the best Secret Santa detective win!** 🎁🎄

---

⭐ If you enjoyed this project, consider giving the repository a star!
