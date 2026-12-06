<div align="center">

<img src="assets/GoFo-Playground-Booking-cover-rounded.png" alt="GoFo Playground Booking cover" width="100%" />

# GoFo Playground Booking

**Java console system for booking football playgrounds: owners register and list their pitches, and players sign in and book hourly time slots.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/gofo-system"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/GoFo-System/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**GoFo** is a console booking system for **football playgrounds**, written in Java by a team of three in December 2021 as a software-engineering course project. It has two roles that share one menu-driven program:

| Role | What they can do |
|---|---|
| ⚽ **Player** | Register, log in, browse every playground, pick one by name and **book a range of hours** |
| 🏟️ **Playground owner** | Register, log in and **add playgrounds** with a name, location, payment method and price per hour |

Each playground has **12 hourly slots** (hours `1`–`12`). A booking from `start` to `end` blocks the hours `start … end-1`, so booking `1`→`5` leaves hour `5` free for the next player. Accounts and playgrounds live in memory for as long as the program runs.

## 🧭 Menu Flow

```mermaid
flowchart TB
    S[System Football<br/>1-Player · 2-PlaygroundOwner] --> P[Player System]
    S --> O[PlaygroundOwner System]
    P -- 3 · Transform --> O
    O -- 3 · Transform --> P
    P -- 2 · Register --> P
    O -- 2 · Register --> O
    P -- 1 · Login --> B[List playgrounds<br/>Choose by name<br/>Enter start and end hour]
    B --> B2{Book another?}
    B2 -- 1 --> B
    B2 -- 2 · log out --> P
    O -- 1 · Login --> A[Enter name, location,<br/>payment, price]
    A --> A2{Add another?}
    A2 -- 1 --> A
    A2 -- 2 · log out --> O
```

## 🖥️ Example Session

An owner adds a playground, then a player books it. This is real output; the typed input is shown where the terminal echoes it.

```text
PlaygroundOwner System
1-Login
2-Register
3-Transform to player
4-Close
1
Enter Your information
Enter Your Name : omar
Enter Your Password : pw1
Login Successfully

Enter namePlayground : Arena
Enter location : Cairo
Enter Payment : cash
Enter price : 200
Add another? : 1-yes 2-No
2
Successful log-out
```

After switching with `3`, registering and logging in as a player:

```text
namePlayground: Arena
namePlaygroundOwner: omar
Price: 200.0

Choose NamePlayground : Arena

namePlayground : Arena
namePlaygroundOwner : omar
location : Cairo
Payment : cash
Price : 200.0

Enter Start Time : 1
Enter End Time : 5
Time Is Available and you Booked

Book another? : 1-yes 2-No
1
...
Enter Start Time : 3
Enter End Time : 8
Time Not Available
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | Java 8+ (standard library only) |
| **Interface** | Console menus (`java.util.Scanner`) |
| **Classes** | Registration, Player, PlaygroundOwner, Playground |
| **Storage** | In-memory `ArrayList`s |
| **Docs** | Javadoc comments on every class |

## 📁 Project Structure

```text
GoFo-System
├── src/
│   ├── demo.java             # entry point: role choice and both menus
│   ├── Registration.java     # register / login for players and owners
│   ├── Player.java           # Book(): list playgrounds, choose one, ask for hours
│   ├── Playground.java       # playground data, 12 hourly slots, SearchName(), Range()
│   └── PlaygroundOwner.java  # the owner's own playground list
├── out/production/untitled/  # compiled .class files (committed)
└── untitled.iml              # IntelliJ module
```

## 🚀 Getting Started

**Prerequisites:** JDK 8 or newer.

```bash
git clone https://github.com/KhaledAshrafH/GoFo-System.git
cd GoFo-System
javac -d build src/*.java
java -cp build demo
```

> [!TIP]
> Data lives in memory only, so follow this order for a first run:
> 1. Choose **2** (owner), register, log in and add a playground.
> 2. Log out and switch with **3**.
> 3. Register and log in as a player, then book.

## 👥 Team

- Khaled Ashraf Hanafy ([@KhaledAshrafH](https://github.com/KhaledAshrafH))
- Ahmed Sayed Hassan ([@AhmedSayed117](https://github.com/AhmedSayed117))
- Shimaa Reda Saeed ([@Shimaa-reda](https://github.com/Shimaa-reda))

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
