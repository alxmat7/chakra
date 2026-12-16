# Chakra

A native Windows adaptation of the board game Chakra, featuring single-player gameplay against AI opponents.

The application combines a graphical implementation of the original board game with a Monte Carlo Tree Search (MCTS) based AI engine.

## Screenshots

### Main Menu

![Chakra Main Menu](screenshots/splash-screen.png)

### Gameplay

![Chakra Gameplay](screenshots/gameplay.png)

## Features

- Two-player gameplay against a computer-controlled opponent.
- Three AI difficulty levels: Beginner, Medium and Expert.
- Monte Carlo Tree Search based decision-making.
- Native Windows application developed in C++ using SFML.
- Portable distribution requiring no installation.

## Download

Download the latest Windows release from the [Releases](../../releases/latest) page.

Extract the downloaded archive and launch `Chakra.exe`.

### Windows SmartScreen

Chakra is an independently developed application and is not digitally signed. Windows may display a Microsoft Defender SmartScreen reputation warning when launching the application for the first time.

If you have downloaded the application from this official project repository and the warning is only a SmartScreen reputation warning, you may select **More info → Run anyway** to proceed.

Do not bypass warnings that identify a specific malware threat.

## Technical Overview

The application is implemented in C++, with SFML providing graphics, window management and user interaction.

The implementation includes game state management, legal move generation, game state simulation and AI decision-making using Monte Carlo Tree Search.

## Acknowledgments

This application is an independently developed, non-commercial digital adaptation of Chakra.

- Original publisher: [BLAM!](https://blam-edition.com/)
- Game design: Luka Krleža
- Original illustrations: Claire Conan
- Digital adaptation: Alex Mathew

The original board game supports 2–4 players. This digital adaptation implements the two-player format.

Publication on GitHub is undertaken with permission from BLAM!

[Chakra on BoardGameGeek](https://boardgamegeek.com/boardgame/267378/chakra)

## Licensing

The application is available free of charge for personal, non-commercial use. The source code is not publicly distributed.

All rights in the original board game, artwork and branding remain with their respective rights holders.

Certain visual assets have been adapted from the original artwork using AI-assisted tools.

See [COPYRIGHT.txt](COPYRIGHT.txt) and [LICENSE.txt](LICENSE.txt) for further information.
