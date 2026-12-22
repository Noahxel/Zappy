# Zappy ⚔️

Welcome to **Zappy**.

A network game where teams compete on a resource-rich map.

## Language and Tools 🛠️

![C](https://img.shields.io/badge/-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SFML](https://img.shields.io/badge/SFML-8CC445?style=for-the-badge&logo=sfml&logoColor=white)

- **Language:** C, C++, Python
- **Libraries:** SFML
- **Compilation:** Via Makefile, including `re`, `clean`, and `fclean` rules.
- **Binary Names:** `zappy_server`, `zappy_ai`, `zappy_gui`

## Project Overview 🔎

Zappy is a multiplayer game set on the planet Trantor, featuring resource gathering and team-based competition.

Teams aim to elevate their players by performing rituals with gathered resources.

### Diagram 📊

![zappy_diagram](doc/Zappy_diagram.drawio.png)

### Game Environment

- **Geography:** A flat world with wrap-around edges.
- **Resources:** Includes food and six types of stones, each with different densities and spawning rules.
- **Activities:** Focus on gathering food and stones for survival and elevation rituals.
- **Elevation Ritual:** A key mechanism where players gather specific stone combinations to level up.
- **Vision and Sound:** Players have limited vision and can hear broadcasts without knowing the source.

### GUI protocol

The server describes the game to the graphical client with these commands (see `server/include/command.h`):

- **Commands:**
  - `msz`: Request or provide map size.
  - `bct`: Request or provide content of a tile.
  - `mct`: Request or provide content of the entire map.
  - `tna`: Request or provide names of all teams.
  - `pnw`: Notify connection of a new player.
  - `ppo`: Request or provide a player's position.
  - `plv`: Request or provide a player's level.
  - `pin`: Request or provide a player's inventory.
  - `pex`: Notify a player's expulsion.
  - `pbc`: Broadcast a message.
  - `pic`: Notify start of an incantation.
  - `pie`: Notify end of an incantation.
  - `pdr`: Notify resource dropping.
  - `pgt`: Notify resource collecting.
  - `pdi`: Notify death of a player.
  - `enw`: Notify an egg laid by a player.
  - `ebo`: Notify player connection for an egg.
  - `edi`: Notify death of a hatched egg.
  - `sgt`: Request or set time unit.
  - `pwa`: List every player with position, level and team.
  - `seg`: Notify end of the game.

## Preview 📸

![zappy_game](preview/zappy.png)

### Binaries

1. **Server (`zappy_server`):** Generates the world and manages game logic.
2. **Graphical Client (`zappy_gui`):** Visualizes the game world.
3. **AI Client (`zappy_ai`):** Controls a player autonomously.

### Build and run

```bash
make
./zappy_server -p 4242 -x 10 -y 10 -n red blue -c 6 -f 100
./zappy_gui -p 4242 -h localhost
./zappy_ai -p 4242 -n red -h localhost
```

`-c` is the number of players allowed per team and `-f` the time unit (actions take `duration / f` seconds). Each AI forks new AI processes until its team has six players.

Tests: Criterion for the server and the GUI, pytest for the AI.

## Authors

Adèle de Prémonville, Louis Chambon, Lucas Holczinger, Noah Le Veve and Hugo Pattein, Epitech project.

## License

This project is released under the MIT License. See `LICENSE` for more details.
