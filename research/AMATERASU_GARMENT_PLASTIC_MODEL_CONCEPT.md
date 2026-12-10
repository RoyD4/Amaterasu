# AGPF — Garment Plastic-model & Ring Surface Attachment

AGPF: Amaterasu Garment Plastic-model Foundation / 衣装プラモデル生成基盤（研究名称候補 / proposed research name）

Record date / 作成日: 2026-12-11 JST  
Research Status: Concept / Research Proposal  
Implementation Status: Not Started

## 日本語

「Plastic-model」はプラスチック素材ではなく、独立部品を組み立てる考え方を表します。衣装を完成Meshだけでなく、Point（基準点）、Line（境界・接続線）、Area（生地部品）、Seam（縫合関係）、Material、Constraintから生成し、その構造をRecipeとして残す構想です。

### 意味を持つ構造ID
人体と衣装を別々に識別します。人体では首・肩・上腕・手首・胸・腰・大腿・足首などの点/線/面/輪状領域に意味IDを与え、衣装では部品・縁・縫合・支持帯にIDを与えます。下の `body-neck`、`garment-neck` 等は説明用ラベルであり、正式な内部ID規格ではありません。IDは描画Meshの頂点番号と別に保ち、再Mesh化後は部品と領域への対応を再計算します。対応が不明なら古い頂点番号へ黙って結び直さず、保留して元Recipeを保持します。

### 輪状面支持と独立した輪状補強
Ring Surface Anchorは、人体の輪状領域と衣装の輪状領域を、一本の線だけでなく**幅を持つ帯状面**として対応付ける提案です。身体/衣装領域ID、基準位置・周長、帯幅、支持方向、固定強度、許容移動範囲、滑動・回転・伸縮・復元を支持条件として設定します。身体は動く支持基準を提供し、衣装全体を身体へ一律固定するものではありません。

完全固定・緩やかな固定・自由支持を比較し、初期候補は緩やかな固定です。例えば首帯の身体表面に沿う滑りと回転を指定範囲内で許し、表面から離れる量や帯の広がりには柔らかな復元を設定します。完全固定では対応基準の相対運動を止め、自由支持ではAnchorによる拘束を与えず接触等に任せます。衣装サイズ調整と、生地そのものの伸縮は別の情報です。強さ・単位・安定条件は未決で、どの方式も未検証です。

Reinforced Loopは、襟・袖口・腰・裾の局所的な引張/曲げ剛性、厚さ、摩擦、復元、減衰を周囲の生地と変える考え方です。これは支持とは独立で、支持だけ、補強だけ、両方、どちらもなしを許します。

### Tシャツ例と処理
前身頃・後身頃・左袖・右袖・襟を独立Areaとし、各部品の基準点と接続線を定め、肩・脇・袖・襟のSeam関係を記録します。組立後の `garment-neck` 帯を `body-neck` 帯へ対応付け、必要なら左右の上腕帯も対応させます。最初は首の緩やかな支持のみを試す構成も選べます。襟の補強は別の有無/物性指定です。

1. 身体の現在形状と領域の意味IDから、身体側の帯面と基準を計算する。
2. Point/Line/AreaとSeamのRecipeから衣装を組み立て、描画解像度とは独立した構造対応を作る。
3. 対応する身体帯と衣装帯を選び、支持モードと許容滑動・回転・伸縮・復元を設定する。
4. 生地単位の集約物性と、任意の輪状補強を割り当てる。素材生成は独立させ、仮のMaterial Profileでも開始できる。
5. 重力・風・身体動作・身体/外部Objectとの接触・摩擦・張力・曲げ等から、支持条件の範囲で衣装の変形を計算する。揺れ幅を固定した再生とは区別する。
6. 体型や骨格比率が変われば領域/帯面と対応を再計算し、衣装寸法調整と素材伸縮を分けて再評価する。構造ID・部品・基準形状・Seam・素材参照・身体領域参照・支持/変形条件を保存し、失敗時は元Recipeを保持する。

AFMF等の素材生成、身体生成、Dynamicsとは責務を分けます。リアルタイムで糸一本ずつを計算せず、生地の集約物性を優先する案です。身体寸法、筋肉量、脂肪量、比率変化への対応は将来目標であり、実現済みではありません。初期研究は簡易人体と仮物性で行えるようにし、既存衣装を廃止せず、初回公開の追加必須条件にしません。

## English

“Plastic-model” means assembling independent parts, not using plastic as a material. AGPF is a proposed way to generate garments from Points (references), Lines (boundaries and connections), Areas (fabric parts), Seams, Materials and Constraints, and to retain their structure as a Recipe rather than only a finished mesh.

