# AMATERASU — Adaptive Generative Geometry Architecture (AGGA)

AGGA：研究名称候補 / proposed research name

Record date / 作成日: 2026-12-31 JST  
Research Status: Concept / Research Proposal  
Implementation Status: Not Started

## 日本語

Amaterasuでは、Geometryの生成方法を特定の技術に固定せず、将来の新しい形状生成・描写・演算方式を取り入れられる基盤を構想しています。

基本となるのは、形状の生成条件を記録するRecipe、部品や線・面の意味を示すID、素材情報及び接続関係を、特定の頂点番号やMesh構成から分離する考え方です。

- **Exchangeable Geometry Architecture**：生成方式を版管理し、既存のデザインや接続情報を維持しながら、異なる生成方式を利用できる構造を目指します。
- **Semantic Line-Guided Geometry**：部品の輪郭、接続線、支持線などの意味を利用し、面の分割方向・密度・形状を目的に応じて調整する方式を検討します。
- **Weave-Aware Geometry**：衣装形状と繊維・糸・織り・編みの構造を分けて管理し、布目、表面の質感、方向別の変形特性及び必要なGeometry密度に反映する方式を検討します。

衣装全体のGeometry、織り・編み構造、糸・繊維の構造を異なる詳細度で管理し、演算用の形状と描写用の形状も用途に応じて分離できる設計を目指します。詳細な繊維Geometryを常に生成することは前提としません。

この思想は衣装だけでなく、人体、髪、Object、建築、World等への応用も想定しています。既存データとの互換性、再生成、接続の整合性、安全性を維持しながら、利用環境と技術の進歩に応じて品質を発展させることが目標です。

### Weave-Structured Geometry — 織編構造型Geometry（WSG、仮称）

Weave-Aware Geometryを具体化する候補として、糸の方向、交差、ループ、繰り返し構造をGeometry生成の入力とし、その構造に対応する生地特性を組み合わせるWSGを構想しています。同じ糸で織り方・編み方を変える場合と、同じ構造で糸素材を変える場合を区別します。方向別の物理特性は推定を検討し、測定値が利用できる場合はその測定根拠を重視します。推定値・実測値・未定値は区別します。

既述の衣装全体・織編構造・糸の詳細という階層を利用し、必要な場所だけ詳細化する方針です。型紙と立体の対応、材料方向、Recipe、意味ID、部品の独立性を保ち、AFMFの糸・素材研究、AGPFの衣装部品生成・接続研究との将来連携を検討します。既存研究を吸収・置換するものではありません。

Meshの辺方向を変えるだけで実物同等の物理特性が得られるとは扱いません。物理的妥当性、異なる生成方式や品質間の互換性、性能は未検証です。

### Adaptive Skin Geometry — 個体適応型皮膚Geometry（ASG、仮称）

Amaterasuでは、個体の身体構造や体型に応じて皮膚のGeometryを生成し、外見を調整しやすくする方式を構想しています。

骨格、筋肉、脂肪、皮膚などの構造を分離し、身長、身体比率、部位ごとの形状に応じて、皮膚の曲面、面の方向、密度などを選択できる生成基盤を目指します。身体構造の変更、皮膚外形の調整、肌色や質感等の表面表現を分け、不必要な全体再生成を避けることを検討しています。

顔、関節、身体の特徴的な曲面などの意味を利用し、必要な領域に詳細なGeometryを配置する考え方も含みます。演算用と描写用の形状を分け、利用環境や技術の進歩に応じて品質を段階的に向上させることを想定しています。

身体Recipeや部位の意味ID、外見設定、接続に必要な情報を特定のMesh構造から分離し、将来のGeometry生成方式の変更に対応できることが目標です。衣装や髪、動作、保存復元との連携を考慮します。

本構想はAGGAにおける人体向け生成方式の候補であり、完成した実装、物理的又は医学的妥当性、性能、互換性、新規性、特許取得又は第三者権利の非侵害を主張するものではありません。

本資料は将来の研究構想を記録するものであり、完成した実装、性能保証、特許取得、新規性又は第三者権利の非侵害を主張するものではありません。

AMATERASU — Roy App Works

## English

Amaterasu explores a geometry architecture designed to accommodate future generation, rendering, and computational methods rather than relying on a single fixed geometry technique.

The concept separates recipes, semantic identifiers, material data, and connection relationships from any particular vertex numbering or mesh representation.

- **Exchangeable Geometry Architecture:** Version and exchange generation methods while aiming to preserve existing designs and connection information.
- **Semantic Line-Guided Geometry:** Use meaningful contours, connection lines, and support lines to guide mesh orientation, density, and shape.
- **Weave-Aware Geometry:** Represent garment shape separately from fiber, yarn, weave, and knit structures, and explore their influence on material direction, surface appearance, directional deformation, and required geometric detail.

Garment-scale geometry, fabric structures, and yarn or fiber structures may be represented at different levels of detail. Geometry used for computation may also be separated from geometry used for rendering. Explicit fiber geometry is not required at all times.

Potential applications include garments, avatars, hair, objects, architecture, and worlds. The objective is to support progressive quality improvements while preserving data compatibility, regeneration, connection integrity, and safety.

### Weave-Structured Geometry (WSG; proposed name)

