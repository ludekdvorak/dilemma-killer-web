# Dilemma Killer Web

A fast, social decision-game experience combining the neon arcade presentation from the Figma Make concept with the reusable groups, authentication, persistence, and random-selection mechanics from the existing Java project.

## Sources

- [Figma Make: Interactive Game Website](https://www.figma.com/make/9pnHd2kWs3Mjm7mW9HRkrr/Interactive-Game-Website)
- [Existing implementation: dilemma-killer-java](https://github.com/ludekdvorak/dilemma-killer-java)

## Product flow

1. Select 2–10 players or load a saved group.
2. Toggle which group members are present.
3. Choose a purpose and/or game.
4. Play a short animated randomness or party game.
5. Reveal the result with a celebratory, replayable finish.

## Initial design scope

The Figma concept defines four primary screens:

- player-count landing screen
- crew naming and avatar selection
- game selection
- active game with turns, card reveals, and scoreboard

The visual language is dark neon arcade: grid backgrounds, purple/cyan glow, large display typography, particles, responsive controls, and fast feedback.

## Implementation direction

- **Frontend:** React, TypeScript, and Vite
- **Backend:** preserve and adapt the Java 17 / Spring Boot 3 API
- **Database:** PostgreSQL
- **Authentication:** optional JWT account flow; guest play remains available
- **Reusable logic:** saved players/groups, participant toggles, wheel, dice, cards, premium-ready feature flags
- **Game model:** one shared engine supporting both random decision games and prompt-based party games

## Delivery phases

1. Establish design tokens, layout primitives, routing, and motion rules.
2. Implement player selection, crew setup, and reusable groups.
3. Implement the game catalog and shared game-session model.
4. Port wheel, dice, and card-selection logic.
5. Add the six Figma party-game modes.
6. Integrate authentication and persistence.
7. Add accessibility, responsive behavior, reduced-motion support, tests, and deployment configuration.

## Experience principles

- Reach play in under 10 seconds.
- Keep text short and controls obvious.
- Use animation to build anticipation without slowing the flow.
- Keep outcomes fair and non-gambling.
- Support replay without manipulative monetization.
