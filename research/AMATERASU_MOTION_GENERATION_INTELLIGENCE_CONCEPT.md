# Amaterasu Motion Generation Intelligence

**関節起点型モーション生成知能基盤 — 名称候補 / Proposed research name**

Record date / 文書作成日：2026-12-08 JST

Research Status: **Concept / Proposed**  
Implementation Status: **Not Implemented**

## 日本語

Amaterasu Motion Generation Intelligence（AMGI、名称候補）は、関節の動作特性、関節間の連動、身体構造、環境との関係を学び、目的に応じた動作生成を目指す将来研究です。中心思想を **Joint First Intelligence（関節起点型知能）** と呼びます。関節からの学習と完成モーションからの学習を、相互補完するものとして検討します。

独立した関連研究として、Amaterasu Motion Trace Foundation（AMTF、名称候補）を構想しています。動画の前面に透明な編集レイヤーを置き、ドットで関節、棒で骨、円で頭部などを表す仕組みです。利用者による骨格作成、自動追尾、コマ送り、手動修正を研究し、動画と骨格データを独立して保存することを目指します。AMTFはAMGIに学習候補データを提供する構想であり、追尾結果がそのまま正しい教師データになるとは扱いません。

大量の2D骨格情報と信頼できる3D情報を組み合わせ、複数方向の観測、時系列、仮想3D骨格の投影や仮想空間での実験を利用する可能性を検討します。**観測値・推定値・補間値・手動修正値は区別します。** 2Dデータ量だけで正確な3D復元が保証されるとは主張しません。

学習は、単一関節の **Joint Learning**、関節間の **Joint Coordination**、全身の **Body Coordination**、目的に応じた **Intent Control** の4階層を候補とします。関節の種類、回転軸、可動域、動きの速さ、骨の長さ、接地やバランスなどと、身体全体の動作との関係を研究します。動画から直接分からない力・負荷・筋肉特性を、観測済みの値とは扱いません。

固定された人体骨格への依存を避けながら、対象の身体構造を考慮する方針です。身体比率の違い、手指・足指・脊椎などの微細関節、多腕・多脚、動物、非人型、機械、可動Objectへの対応は長期目標です。AIモデルや学習方式は固定せず、初期研究はローカル環境を優先します。

姿勢推定、2Dからの3D姿勢推定、データを用いた物理ベースの身体制御には既存研究があります。本構想を世界初、独自性が確立した方式、実証済みの技術とは位置付けません。既存MotionやAmaterasuのABMG・ANMA等と補完的に連携する可能性を検討し、これらを置き換えたり、統合済みと主張したりしません。

**AMGI・AMTFは構想段階であり、実装、AI学習、動作生成実験、製品統合は行っていません。** 未知の身体への適応、追尾や3D推定の正確さ、性能、提供時期は保証しません。データ利用は権利・プライバシー・本人の同意の確認を前提とします。Home World初回リリースの条件には追加しません。

## English

Amaterasu Motion Generation Intelligence (AMGI; proposed name) is a future research concept for learning joint behavior, relationships between joints, body structure, and interaction with the environment to generate goal-directed motion. Its guiding idea is **Joint First Intelligence**. Joint-level learning and learning from complete motions are considered complementary approaches.

Amaterasu Motion Trace Foundation (AMTF; proposed name) is conceived as a separate related foundation. A transparent editing layer over video would represent joints with dots, bones with bars, and features such as the head with circles. Research would explore user-defined skeletons, automatic tracking, frame stepping, manual corrections, and independent storage of video and skeletal data. AMTF could provide candidate learning data to AMGI; tracking results would not automatically become correct training labels.

The concept combines abundant 2D skeletal information with reliable 3D information, considering multiple views, temporal information, projections of virtual 3D skeletons, and experiments in virtual environments. **Observations, estimates, interpolations, and manual corrections would be distinguished.** More 2D data alone does not guarantee accurate 3D reconstruction.

Four candidate levels are **Joint Learning**, **Joint Coordination**, **Body Coordination**, and **Intent Control**. Research would relate joint types, rotation axes, ranges of motion, motion speeds, bone lengths, contact, and balance to whole-body movement. Forces, loads, and muscle properties that cannot be directly observed in video would not be treated as measured facts.

The aim is to avoid dependence on a fixed human skeleton while remaining aware of each body's structure. Different proportions, fine joints in fingers, toes and the spine, multiple limbs, animals, non-humanoid bodies, machines, and articulated objects are long-term directions. No AI model or learning method is selected, and initial research would prioritize local environments.

Pose estimation, 2D-to-3D pose estimation, and data-driven physics-based body control are established research areas. No claim of a first, established originality, or demonstrated technology is made. Potential complementary relationships with existing motion and Amaterasu concepts such as ABMG and ANMA do not imply replacement or completed integration.

**AMGI and AMTF are concepts: no implementation, AI training, motion-generation experiments, or product integration have been performed.** Adaptation to unseen bodies, tracking or 3D accuracy, performance, and delivery dates are not guaranteed. Data use would require consideration of rights, privacy, and the consent of the people involved. These concepts are not prerequisites for the first Home World release.

## Related research

- [Realtime Multi-Person 2D Pose Estimation using Part Affinity Fields — Cao et al., CVPR 2017](https://arxiv.org/abs/1611.08050)
- [3D human pose estimation in video with temporal convolutions and semi-supervised training — Pavllo et al., CVPR 2019](https://arxiv.org/abs/1811.11742)
- [DeepMimic — example-guided physics-based character skills, Peng et al., SIGGRAPH 2018](https://xbpeng.github.io/projects/DeepMimic/index.html)
- [Amaterasu Body-driven Motion Generation](AMATERASU_BODY_DRIVEN_MOTION_GENERATION.md)
- [Amaterasu Neuromuscular Architecture](AMATERASU_NEUROMUSCULAR_ARCHITECTURE_CONCEPT.md)
