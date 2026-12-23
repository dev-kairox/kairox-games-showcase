<p align="center">
  <a href="https://youtu.be/OQ8hkxEjK_g"><img src="media/preview.webp" alt="Preview of the Kairox trailer: TV and phone screens from several party games" width="840"></a>
</p>

<h1 align="center">Kairox</h1>

<p align="center">
  <b>Party games where the TV is the table and every phone is a controller.</b><br>
  <a href="https://youtu.be/OQ8hkxEjK_g">▶ Watch the trailer on YouTube (1:32)</a>
</p>

Everyone scans one QR code, types a first name and plays. The host picks a game from their phone, the big screen
opens it, and every phone follows along by itself. Players need nothing but a browser.

## The games so far

| | Game | Players | |
| --- | --- | --- | --- |
| <img src="media/games/sunken-die.webp" width="260" alt=""> | **Sunken Die** | 1-8 | Push-your-luck dice with a ghostly crew. 3D dice on the TV. |
| <img src="media/games/yikes.webp" width="260" alt=""> | **Yikes!** | 3-8 | Draw, write slogans, mix them into T-shirts, then fight. |
| <img src="media/games/lost-in-doodle.webp" width="260" alt=""> | **Lost in Doodle** | 4-12 | A message gets drawn, guessed and redrawn until it makes no sense. |
| <img src="media/games/lupo-mannaro.webp" width="260" alt=""> | **Lupo Mannaro** | 4-16 | Hidden roles in an Italian hill town. Someone is a wolf. |
| <img src="media/games/press-mess.webp" width="260" alt=""> | **Press Mess!** | 3-10 | Build the worst possible headline from a tray of words. |
| <img src="media/games/shake-and-spell.webp" width="260" alt=""> | **Shake & Spell** | 1-8 | Swipe letter dice to find words before the time runs out. |
| <img src="media/games/quick-think.webp" width="260" alt=""> | **Quick Think!** | 2-12 | One letter, eight categories. Matching answers score nothing. |
| <img src="media/games/paper-moons.webp" width="260" alt=""> | **Paper Moons** | 3-8 | Give a clue for a dreamlike card. Not too clear, not too vague. |
| <img src="media/games/cosmic-loop.webp" width="260" alt=""> | **Cosmic Loop** | 3-8 | Answer the prompt with the perfect GIF. |

New games plug into the same hub, so this list keeps growing.

## How it works

```mermaid
flowchart LR
  P["Phones<br/>(any browser)"] <-->|WebSocket| H["Kairox hub<br/>lobby, launcher, history"]
  H <-->|WebSocket| T["TV or laptop"]
  H -->|starts one at a time| G["Game server<br/>(own process and port)"]
  P <--> G
  G <--> T
  R["Far-away phones"] <-->|optional tunnel| W["Gateway"]
  W <--> H
  W <--> G
```

- **One hub, a growing library.** The hub owns the QR code, tonight's lobby and the game history. Each game is its
  own Node server, and a small connector loaded at startup adds sign-in, exits and result reporting without editing
  the game's files.
- **The server is the referee.** Phones send intentions and the server validates them. Hidden roles, hands and votes
  go only to the phone that owns them.
- **Phones can drop out.** Lock the screen or lose Wi-Fi, come back, and you are still in the game.
- **Play from anywhere.** An optional gateway puts the lobby and the open game behind one address, so
  friends in another house can join. Big-screen controls stay closed to the internet.
- **Runs where the TV is.** A Windows app (Electron) for a laptop on HDMI, and a Google TV app (Capacitor).

**Built with** TypeScript and JavaScript, React, Vite, Node.js, Express, Socket.IO, Colyseus, Three.js, PixiJS, GSAP,
Electron, Capacitor and Vitest.

## Built with AI

I direct AI agents through a workflow I set up: shared rules, reusable skills, one art sample to approve before anything
else is made, simulated games, then real playtests. **[See how it works](AI_WORKFLOW.md)**

## Source code

This page is a showcase. The source is in a private repository.

## Credits

The trailer shows the real games, played by demo players with sample answers. Its music is the Kairox hub theme, made with
Google Lyria. Sound effects are from the Sonniss GDC bundle.
