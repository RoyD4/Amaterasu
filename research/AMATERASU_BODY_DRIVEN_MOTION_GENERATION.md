# Amaterasu Body-driven Motion Generation

**身体主導Motion生成基盤 — 研究名称候補 / Research concept**

Record date / 文書作成日：2026-12-07 JST

Status: **Research Concept / Not Implemented or Experimentally Validated**

## 日本語

「身体に動作を合わせるだけでなく、身体から動作を生み出す。」

Amaterasu Body-driven Motion Generation（ABMG、名称候補）は、アバターの身体構造、置かれた環境、達成したい目的、守るべき制約から、その身体に適した動作を探索する研究構想です。

Motionを関節角度の記録だけではなく、身体と条件に対する時間的な解として捉えます。中心仮説は「条件駆動型動作創発 / Conditional Motion Emergence」（名称候補）です。完成した動作を直接与えなくても、条件から有効な動作が得られるか、条件の違いで動作候補がどう変わるかを調べます。

主動作、追従動作、全身の補正を協調させる構成を目指します。例えば、脚の動きと腕や胴体の動きの関係も研究対象です。検証できた動作は、その身体と利用条件に結び付いた再利用可能なMotion資産として保存し、生成と通常再生を分けることを考えています。

既存Motion、Retargeting、IK、物理シミュレーションを排除しません。参照動作を使う方法と使わない方法を区別し、共存・比較を可能にします。長期的には人型だけでなく、四足、多腕、機械型、独自骨格への拡張も目指します。

身体と環境から動作を生み出す考え方には、Spacetime Constraints、受動歩行、形態計算、最適制御、物理ベースアニメーションなどの先行研究があります。本構想を世界初や完全独自の方式とは位置付けません。

**現時点は構想・研究準備の段階で、ABMGによる動作生成の実装や実証はありません。** 条件を与えれば必ず解が存在する、ただ一つの動作へ収束する、自然な人体動作と一致する、すべての身体で成立するとは主張しません。複数の候補、成立しない条件、探索で見つからない場合も区別して検討します。

ABMGの完成を初回Avatar Room公開の必須条件にはしません。既存研究や検証済みMotionを維持し、正式製品への採用・性能・提供時期は別の判断と検証を必要とします。

## English

Amaterasu Body-driven Motion Generation (ABMG; proposed name) explores how an avatar's body, environment, objectives, and constraints could lead to suitable motion, alongside adapting existing motion to a body.

Motion is considered a time-dependent solution to bodily and environmental conditions rather than only a recorded sequence of joint angles. The central hypothesis, provisionally called **Conditional Motion Emergence**, asks whether valid motion can be discovered without directly supplying a completed motion, and how different conditions affect the resulting candidates.

The concept includes coordination between primary, secondary, and corrective motion. Validated results could become reusable motion assets tied to the body and conditions for which they were checked, separating generation from ordinary playback. Existing motion, retargeting, inverse kinematics, references, and physics simulation remain complementary approaches. Non-humanoid and custom skeletons are long-term research directions.

Related ideas have substantial prior work in spacetime constraints, passive walking, morphological computation, optimal control, and physics-based animation. This concept does not claim to be a first or wholly original method.

**ABMG is a research concept, not an implemented or experimentally validated system.** Feasibility, numerical discovery, uniqueness, visual naturalness, and agreement with human movement are different questions. No universal convergence, arbitrary-body compatibility, performance, or delivery date is promised. Completion is not a prerequisite for the first Avatar Room release.

## Related research and existing work

- [Spacetime constraints — Witkin and Kass](https://doi.org/10.1145/378456.378507)
- [Passive Dynamic Walking — McGeer](https://doi.org/10.1177/027836499000900206)
- [Quantifying Morphological Computation — Zahedi and Ay](https://www.mdpi.com/1099-4300/15/5/1887)
- [OpenSim Moco — musculoskeletal optimal control](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008493)
- [Amaterasu Neuromuscular Architecture](AMATERASU_NEUROMUSCULAR_ARCHITECTURE_CONCEPT.md) — a separate existing research concept; ABMG does not replace or certify it.
- [Universal Spatial Compatibility](AMATERASU_UNIVERSAL_SPATIAL_COMPATIBILITY_CONCEPT.md)
