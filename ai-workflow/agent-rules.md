# Agent rules (excerpt)

A shortened part of the `AGENTS.md` file that every AI agent reads before working on Kairox.

## Before building

- Check the approved asset libraries before planning any custom art.
- Generate **one sample of the first image**, show it to the owner, and stop until it is approved. No game code first.
- If the sample is rejected, make one replacement and stop again.

## Screens

- **The TV shows, the phone controls.** Nobody should have to click the big screen.
- **Less is more.** Every piece of text, counter or icon must help someone act or understand right now.
- **Show before you tell.** Pictures, color and motion before words.
- One `Host` button in the same corner in every game. Ending a game always asks for confirmation.

## Code

- The server is the referee. Validate every action and never trust a phone.
- Secret information only goes to the phone that owns it.
- Never commit secrets, and never put personal data in logs.

## Afterward

- Record which tool made each asset.
- Add a line to the usage log with the docs, skills and tools used.
- Update the shared docs with what was learned.
