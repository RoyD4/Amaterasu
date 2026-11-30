# Amaterasu Living Dungeon Concept (ALDC)

**Amaterasu 生きたダンジョン構想**

A Dungeon Where Users Become Part of the World

Record date: 2026-12-01 (JST) / Research body: Roy App Works

Related: [Amaterasu Attraction World (AAW)](AMATERASU_ATTRACTION_WORLD_FUTURE_CONCEPT.md) / [Amaterasu Shared Arena Concept (ASAC)](AMATERASU_SHARED_ARENA_CONCEPT.md) / Official site: [Amaterasu research page — ALDC](https://roy-app-works.netlify.app/research/amaterasu/#aldc)

## 1. Research Status

- Status: **Research Concept / Future Development Concept**
- Implementation: **Not Implemented** (implementation has not started)
- Development start: Undetermined
- Release Date: **Undetermined**

This document describes a future research and development concept. It does not represent currently implemented functionality, and it does not guarantee the size of the dungeon, concurrent user capacity, performance, or a release date.

## 2. Purpose

Amaterasu envisions a large-scale dungeon where multiple users can gather within the same world and experience adventures from different perspectives.

ALDC is an additional research concept related to the existing Amaterasu Attraction World (AAW) and Amaterasu Shared Arena Concept (ASAC). Its central idea is that users do not only play a game inside a world; they also become part of what shapes that world.

## 3. Official Large-Scale Dungeon Vision

In the future, Roy App Works envisions providing at least one large-scale dungeon on Amaterasu as an official attraction.

In this official dungeon, Amaterasu would provide:

- A common 3D space
- Terrain
- Buildings
- Natural environments
- The structure of the dungeon
- The scenery of the world
- Common game rules
- Experiences shared between users

The dungeon is not intended solely as a standalone game product. It is positioned as an official attraction that demonstrates the possibilities of Amaterasu's shared spaces, avatars, objects, communication, and user-participatory world building.

The scale of the dungeon, the number of users it can accommodate, and its release timing are undetermined.

## 4. Adventurer Participation

Users could join as adventurers. Envisioned experiences include:

- Exploring with their own avatar
- Combat
- Adventure
- Cooperating with other users
- Clearing the dungeon
- Taking part in events

## 5. Monster Participation

Users could also take part as monsters themselves. Envisioned experiences include:

- Moving as a monster
- Monster-specific abilities
- Fighting adventurers
- Cooperating with other monsters
- Activities inside the dungeon

Becoming a monster is not intended to destroy or overwrite the user's normal avatar. The direction is to manage the user's normal avatar and their monster form and state inside the attraction independently.

## 6. Dungeon Master and World Contributor Roles

Users could take part on the side that shapes the dungeon. Envisioned experiences include:

- Placing monsters
- Choosing monster types
- Composing events
- Candidate placement of traps and obstacles
- Creating new experiences for adventurers

What can be placed, how many, where, and with what permissions would be controlled by future rules. The concept does not assume a mechanism through which users could freely destroy other users' experiences or the shared world.

## 7. Spectator Participation

Users could also enjoy the world as spectators without directly participating in combat. Envisioned experiences include:

- Watching adventurers' activities
- Watching battles with monsters
- Watching large events
- Using spectator viewpoints

This remains consistent with the participant and spectator separation described in [ASAC](AMATERASU_SHARED_ARENA_CONCEPT.md).

## 8. AI and User-Controlled Creatures

As a future research candidate, the concept considers whether control of a monster could switch between AI and users, for example:

- Control by AI
- Control by a user
- Handover of control
- AI resuming control after a user leaves
- Safe handling when a connection is lost
- Event management by the operator

AI/user control switching is **not a decided specification** and is not implemented. Monster growth, evolution, abilities, rankings, and similar ideas are also future research candidates and are not committed features.

## 9. Shared Space and Avatar Presence

The concept explores an approach in which Amaterasu provides the space and scenery, while each user's avatar acts as an independent presence within that space.

At a conceptual level:

- Amaterasu provides the shared space and its scenery, including for the official dungeon.
- Each device renders the 3D world on the client side.
- Rather than constantly sending detailed information about every user in the world to every device, the direction is to obtain the information that is needed, based on what is relevant to each user, such as what is in their view or on their map.
- The goal is near-real-time interaction between avatars.

Users are not required to provide scenery from their own servers, and owning a dedicated physical server is not a requirement for users.

Information sent from individual devices would not be treated as unconditionally correct. Important shared-world results, such as game outcomes, would be validated by a trusted authority to keep the experience fair.

Location in this concept means a position inside the virtual world. It does not mean real-world GPS coordinates, physical addresses, or network addresses, and the concept does not assume sharing such information with other users.

Detailed technical designs, communication methods, and internal specifications are not published.

## 10. Community-driven Experiences

The world aims to be one where different experiences emerge through user participation, rather than one that only repeats events decided in advance by the developer. Adventurers, monsters, users who shape the dungeon, and spectators each take part in the world from their own position.

The central idea of this concept is that users become part of what shapes the game world, not only players of the game.

## 11. Future Creator Ecosystem

In the future, independent developers and creators could potentially build their own dungeons, monsters, events, game rules, and other shared experiences using the Amaterasu infrastructure.

No SDK, API, or third-party creation feature is currently provided, and external developers are not being recruited.

This concept does **not** mean that the Amaterasu source code as a whole will be published or made open source, and it does not grant reuse rights to third parties. The existing copyright and license policy of this repository is not changed.

## 12. Safety and Compatibility Principles

- Code, monsters, attractions, and other content created by third parties would not be executed in the official environment unconditionally. They would go through checks for safety, compatibility, and permissions.
- Becoming a monster inside the dungeon would not damage the user's normal avatar, personal space, or saved data in other worlds. The existing policy of keeping worlds isolated is maintained.
- Permissions such as placing monsters or handing over control would be governed by rules.
- The dungeon is not intended to stop as a whole because a user leaves or loses connection.
- Information that a user is not permitted to see would be restricted from being delivered, not only hidden on screen.

Detailed security and anti-cheat specifications are not published.

## 13. Relationship with Attraction World

ALDC is an additional research concept within the [Amaterasu Attraction World (AAW)](AMATERASU_ATTRACTION_WORLD_FUTURE_CONCEPT.md) concept, whose initial content idea is an official dungeon. ALDC describes how that dungeon could become a multi-role shared attraction. It does not change the existing AAW concept.

## 14. Relationship with Shared Arena Concept

[ASAC](AMATERASU_SHARED_ARENA_CONCEPT.md) studies a small-scale shared arena where participants and spectators coexist as an early technical demonstration candidate. ALDC is a future concept for a larger official dungeon with multiple roles. The two are related, and ALDC does not replace the published ASAC content.

## 15. Relationship with Home World

Amaterasu's first general release continues to prioritize the Home World product.

- ALDC is not a requirement for the first general release.
- ALDC does not delay current work on avatars, 3D operation, object editing, saving and restoring, or quality improvements.
- Home World data and the user's normal avatar remain independent from the dungeon.

Within the existing product stages (F0 Foundation, F1 Personal World Prototype, F2 Home World Product, F3 Connected Worlds, F4 Creator Ecosystem, F5 Public World, F6 Spatial OS), ALDC is related to shared-space technical demonstrations (F3), community creation (F4), and the expansion of shared worlds (F5). These are related candidates only; they do not define a formal development order or change existing roadmap IDs, dependencies, progress, or verdicts.

## 16. Future Research Directions

- Multi-role participation (adventurer, monster, dungeon contributor, spectator)
- Rules and permissions for shaping the dungeon
- Switching control of creatures between AI and users
- Obtaining only the information each user needs, based on view and map
- Near-real-time avatar interaction with client-side rendering
- Separating static scenery from real-time state
- Validating important shared-world results by a trusted authority
- Gradual expansion from small-scale technical demonstrations

## 17. Current Limitations

- No dungeon, monster, or role system has been implemented.
- No avatar communication or real-time synchronization has been implemented.
- AI/user control switching is undecided and unimplemented.
- Capacity, performance, communication methods, and server configuration are undetermined and unverified.
- No SDK, API, or third-party creation feature is provided.

## 18. Disclaimer

This is a future research and development concept. It does not represent currently implemented functionality or guarantee concurrent user capacity, performance, or a release date. The concept and its contents may change through future study.

---

## 日本語要約

Amaterasuでは、将来的に複数のユーザーが同じ世界に集まり、さまざまな立場から冒険を楽しめる大型ダンジョンの提供を構想しています。

ユーザーは冒険者としてダンジョンを探索するだけでなく、自らモンスターとなって活動したり、モンスターの配置を通じてほかのユーザーの冒険を構成したりすることも想定しています。また、直接戦闘に参加せず、観客として世界で起きている出来事を楽しめる環境も構想しています。

Amaterasuが空間と情景を提供し、ユーザー一人ひとりの活動によって、その世界が変化していく環境を目指します。将来的には、有志の開発者やクリエイターが独自のダンジョン、モンスター、イベント、ゲームルールなどを制作できる環境への発展も構想しています。

モンスターとして参加しても通常のアバターや他のWorldのデータは変更しない方針です。Home World優先の方針は維持し、本構想は初回一般公開の必須条件ではありません。有志の制作参加構想は、ソースコード全体の公開やオープンソース化を意味しません。

※本内容は将来の研究・開発構想です。現時点で実装済みの機能、同時接続人数、性能、提供時期を保証するものではありません。
