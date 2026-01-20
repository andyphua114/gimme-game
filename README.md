# Gimme! 🏃‍♂️💨

**Gimme!** is a high-energy, fast-paced game designed for parties, events, or icebreakers. It operates as a digital "scavenger hunt" or "simon says" where players have 15 seconds to fulfill a request displayed on the screen.

It is a self-contained Single Page Application (SPA) that runs entirely in the browser with no backend requirements.

## 🎮 Game Flow

The game is divided into three distinct phases:

1. **Standby Screen:**
* A holding screen displayed before the game starts.
* Features a "Standby" pulsing animation to build anticipation.
* Used to wait for all players to be ready before the host starts the timer.

2. **The Main Game:**
* Questions appear one by one.
* **The Timer:** A 15-second countdown begins immediately. A progress bar shrinks at the bottom of the screen.
* **Time's Up:** When the timer hits zero, the screen flashes red and displays "TIME IS UP!"


3. **Intermission:**
* A break screen used to tally scores or prepare for the next phase.


4. **Bonus Round:**
* Tiebreaker questions (Gold theme). These rounds are untimed (sudden death).



## ✨ Features

* **Zero Dependencies:** The entire game is contained within a single `index.html` file.
* **Persistent State:** Uses `localStorage` to save your questions and current game state. If you accidentally refresh the browser, you pick up exactly where you left off.
* **Customizable Content:** An admin "Lobby" allows you to add, edit, or delete questions and assign them to the Main Game or Bonus Round.
* **Visual Feedback:**
* Clean, dark-mode interface.
* Color-coded phases (Purple for Setup, Red for Danger/Main, Gold for Bonus).
* Intense visual alarms when time runs out.



## 🚀 How to Run

1. Download the `index.html` file.
2. Double-click `index.html` to open it in any modern web browser (Chrome, Firefox, Safari, Edge).
3. **That's it!** No server, Node.js, or internet connection required.

## 🕹️ How to Play (Host Guide)

1. **Setup Phase:**
* When you first open the file, you are in the **Lobby**.
* Enter your commands (e.g., *"Gimme a left shoe!", "Find something distinctively blue!", "Do a jumping jack!"*).
* Select whether the question is for the **MAIN** game or the **BONUS** round.
* Click **Start Game**.
* The screen will transition to the **Standby** mode. Wait for everyone to be ready.
* Click **BEGIN** to trigger the first question and timer.


2. **Main Game:**
* Project this screen onto a TV or monitor.
* Read the prompt aloud.
* Players race to complete the task before the 15-second timer kills the lights.
* Click **Next** to proceed to the next prompt.


3. **Controls:**
* **Exit to Lobby:** Found in the top right corner (allows you to pause and edit questions mid-game).
* **Hard Reset:** Found in the Lobby (clears all data and questions to start fresh).



## 🛠️ Customization

Because the game is built with simple HTML/CSS, you can easily tweak the colors. Look for the `:root` section in the `<style>` tag at the top of the file:

```css
:root {
    --bg-color: #121212;
    --accent-color: #BB86FC; /* Change this for main button colors */
    --danger-color: #CF6679; /* Change this for the timer bar */
    --gold-color: #FFD700;   /* Change this for bonus rounds */
}

```

## 🏗️ Technologies Used

* **HTML5**
* **CSS3** (Flexbox, CSS Variables, Transitions)
* **Vanilla JavaScript** (ES6+)
* **Local Storage API** (For data persistence)

---

## ⚡ Vibe Check

The project is vibecoded using Google Antigravity.