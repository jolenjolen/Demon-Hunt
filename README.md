# 👹 Demon-Hunt

> *"They say the demons you face reflect the ones you hide."*

**Demon-Hunt** is an open-source, location-based adventure game inspired by *Jujutsu Kaisen* and *Pokémon Go*.  
Step into the real world where unseen demons dwell — and hunt them before they hunt you.

Play the hosted version here: **[https://demon-hunt.game](https://demon-hunt.game)** *(example link — replace with your domain)*

---

## 🌒 Overview

Demon-Hunt transforms your surroundings into a supernatural battlefield.  
Using real-world GPS data and open-source maps, players uncover hidden demons that only appear when they enter a **close proximity zone**. Once detected, a **5-minute encounter timer** begins — you must move closer to reveal the demon’s **level**, decide to fight, or flee.

Defeat demons, gain levels, and unlock powerful skills.  
But beware: **losing resets your stats to zero.**

---

## ⚔️ Gameplay Features

### 🎯 **Proximity Detection**
- Demons remain invisible until you’re nearby.  
- Once in range, a **circle zone** appears with a **5-minute countdown**.  
- Enter the inner circle to reveal the demon’s **level and nature**.

### 💀 **Combat System**
- If your **level > demon’s**, you can engage and win to level up.  
- If your **level < demon’s**, you can still fight — but losing wipes your stats.  
- Team up with nearby players — **party levels combine** for a better chance.

### 🧿 **Skills & Classes**
Every player begins with a **unique primary skill**:
- *God’s Eye* — detect all demons within a wide area.  
- *Healer* — revive fallen allies.  
- *Timebender* — extend battle duration.  
- *Curse Breaker* — increase damage vs. cursed entities.  

Skills encourage team-based strategy and exploration.

### 🕯️ **Lore & Story**
Every demon is **carefully designed and placed** in real-world locations tied to myths, local history, or pure imagination.  
Some areas may hold **multiple demons** or even rare **boss entities**.

---

## 🌍 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React + Leaflet.js (OpenStreetMap integration) |
| **Backend** | Node.js + Express |
| **Database** | MongoDB |
| **Auth** | Firebase / JWT |
| **Realtime** | WebSockets |
| **Hosting** | Vercel / Render / Railway |
| **Map Data** | OpenStreetMap API |

---

## 🚀 Getting Started (for Developers)

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/yourusername/demon-hunt.git
cd demon-hunt
```
2️⃣ Install Dependencies
```bash
Copy code
npm install
```
3️⃣ Environment Setup
Create a .env file with:
```bash
makefile
Copy code
MONGODB_URI=
JWT_SECRET=
MAP_API_KEY=
```
4️⃣ Run Locally
```bash
Copy code
npm run dev
```
The game will be available at:
http://localhost:5173 (or your configured port)

🧩 Contribution Guide
We welcome developers, artists, writers, and designers!

Ways to Contribute:
💻 Developers: Improve gameplay logic, map integrations, or performance.

🎨 Artists: Design demon sprites, map icons, and UI elements.

📜 Writers: Craft demon backstories, lore entries, and questlines.

🧠 Thinkers: Suggest balance changes or new gameplay features.

To contribute:

Fork the repository.

Create a new branch: git checkout -b feature/your-feature-name

Commit your changes: git commit -m "Add new feature"

Push to your fork and submit a Pull Request.

🧠 Philosophy
"Curiosity rewards the brave, but pride destroys the careless."

Demon-Hunt’s gameplay loop embraces risk, discovery, and cooperation.
It’s built on the idea that growth only happens through facing danger — both in-game and in life.

This project is open-source by design, inviting creative collaboration and technical exploration.
Players can enjoy the official hosted version, while developers can learn, modify, and expand freely.

🏆 Roadmap
 Map integration (OpenStreetMap + Leaflet)

 Proximity-based event triggers

 Combat system

 Party system

 Demon database with lore

 Global leaderboard

 Skill tree system

 Seasonal world events

 AR integration (experimental)

⚖️ License
This project is licensed under the MIT License — you are free to use, modify, and distribute the code with attribution.

🌌 Join the Hunt
💬 Discord: Join our community

🐦 Twitter/X: @DemonHuntGame

🌍 Website: https://demon-hunt.game

Demon-Hunt is more than a game — it’s a world hiding in plain sight.
Step outside. The hunt has already begun.
