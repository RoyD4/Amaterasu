# Amaterasu Neuromuscular Architecture (ANMA)

**神経・筋肉・骨格連動型運動基盤（研究構想）**

Toward Motion That Knows the Difference Between Tension and Relaxation

Record date: 2026-12-04 (JST), including the Video-to-Neuromuscular Motion Conversion addendum / Research body: Roy App Works

Related: [Amaterasu Shared Arena Concept (ASAC)](AMATERASU_SHARED_ARENA_CONCEPT.md) / [Amaterasu Living Dungeon Concept (ALDC)](AMATERASU_LIVING_DUNGEON_CONCEPT.md) / Official site: [Amaterasu research page — ANMA](https://roy-app-works.netlify.app/research/amaterasu/#anma)

## 1. Research Status

- Status: **Research Concept**
- Implementation: **Not Implemented** (no model, experiment or source code has been started)
- Verification: **Not Verified** (no accuracy, naturalness or performance result exists)
- Development start: Undetermined
- Release Date: **Undetermined**

This document describes a long-term research concept. It does not represent implemented functionality, and it makes no claim about medical accuracy, simulation fidelity, performance, or a release date. "ANMA" is a provisional research name, not a registered product or feature name.

## 2. Research Overview

Most avatar motion today is described kinematically: which joint rotates, in which direction, by how much, and when. Amaterasu Neuromuscular Architecture (ANMA) is a research concept for adding a second, complementary description inspired by how the human body actually produces movement: neural commands, muscle activation, contraction and relaxation, and the resulting joint motion and body response.

The central idea is to relate a joint's direction and target angle to the activity of the muscles acting on it, while keeping these as **separate pieces of information**. The same elbow angle can be held loosely or with strong co-contraction; a relaxed arm and a braced arm respond differently to an external push. A purely angle-based description cannot tell these states apart.

## 3. Motivation

- **Expressiveness:** distinguish tension, relaxation, effort and fatigue even when joint angles are similar.
- **Physical response:** allow the same pose to react differently to external forces depending on how "active" the body is.
- **Coexistence:** add this layer alongside existing kinematic motion rather than replacing it.
- **Lightweight design:** aim for a level of detail suitable for real-time avatars, not for clinical or medical simulation.
- **Creation:** in the long term, give users new ways to author and adjust motion.

Reproducing the human nervous system in medical detail is explicitly **not** an initial goal.

## 4. Background and Related Research

Muscle-driven and neuromuscular simulation is a long-established field. ANMA builds on this body of work and does not claim to be the first muscle or neuromuscular simulation.

- **Hill-type muscle models.** A. V. Hill's work on muscle mechanics (1938) and later reviews such as Zajac (1989) underlie the widely used "Hill-type" muscle model, which represents a muscle with contractile and elastic elements and treats activation and contraction dynamics separately.
- **OpenSim.** An open-source platform for building musculoskeletal models and creating dynamic simulations of movement (Delp et al., 2007; Seth et al., 2018).
- **Computed Muscle Control (CMC).** A method that computes muscle excitations which drive a musculoskeletal model to track desired kinematics (Thelen, Anderson & Delp, 2003).
- **Musculotendon model comparisons.** Studies of the speed and accuracy trade-offs between muscle model formulations (e.g. Millard et al., 2013).
- **MyoSuite.** A suite of musculoskeletal models and tasks in the MuJoCo physics engine for learning motor control, including contact-rich hand manipulation (Caggiano et al., 2022).
- **Muscle-driven character animation.** Computer graphics research on muscle-based locomotion (Geijtenbeek et al., 2013), musculotendon simulation for hand animation (Sueda et al., 2008), and full-body muscle-actuated human simulation and control (Lee et al., 2019).

**What ANMA adds is not a new muscle model.** The research questions specific to Amaterasu are:

- how to keep a neuromuscular layer **lightweight** enough for everyday avatars;
- how to make it **coexist with existing kinematic motion** and saved motion data without breaking compatibility;
- how to apply it across **multiple avatar styles** (realistic and stylised);
- how it can support future **shared spaces** and **user motion creation**.

## 5. Conceptual Architecture

The concept is organised as a chain of logical responsibilities:

```text
Neural Excitation        (the command: "how strongly is this muscle being told to act?")
        ↓
Muscle Activation        (the muscle's internal state of activity, which follows the command over time)
        ↓
Muscle Contraction / Force
        ↓
Joint Motion / Physical Response
        ↓
Body Deformation
        ↓
Avatar Presentation
```

Each step describes a **responsibility**, not a separate software component that must be built. In the real body, sensory feedback, reflexes, tendons, interaction between many muscles and external forces all take part; a single excitation value does not uniquely determine a joint angle or a muscle force, and ANMA does not assume that it does.

## 6. Neural Excitation and Muscle Activation

ANMA treats **excitation** (a command) and **activation** (the muscle's resulting state) as distinct concepts. Following established muscle modelling practice, activation responds to excitation over time rather than instantly, and both are kept separate from force, muscle length and joint angle.

The actual quantities, units, value ranges, time responses and equations are future research topics. No schema, formula or physiological constant is fixed by this concept.

## 7. Joint Targets and Physical Response

A joint target (where the joint should go) and muscle activity (how the body is working to get or stay there) are related but independent. Keeping them separate is what could allow:

- the same angle with different levels of tension;
- different reactions to an external load or impact;
- gradual relaxation, effort or tiredness that is visible in motion.

Joint limits and existing joint definitions remain the safety boundary for any motion.

## 8. Hybrid Motion Compatibility

Existing kinematic motion remains supported. ANMA envisions three approaches that can coexist:

| Approach | Describes |
|---|---|
| Kinematic Motion | joint angles, rotation direction, timing, interpolation |
| Neuromuscular Motion | neural excitation, muscle activation, contraction and relaxation, tension and physical response |
| Hybrid Motion | joint targets combined with muscle activity, physical constraints, ground contact, balance and body deformation |

ANMA does not assume the removal or full redevelopment of existing motion. How different approaches share control of the same joint, and how stability is maintained, are open research questions.

## 9. Avatar Style Compatibility

The concept is intended to apply to both realistic (Human) and stylised (Anime) avatars, and to relate muscle groups to existing body regions and joints as an extension. Existing joint and motion identifiers, avatar identity, creator rights and saved-data compatibility are to be preserved.

## 10. Future Applications

Possible long-term applications include:

- more natural idle, gesture and emotional body language;
- user motion creation and adjustment;
- sports, martial arts, dance and adventure activities in shared spaces such as those explored in ASAC and ALDC;
- handling tools and objects with believable effort.

Estimating motion from video is a possible application area, but recovering a person's actual muscle activity uniquely from video is **not** claimed.

### 10.1 Video-to-Neuromuscular Motion Conversion (provisional)

One future application under study is converting video into editable avatar motion that carries both joint movement and muscle activity.

The envisioned flow is:

```text
Video (that the user has the right to use)
        ↓
Body and joint analysis (positions, angles, directions, velocities)
        ↓
Musculoskeletal model
        ↓
Candidate muscle activity and neural excitation parameters (estimates with confidence)
        ↓
Editable avatar motion (joint information and muscle information)
```

Research directions include:

- estimating joint motion from video, and then estimating **candidate** muscle activity with a musculoskeletal model;
- keeping the confidence of each estimate and the assumptions behind it, so that uncertain parts are visible;
- letting users review and correct both joint and muscle parameters without losing the original estimates;
- transferring converted motion to avatars with different proportions, such as realistic (Human) and stylised (Anime) avatars;
- lightweight playback of converted motion, without re-analysing the video;
- keeping motion data separate from avatar originals, so that creating or playing motion does not change an avatar;
- possible future sharing of motions, only where the rights involved allow it.

Video-based estimation of movement dynamics is an active research area. For example, OpenCap estimates musculoskeletal dynamics, including muscle activations, from smartphone videos (Uhlrich et al., 2023), and Muscles in Action learns relationships between video and measured muscle activity (Chiquier & Vondrick, 2023). ANMA's focus is different: turning estimates into **editable, transferable and lightweight avatar motion**, not clinical measurement.

Important limitations:

- Many different combinations of muscle forces can produce the same movement, and how tense or relaxed a person is cannot be fully observed from motion alone. Muscle activity and neural excitation estimated from video are therefore **candidates based on assumptions**, not the person's actual values.
- Video quality, viewpoint, occlusion and fast movement limit the accuracy of joint estimation.
- Only video that the user has the right to use would be considered. The consent and privacy of people who appear in a video, the protection of minors, and the rights of others (including bystanders) must be respected. Source video is not intended to be included in shared motion data.

## 11. Research Stages

These are candidate stages for organising research, not formal development phases.

| Stage | Focus |
|---|---|
| Concept | Record the research idea, its relation to existing research, and how it could connect to future design (this document) |
| Stage 1 | A simplified elbow model inspired by antagonistic muscle pairs (e.g. biceps and triceps): relation between command, activation and joint direction |
| Stage 2 | Shoulder, arm, neck and spine; interaction between multiple joints and muscle groups |
| Stage 3 | Full body: pelvis, legs, ground contact, balance and external forces |
| Stage 4 | Neural commands, sensory feedback, reflexes, fatigue and load response |
| Stage 5 | User motion creation, motion estimation from video (including Video-to-Neuromuscular Motion Conversion), and joint editing |
| Stage 6 | Applications in Amaterasu's physical spaces: sports, martial arts, dance, adventure and tool use |

Only the Concept stage has been carried out.

## 12. Limitations

- ANMA is not a medical, clinical or anatomical simulation and must not be used for health, injury or treatment decisions.
- Real neuromuscular control involves feedback, reflexes, tendons and many interacting muscles; any Amaterasu model will be a simplification.
- Video or kinematics cannot uniquely determine real muscle activity or neural excitation; estimates from video depend on assumptions and must be presented as candidates with confidence.
- Performance, stability, naturalness and storage cost are unknown until research is carried out.
- Existing research tools mentioned above are cited as background; ANMA is not affiliated with them.

## 13. Current Research Status

As of 2026-12-04, ANMA exists as a research concept only. No muscle or neural model, experiment, data format or source code has been created. ANMA is not a prerequisite for other Amaterasu development; existing and near-term avatar features use conventional motion.

## 14. Japanese Summary（日本語要約）

ANMA（Amaterasu Neuromuscular Architecture、仮称）は、従来の関節角度中心のMotionに加え、人体の神経指令・筋肉の活動・収縮と弛緩・関節運動・身体の応答を参考にした運動表現を研究する長期構想です。

- 関節の向き・目標角度と、筋肉への刺激・活動度を関連づけつつ、別の情報として扱うことで、同じ角度でも「力み」「脱力」「外力への応答」の違いを表現できる可能性を研究します。
- 刺激（指令）と筋活動（状態）を同一視せず、時間的に追従する別の概念として扱います。具体的な単位・数値範囲・演算式は今後の研究対象で、今回は確定しません。
- 既存のKinematic Motionを廃止せず、Neuromuscular Motion・Hybrid Motionと共存させる構成を検討します。
- Human・Animeの両方のAvatar Styleへの応用、Motion制作、スポーツ・格闘技・ダンス・冒険への応用を将来の可能性として研究します。
- 筋骨格シミュレーションは既存の研究分野（Hill型筋モデル、OpenSim、Computed Muscle Control、MyoSuite、筋駆動のキャラクターアニメーション等）であり、ANMAは世界初の手法を主張しません。Amaterasu固有の課題は、軽量性、既存Motionとの互換性、複数のAvatar Styleへの適用、将来の空間とMotion制作への応用です。
- 医学的な完全再現は目標とせず、映像から実際の筋活動を一意に復元できるとは主張しません。
- 将来の応用研究として、Video-to-Neuromuscular Motion Conversion（仮称）を構想しています。利用権のある動画から関節の運動を推定し、筋骨格モデルを用いて筋肉の活動度・神経刺激の**候補**を推定して、信頼度付きの編集可能なAvatar Motionへ変換するものです。関節と筋肉の情報の手動補正、Human・Animeなど異なるAvatarへの転送、軽量な再生、Avatar原本とMotionデータの分離、権利が許す範囲での将来のMotion共有を研究候補とします。動画から実際の神経刺激や筋活動を一意に特定できるとは主張しません。元の動画の利用権、撮影された人物の同意・プライバシー、未成年者の保護を前提とします。
- 現在は研究構想のみで、実装・実験・検証は行っていません。ANMAは他のAmaterasuの開発の前提条件ではなく、既存・近い将来のAvatarの機能は従来のMotion方式を使います。

## 15. References

Bibliographic details were checked on 2026-12-04 (JST) against publisher, index or project pages.

1. A. V. Hill. "The heat of shortening and the dynamic constants of muscle." *Proceedings of the Royal Society B*, 126(843), 136–195, 1938. https://doi.org/10.1098/rspb.1938.0050
2. F. E. Zajac. "Muscle and tendon: properties, models, scaling, and application to biomechanics and motor control." *Critical Reviews in Biomedical Engineering*, 17(4), 359–411, 1989.
3. S. L. Delp, F. C. Anderson, A. S. Arnold, P. Loan, A. Habib, C. T. John, E. Guendelman, D. G. Thelen. "OpenSim: Open-source software to create and analyze dynamic simulations of movement." *IEEE Transactions on Biomedical Engineering*, 54(11), 2007. https://doi.org/10.1109/TBME.2007.901024
4. A. Seth et al. "OpenSim: Simulating musculoskeletal dynamics and neuromuscular control to study human and animal movement." *PLoS Computational Biology*, 2018. https://doi.org/10.1371/journal.pcbi.1006223
5. D. G. Thelen, F. C. Anderson, S. L. Delp. "Generating dynamic simulations of movement using computed muscle control." *Journal of Biomechanics*, 36(3), 321–328, 2003. https://doi.org/10.1016/S0021-9290(02)00432-3
6. D. G. Thelen. "Adjustment of muscle mechanics model parameters to simulate dynamic contractions in older adults." *Journal of Biomechanical Engineering*, 125(1), 70–77, 2003.
7. M. Millard, T. Uchida, A. Seth, S. L. Delp. "Flexing computational muscle: modeling and simulation of musculotendon dynamics." *Journal of Biomechanical Engineering*, 135(2), 2013.
8. V. Caggiano, H. Wang, G. Durandau, M. Sartori, V. Kumar. "MyoSuite: A contact-rich simulation suite for musculoskeletal motor control." *Proceedings of the 4th Annual Learning for Dynamics and Control Conference*, PMLR 168, 2022. https://proceedings.mlr.press/v168/caggiano22a.html
9. S. Sueda, A. Kaufman, D. K. Pai. "Musculotendon simulation for hand animation." *ACM Transactions on Graphics*, 27(3), 2008 (SIGGRAPH 2008). https://doi.org/10.1145/1360612.1360682
10. T. Geijtenbeek, M. van de Panne, A. F. van der Stappen. "Flexible muscle-based locomotion for bipedal creatures." *ACM Transactions on Graphics*, 32(6), 2013 (SIGGRAPH Asia 2013). https://doi.org/10.1145/2508363.2508399
11. S. Lee, M. Park, K. Lee, J. Lee. "Scalable muscle-actuated human simulation and control." *ACM Transactions on Graphics*, 38, Article 73, 2019 (SIGGRAPH 2019). https://doi.org/10.1145/3306346.3322972
12. S. D. Uhlrich, A. Falisse, Ł. Kidziński, J. Muccini, M. Ko, A. S. Chaudhari, J. L. Hicks, S. L. Delp. "OpenCap: Human movement dynamics from smartphone videos." *PLOS Computational Biology*, 19(10), e1011462, 2023. https://doi.org/10.1371/journal.pcbi.1011462
13. M. Chiquier, C. Vondrick. "Muscles in Action." *Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV)*, 2023. https://doi.org/10.1109/ICCV51070.2023.02019
14. Z. Cao, G. Hidalgo, T. Simon, S.-E. Wei, Y. Sheikh. "OpenPose: Realtime multi-person 2D pose estimation using Part Affinity Fields." arXiv:1812.08008, 2018. https://arxiv.org/abs/1812.08008
15. A. Kanazawa, M. J. Black, D. W. Jacobs, J. Malik. "End-to-end recovery of human shape and pose." *CVPR*, 2018. https://arxiv.org/abs/1712.06584
16. X. B. Peng, A. Kanazawa, J. Malik, P. Abbeel, S. Levine. "SFV: Reinforcement learning of physical skills from videos." *ACM Transactions on Graphics*, 37(6), Article 178, 2018. https://doi.org/10.1145/3272127.3275014
17. R. D. Crowninshield, R. A. Brand. "A physiologically based criterion of muscle force prediction in locomotion." *Journal of Biomechanics*, 14(11), 793–801, 1981. https://doi.org/10.1016/0021-9290(81)90035-X
18. J. L. Hicks, T. K. Uchida, A. Seth, A. Rajagopal, S. L. Delp. "Is my model good enough? Best practices for verification and validation of musculoskeletal models and simulations of movement." *Journal of Biomechanical Engineering*, 137(2), 020905, 2015. https://doi.org/10.1115/1.4029304

This concept does **not** grant reuse rights to third parties. The existing copyright and license policy of this repository is not changed by this document.
