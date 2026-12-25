# OMDU Revival: Claude Code-assisted backend and proxy DLL for a shut-down tower-defense game

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-19
Stage: In progress

At 20:16:18 Beijing time on December 19, 2026, a candidate relays OMDU Revival. Orcs Must Die! Unchained is an action tower-defense game whose official service closed in 2019, leaving the original Steam client at login. The project rebuilds a .NET 8 backend from scratch and uses a C++/MinHook proxy DLL to turn the UE3 client into a host's listen server. Its aim is preserving the original menu, accounts, decks, quests, rewards and final live-patch progression, not distributing the game.

Supplementary reading of mustafaefe488-hub/omdu-revival's README pins commit df59dba, dated December 18, 2026 at 07:46:31 Beijing time, before the candidate. This is project-documentation evidence, not a new window post. The README explicitly credits Claude Code for reverse engineering, implementation and testing. It labels login, prologue, survival map/wave behavior and post-game results as verified in-game, while menus, heroes, store and quests are labeled working through automated tests. The test harness reportedly drives about 700 packets per run, not 700 independent feature tests. Endless, Chaos Trials, weekly challenges, LAN/VPN co-op and Sabotage are described as implemented but still undergoing in-game verification. Login or a local gameplay loop does not establish complete multiplayer restoration.

The repository says it includes only original code and configuration, requiring the user's own Steam installation and local ILSpy extraction of client message classes. MIT covers project code, while the game and third-party materials retain their rights. The documentation acknowledges remaining GUESS estimates and lists dedicated always-on servers and an English installation guide on the roadmap. The pinned README was read, not the full implementation, test logs or gameplay footage. No software was installed or executed, game files obtained or protocol verified here. The sealed author field is empty; the reteller is not credited as the developer. Status is project-reported work in progress, not independent reproduction by this collection.

Sealed candidate: 1 like, 117 views, 0 reposts, 0 replies. About 700 packets describes one documented test run's traffic, not a measurement here.

## Sources

- [OMDU Revival/Claude Code backend-rebuild report, December 19, 2026 at 20:16:18 Beijing time](https://x.com/i/status/2134261538257080513)
- [Supplementary pinned README, committed December 18, 2026 at 07:46:31 Beijing time; separates hardware results, automated tests and pending modes](https://github.com/mustafaefe488-hub/omdu-revival/blob/df59dba7d9b5573b691ba5cc4de192ed747183af/README.md)

[中文](../omdu-revival-claude-server-emulator-proxy.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