WSG is a proposed refinement of Weave-Aware Geometry: yarn directions, interlacing, loops and repeating structures would guide geometry generation and be associated with the resulting fabric's properties. Changing the fabric structure with the same yarn is distinct from changing the yarn material within the same structure. Directional physical properties may be estimated; where measured fabric data is available, its measurement evidence takes priority. Estimated, measured and undetermined values would remain distinguishable.

The garment, fabric-structure and yarn-detail scales described above would support detail where needed. Future links with AFMF yarn/material research and AGPF garment-part generation and connection research would aim to preserve pattern-to-surface correspondence, material directions, recipes, semantic identifiers and part independence. Existing research would not be absorbed or replaced.

Changing mesh-edge orientation alone is not assumed to reproduce real fabric behavior. Physical validity, compatibility across generation methods or quality levels, and performance remain unverified.

### Adaptive Skin Geometry (ASG; proposed name)

Amaterasu explores an approach to generating skin geometry adapted to an individual's body structure and proportions, with the aim of supporting flexible appearance adjustments.

The concept separates the skeleton, muscles, fat, and skin, and explores generating skin surfaces with geometry orientation, density, and curvature suited to individual body dimensions and regions. Changes to body structure, skin shape, and surface appearance, including skin tone and texture, may be managed separately to avoid unnecessary regeneration of the entire body.

Semantic regions and lines, such as facial features, joints, and characteristic body contours, may guide localized geometric detail. Computational and visual geometry may be separated, supporting progressive quality improvements according to available hardware and future generation techniques.

The goal is to separate body recipes, semantic identifiers, appearance settings, and connection information from any particular mesh representation, while considering compatibility with clothing, hair, motion, and saved data.

ASG is a proposed human-body application of AGGA. This document records a future research concept and does not claim completed implementation, physical or medical validity, guaranteed performance or compatibility, novelty, patent status, or non-infringement of third-party rights.

This publication records a future research concept. It does not claim completed implementation, guaranteed performance, patent status, novelty, or non-infringement of third-party rights.

AMATERASU — Roy App Works

## 関連する公開研究 / Related public concepts

- [Garment Plastic-model & Ring Surface Attachment](AMATERASU_GARMENT_PLASTIC_MODEL_CONCEPT.md)
- [Design-Driven Functional Garment Generation](AMATERASU_DESIGN_DRIVEN_FUNCTIONAL_GARMENT_CONCEPT.md)
- [Universal Spatial Compatibility](AMATERASU_UNIVERSAL_SPATIAL_COMPATIBILITY_CONCEPT.md)

---

## ACG — 日付付き追補 / Dated addendum

追補作成日時 / Addendum prepared: 2026-12-31 15:08 JST  
Research Status: Concept / Research Proposal  
Implementation Status: Not Started

以下は初回AGGA・WSG・ASG本文への追加構想です。 / The following is a later concept addendum to the initial AGGA, WSG and ASG text.

### 日本語

#### AMATERASU — Adaptive Connection Geometry（ACG、仮称）
##### 適応型接続Geometry・接続特性管理

Amaterasuでは、異なる構造や素材特性を持つGeometryを接続する際に、接続部分自体にも独立した特性を設定できる方式を構想しています。

接続を単なる形状の位置合わせではなく、部品間の意味的な対応関係と接続固有の性質を持つ構造として管理することを目指します。接続強度、伸縮、曲げ、可動範囲等を将来の特性候補とし、両側の部品や素材の情報は独立して保持します。

固定型、弾性型、可動型に加え、接続領域内で性質を段階的に変化させる方式も検討します。接続を点、線、面又は有限幅領域として扱い、対応や拘束のみで表現する場合と、必要な局所Geometryを生成する場合を区別する構想です。

本構想はAGGAの発展候補であり、WSG、ASG及び既存の衣装・人体等の研究との将来的な連携を想定しています。衣装、人体、髪、Object、建築等への応用を検討しながら、部品の独立性、Recipe、意味ID、生成方式の交換及び保存復元との整合を目指します。

本資料は将来の研究構想です。実装、物理的・医学的・構造的妥当性、接続強度、性能、互換性、新規性、特許取得又は第三者権利の非侵害を認定するものではありません。

AMATERASU — Roy App Works

### English

#### AMATERASU — Adaptive Connection Geometry (ACG; proposed name)

Amaterasu explores an approach in which connections between geometries with different structures or material properties can have their own independently defined characteristics.

A connection would be represented not merely as geometric alignment, but as a relationship with semantic correspondences and connection-specific properties. Candidate properties include connection strength, extensibility, bending behavior, and permitted motion, while the connected parts retain their independent geometry and material information.

The concept considers fixed, elastic, movable, and graded-transition connections. Connections may be represented at points, lines, surfaces, or finite-width regions, distinguishing correspondence- or constraint-based representations from locally generated connection geometry where needed.

ACG is a proposed extension of AGGA, intended to explore future integration with WSG, ASG, and existing garment and body research. Potential applications include garments, avatars, hair, objects, and architecture. The goal is to preserve part independence, recipes, semantic identifiers, and compatibility with exchangeable generation methods and saved data.

This document records a future research concept. It does not claim completed implementation, validated physical, medical, or structural behavior, connection strength, guaranteed performance or compatibility, novelty, patent status, or non-infringement of third-party rights.

AMATERASU — Roy App Works
