# Amaterasu Shared Arena Concept (ASAC)

**Amaterasu 共有アリーナ構想**

Shared Worlds That Grow with Their Users

Record date: 2026-11-28 (JST) / Research body: Roy App Works

Related: [Amaterasu Attraction World (AAW)](AMATERASU_ATTRACTION_WORLD_FUTURE_CONCEPT.md) / Official site: [Amaterasu research page — ASAC](https://roy-app-works.netlify.app/research/amaterasu/#asac)

## 1. Research Status

- Status: **Research Concept / Future Development Concept**
- Implementation: **Not Implemented** (implementation has not started)
- Development start: Undetermined
- Release Date: **Undetermined**

This document describes a future research and development concept. It does not represent currently implemented functionality, and it does not guarantee a release date, a development start date, a number of simultaneous users, or any level of performance.

## 2. Purpose

ASAC is an additional research candidate within the existing Amaterasu Attraction World (AAW) concept.

Amaterasu aims to provide not only personal worlds, but also shared environments where multiple users can gather and experience activities together. ASAC explores how such shared environments could be built step by step, starting from small, manageable spaces.

The purpose of this concept is not limited to creating a single game. It is to study a shared foundation on which many kinds of shared experiences could eventually be built, including by independent developers and creators.

## 3. Shared Arena Concept

In the future, multiple users may be able to join the same Amaterasu 3D space over the internet.

In the initial stage, the concept does not envision a large-scale shared world. Instead, it envisions technical demonstrations using small-scale shared spaces that can be managed and evaluated.

The shared arena does not abolish, merge with, or replace the existing Home World. Home World and shared attraction spaces are treated as separate worlds with independent roles.

## 4. Participant and Spectator Separation

The concept studies a logical separation of roles inside a shared space.

**Participants**

- Active control
- Taking part in the game or activity
- Attraction-specific processing

**Spectators**

- Viewing the shared experience
- Watching matches or events
- Candidate features such as spectator camera control

Spectators would not necessarily require the same game computation or permissions as active participants.

This role separation is not limited to fighting games. It is intended as a general concept that could apply to many kinds of future shared experiences.

## 5. Fighting Tournament as a Demonstration Candidate

As one potential early technical demonstration, the concept envisions a small-scale shared arena where active participants and spectators coexist.

For example, a fighting game tournament could allow participating users to compete while others watch the matches from within the same virtual space. Envisioned experiences include:

- Users entering the shared arena
- Users who wish to compete joining as participants
- Other users watching as spectators
- Spectators viewing matches from within the same 3D space
- Sharing match progress and results
- Holding tournament-style events

The fighting game is only a technical demonstration candidate. It is not intended to be a main Amaterasu product. No commitment is made regarding development start, feature implementation, release timing, or the number of simultaneous users.

## 6. Efficient Shared World Architecture

The following are design candidates for future study. None of them is decided.

- Distribution and reuse of static spaces, images, and 3D assets
- 3D rendering on the client side
- Communication centered on necessary state information
- Separating participant and spectator processing
- Gradual expansion starting from a small-scale operating environment
- Readiness for future server distribution

No specific communication protocol, implementation method, server configuration, or performance target is defined by this document.

## 7. Community-driven Development

Amaterasu does not intend for the original developer to create every world and experience alone. In the future, Amaterasu aims to provide an environment where independent developers and creators can take part.

Examples of things that could be created:

- Fighting games
- Dungeons
- Adventures
- Racing
- Athletics
- Puzzles and mystery solving
- Exhibitions
- Social events
- Other original shared experiences

Amaterasu aims to become a foundation where worlds can evolve together with their users, rather than being created solely by the original developers.

This community participation concept does **not** mean that the Amaterasu source code as a whole will be published or made open source. The existing copyright and license policy of this repository is not changed by this document.

## 8. Future Creator Interfaces

The following are future candidates for supporting creators. **None of them is currently provided.**

- SDK
- Creation interfaces
- APIs
- Sample implementations
- Common asset specifications
- Permission management
- Compatibility specifications
- Mechanisms for safe publication and deployment

## 9. Security and Compatibility Principles

Spaces, objects, and attractions created by third parties would not be executed or deployed unconditionally.

The direction is that such content would pass through checks for safety, compatibility, and permissions before being brought into a world. Detailed internal security specifications are not published.

The concept also keeps the existing design principles of Amaterasu:

- Independence of the common foundation (Common Core)
- Modular design that keeps the common foundation separate from device-, service-, and attraction-specific parts
- OS- and device-independent design philosophy
- Non-destructive compatibility
- Independence of Home World data
- Extensibility toward a future distributed network

### Conceptual layers (explanatory only)

To study a common foundation that does not depend on any individual attraction such as a fighting game, the concept uses the following explanatory layers:

- Amaterasu Common Core
- Shared World / Attraction Infrastructure
- Participant / Spectator Roles
- Attraction-specific Rules
- Creator Interfaces

These are explanatory concept names only. They are not registered as formal Core names, Port IDs, or API contracts, and they do not define a new architecture.

## 10. Relationship with Attraction World

ASAC is an additional research candidate within the [Amaterasu Attraction World (AAW)](AMATERASU_ATTRACTION_WORLD_FUTURE_CONCEPT.md) concept. It focuses on the shared-space, participant/spectator, and community-creation aspects of Attraction World. It does not change the existing AAW concept.

## 11. Relationship with Home World

Amaterasu's first general release continues to prioritize the Home World product, centered on creating personal spaces and using avatars.

- Completion of ASAC is not a requirement for the first general release.
- ASAC is not a reason to delay Home World development.
- ASAC does not replace or merge with Home World, and Home World data remains independent.

## 12. Relationship with the Product Roadmap

The existing product stages are:

- F0: Foundation
- F1: Personal World Prototype
- F2: Home World Product
- F3: Connected Worlds
- F4: Creator Ecosystem
- F5: Public World
- F6: Spatial OS

ASAC is organized as a future technical demonstration candidate related to **F3: Connected Worlds**. The creator environment for independent developers is organized as a future concept related to **F4: Creator Ecosystem**.

This positioning does not change the formal roadmap IDs, dependencies, progress, maturity, or any existing verdicts.

## 13. Future Research Topics

- Small-scale shared space with a limited number of users
- Logical separation of participant and spectator roles
- State sharing for match progress and results
- Spectator viewing from within the same 3D space
- Reuse of static assets and client-side rendering
- Safe review, compatibility checks, and permissions for third-party content
- Gradual expansion and future server distribution

## 14. Current Limitations

- No shared-space functionality has been implemented.
- No fighting game or tournament system has been implemented.
- No SDK, API, or third-party creation feature is provided.
- Communication method, server configuration, capacity, and performance are undefined and unverified.
- No recruitment of external developers is being conducted.

## 15. Disclaimer

This is a future research and development concept. It does not represent currently implemented functionality or guarantee a release date. The concept and its contents may change through future study.

---

## 日本語要約

Amaterasuでは、ユーザーが自身の個別空間を所有するだけでなく、複数のユーザーが同じ空間に集まり、体験を共有できる環境の実現を目指しています。

その初期の技術実証候補として、参加者と観客が共存する小規模な共有アリーナを構想しています。例えば、格闘ゲームのトーナメントを開催し、希望するユーザーが対戦者として参加する一方、ほかのユーザーは観客として同じ空間から試合を観戦することができます。

この構想の目的は、単一のゲームを完成させることではありません。将来的には、有志の開発者やクリエイターがAmaterasuの共通基盤を利用し、独自のゲーム、ダンジョン、イベント、アドベンチャー、その他の共有体験を制作できる環境への発展を目指しています。小規模な共有空間から始め、技術の成熟とユーザーの参加に合わせて、段階的に世界を拡張していく方針です。

Home World優先の方針は維持し、本構想は初回一般公開の必須条件ではありません。有志開発者の参加構想は、ソースコード全体の公開やオープンソース化を意味しません。

※本内容は将来の研究・開発構想であり、現時点で実装済みの機能や提供時期を保証するものではありません。
