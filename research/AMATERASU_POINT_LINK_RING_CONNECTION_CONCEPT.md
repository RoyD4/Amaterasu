# Amaterasu — Adaptive Point-Link Geometry (APLG) and Adaptive Ring Connection Zone (ARCZ): Research Concepts

Record date / 構想記録作成日: 2027-01-02 JST  
Research Status: Concept / Proposed  
Implementation Status: Not Started

## 日本語

Amaterasuでは、点と短い接続線に位置・素材・意味および変形特性を持たせ、必要に応じて面を生成・保持するAdaptive Point-Link Geometry（APLG：適応型点・線Geometry）を研究構想として検討しています。型紙やRecipeなどの原本を保ち、既存Mesh方式と併存・交換できる構成と、演算用Geometryと描写用Geometryの詳細度を独立に扱う可能性を研究します。点・線だけですべての面機能を代替するという主張ではありません。

衣装への応用候補であるAdaptive Ring Connection Zone（ARCZ：適応型輪状接続領域）は、襟ぐり・袖ぐり・腰回り等の意味的な輪状境界を点と線で表し、必要に応じて、間隔を持つ複数の輪とその間の接続から有限幅の領域を構成する構想です。接合部から周囲の布への特性遷移や面Meshとの複合利用を検討します。縫合輪・人体への支持輪・自由開口輪を区別し、一律に人体へ固定しません。既存AGPFの輪状面・補強構想を置き換えず、その接続表現を検討する追補です。

質点ばね、PBD/XPBD、糸・布・弾性棒、形状変形の既存研究と重なる部分があります。部品接続、変形、描写、計算負荷を今後比較する構想であり、幅・輪数・密度・物性・対応方法は未決定です。交差抑制、自然な変形、接合の安定、負荷低減は研究目的であって実測成果ではありません。新規性、非侵害、性能、物理的妥当性、特許取得および公開による権利保護は確立・保証されていません。初回製品リリースの追加条件とはしません。

## English

Amaterasu is exploring Adaptive Point-Link Geometry (APLG), a research concept in which points and short connecting links carry geometric, material, semantic, and deformation-related information, with surfaces generated or maintained when needed. It considers retaining original patterns and recipes, coexistence and interchangeability with existing mesh methods, and potentially independent levels of computational and visual detail. It does not claim that points and links replace all surface functions.

Adaptive Ring Connection Zone (ARCZ) is a proposed garment application representing semantic ring-shaped boundaries, such as necklines, armholes, and waist regions, using points and links. Where appropriate, multiple spaced rings and their connections may form a finite-width region. Gradual property transitions into surrounding fabric and hybrid use with surface meshes would be studied. Sewn connections, body-support rings, and free openings have distinct roles; they would not all be fixed to the body. This is an extension exploring connection representation, not a replacement for AGPF's existing ring-surface and reinforcement concepts.

The ideas overlap with prior work on mass-spring models, PBD/XPBD, yarns, cloth, elastic rods, and shape deformation. Future comparisons would examine connectivity, deformation, rendering, and computational cost; widths, ring counts, densities, material properties, and correspondence methods remain undecided. Reduced intersections, natural deformation, stable joins, and lower cost are research objectives, not measured results. Novelty, non-infringement, performance, physical validity, patentability, and legal protection through publication are neither established nor guaranteed. These concepts are not additional prerequisites for the initial product release.

## 関連公開構想 / Related public concepts

- [AGGA / WSG / ASG / ACG](AMATERASU_ADAPTIVE_GENERATIVE_GEOMETRY_CONCEPT.md)
- [AGPF — Garment Plastic-model & Ring Surface Attachment](AMATERASU_GARMENT_PLASTIC_MODEL_CONCEPT.md)

## 関連研究 / Selected related work

- [Xavier Provot — Deformation constraints in a mass-spring model to describe rigid cloth behaviour (1995)](https://graphicsinterface.org/proceedings/gi1995/gi1995-17/)
- [Matthias Müller et al. — Position Based Dynamics (VRIPHYS 2006 version; journal version 2007)](https://matthias-research.github.io/pages/publications/posBasedDyn.pdf)
- [Miles Macklin et al. — XPBD: Position-Based Simulation of Compliant Constrained Dynamics (2016)](https://matthias-research.github.io/pages/publications/XPBD.pdf)
- [Miklós Bergou et al. — Discrete Elastic Rods (2008)](https://www.cs.columbia.edu/cg/rods/)
- [Jonathan Kaldor et al. — Simulating Knitted Cloth at the Yarn Level (2008)](https://www.cs.cornell.edu/~srm/publications/SG08-knit.html)
- [Robert W. Sumner et al. — Embedded Deformation for Shape Manipulation (2007)](https://people.inf.ethz.ch/sumnerb/research/embdef/Sumner2007EDF.pdf)

These references provide context, not validation of APLG or ARCZ. / 参考文献は背景であり、APLG／ARCZの検証結果ではありません。