### Semantic structure identifiers
Body and garment structures have separate identifiers. Body points, lines, surfaces and annular regions can represent the neck, shoulders, upper arms, wrists, chest, waist, thighs or ankles. Garment identifiers represent parts, boundaries, seams and support bands. Labels such as `body-neck` and `garment-neck` are illustrative, not an internal schema or formally assigned IDs. Structural IDs are separate from rendering vertex indices. After remeshing, their geometric correspondence is recalculated; unresolved correspondence is held for review while the original Recipe is retained, rather than silently reusing old vertex indices.

### Ring surface support and independent reinforcement
A Ring Surface Anchor associates a body annular region with a garment annular region using a **finite-width surface band**, rather than only a point or a line. Its proposed settings include body/garment region IDs, reference position and circumference, band width, support direction, fixing strength, permitted movement, sliding, rotation, stretch and recovery. The body supplies a moving reference; the whole garment is not uniformly locked to it.

Rigid, compliant and free support are comparison candidates, initially favoring compliant support. For example, a neck band could permit bounded tangential sliding and rotation while applying a compliant return to separation from the body or changes in the band’s extent. Rigid support would prevent relative movement of the associated reference, while free support would apply no anchor constraint and rely on contact and other interactions. Garment resizing and material stretch remain separate. Strength values, units and stability conditions are undecided, and none of these modes has been validated.

A Reinforced Loop separately changes local tensile/bending stiffness, thickness, friction, recovery and damping at a collar, cuff, waist or hem. Support and reinforcement can be used together, individually, or not at all.

### T-shirt example and processing
Independent Areas form the front, back, left sleeve, right sleeve and collar. Reference points and connection lines define shoulder, side, sleeve and collar Seams. The assembled `garment-neck` band is associated with `body-neck`; upper-arm bands may also be associated when needed. An initial experiment could use only compliant neck support. Collar reinforcement is a separate optional material setting.

1. Derive body bands and reference frames from current body geometry and semantic region IDs.
2. Assemble the garment from its Point/Line/Area and Seam Recipe, keeping structural correspondence separate from rendering resolution.
3. Associate body and garment bands and select support mode, permitted sliding, rotation, stretch and recovery.
4. Assign aggregate fabric properties and optional loop reinforcement. Material generation remains separate; provisional profiles can be used.
5. Calculate deformation from gravity, wind, body movement, contact with the body or external objects, friction, tension and bending within the support conditions, rather than replaying a fixed sway amplitude.
6. Recalculate regions, bands and correspondence after body or skeletal-proportion changes; assess garment resizing separately from fabric stretch. Save structural IDs, parts, reference shapes, seams, material/body-region references and support/deformation conditions, retaining the original Recipe on failure.

Material generation such as AFMF, body generation and dynamics remain separate responsibilities. Aggregate fabric behavior is preferred over simulating each yarn in real time. Adaptation to dimensions, muscle/fat volume and proportions is future work. Initial research may use a simple body and provisional material properties. Existing garment methods are retained, and this research is not an additional prerequisite for the initial product release.

## 構造図 / Conceptual structure

```mermaid
flowchart TD
  B[Body geometry + semantic region IDs] --> BA[Body annular band]
  P[Point / Line / Area / Seam Recipe] --> G[Assembled garment + semantic region IDs]
  G --> GA[Garment annular band]
  BA --> A[Band correspondence + support conditions]
  GA --> A
  M[Independent aggregate fabric properties] --> D[Cloth response to environment]
  R[Optional independent Reinforced Loop] --> D
  A --> D
  E[Gravity / wind / motion / contact] --> D
  D --> S[Validate + preserve Recipe]
```

## 研究状態と先行技術 / Status and prior work

構想段階・未実装です。支持・衣装設計・物理布には既存研究と製品機能があり、本構想の新規性・優位性・非侵害は確認していません。自然な変形、全体型適合、性能、権利保護を保証しません。この文書は技術記録の候補であり、公開日時や防衛的公開の法的効果をSHAだけで証明しません。

This is an unimplemented research proposal. Garment design, attachments and cloth physics have substantial prior work. Novelty, superiority and non-infringement are not established. Natural deformation, arbitrary-body fitting, performance and legal protection are not guaranteed. This is a candidate technical record; a hash alone proves neither public availability at a particular time nor the legal effect of defensive publication.

Related public disclosures / 関連公開資料:
- [Generation of Improved Clothing Models — US20210326955A1](https://patents.google.com/patent/US20210326955A1/en)
- [Body-part boundary determination — US12482127B2](https://patents.google.com/patent/US12482127B2/en)
- [Localized clothing deformation — US20260170201A1](https://patents.google.com/patent/US20260170201A1/en)
- [Designing Personalized Garments with Body Movement](https://doi.org/10.1111/cgf.14728)
- [Large Steps in Cloth Simulation — author’s publications](https://www.cs.cmu.edu/~baraff/papers/index.html)
- [Position Based Dynamics — 2006 author version](https://matthias-research.github.io/pages/publications/posBasedDyn.pdf)
- [CLO official documentation: How to Use Pins](https://support.clo3d.com/hc/en-us/articles/115000295707-How-to-Use-Pins)
