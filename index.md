<style>
/* ===== 雪国テーマ（CSS-only・JavaScript不要） ===== */

html::before,
html::after {
    content: '';
    position: fixed;
    top: -100vh;
    left: 0;
    width: 5px;
    height: 5px;
    border-radius: 50%;
    background: transparent;
    pointer-events: none;
    z-index: 0;
}

html::before {
    box-shadow:
         5vw   3vh rgba(255,255,255,0.80),
        11vw  18vh rgba(255,255,255,0.55),
        19vw  34vh rgba(255,255,255,0.70),
        26vw   7vh rgba(255,255,255,0.60),
        33vw  52vh rgba(255,255,255,0.80),
        40vw  22vh rgba(255,255,255,0.50),
        47vw  68vh rgba(255,255,255,0.75),
        54vw  43vh rgba(255,255,255,0.60),
        61vw  87vh rgba(255,255,255,0.55),
        68vw  11vh rgba(255,255,255,0.80),
        75vw  57vh rgba(255,255,255,0.65),
        82vw  29vh rgba(255,255,255,0.70),
        89vw  73vh rgba(255,255,255,0.50),
        95vw  44vh rgba(255,255,255,0.75),
         2vw  61vh rgba(255,255,255,0.60),
         9vw  82vh rgba(255,255,255,0.80),
        16vw  36vh rgba(255,255,255,0.55),
        23vw  96vh rgba(255,255,255,0.70),
        30vw  15vh rgba(255,255,255,0.65),
        37vw  79vh rgba(255,255,255,0.50);
    animation: cssSnowFall 12s linear -4s infinite;
}

html::after {
    box-shadow:
         7vw  51vh rgba(255,255,255,0.60),
        14vw   8vh rgba(255,255,255,0.75),
        21vw  63vh rgba(255,255,255,0.55),
        28vw  28vh rgba(255,255,255,0.80),
        35vw  77vh rgba(255,255,255,0.50),
        42vw  42vh rgba(255,255,255,0.70),
        49vw  91vh rgba(255,255,255,0.65),
        56vw  16vh rgba(255,255,255,0.80),
        63vw  69vh rgba(255,255,255,0.55),
        70vw  33vh rgba(255,255,255,0.75),
        77vw  84vh rgba(255,255,255,0.60),
        84vw  47vh rgba(255,255,255,0.70),
        91vw   2vh rgba(255,255,255,0.80),
        97vw  58vh rgba(255,255,255,0.50),
         4vw  23vh rgba(255,255,255,0.65),
        11vw  93vh rgba(255,255,255,0.75),
        18vw  38vh rgba(255,255,255,0.55),
        25vw  74vh rgba(255,255,255,0.70),
        32vw  12vh rgba(255,255,255,0.60),
        39vw  55vh rgba(255,255,255,0.80);
    animation: cssSnowFall 17s linear -9s infinite;
}

@keyframes cssSnowFall {
    from { transform: translateY(0); }
    to   { transform: translateY(200vh); }
}

html {
    background: linear-gradient(160deg, #102b4c 0%, #173761 30%, #264985 60%, #3566b0 100%);
    min-height: 100%;
}

body {
    position: relative;
    z-index: 1;
    max-width: 960px;
    margin: 36px auto 72px auto;
    background: rgba(235, 246, 255, 0.94);
    backdrop-filter: blur(14px);
    -webkit-backdrop-filter: blur(14px);
    border-radius: 22px;
    box-shadow: 0 8px 48px rgba(0, 20, 60, 0.45), 0 0 0 1px rgba(160, 210, 250, 0.25);
    padding: 52px 60px;
    font-family: "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", sans-serif;
    color: #1b2d3f;
    line-height: 1.85;
}

h1 {
    font-size: 2em;
    font-weight: bold;
    color: #0b3560;
    border-bottom: 3px solid transparent;
    border-image: linear-gradient(to right, #4a9eda, #b0e0f5, #4a9eda) 1;
    padding-bottom: 0.4em;
    letter-spacing: 0.04em;
}

h2 {
    font-size: 1.45em;
    font-weight: bold;
    color: #0b3560;
    margin-top: 2.2em;
    padding: 0.45em 1em;
    background: linear-gradient(135deg, #cfe9ff 0%, #e8f6ff 100%);
    border-left: 5px solid #4a9eda;
    border-radius: 0 12px 12px 0;
    box-shadow: 0 2px 8px rgba(74, 158, 218, 0.12);
}

h3 {
    font-size: 1.22em;
    font-weight: bold;
    color: #165b8a;
    margin-top: 1.8em;
    padding-bottom: 0.3em;
    border-bottom: 2px dashed #9fd3f0;
}

h4 {
    font-size: 1.05em;
    font-weight: bold;
    color: #1d6fa5;
    margin-top: 1.4em;
}

a {
    color: #1d6fa5;
    text-decoration: none;
    transition: color 0.2s;
}

a:hover {
    color: #0b3560;
    text-decoration: underline;
}

hr {
    border: none;
    height: 2px;
    background: linear-gradient(to right, transparent, #4a9eda, #b0e0f5, #4a9eda, transparent);
    margin: 2.2em 0;
    border-radius: 2px;
}

img {
    border-radius: 14px;
    box-shadow: 0 4px 18px rgba(0, 20, 60, 0.18);
    display: block;
    margin: 1.2em auto;
}

body > img:first-of-type {
    border-radius: 0;
    box-shadow: none;
}

table {
    width: 100%;
    border-collapse: separate;
    border-spacing: 0;
    border-radius: 14px;
    overflow: hidden;
    box-shadow: 0 2px 14px rgba(74, 158, 218, 0.18);
    margin: 1.2em 0;
}

table > thead > tr > th {
    background: linear-gradient(135deg, #2471a3, #4a9eda);
    color: #fff;
    padding: 11px 18px;
    font-weight: bold;
    text-align: left;
    border: none;
}

table > thead > tr > td,
table > tbody > tr > th,
table > tbody > tr > td {
    padding: 9px 18px;
    border: none;
    border-top: 1px solid #cfe9ff;
}

table > tbody > tr:nth-child(even) > td {
    background: rgba(160, 216, 245, 0.13);
}

table > tbody > tr:hover > td {
    background: rgba(74, 158, 218, 0.09);
    transition: background 0.2s;
}

pre {
    background: #091829 !important;
    border: 1px solid rgba(74, 158, 218, 0.3) !important;
    border-radius: 14px !important;
    padding: 22px 26px !important;
    box-shadow: 0 2px 14px rgba(0, 0, 0, 0.22);
}

pre code {
    background: transparent !important;
    color: #c0e4f8 !important;
    padding: 0;
}

:not(pre):not(.hljs) > code {
    background: rgba(74, 158, 218, 0.13);
    padding: 2px 7px;
    border-radius: 5px;
    font-size: 0.9em;
    color: #0b3560;
}

details {
    background: rgba(207, 233, 255, 0.35);
    border: 1px solid #9fd3f0;
    border-radius: 14px;
    margin: 0.9em 0;
    overflow: hidden;
}

details > summary {
    padding: 13px 20px;
    cursor: pointer;
    font-weight: bold;
    color: #0b3560;
    background: linear-gradient(135deg, #cfe9ff, #e8f6ff);
    user-select: none;
    transition: background 0.2s;
    border-radius: 14px;
    list-style: none;
}

details > summary::before {
    content: "▶ ";
    font-size: 0.75em;
    color: #4a9eda;
}

details[open] > summary {
    border-radius: 14px 14px 0 0;
}

details[open] > summary::before {
    content: "▼ ";
}

details > summary:hover {
    background: linear-gradient(135deg, #b3d8f5, #cfe9ff);
}

details.feature > *:not(summary) {
    margin-left: 24px;
    margin-right: 24px;
}

details > ul {
    padding: 14px 26px;
    margin: 0;
}

blockquote {
    background: rgba(160, 216, 245, 0.18);
    border-left: 4px solid #4a9eda;
    border-radius: 0 12px 12px 0;
    padding: 12px 22px;
}

strong {
    color: #0b3560;
}

ul li,
ol li {
    margin: 0.4em 0;
}

p > a[href*="%E7%9B%AE%E6%AC%A1"] {
    display: inline-block;
    padding: 4px 16px;
    background: linear-gradient(135deg, #4a9eda, #7ec8e3);
    color: #fff !important;
    border-radius: 20px;
    font-size: 0.85em;
    margin-top: 0.6em;
    transition: transform 0.2s, box-shadow 0.2s;
    box-shadow: 0 2px 8px rgba(74, 158, 218, 0.3);
}

p > a[href*="%E7%9B%AE%E6%AC%A1"]:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 14px rgba(74, 158, 218, 0.45);
    text-decoration: none !important;
}
</style>

 <img src="Assets/PENTAKT.png" width="600">

---

説明資料：[https://takebayashinaoya.github.io/PENTAKT_Portfolio.github.io/](https://takebayashinaoya.github.io/PENTAKT_Portfolio.github.io/)  
紹介動画：[https://youtu.be/ZPSJcWXKS-U](https://youtu.be/ZPSJcWXKS-U)  
ソースコード：[https://github.com/TakebayashiNaoya/ProjectBeast](https://github.com/TakebayashiNaoya/ProjectBeast)  
ROM：[https://github.com/TakebayashiNaoya/ProjectBeast/releases/tag/v1.2.0](https://github.com/TakebayashiNaoya/ProjectBeast/releases/tag/v1.2.0)  

---

## 自己紹介
### 氏名：竹林尚哉（たけばやしなおや）
 <img src="Assets/Takebayashi.png" width="300">

本校に入学する前は、3年間溶接工として働いておりました。  
将来のキャリアを考えたとき、やはり好きなことを仕事にしたいと考え、ゲームプログラマーを目指すようになりました。
 

**趣味** : ドライブ、旅行  
**特技** : 溶接  
**休日の過ごし方** : 積みゲーの消化、ネッ友とゲーム  
**好きなゲームジャンル** : MMO、FPS、RPG、謎解き、サンドボックス、レース  
**最近遊んだゲーム** : サブノーティカ2、リズム天国、スターフォックス

**長所** :   
- **行動力** : 何をするにしても動き出しが速く、躊躇いがありません。試行回数が増える分、リカバリーも速いです。
- **正直者** : 言い訳や嘘をつくのが嫌い（できない）です。そのため、前職でも信用して仕事を任せていただいていました。
- **大体なんとかできる** : 時間がなくても大体なんとかできます。前職では「間に合わないはありえない」と口癖のように言われてきました。そのような環境に身を置いたことで、「間に合わない」のではなく「間に合わせようとしていない」だけだと気付きました。それ以降、緊急の仕事が舞い込んできても、きちんと期日までに終わらせてきました。

## 目次

- [1. プロジェクト概要](#1-プロジェクト概要)
  - [作品概要](#作品概要)
  - [受賞](#受賞)
  - [ゲーム内容](#ゲーム内容)
  - [操作方法](#操作方法)
  - [担当ソースコード](#担当ソースコード)
- [2. Physics実装](#2-physics実装)
  - [GhostBody](#ghostbody)
  - [CharacterController](#charactercontroller)
- [3. グラフィックス・レンダリング実装](#3-グラフィックスレンダリング実装)
  - [レンダリングパイプライン](#レンダリングパイプライン)
  - [PBRレンダリング](#pbrレンダリング)
  - [シャドウ（カスケードシャドウマップ）](#シャドウカスケードシャドウマップ)
  - [キャラクターのアウトライン](#キャラクターのアウトライン)
  - [ポストエフェクト（ブルーム）](#ポストエフェクトブルーム)
  - [トーンマップ](#トーンマップ)
  - [コンピュートシェーダー（海・渦潮）](#コンピュートシェーダー海渦潮)
  - [地形システム](#地形システム)
  - [SDFフォント](#sdfフォント)
  - [動画再生システム](#動画再生システム)
- [4. ゲームプレイシステム実装](#4-ゲームプレイシステム実装)
  - [機能一覧](#機能一覧)
  - [経路探索（歩行可否グリッドとフローフィールド）](#経路探索歩行可否グリッドとフローフィールド)
- [5. パフォーマンス最適化・その他機能](#5-パフォーマンス最適化その他機能)
  - [フラスタムカリング](#フラスタムカリング)
  - [リソースの非同期読み込み](#リソースの非同期読み込み)
  - [ディザリング](#ディザリング)
  - [足跡デカールとディスクリプタヒープの上限](#足跡デカールとディスクリプタヒープの上限)
  - [ロード時間の短縮（時分割ロードとシェーダーキャッシュ）](#ロード時間の短縮時分割ロードとシェーダーキャッシュ)
  - [GPUデバイスロストの原因調査（DRED）](#gpuデバイスロストの原因調査dred)
- [6. 開発プロセス・ボツ案](#6-開発プロセスボツ案)
  - [未使用機能](#未使用機能)
  - [遊びを絞るために削除した機能](#遊びを絞るために削除した機能)
  - [ボツにした機能](#ボツにした機能)

---

## 1. プロジェクト概要

### 作品概要

| 項目 | 内容 |
|------|------|
| タイトル | ぺんたくと |
| 制作人数 | 4人 |
| 製作期間 | 2026年2月～2026年11月 |
| ゲームジャンル | 3Dアクション |
| プレイ人数 | 1 |
| 対応ハード | PC (Windows 11) / Xbox コントローラー |
| 使用言語 | C++ |
| エンジン | BeastEngine（学校内製エンジン（k2EngineLow） / DirectX12） |
| 使用ツール | Visual Studio 2026<br>Visual Studio CodeAdobe<br>Photoshop 2026<br>3dsMax 2026<br>Effekseer<br>GitHub<br>Fork |
| GitHub URL | [https://github.com/TakebayashiNaoya/ProjectBeast](https://github.com/TakebayashiNaoya/ProjectBeast) |
| YouTube URL | [https://youtu.be/ZPSJcWXKS-U](https://youtu.be/ZPSJcWXKS-U) |

### 受賞

本作は、U-22 プログラミング・コンテスト2026で**経済産業省 商務情報政策局長賞**を受賞しました。

 <img src="Assets/U22.jpg" width="600">

### ゲーム内容

親ペンギンを操作し、制限時間内に子ペンギンを集め、シロクマやシャチから守りながらアチーブメントを達成して、ハイスコアを狙うゲームです。  
個性的な子ペンギンたちに、煩わしさや可愛らしさを感じられるゲームを目指しました。

 <img src="Assets/InGame.png" width="600">
 <img src="Assets/Result.png" width="600">

[⇑目次に戻る](#目次)

### 操作方法

Xboxのコントローラーとキーボードで遊べます。

 <img src="Assets/Controls_Pad.png" width="760">
 <img src="Assets/Controls_Keyboard.png" width="760">

| 操作 | パッド（Xbox） | キーボード |
|---|---|---|
| 移動（浅く倒すとしのび足、深く倒すとダッシュ） | 左スティック | WASD（いつもダッシュ） |
| カメラ | 右スティック | 矢印キー |
| かまくらに入る・出る、メニューの決定 | A | J |
| 散った子ペンギンを呼び集める、イベントのスキップ | Y | I |
| 戻る | B | K |
| 陣形の切り替え（前 / 次） | LB / RB | B / 7 |
| ポーズ | メニュー / ビュー | Enter / Space |

コントローラーをつないでいる間は、キーボードは効きません。

[⇑目次に戻る](#目次)

### 担当ソースコード

<details>
<summary>エンジン（BeastEngine）</summary>

- BeastEngine/
  - Geometry/
    - Frustum (.cpp / .h)
    - TriangleCuller (.cpp / .h)
  - Graphics/
    - Camera/
      - CameraSystem (.cpp / .h)
    - Effect/
      - BeastEffectEmitter (.cpp / .h)
    - Font/
      - SDFFontEngine (.cpp / .h)
    - Light/
      - HemisphereLight (.cpp / .h)
      - PointLight (.cpp / .h)
      - SceneLight (.cpp / .h)
      - SpotLight (.cpp / .h)
    - PostEffect/
      - Bloom (.cpp / .h)
      - GaussianBlur (.cpp / .h)
      - PostEffectManager (.cpp / .h)
      - PostEffectTypes (.h)
      - RadialBlur (.cpp / .h)
      - ToneMap (.cpp / .h)
    - Shadow/
      - ShadowMap (.cpp / .h)
    - Video/
      - VideoClip (.cpp / .h)
      - VideoFrameTexture (.cpp / .h)
      - VideoPlayer (.cpp / .h)
      - VideoRender (.cpp / .h)
    - BeastMeshParts (.cpp / .h)
    - BeastModel (.cpp / .h)
    - FontRender (.cpp / .h)
    - GraphicsEnums (.h)
    - ICustomRenderer (.h)
    - IRenderer (.h)
    - ModelRender (.cpp / .h)
    - MyRenderer (.h)
    - OcclusionDitherManager (.cpp / .h)
    - RenderViewContext (.h)
    - RenderingEngine (.cpp / .h)
    - SpriteRender (.cpp / .h)
  - Nature/
    - INatureObject (.h)
    - SkyCube (.cpp / .h)
  - Physics/
    - BoundingVolume (.cpp / .h)
    - BoxCollider (.cpp / .h)
    - BroadphaseImpl (.cpp / .h)
    - BroadphaseInterface (.cpp / .h)
    - CapsuleCollider (.cpp / .h)
    - CharacterController (.cpp / .h)
    - CollisionAttr (.h)
    - DebugWireframe (.cpp / .h)
    - GhostBody (.cpp / .h)
    - GhostBodyManager (.cpp / .h)
    - GhostPrimitive (.cpp / .h)
    - ICollider (.h)
    - MeshCollider (.cpp / .h)
    - PhysicalBody (.cpp / .h)
    - Physics (.cpp / .h)
    - RigidBody (.cpp / .h)
    - SphereCollider (.cpp / .h)
    - Types (.h)
  - Resource/
    - AnimationClipResource (.cpp / .h)
    - ModelResource (.cpp / .h)
    - ResourceManager (.cpp / .h)
    - SkeletonResource (.h)
  - BeastEngine (.cpp / .h)
  - BeastEnginePreCompile (.cpp / .h)

</details>

<details>
<summary>ゲーム（Game/Source）</summary>

- Game/Source/
  - Actor/Character/
    - PlayerFront (.cpp / .h)
  - Actor/Character/Orca/
    - Orca (.cpp / .h)
    - OrcaController (.cpp / .h)
    - OrcaIState (.cpp / .h)
    - OrcaManager (.cpp / .h)
    - OrcaParameter (.h)
    - OrcaSeaGrid (.cpp / .h)
    - OrcaStateMachine (.cpp / .h)
    - OrcaStatus (.cpp / .h)
    - OrcaTypes (.h)
  - Actor/Character/Penguin/
    - PenguinSlideRule (.h)
  - Actor/Character/Penguin/Formation/
    - Effect/
      - FormationEffectChain (.h)
      - FormationEffects (.cpp / .h)
      - IFormationEffect (.h)
    - FormationContext (.h)
    - FormationController (.cpp / .h)
    - FormationDebugMonitor (.cpp / .h)
    - FormationFetchRule (.h)
    - FormationRangeVisualizer (.cpp / .h)
    - Formations (.cpp / .h)
    - FormationVisual (.cpp / .h)
    - MasterFormationParameter (.h)
    - TerrainCircle (.cpp / .h)
  - Actor/Stage/
    - StageNavGrid (.cpp / .h)
    - TerrainObject (.cpp / .h)
  - Camera/
    - CameraController (.cpp / .h)
    - CameraSteering (.cpp / .h)
  - Effect/
    - Decal (.cpp / .h)
    - DecalManager (.cpp / .h)
    - DecalProfiler (.cpp / .h)
  - GameLog/
    - GameLogManager (.cpp / .h)
  - Graphics/
    - PBRParameter (.cpp / .h)
    - PBRStatus (.cpp / .h)
  - Manager/
    - FeverTimeManager (.cpp / .h)
  - Nature/
    - Ocean (.cpp / .h)
    - OceanParameter (.h)
    - Whirlpool (.cpp / .h)
    - WhirlpoolManager (.cpp / .h)
    - WhirlpoolParameter (.h)
  - Noise/
    - NoiseManager (.cpp / .h)
  - Scene/
    - EasyInGameScene (.h)
    - HardInGameScene (.h)
    - InGameSceneBase (.cpp / .h)
    - NormalInGameScene (.h)
  - UI/
    - Fever/
      - FeverIconMenu (.cpp / .h)
    - FormationWheel/
      - FormationWheelMenu (.cpp / .h)
    - Menus/
      - LevelUpIconMenu (.cpp / .h)
    - Model/
      - LevelUpIconAnimStatus (.cpp / .h)

</details>

<details>
<summary>シェーダー（Game/Assets/shader）</summary>

- Game/Assets/shader/
  - PostEffect/
    - bloom.fx
    - blur.fx
    - kawaseBloom.fx
    - radialBlur.fx
    - toneMap.fx
  - debugWireFrame.fx
  - DeferredLighting.fx
  - DeferredLighting_cav_register.h
  - DeferredLighting_srv_uav_register.h
  - DrawVolumeLight.fx
  - FormationRange.fx
  - IBL.h
  - LinearFillGauge.fx
  - model.fx
  - model_srv_uav_register.h
  - ModelVSCommon.h
  - Ocean.fx
  - OceanWaveCS.hlsl
  - outline.fx
  - RenderToGBuffer.fx
  - Sampler.h
  - Shadow.h
  - shadowMap.fx
  - SDFFont.fx
  - SkyCubeMap.fx
  - sprite.fx
  - Terrain.fx
  - toon.fx
  - Whirlpool.fx

</details>

<details>
<summary>パラメーター（Game/Assets/parameter）</summary>

- Game/Assets/parameter/
  - character/orca/
    - OrcaLayout_Easy / _Normal / _Hard (.json)
    - OrcaParameter (.json / .bin)
  - character/penguin/formation/
    - FormationParameter.json
    - FormationSwitchTuning.json
    - FormationVisualTuning.json
  - fever/
    - feverParameter_Easy / _Normal / _Hard (.json)
  - Graphics/
    - PBRParameter.json
  - nature/
    - oceanParameter_Easy / _Normal / _Hard (.json / .bin)
    - whirlpoolParameter_Easy / _Normal / _Hard (.json / .bin)
  - UI/fever/
    - FeverIcon.json
  - UI/formationWheel/
    - FormationWheel.json
    - FormationWheelTuning.json
  - UI/levelUp/
    - LevelUpIcon.json

</details>

[⇑目次に戻る](#目次)

---

## 2. Physics実装

### GhostBody

 <img src="Assets/BVH.png" width="600">

攻撃判定や索敵範囲のような「すり抜けるが、接触は検知したい」判定のために、BulletPhysics の `btGhostObject` をラップした **`GhostBody`** を自作しました。直接扱うと、生成・破棄の管理や衝突のフィルタリング、通知の処理がゲームコードに散らばるためです。コライダー類は、チームが役割をすぐ把握できるよう Unity の同名クラスに名前を揃えています。

| 工夫 | 効果 |
|---|---|
| BVH（btDbvt）の広域判定で近いペアだけに絞り、包含球でも早期に除外 | O(n²) の総当たりを回避 |
| 自分の種別（Attribute）と当たる相手（Mask）をビットフラグで持つ | 種別を追加しても判定ロジックは変更不要 |
| 生成時に自動登録し、デストラクタで自動解除 | 登録漏れとダングリングポインタを防止 |
| 判定はペアを通知するだけにし、処理は呼び出し側で行う | 同じフレームでの二重ヒットを防止 |

[⇑目次に戻る](#目次)

---

### CharacterController

 <img src="Assets/WallKick.gif" width="600">

壁や床と衝突しながら移動する **`CharacterController`** を自作しました。カプセルコライダーと `btRigidBody` を使い、移動の解決は自前で行います。`CharacterController` / `CapsuleCollider` / `RigidBody` / `RaycastHit` は Unity の同名クラスに命名を揃えました。

| 工夫 | 効果 |
|---|---|
| Sweep Test で壁を検出し、移動ベクトルから法線成分を打ち消す反復スライディング解決 | 壁沿いに滑り、コーナーでもスタックしない |
| 重力を毎フレーム加算し、上下のスイープテストで接地と天井衝突を判定 | 接地・天井衝突を安定して判定 |
| `SetSeaLevel()` で海面より下に沈まないようにし、泳ぎ状態では重力をOFFにして波面の高さに追従 | 海面に浮かぶ・泳ぐ動きを実現 |
| `RequestTeleport()` で、次の `Execute()` に衝突判定なしで目標座標へ移動 | ステージ切り替えやリスポーンに使用 |

[⇑目次に戻る](#目次)

---

## 3. グラフィックス・レンダリング実装

### レンダリングパイプライン

最初はフォワードのみで実装しましたが、ライトが増えると重くなる問題がありました。解決と比較学習のためにディファードも実装し、最終的に **フォワード＋ディファードのハイブリッド構成** にしました。

| 工夫 | 効果 |
|---|---|
| GBuffer（アルベド・法線・メタリックスムース）に情報を書き込み、ライティングを画面全体で1回だけ計算 | ライトが増えても重くなりにくい |
| GBuffer のメタリックスムースの枠を、スペキュラーマップから PBR 用（metallic / smooth / ライト倍率）に差し替え | ディファードでも PBR を扱える |
| 不透明はディファード、半透明・スカイキューブ等はフォワードで描画 | GBuffer は1ピクセル1情報で半透明を重ねられない問題を回避 |
| `SetForwardRendering(true)` でモデル単位にフォワードへ切り替え | 描画経路をモデルごとに選べる |

[⇑目次に戻る](#目次)

---

### PBRレンダリング

| PBRなし | PBRあり |
| ------- | ------- |
| <img src="Assets/PBR_OFF.gif" width="600"> | <img src="Assets/PBR_ON.gif" width="600"> |

見た目の質を上げるため、**PBR（物理ベースレンダリング）** を実装しました。

| 工夫 | 効果 |
|---|---|
| 拡散反射に正規化Lambert + フレネル補正 | 物理的に自然な拡散反射 |
| 鏡面反射に Cook-Torrance（GGX法線分布・幾何減衰・フレネル反射） | 材質ごとのハイライトを表現 |
| モデルごとの `PBRParam`（dirLightScale / ambientScale / metallicOffset / smoothOffset）を json で設定 | プログラマー以外も見た目を調整できる |

[⇑目次に戻る](#目次)

---

### シャドウ（カスケードシャドウマップ）

オブジェクトが浮いて見えないよう、**カスケードシャドウマップ（CSM）** を実装しました。12000ユニットまで影を出すと1枚のシャドウマップでは足元の影がガタガタになったため、視錐台を距離で3分割し、区間ごとに 2048×2048 のシャドウマップを持たせています。

| 工夫 | 効果 |
|---|---|
| 分割位置は対数分割と等分割を係数で混ぜる Practical Split Scheme | 近景が狭すぎ・広すぎになるのを回避 |
| 投影範囲を視錐台の外接球に合わせ、中心をワールド原点基準のライト空間で1テクセル単位に丸める | カメラが回転しても影がちらつかない |
| キャスターのカリングを球ではなく箱同士の交差で行う（描画側は `RenderingEngine`、影側は `ShadowMap`） | 球判定で隅のキャスターが漏れ、影が点滅する問題を解消 |
| 受け手側の影判定を `Shadow.h` に共通化（ディファード・`Ocean.fx`・`Whirlpool.fx`）、3×3 PCF と深度バイアスを適用 | ジャギとシャドウアクネを抑制 |
| 影パス（`shadowMap.fx`）でも GBuffer パスと同じ `clip()` 判定を行う | 草や柵、フェード中のモデルが四角い・不透明な影を落とさない |
| 影を有効にしても差が出ない原因が環境光だったため、直接光と環境光それぞれに「影の中で残す割合」を持たせ、ImGui で実行中に調整 | 影の濃さを狙いどおりに出せる |

[⇑目次に戻る](#目次)

---

### キャラクターのアウトライン

氷と海に溶けやすいキャラクターだけに輪郭線を付け、背景から浮かせています。法線方向へ押し出したモデルを前面カリングで再描画し、残る背面を輪郭線にする **背面法線押し出し方式** です。

| 工夫 | 効果 |
|---|---|
| 押し出しをクリップ空間のXY方向で行い、`w` を掛ける | 遠くでも輪郭線が細く消えない |
| 押し出し量にワールド単位の上限を設定 | 数十体いる遠景の子ペンギンが黒い塊に潰れない |
| スキニング版の頂点シェーダーを用意（スキン行列にワールド変換を含むため `mWorld` は掛けない） | アニメーション中も本体と輪郭線がずれない |
| 輪郭線だけをフォワードで重ねる経路を `ModelRender` に追加し、`EnableOutline()` だけで有効化 | トゥーン無効のディファード描画でも輪郭線を使える |

[⇑目次に戻る](#目次)

---

### ポストエフェクト（ブルーム）

| ブルームなし | ブルームあり |
| ------- | ------- |
| <img src="Assets/Ocean_Bloom_OFF.gif" width="600"> | <img src="Assets/Ocean_Bloom_ON.gif" width="600"> |

海の鏡面反射を輝かせるために、**ブルーム**を実装しました。海のスペキュラはHDR（1.0超）で出力し、しきい値を超えた部分を光らせています。

| 工夫 | 効果 |
|---|---|
| しきい値を超えるピクセルを抽出し、ぼかしてからメインRTに加算合成 | 明るい部分だけが光る |
| 通常ブルーム（1段ブラー）に加え、半分ずつ縮小しながら最大4段ブラーして平均合成する川瀬式ブルームを実装 | 川瀬式では広く光る |
| ブラーは平均とガウシアンから選択可能 | ぼかし方を切り替えて見比べられる |

[⇑目次に戻る](#目次)

---

### トーンマップ

HDRバッファ（`R32G32B32A32_FLOAT`）を0〜1へ圧縮し、明部が白く潰れるのを防ぐ**トーンマップ**を実装しました。5つの方式を実行中に切り替えて見比べ、雪原と海の明部が素直に収まる enReinhard を採用しました。

| 方式 | 内容 |
|---|---|
| enNone | なし（比較基準） |
| enExposure | 露出を掛けてクランプ。すぐ飽和する |
| enReinhard | `x / (1 + x)`。全域をなだらかに圧縮 |
| enReinhardExtended | 指定輝度を純白まで持ち上げられる |
| enACES | Narkowicz近似のフィルミック。中間調が明るい |
| enUncharted2 | Hableのフィルミック。暗部が締まる |

| 工夫 | 効果 |
|---|---|
| 色比を保って輝度だけを圧縮する輝度ベースを既定に | RGBベースで起きる明部の白抜け（Reinhardで彩度0.001まで低下）を防止 |
| 方式ごとの適正露出を実測し、切り替え時に自動適用（enReinhardは2.6、enACESは1.0など） | 明るさを揃えてカーブを比較できる |
| メインRTと同設定の専用RTを経由する2パス構成 | 同じRTを読みながら書けない制約を回避し、フォーマット変換も不要 |
| 全方式のスプライトを初期化時に作り、`EnToneMapType` を添字に選択 | PSがPSOに焼き込まれていても、実行中に方式を切り替えられる |
| ブルーム → トーンマップの順で実行 | 1.0超の値が潰れる前に輝度抽出できる |
| バックバッファは非sRGBのまま、sRGBエンコードは既定オフ | 画面が明るくなり、ライト等を全面再調整する事態を回避 |

[⇑目次に戻る](#目次)

---

### コンピュートシェーダー（海・渦潮）

**海**

 <img src="Assets/Ocean_Bloom_OFF.gif" width="600">

128×128（約17,000頂点）の海面の波高さを、**コンピュートシェーダー**で計算しています。

 <img src="Assets/Wave.gif" width="600">

| 工夫 | 効果 |
|---|---|
| X方向と斜め方向の2本のsin波を合成 | 向きの異なる波が重なる |
| 波高さキャッシュをチャンクAABBの構築にも使用 | 計算結果を描画以外にも再利用 |
| 法線は頂点シェーダーで隣接点との差分から再構築 | 波の形に合った法線でライティングできる |
| 振幅・周波数・スペキュラ・海専用アンビエント強度をJSONで調整可能 | 他オブジェクトに影響させずに海の見た目を調整できる |

**渦潮**

 <img src="Assets/Whirlpool.gif" width="600">

UV回転で渦を表し、`Ocean::SampleWaveHeight()` で頂点を海面の高さに合わせています。

| 工夫 | 効果 |
|---|---|
| `Ocean::SampleWaveHeight()` で頂点を海面の高さに合わせる | 波打つ海面に渦が沿う |
| 拡大率の変化時間・最大で留まる時間・生成間隔をパラメータ化 | 渦の出現から消滅までの流れを調整できる |
| 子ペンギンを半径方向に引き寄せながら回転させ、軌道半径に落ち着かせる | 渦に巻き込まれる動きを表現 |
| 軌道半径と回転速度に個体ごとのばらつきを設定 | 子ペンギンの動きが揃わない |

[⇑目次に戻る](#目次)

---

### 地形システム

<img src="Assets/TutorialStageHeightMap.png" width="300"><img src="Assets/TutorialStageSplatMap.png" width="300"><img src="Assets/TutorialStage.png" width="600">

ハイトマップからメッシュを生成し、**スプラットマップ**でテクスチャを塗り分ける地形システムを実装しました。

| 工夫 | 効果 |
|---|---|
| R16_UNORMのDDSを `pixel / 65535.0f × heightScale` で高さに変換し、`TkmFile` として登録 | 既存の描画パスにそのまま流せる |
| `subsample` で解像度を落とせる | メッシュの頂点数を調整できる |
| R=雪・G=草・B=岩をウェイトに `Terrain.fx` で3種のアルベドを加重平均し、ノーマル・ラフネスも紐付け | 塗り分けた地形にもPBRライティングが効く |
| 地形をチャンク分割し、各チャンクに `ModelRender` を割り当て | 画面内のチャンクだけを描画（フラスタムカリング） |
| コリジョンは描画用チャンクと別に、フルメッシュから `PhysicalBody` で生成 | 描画の分割と当たり判定を切り離せる |

[⇑目次に戻る](#目次)

---

### SDFフォント

<img src="Assets/sdf_atlas.png" width="300">

拡大で荒れるビットマップの `Font` に代えて、**SDFフォント**を実装しました。輪郭からの距離を `SDFFont.fx` でしきい値処理し、どのスケールでも鮮明に描きます。

| 工夫 | 効果 |
|---|---|
| `msdf-atlas-gen` でSDFアトラス（PNG）とメタデータ（JSON）を生成 | 外部ツールでアトラスを用意できる |
| グリフをコードポイントをキーにunordered_mapへ展開 | 文字からグリフ情報をすぐ引ける |
| `SpriteBatch` + カスタムPSで1文字ずつ描画 | 既存のスプライト描画の仕組みに乗せられる |
| `FontRender` を差し替えるだけで切り替え | ゲームコードは変更不要 |

[⇑目次に戻る](#目次)

---

### 動画再生システム

 <img src="Assets/Tutorial.gif" width="600">

ステージセレクトでプレイ映像を流すため、**動画再生**を自作しました。`VideoClip`（フレームの保持・デコード）、`VideoPlayer`（再生・停止・ループ・速度）、`VideoFrameTexture`（CPU→GPU転送）、`VideoRender`（スプライト描画）に役割を分けています。

| 工夫 | 効果 |
|---|---|
| 連番PNG（全フレーム事前ロード）とMP4（Media Foundationでストリーミングデコード）の2形式に対応 | 素材に応じて形式を選べる |
| `IMFSourceReader` を `void*` で保持 | Windows.hを隠せる |
| UPLOADヒープからDEFAULTヒープへ `CopyTextureRegion` で転送し、前後にリソースバリアを挟む | CPUとGPUの同期を取って転送できる |
| 前フレームと同じ番号なら転送を省略 | 不要な転送を削減 |

[⇑目次に戻る](#目次)

---

## 4. ゲームプレイシステム実装

### 機能一覧

各機能の詳細は、表の下の項目を開くと読めます。

| 機能 | 内容 | 技術的なポイント |
|---|---|---|
| [陣形システム](#陣形システム) | LB/RBで3つの陣形（はやい・まもり・あつめる）を切り替え、隊列の形と能力が変わる | 効果をコンポジット・ストラテジー構成で組み合わせ、新しい効果はクラス1つの追加で済む |
| [陣形の演出とはぐれた子の迎え](#陣形の演出とはぐれた子の迎え) | 陣形ごとに足元のオーラやバリアを表示。「あつめる」では仲間がはぐれた子を迎えに行く | 演出と効果を分離。迎えの割り当ては純関数にし、9つの規則をロード時に自己テスト |
| [陣形UI](#陣形ui) | 左下に陣形・レベル・ゲージを表示し、切り替え時にカットインを出す | 見た目の数値をJSONのホットリロードで調整 |
| [シャチ](#シャチ海だけを泳ぐ敵) | 海を泳ぐ子ペンギンだけを狙う敵 | 剛体を使わず「泳げる場所の地図」で海に閉じ込める。水域ごとの連結域とA*で経路探索 |
| [敵の回り込み](#敵の回り込み正面から襲わせる) | 敵がプレイヤーの正面へ回り込んでから襲う | 渦巻き軌道で正面から迫る。状態遷移を純関数にして自己テスト |
| [自動スライド](#自動スライド) | 下り坂で自動的に滑る | ヒステリシスで滑る・立つの往復を防止。規則は `static_assert` でビルド時にテスト |
| [レベルアップ演出](#レベルアップ演出) | 陣形レベルが上がると頭上にアイコンを表示 | 既存のUIアニメーション基盤を再利用 |
| [フィーバータイム](#フィーバータイム) | 全員捕獲か残り時間で発生し、子ペンギンが空から降ってくる | 「FEVER」を1文字ずつベジェ曲線で連鎖ジャンプさせる演出 |
| [ゲームカメラ](#ゲームカメラ躍動感と酔い対策) | 速度に応じた疾走感と、衝撃時の画面揺れ | 連続ノイズとtrauma方式の揺れ。アクセシビリティ指針に沿った酔い対策 |
| [ステージ選択の決定演出](#ステージ選択の決定演出) | 決定するとステージ映像へズームインして白フェード | メニューを消してから映像だけを寄せる |
| [子ペンギンの察知](#子ペンギンの察知視界と音) | 子ペンギンが親を視界と音で察知する | 遮蔽判定のレイを8フレームに分散。タイプ別の察知性能で個性を出す |

<details class="feature" id="陣形システム">
<summary>陣形システム</summary>

| はやい | まもり | あつめる |
| ------- | ------- | ------- |
| <img src="Assets/Formation_Speed.gif" width="600"> | <img src="Assets/Formation_Defense.gif" width="600"> | <img src="Assets/Formation_Gather.gif" width="600"> |

親ペンギンに追従する子ペンギンたちの隊列を「陣形」として実装しました。LB/RBで3つの陣形を切り替えると、隊列の形と、移動速度・守り・子ペンギンの集めやすさが変わります。

| 陣形 | クラス | 隊列 | 効果 |
|---|---|---|---|
| はやい | `SpeedFormation` | 三角（ボウリングのピン配置） | 移動速度 ×1.4 |
| まもり | `DefenseFormation` | 間隔の狭いリング | 移動速度 ×0.85、渦潮に流されない、シロクマ・シャチの攻撃を弾く |
| あつめる | `GatherFormation` | 間隔の広いリング | 範囲に入ったはぐれた子を、群れの仲間が迎えに行く |

どの陣形も、陣形レベルに応じて速度が上がります（1.0 + 0.1 × レベル）。

#### IFormationによる陣形の抽象化

各陣形は `IFormation` を継承し、`CalculatePositions()` で子ペンギンの配置座標を計算します。

- **リング陣形（まもり・あつめる）**：共通基底クラス `RingFormation` が、リング k（1始まり）に `baseFollowers*k` 体を等間隔配置するロジックを持ちます。各リングの半径は `radiusPerRing*k` となり、全リングで隣接間隔が均一になるよう設計しています。2陣形はこの基底クラスを継承し、`radiusPerRing`（まもり 8 / あつめる 35）などのパラメーターだけをJSONで変えて隊列の密度を作り分けています。
- **はやい（三角）**：ボーリングのピン配置のようにレベル1で9体を4行に並べ、レベルが上がるごとに外周を1層ずつ拡張していくアルゴリズムを実装しました。

```c++
// RingFormation::CalculatePositions（抜粋）
// リング ring（1始まり）: baseFollowers*ring 体を半径 radiusPerRing*ring に等間隔配置
for (int ring = 1; placed < count; ++ring)
{
    const int   ringCount = m_param->baseFollowers * ring;
    const float radius    = m_param->radiusPerRing * ring;
    for (int i = 0; i < ringCount && placed < count; ++i)
    {
        const float angle = startAngle + (float)i / ringCount * 2.0f * Math::PI;
        Vector3 pos = center;
        pos.x += radius * sinf(angle);
        pos.z += radius * cosf(angle);
        out.push_back(pos);
        ++placed;
    }
}
```

#### 効果の組み合わせ：コンポジット・ストラテジー構成

陣形ごとの効果（速度倍率・渦潮耐性・攻撃の無効化・迎え）を組み合わせるとき、if文の羅列にならないよう、`IFormationEffect` を起点にしたコンポジット・ストラテジー構成で設計しました。

- `IFormationEffect`：`GetSpeedMultiplier()` / `HasWhirlpoolResistance()` / `Enter` / `Update` / `Exit` を持つ、効果1つ分のインターフェース
- `FormationEffectChain`：複数の `IFormationEffect` を保持し、速度倍率は全エフェクトの**乗算**、渦潮耐性は全エフェクトの**OR**で合成する
- 各 `IFormation` はコンストラクタで具体エフェクトを組み合わせて `m_passive` に登録する

```c++
// DefenseFormation（まもり）のコンストラクタ（抜粋）
m_passive.AddEffect(std::make_unique<LevelSpeedEffect>(&param.passiveSpeedBase, &param.passiveSpeedPerLevel));
m_passive.AddEffect(std::make_unique<SpeedModifierEffect>(&param.passiveSpeedMultiplier));
if (param.passiveWhirlpoolResistance) m_passive.AddEffect(std::make_unique<WhirlpoolResistanceEffect>());
if (param.passiveBearAttackNullify)   m_passive.AddEffect(std::make_unique<BearAttackNullifyEffect>());

// 演出（見た目）は効果と分けて持つ
m_passiveVisual = std::make_unique<FormationAuraVisual>(EnFormationType::Defense,
    EnEffectKind::DefenseBarrierBegin, EnEffectKind::DefenseBarrierEnd,
    EnAuraFit::OuterRadius, EnAuraScale::Uniform, param);
```

効果はエフェクトのポインタ経由でパラメーターを読むので、JSONをホットリロードすると即座に反映されます。「はぐれた子の迎え」を足したときも、`FormationEffects.h` に `WildChildFetchEffect` を1つ追加して `GatherFormation` のコンストラクタで登録するだけで済み、既存の陣形クラスには手を入れていません。

#### FormationControllerによるレベル管理・入隊判定・範囲の可視化

`FormationController` は3種類の `IFormation` インスタンスを配列で保持し、現在の陣形への切り替え・座標計算の委譲・陣形レベル管理（満員になったリング数）をまとめて行います。入隊判定半径は「最外半径 + 入隊マージン」で求めます。

この入隊範囲を可視化するため、地形の起伏に貼り付く円 `TerrainCircle` と、それを束ねる `FormationRangeVisualizer` を実装しました。`TerrainCircle` は中心座標から `PhysicsWorld::Raycast` → `Ocean::SampleWaveHeight` の順に地表高さをサンプリングして円周上の各頂点のYを決定し、陸地でも海面でも地形に沿ったリングを描画します。  
これらは既存の `RenderingEngine` にゲーム側専用の描画クラスを差し込むための新インターフェース `ICustomRenderer` を経由して呼び出しており、エンジン側のフォワードレンダリングパスに独自メッシュ・独自シェーダー（`FormationRange.fx`）で割り込めるようにしました。

</details>

<details class="feature" id="陣形の演出とはぐれた子の迎え">
<summary>陣形の演出とはぐれた子の迎え</summary>

「今どの陣形か」をひと目でわかるようにするため、陣形ごとに親ペンギンの足元へ演出を出し、陣形「あつめる」には、群れの仲間がはぐれた子を迎えに行く効果を追加しました。

#### 演出は効果と分けて持つ

演出は `IFormationVisual`（`Enter` / `Update` / `Exit`）として効果のチェーンとは別に持たせ、`FormationController` が陣形に入ったとき・陣形中・抜けたときに呼びます。3陣形の演出は、どれも1つのクラス `FormationAuraVisual` の設定違いです。

| 陣形 | エフェクト | 大きさを合わせる円 | 広げる向き |
|---|---|---|---|
| はやい | 足元のオーラ | 隊列の最外半径 | 水平のみ |
| まもり | ドーム型のバリア | 隊列の最外半径 | XYZとも |
| あつめる | 足元のオーラ | 迎えの範囲 | 水平のみ |

大きさは「合わせる円の半径 ÷ エフェクトの大きさ1のときの半径」で求め、毎フレーム補間して追従させています。子ペンギンが入隊して隊列が広がると、演出も一緒にじわっと広がります。水平に広げる演出はYを1のまま残すことで、オーラが地面から浮かないようにしました。エフェクト1つ分の半径は `FormationVisualTuning.json` で陣形ごとに調整でき、デバッグビルドではファイルの更新を検知して読み直します。

陣形を抜けるときは、終了用のエフェクト（バリアが割れる演出など）を出します。このとき `FormationContext` の隊列半径はもう**次の陣形の値**になっているため、直前まで補間していた大きさで出すようにしています。

#### 迎えの組み合わせを純関数にする

あつめる陣形では、親から一定範囲（650 + 35 × 陣形レベル）に入ったはぐれた子へ、群れの仲間が1.5倍速で迎えに行きます。誰が誰を迎えに行くかは `FormationFetchRule.h` の純関数 `SelectPairs` で決めます。

```c++
// 範囲内の野良を親に近い順に見て、いちばん近い空いた仲間を1体ずつ割り当てる（抜粋）
for (const int wild : order)            // order: 範囲内の野良を親に近い順に並べた添字
{
    int best = -1;
    float bestSq = FLT_MAX;
    for (int f = 0; f < followerCount; f++)
    {
        if (used[f]) continue;
        const float distSq = DistanceSqXZ(followerPositions[f], wildPositions[wild]);
        if (distSq < bestSq) { bestSq = distSq; best = f; }
    }
    if (best < 0) break;                // 仲間が足りなくなったら打ち切る
    used[best] = true;
    pairs.push_back({ wild, best });
}
```

親に近い子から順に割り当てるので、仲間が足りないときは親の近くの子が優先されます。1体の仲間を2匹に割り当てないこと、高さを距離に入れないこと、同じ距離なら添字の小さい方を選ぶこと（毎フレーム組み合わせが入れ替わらないため）など、9つの約束を `SelfTest()` に書き、デバッグビルドのロード時に `K2_ASSERT` で確かめています。ゲームの状態に触れない純関数にしたので、ステージを動かさずに規則だけを検証できます。

</details>

<details class="feature" id="陣形ui">
<summary>陣形UI</summary>

画面左下に、現在の陣形のアイコンと名前、陣形レベル、次のレベルまでの隊員数ゲージをまとめた `FormationWheelMenu` を実装しました。現在の陣形アイコンを中央に大きく、LB/RBで切り替わる陣形アイコンをその左右に小さく並べ、切り替え中は各アイコンが横にスライドします（`FormationController::IsSwitchingFormation()` と連動して連続入力をロック）。

陣形を切り替えた瞬間には、黒帯が縦に開き、アイコンが左から・陣形名と副題（「子ペンギンが迎えにいく」など）が右から滑り込むカットインを出します。説明画面を削除したので、陣形の意味は切り替えたその場で覚えてもらう作りにしました。演出はタイマー1本から位置・スケール・αを直接計算しており、連続で切り替えたときは中身を差し替えて表示の頭から再生し直します。

座標・サイズ・色などの見た目パラメーターは `FormationWheelTuning.json` からホットリロードで調整でき、デザイン確認のたびにビルドし直す手間を無くしました。レベルアップの表示もこの枠のすぐ上に出し、画面の表示を四隅と上中央にまとめてプレイの中心を空けています。

</details>

<details class="feature" id="シャチ海だけを泳ぐ敵">
<summary>シャチ（海だけを泳ぐ敵）</summary>

<img src="Assets/Orca.gif" width="600">

海を泳いでいる子ペンギンだけを狙う敵「シャチ」を実装しました。陸ではシロクマ、海ではシャチに狙われるので、陸と海のどちらを通るかに判断が生まれます。

AIの状態（待機・探索・巡回・咆哮・追跡・攻撃・気絶）と遷移は、シロクマのAI（`EnemyController`）を `OrcaController` に1対1で写しています。差し替えたのは移動・標的の条件（泳いでいる子だけ）・アニメーションと深さの3点です。各状態の関数には対応する `EnemyController.cpp` の行番号をコメントで残し、シロクマのAIを直したときにシャチへ反映し忘れないようにしました。

#### 物理を使わず「地図」で海に閉じ込める

深い海には地形のコリジョンが無いため、物理演算では浅瀬の手前でシャチを止められません。そこでシャチからは剛体を外し、海に留める役目を `OrcaSeaGrid`（泳げる場所の地図）に任せました。

ロード時に、地形の高さから1辺25のセルを2種類に分けます。

- **海セル**：セル内3×3点の地形の高さの最大値が -6 以下で、外周の氷壁（原点から半径3700）の内側にある
- **航行可能セル**：海セルのうち、セル内のどの点からも海でないセルまで15以上離れている

シャチの移動は必ず `ResolveMove(from, to)` の戻り値で書き換えます。線分をセル半分以下の刻みで進め、各刻みで「そのまま → Xだけ → Zだけ → 止まる」の順に試すので、移動前が航行可能なら移動後も必ず航行可能です。体の幅は航行可能セルの段階で引いてあるため、移動時に体の大きさを考える必要がありません。壁沿いにはXだけ・Zだけの移動で滑っていきます。

#### 経路探索と連結域

流氷で区切られた海は、つながっていない複数の水域に分かれます。地図を作るときに航行可能セルへ連結域の番号を振っておき、シャチは自分が生まれた水域の中だけで目標を選びます。目標が泳げない場所にあるときは、同じ水域で最も近い航行可能な点へ向かいます。

目標まで航行可能セルだけを通る直線で行けるときは直進し、行けないときはA*（8方向、角の斜め抜けは禁止）で経路を探して、見通しの利く経由点を間引きます。探索用の作業配列は探索ごとの番号で使い回し、毎回の確保と初期化を避けています。

`OrcaSeaGrid` はエンジンのシングルトンに依存せず、地形の高さを関数で受け取ります。そのため、合成した地形で `SelfTest()` を回し、「航行可能な点から動いても航行可能のまま」「別の水域への経路は返さない」といった約束を確かめられます。

#### 深さで状態を見せる

シャチの高さは「波の高さ − 深さ」で決め、海のうねりに乗せています。追跡中は深さ48で背びれだけを水面に出し、噛みつくときは深さ15まで浮上して頭を25°持ち上げます。背びれが近づいてくるのが見えるので、プレイヤーは陸へ逃げるか「まもり」陣形で弾くかを選べます。

子を探す視線は、水面より少し上から水平に飛ばしています。シャチの位置（水面下）から飛ばすと地形の下をくぐって、流氷の向こうの子まで見えてしまったためです。

</details>

<details class="feature" id="敵の回り込み正面から襲わせる">
<summary>敵の回り込み（正面から襲わせる）</summary>

シロクマが画面の外や親ペンギンの背後から子ペンギンを襲うと、プレイヤーは気づけません。そこで知らせるUIを足すのではなく、**敵のほうがプレイヤーの見ている正面へ回り込んでから襲う**ようにしました。シロクマ（`EnemyController`）・シャチ（`OrcaController`）・渦潮（`WhirlpoolManager`）で共通の `PlayerFront` を使っています。

「正面」はカメラ前方のXZ成分、起点は親ペンギンの位置です（カメラが真上・真下を向いているときは親の向きを使います）。

#### 回り込みの状態

回り込みは `Idle`（直行）→ `Flanking`（回り込み中）→ `Done`（回り込み終了）の3状態で、次の条件で切り替えます。

| 条件 | 結果 | 理由 |
|---|---|---|
| 狙った子が親から450より遠い | 回り込まずに直行 | 群れから外れた子には「正面」が定義できない |
| 敵が正面のコーン（半角40°）に入った | 回り込み終了 → 突進 | 正面から見えている |
| 回り込み開始から5秒経過 | 回り込み終了 → 突進 | いつまでも襲ってこない状態を防ぐ |
| 回り込み中に、狙った子が親から900より遠くなった | 直行へ戻す | 子が群れから離れた |

攻撃するのは回り込み中でなく、かつ敵が画面に映っているときだけです。画面に映っているかは、`RenderingEngine` が持つフラスタムではなく、その時点のメインカメラの行列から組み直して判定します。`RenderingEngine` のフラスタムは描画の先頭で更新されるので、ゲームの更新中は1フレーム前の値になっているためです。

#### 円ではなく渦巻きで迫る

回り込み中は、親から見た敵の方位角を正面側へ最大45°回した点へ向かわせます。半径を一定にすると親の周りを円く回り続けるので、**正面に近づくほど半径を狙った子の距離まで縮め**、渦巻きを描いて正面から迫るようにしました。

```c++
// PlayerFront::StepApproach（抜粋）
const float step = min(fabsf(delta), leadAngle) * next.orbitSign;   // 正面寄りに回す角度
const float steerAngle = enemyAngle + step;

// 正面に近いほど子の距離まで縮める（円ではなく渦巻きで正面から迫る）
const float remainAngle = fabsf(delta) - fabsf(step);
const float spiral = clamp((remainAngle - frontHalfAngle) / (PI - frontHalfAngle), 0.0f, 1.0f);
const float innerRadius = min(targetToParent, params.orbitRadius);
// 先の点を純追尾すると軌道の内側へ落ちるので、その分だけ遠くに置く
const float steerDistance = (innerRadius + (params.orbitRadius - innerRadius) * spiral) / cosf(leadAngle);
```

回る向き（左回り・右回り）は一度決めたら保持します。敵がちょうど真後ろにいると、左右のどちらが近いかが毎フレーム入れ替わり、その場で震えてしまうためです。

`StepApproach` は「今の状態と1フレーム分の入力から次の状態を返す」純関数にしてあり、親やカメラを読むのは `GetFront` / `IsVisible` だけに限っています。直行・回り込みの開始・時間切れ・正面での終了などの約束は `SelfTest()` に書き、デバッグビルドのロード時に確かめています。

渦潮も同じ `PlayerFront` を使い、親の足元と背後を避けて、正面側かつ画面に映る位置にだけ発生させています。

</details>

<details class="feature" id="自動スライド">
<summary>自動スライド</summary>

<img src="Assets/AutoSlide.gif" width="600">

操作を減らすため、坂を下るときに自動で滑るようにしました。滑るかどうかの判定は `PenguinSlideRule.h` の `constexpr` 関数 `Decide` にまとめ、親ペンギンと子ペンギンで共用しています。

```c++
// 滑るかどうかを決める（抜粋）
if (!hasMoveInput) return EnDecision::Stand;
const bool isSlopeFaster = slopeSpeed > standingSpeed;   // 走るより速く滑れる坂か

if (!isSliding)  // 滑り始め：はっきりした下り坂（約3.4°）
    return (canStart && slope > SLOPE_ENTER && isSlopeFaster) ? EnDecision::Drive : EnDecision::Stand;

if (slope > SLOPE_KEEP && isSlopeFaster) return EnDecision::Drive;              // 滑り続け：緩い下り（約1.1°）でもよい
if (currentSpeed > standingSpeed * COAST_SPEED_MARGIN) return EnDecision::Coast; // 坂が終わっても勢いが残る間は滑る
return EnDecision::Stand;
```

自動にすると、ボタンなら起きなかった「滑ったり立ったりを細かく繰り返す」問題が出ます。そこで次の3つで防いでいます。

- **始めと続けでしきい値を分ける**（ヒステリシス）：滑り始めは約3.4°の下り、滑り続けは約1.1°の下りで判定し、坂の境目で状態が往復しないようにしました
- **走るより速い坂でだけ滑る**：緩すぎて滑るほうが遅い坂では走らせます
- **勢いで滑り続ける**（Coast）：坂が終わっても、速さが走る速さの1.05倍を上回る間は滑り続け、平地で急に立ち止まらないようにしました

規則のテストは `static_assert` で書いています（「緩い坂では滑り始めない」「勢いがなくなったら立つ」など8件）。規則を変えてテストが崩れるとビルドが通らないので、調整のたびに実行して確かめる手間がかかりません。

</details>

<details class="feature" id="レベルアップ演出">
<summary>レベルアップ演出</summary>

 <img src="Assets/LevelUp.gif" width="600">

陣形のリングが満員になり陣形レベルが上がった瞬間、親ペンギンの頭上にアイコンを表示する `LevelUpIconMenu` を実装しました。ワールド座標をスクリーン座標に変換して追従させつつ、上昇移動とフェードイン→待機→フェードアウトを行います。色のフェード自体は既存の `UIColorAnimation` に任せ、`LevelUpIconMenu` 側はフェードイン用アニメーションからフェードアウト用アニメーションへ差し替えるタイミング管理と移動更新だけに責務を絞ることで、既存のUIアニメーション基盤を再利用しつつ演出固有のロジックを薄く保っています。

</details>

<details class="feature" id="フィーバータイム">
<summary>フィーバータイム</summary>

 <img src="Assets/Fever.gif" width="600">

ステージ上の子ペンギンを全員捕獲した瞬間、または残り時間が一定を下回った瞬間のどちらか早い方で発生する「フィーバータイム」を実装しました。`FeverTimeManager` が発生条件の判定と、上空からの子ペンギン投下キューの管理（1回のフィーバーで投下する総数の上限、捕獲するたびにキューへ積み増す挙動など）をまとめて担当します。

フィーバー開始時には画面に「FEVER」の文字をF→E→V→E→Rの順に波打つようにジャンプさせながら登場させ、一定時間後に同じ順番でジャンプ退場させる演出を `FeverIconMenu` で実装しました。文字ごとに移動用のベジェ曲線とアルファ用のカーブを個別に持たせ、開始タイミングをずらして再生することで、文字が連鎖的にジャンプしているように見えるようにしています。

</details>

<details class="feature" id="ゲームカメラ躍動感と酔い対策">
<summary>ゲームカメラ（躍動感と酔い対策）</summary>

試遊で「カメラの動きが単調」というフィードバックを受け、既存の追従カメラ（右スティックによる注視点周りの回転）に、**躍動感を出す後処理レイヤー**と**衝撃演出**（画面揺れ）を追加実装しました。一方で、揺れや視野角変化は映像酔いの原因になりやすいため、カメラ演出の定番資料とアクセシビリティガイドラインに当たり、それらの指針に沿って設計・調整しています。

#### 速度連動の演出レイヤー（CameraSteering）

親ペンギンの速度に応じて、疾走感を出す3つの演出を掛けています。

- **視野角の拡大**：最高速時に60°→65°へ広げ、スピード感を強調
- **先読み**：注視点を移動方向へ最大55ユニットずらし、進行方向の視界を確保
- **低アングル**：高速時にカメラ高さを15ユニット下げ、地面の流れを強調

速度はステートマシンに依存せず**位置差分から推定**して平滑化しているため、どのキャラクターを追従していても機能します。平滑化はすべて時定数ベースの係数 `1 - exp(-Δt/τ)` で行い、フレームレートに依存しない追従になるようにしました。カメラ位置自体も時定数0.18秒のバネ追従にして、加速時はターゲットが画面の先へ引っ張り、停止時はふわっと収まる「遅れ」の気持ちよさを出しています（回転は操作遅延を出さないため即時反映）。

#### 画面揺れ：trauma方式＋連続ノイズ

咆哮（距離比例）・「まもり」陣形の弾き反撃・イグルー崩壊などの衝撃を画面揺れで表現する `StartShake` を `GameCamera` に実装しました。当初は毎フレーム乱数でカメラ位置をオフセットしていましたが、これは**60Hzの不連続な白色ノイズ**であり、ガタガタした動きが酔いを誘発します。GDC 2016 の講演 "Math for Game Programmers: Juicing Your Cameras with Math"（Squirrel Eiserloh）で示されている定石に沿って、次の形に作り直しました。

- **乱数ではなく連続ノイズで揺らす**：非整数比の2つのsin波（約13Hz＋8Hz）を合成した簡易Perlinノイズ。フレーム間が連続するため滑らかに揺れ、周期性も見えない
- **減衰はtrauma方式（残量の2乗）**：線形減衰よりも「ドンッと揺れてスッと収まる」立ち上がりと収束になる
- **揺れは画面の右・上方向のみ**：視線方向の揺れはズームの脈動に見えるため入れない。また上下動は横揺れより酔いやすいため、縦の振幅は横の0.7倍に抑制

#### 酔い対策の設計指針

Xbox Accessibility Guidelines や Game Accessibility Guidelines は、**視野角の変化・画面の上下動・持続的な揺れ**を映像酔いのトリガーとして挙げています。これを踏まえて次の方針で数値を決めました。

- 視野角の振れ幅は小さく（当初の10°から**5°**）、変化は時定数0.5秒でゆっくり
- 揺れは0.25〜0.5秒の**短いバースト限定**にし、持続的な揺れは使わない
- 上下方向の動き（低アングル降下・縦揺れ）は横方向より控えめにする

対象年齢の低いゲームであるため、派手さより「酔わないこと」を優先し、それでも感度の高いプレイヤー向けに揺れのON/OFF設定を用意することを次の課題としています。

**参考資料**
- [Math for Game Programmers: Juicing Your Cameras with Math（GDC 2016, Squirrel Eiserloh）](http://www.mathforgameprogrammers.com/gdc2016/GDC2016_Eiserloh_Squirrel_JuicingYourCameras.pdf)
- [Camera Shake（Roystan）](https://roystan.net/articles/camera-shake/)
- [Xbox Accessibility Guideline 117（Microsoft）](https://learn.microsoft.com/en-us/gaming/accessibility/xbox-accessibility-guidelines/117)
- [Game Accessibility Guidelines：Field of View](https://gameaccessibilityguidelines.com/if-the-game-uses-field-of-view-3d-engine-only-set-an-appropriate-default-for-the-expected-viewing-environment/)

</details>

<details class="feature" id="ステージ選択の決定演出">
<summary>ステージ選択の決定演出</summary>

ステージを決定した瞬間から、そのステージへ入っていく感覚を作るために、**画面中央へのズームイン＋白フェード**の演出を実装しました。ステージ選択画面には各ステージのプレイ映像がループ再生されているので、その映像へ吸い込まれていく形にしています。

#### 中央原点の座標系を利用する

UIの座標系が画面中央を原点にしているため、**位置とスケールの両方に同じ倍率を掛けるだけ**で中央への放射状のズームになります。倍率は経過時間の2乗カーブ（`1 + (最終倍率 - 1) × u²`）で上げていて、じわっと始まって最後に一気に寄る加速感を出しています。

ズームの後半に白フェードを重ね、白が満ちきったところで既存のシーン遷移（暗転→ロード）へつながります。演出とロードの境目が白で隠れるため、ステージ選択からインゲームまでが途切れずに見えます。

#### メニューは消してから寄る

当初は画面上の全パーツをまとめてズームさせていましたが、見出し・ステージ名のバブル・カーソル枠・操作ボタンまで一緒に拡大され、**文字やアイコンが四方へ散っていくのが目に入って「ステージへ入っていく」感覚が薄れて**いました。

そこで、決定した瞬間にメニュー類をすべて非表示にし、**ズームさせるのはステージ映像だけ**に変えました。実装上の注意点として、描画フラグを毎フレーム立て直している処理が先に走るため、演出側で毎フレーム消し直す必要がありました。

#### カーソル移動の手応え

決定前のカーソル移動にも、SEと合わせて**フレームが一瞬だけ拡大して戻るポップ**を入れています。0.15秒・1.2倍の短いもので、タイトル画面のカーソルと同じ挙動に揃えました。選択肢を移動しているという手応えが出て、入力が通ったかどうかが分かりやすくなります。

</details>

<details class="feature" id="子ペンギンの察知視界と音">
<summary>子ペンギンの察知（視界と音）</summary>

<img src="Assets/Perception.gif" width="600">

当初、子ペンギンは距離さえ近ければ壁の向こうにいる親にも無条件で寄っていきました。これでは「はぐれた子を探しに行く」という遊びが成立しないため、子が親を**視界と音で察知する**モデルを実装しました。

#### 察知の判定

親を知覚できたかどうかは、次の順で判定します。

1. **距離**：タイプ別の察知距離の内側にいるか
2. **視野角**：子の体の正面（移動方向ではなく `transform` の向き）から見て視野角の内側か
3. **遮蔽**：親との間に地形が挟まっていないか（レイキャスト）

3の遮蔽判定はコストが高いため、**子ごとにスロットをずらして8フレームに1回**だけ撃っています。子が100体でも1フレームあたり最大12.5本で、実際は距離と向きの足切りを通った子だけなのでさらに少なくなります。レイの視点は足元ではなく背丈70に対して**高さ42**から飛ばしています。足元どうしを結ぶと、なだらかな凸斜面でも地面をかすめて「見えていない」と誤判定するためです。

視界に入っていなくても、親のホイッスルや足音が聞こえれば**音だけ先に届きます**。この状態の子は頭上に「？」を出し、その場でゆっくり親のほうへ振り向きます。振り向いた結果、親が視界に入れば「！」を経て寄ってきます。振り向き中は旋回速度を落としているので、プレイヤーには「気づかれるまでの猶予」が生まれます。

#### タイプごとの個性を察知性能で作る

子ペンギンには5タイプありますが、配合比率だけでは実測しても個性が見えていませんでした。そこで**察知性能そのものをタイプ別のテーブル**にして差を付けました。

| タイプ | 察知距離 | 視野角 | 反応の遅さ | 性格づけ |
|---|---|---|---|---|
| まじめ | 420 | 120° | 0.2秒 | 一番よく気づく |
| 甘えん坊 | 360 | 100° | 0.3秒 | 親を探しているので広い |
| やんちゃ | 180 | 50° | 1.2秒 | よそ見をしていて気づかない |
| おっちょこ | 240 | 70° | 0.8秒 | どんくさい |
| 世話焼き | 300 | 90° | 0.4秒 | 標準 |

また、一度でも親を見た子が最後まで追い続けるとステージ中の子が全員集まってしまうため、知覚できない状態が**4秒**続いたら寄るのをやめてその場で待つようにしています。

#### シロクマからの逃走を最優先にする

シロクマに追われている子は、隊列復帰よりも**逃走を優先**します。クマが離れてからも1秒は逃げ続け（0にするとクマの脇をすり抜けた瞬間に立ち止まって不自然になる）、逃げ終わってから2秒は隊列に戻れません。この「集め直す時間」がないと、散った直後にその場で入隊し直してしまい、体験の谷ができませんでした。

逃走方向は1.5〜2秒ごとに選び直し、40%は直進、残りは左右45〜90度の回避にしています。まっすぐ逃げるだけだと群れが一方向に固まってしまうためです。

</details>

[⇑目次に戻る](#目次)

---

### 経路探索（歩行可否グリッドとフローフィールド）

<img src="Assets/IceFloeStage.gif" width="600">

ステージを**流氷原**（水路で分断された氷盤の集まり）に変えると、子ペンギンが絶壁へ泳ぎ続けたり氷盤の縁で挟まったりしたため、**簡易ナビゲーション `StageNavGrid` を実装**しました。

#### ハイトマップからグリッドを作る

**地形生成直後の頂点高さ配列を約40単位のセルに落とし、陸・水・通行不能（急斜面）に分類**します。

- 既存の配列を使うので、追加の読み込みやレイキャストは不要です。
- **水と陸の行き来を浜（低い陸セル）だけに許し**、登れない絶壁を経路上の壁にしました。

#### 用途によって2つのアルゴリズムを使い分ける

| 用途 | アルゴリズム | 理由 |
|---|---|---|
| 徘徊先の到達性チェック | A* | 1体・1回きりの単発クエリなので速い |
| 親への追従 | ダイクストラのフローフィールド | 目標1つ・探索元多数。全子で1つの場を共有できる |

**フローフィールドは親から全セルへの最短経路を1回で求めて全ての子で共有**し、0.5秒間隔で更新します。

- 子の数が増えても計算コストは増えません。
- 泳ぎのほうが速いので、水のコストを陸より安くしています。
- 隊列スロットの近くでは、粗いグリッドで寄せが乱れないよう直進に切り替えます。

[⇑目次に戻る](#目次)

---

## 5. パフォーマンス最適化・その他機能

### フラスタムカリング

 <img src="Assets/FrustumCulling.gif" width="600">

※デバッグ用にフラスタムを狭めています。

ビュープロジェクション行列の6平面で、画面外のオブジェクトを描画しない**フラスタムカリング**を実装しました。スポーン直後、ONでは安定して144fps、OFFでは140fpsを割ることが多々ありました。

|フラスタムカリングOFF|フラスタムカリングON|
|---|---|
|<img src="Assets/FPS_Slow.gif" width="600">|<img src="Assets/FPS_Fast.gif" width="600">|

| 工夫 | 効果 |
|---|---|
| AABBで粗判定し、交差したモデルだけポリゴン単位で細判定（静的モデルは頂点座標のAABB＋トライアングルカリング） | 描画するポリゴンを絞り込み |
| アニメーションモデルはボーン座標のAABBのみで判定し、キャラクターは細判定しない | スキニング再計算の高いCPU負荷を回避 |
| 巨大な1枚グリッドの海を、8×8のチャンク→セルの2段階AABB判定で絞る | 可視セルだけをGPUに送る |
| チャンクのY範囲をコンピュートシェーダーの波高さキャッシュから作る | 波の高さを反映したAABBで判定 |

[⇑目次に戻る](#目次)

---

### リソースの非同期読み込み

<img src="Assets/Load.gif" width="600">

BeastEngine に **`ResourceManager`** を実装し、モデル（tkm）・スケルトン（tks）・アニメーション（tka）のファイルIOをワーカースレッドで非同期に実行しています。ロード中もゲームループを止めないためです。

| 工夫 | 効果 |
|---|---|
| 重いファイルIOはワーカースレッド、グローバル状態に触れる登録・初期化はメインスレッド（`IsReady()` で完了確認 → `Finalize()` でバンク登録） | スレッド間でグローバル状態を共有しない |
| 同じパスの2回目以降はキャッシュから返す | 二重IOを防止 |
| `CharacterBase::Update()` で毎フレーム完了を確認し、`ModelRender` を初期化 | ロード中もゲームループが止まらない |

[⇑目次に戻る](#目次)

---

### ディザリング

<img src="Assets/Dithering.gif" width="600">

カメラとプレイヤーの間の遮蔽物を**ディザリング**で透過させました。最初のスイープテストによる検出では、オブジェクト全体や足元のオブジェクトまで半透明になったため、`RenderToGBuffer.fx` 内でカメラ→プレイヤーの円錐に入るピクセルだけを透過する方式に変えました。

| 工夫 | 効果 |
|---|---|
| フラグメントがカメラとプレイヤーの間にあるかを前後判定 | 足元など手前以外のオブジェクトを透過しない |
| 視線からの距離が外側半径以内かで円錐内判定 | 遮蔽している部分だけをピクセル単位で透過 |
| 内側半径（外側の70%）〜外側半径を `smoothstep` で補間 | 透過の境界をフェード |
| 4×4 Bayerパターンでピクセルを間引き、`clip()` で捨てる | ディファードレンダリングと相性が良い |

[⇑目次に戻る](#目次)

---

### 足跡デカールとディスクリプタヒープの上限

<img src="Assets/Footprint.gif" width="600">

地面に足跡を投影する**デカール**を実装しました。枚数を増やす過程で当たった上限から、多くを学びました。

| 問題 | 原因 | 対策・結果 |
|---|---|---|
| CPU時間の約29%をデカールのモデル再初期化が占める | 64枚の共有プールで種類違いの使い回しが起き、条件 `m_kind != kind` が真に。1回約10msの再初期化が118秒のステージで314回発生 | 種類別プールにして解消 |
| フィーバー時にクラッシュ | シェーダー可視ディスクリプタヒープの総数上限（≒4096）。デカール1枚がヒープを1個占有し、フィーバー時は全体で約3590個に達していた | 枠は100個強のため、合計104枚（雪64・草8・岩8・クマ24）で確定 |
| 初期化によるヒッチ | 1枚約8msの初期化をプレイ中に行うとヒッチ、一括で行うとロード画面が約2秒止まる | ロード中の `DecalPrewarm` で1フレーム6枚ずつ全スロットを事前初期化 |
| 足跡が見えない | 濃さではなく色が原因で、淡い氷面に溶けていた | 濃い青に変え、枚数はそのままで見えるように |

プロファイラで `ModelRender::InitFromLoaded`（29.03%）が原因と判明しました。

<img src="Assets/profiler2.png" width="900">

<img src="Assets/profiler1.png" width="900">

[⇑目次に戻る](#目次)

---

### ロード時間の短縮（時分割ロードとシェーダーキャッシュ）

ステージ開始時の5〜6秒のフリーズを、計測で原因を特定したうえで**最大510msに短縮**しました。

| 段階 | 内容 |
|---|---|
| 問題 | ステージ開始時に5〜6秒フリーズする |
| 計測 | 50msを超えたフェーズだけを `Logs/load_trace.txt` に記録 |
| 原因 | シェーダーの実行時コンパイル（1つ数百ms）、地形の初期化（約1.5秒）、ミニマップアイコン生成（約1.3秒、後に削除）、BGMの初回再生（16MB同期読み、約1.3秒）、デカールの事前初期化（約2秒） |
| 対策1 | コンパイル済みバイトコードを `ShaderCache/` に保存。`Assets/shader` 全体の最新mtimeでincludeの編集も検知し、書きかけ `.cso` で起動不能になる欠陥はサイズ照合と一時ファイル経由の保存で修正 |
| 対策2 | 地形の初期化を1フレーム50ms以下の時分割ステートマシンに分割（テクスチャは1フレーム1枚ずつ・1枚約40ms・全11枚、チャンク別ModelRenderは25msの予算内で数個ずつ） |
| 対策3 | BGMを別スレッドで先読みし、OSのファイルキャッシュに載せる |
| 結果 | フリーズは最大510msに。ロード合計時間はほぼ同じですが、アイコンが最後まで回り「進んでいる」と伝わるようになった |

[⇑目次に戻る](#目次)

---

### GPUデバイスロストの原因調査（DRED）

2周目以降で必ず起きるクラッシュを、DirectX 12 の **DRED** で調査基盤を作って特定しました。落ちる場所は毎回違い、いずれもデバイスロストの巻き添えでした。

| 段階 | 内容 |
|---|---|
| 問題 | `DescriptorHeap::Commit` でabort、フィーバー開始時に `OceanMesh::DispatchWaveCS` でアクセス違反、ステージ開始直後に `IndexBuffer::Copy` でアクセス違反 |
| 調査基盤 | デバイス作成**前**に breadcrumbs / page fault を有効化し、理由・VRAM・全コマンド履歴・ページフォルトをレポート出力（Map失敗時も必ず書く）。`BeginRender` / `EndRender` で `GetDeviceRemovedReason` を毎フレーム確認し、描画パス名とモデル名をパンくずに残す。環境変数で全難易度を無入力周回する自動プレイも用意 |
| 絞り込み | 理由は `DXGI_ERROR_DEVICE_HUNG`（TDR）、VRAMは3.9/7.2GBで枯渇ではない。モデル名マーカーの無いドローでハングしており、`ModelRender` を通らないデカールと特定 |
| 原因 | デカールが破棄済み地形テクスチャのSRVを握ったまま描画していた。プール分割前は314回の再初期化で偶然隠れていた |
| 対策 | 地形に世代番号を持たせ、変われば再初期化（アドレス再利用の誤判定を防ぐため） |
| 副産物 | 1周ごと最大164体分の子ペンギンのリークも発見 |

[⇑目次に戻る](#目次)

---

## 6. 開発プロセス・ボツ案

### 未使用機能

実装済みですが、今作では使っていない機能です。

#### リムライト

`DeferredLighting.fx` で、ディレクションライトの結果に加算する形で実装しています。現在は強度パラメータで無効化しています。

#### トゥーンシェーディング（陰の段差）

`toon.fx` に実装し、陰の段階数・閾値・段ごとの色を設定でき、`ModelRender` からモデル単位で有効化できます。**陰がくっきり段になる見た目が絵本調のアートに合わなかった**ため、使っていません。

当初は輪郭線もトゥーンの一部で、トゥーンを有効にしないと使えませんでした。輪郭線は視認性のために必要だったので、描画経路から切り離して使っています（[キャラクターのアウトライン](#キャラクターのアウトライン)）。

### 遊びを絞るために削除した機能

遊びの中心を「子ペンギンを集めて、敵から守る」に絞るため、画面の情報と操作を減らしました。以下は、そのために削除した機能の技術解説です。

| 削除した機能 | 内容 | 技術的なポイント | 代わりにしたこと |
|---|---|---|---|
| [ウルト](#ウルトシステム)（と陣形「円陣」） | 陣形ごとの必殺技 | 陣形と同じ効果チェーンを流用。アイコンの形を保って塗り上がるゲージシェーダー | 陣形を3つに絞り、[陣形ごとの効果と演出](#陣形の演出とはぐれた子の迎え)をはっきりさせた |
| [サブカメラ（小窓）](#サブカメラ小窓描画) | 狙われた子ペンギンを別視点の小窓に映す | ビュー単位で描画パスを回す `RenderViewContext` | [敵が正面へ回り込んでから襲う](#敵の回り込み正面から襲わせる)ようにした |
| [危険矢印UI](#危険矢印ui) | 狙われた子ペンギンの方向を矢印で示す | 画面の内外で矢印を自動で切り替え。定数をヘッダーに一元化 | 同上 |
| [初回操作ヒント](#初回操作ヒント) | 操作を初めて使う場面でヒントを表示 | 状況をきっかけに1回だけ表示。文字は画面に固定して酔いを防ぐ | 操作自体を減らした（ジャンプの削除、[スライドの自動化](#自動スライド)） |

このほか、ミニマップ、ジャンプ、甘えん坊の子ペンギンが親を遅くする仕組みも削除しています。

<details class="feature" id="ウルトシステム">
<summary>ウルトシステム</summary>

| ウルトチャージ中 | ウルト発動可能 | ウルト発動中 |
| ------- | ------- | ------- |
|<img src="Assets/Ult_Charge.gif" width="600">| <img src="Assets/Ult_CanActive.gif" width="600"> | <img src="Assets/Ult_Active.gif" width="600"> |

陣形ごとの必殺技です。ゲージが溜まるとLT/RTで発動でき、陣形ごとに固有の効果（速度アップ・渦潮耐性・シロクマ攻撃無効化・ペンギン呼び出しなど）が一定時間かかります。

効果の組み立ては[陣形のパッシブ](#効果の組み合わせコンポジットストラテジー構成)と同じ `FormationEffectChain` を使い、各陣形に「ウルト中のみ有効な `m_ult`」をもう1本持たせていました。

```c++
// ClusterFormation（密集陣）のウルト効果の組み立て例
m_ult.AddEffect(std::make_unique<WhirlpoolSpeedBoostEffect>(&param.ultWhirlpoolBoostMultiplier));
if (param.ultBearAttackNullify)
{
    m_ult.AddEffect(std::make_unique<BearAttackNullifyEffect>());
}
m_ultVisual = std::make_unique<UltEffectCluster>();  // ウルト演出（ビジュアル）は効果と分離して所有
```

#### UltControllerによる発動・タイマー管理

`UltController` はこのエフェクトチェーンと演出（`IUltEffect`、非所有ポインタ）を受け取り、発動・毎フレーム更新・クールダウン管理を担当します。効果と演出の所有権はどちらも `IFormation` 側が持ち、`UltController` は陣形切り替え時に `SetUlt()` で参照を差し替えるだけにすることで、陣形をまたいだウルトの状態遷移でも安全に破棄・切り替えができるようにしています。  
また、チャージ中（クールダウン中）とディスチャージ中（発動中）のループSEの再生・停止も `UltController` 側で状態同期しており、シーン破棄時だけでなく、それを経由しない破棄経路でも鳴りっぱなしにならないようデストラクタで明示的に停止する保険を入れています。

#### LinearFillGauge：アイコンの形を保ったまま塗りつぶすゲージシェーダー

ウルトのクールダウンゲージには、アイコンの絵柄を保ったまま下から上へ色が塗り上がっていく表現が欲しかったため、専用シェーダー `LinearFillGauge.fx` を新規実装しました。

```hlsl
// UV.y は 0(画像の上端) 〜 1(画像の下端)。下端から g_fillAmount の割合だけ塗りつぶす
float fillLine = 1.0f - g_fillAmount;
float fillMask = smoothstep(fillLine - AA, fillLine + AA, In.uv.y);
float4 tint = lerp(g_baseColor, g_fillColor, fillMask);
float4 color = float4(tint.rgb, tint.a * texAlpha);
```

テクスチャのアルファ値（アイコンの形）はそのまま活かしつつ、UV.y方向のしきい値を `smoothstep` で滑らかにブレンドすることで、スケールを変えずにアンチエイリアスのかかった塗り分けを実現しています。BeastEngine側には対応する `LinearFillGaugeRender`（`IRenderer` 派生）を追加し、ゲーム側からは `UIParts.h` の `UILinearFillGauge` を通して他のUI部品と同じ感覚で `SetFillAmount()` を呼ぶだけで使えるようにしました。

ウルト発動時には、カメラが注視点へ一瞬寄って戻る**パンチイン**（7%・0.3秒）をスローモーション・ラジアルブラーと同時に発火させ、「タメ」の瞬間を作っていました（[ゲームカメラ](#ゲームカメラ躍動感と酔い対策)）。

ウルトの削除に伴い `UltController` とウルト用UIは削除しました。`LinearFillGauge.fx` とその描画クラスはエンジン側に残っていますが、現在は使っていません。

</details>

<details class="feature" id="サブカメラ小窓描画">
<summary>サブカメラ（小窓描画）</summary>

※ ゲームからは削除しましたが、ビュー単位で描画パスを回す `RenderViewContext` / `ExecuteViewPass()` の構成はエンジンに残っています。

 <img src="Assets/SubCamera.gif" width="600">

シロクマに狙われた子ペンギンを別視点で映す**ピクチャー・イン・ピクチャー**（小窓）を実装しました。

#### レンダリングパイプラインへの組み込み

`RenderViewContext` という構造体を新設し、GBuffer・レンダーターゲット・フラスタム・カメラをビュー単位でまとめて管理できるようにしました。  
`RenderingEngine` はメインカメラ→サブカメラの順に `ExecuteViewPass()` を呼び出し、**各ビューで独立した描画パスを実行**します。

```
[メインカメラ] → GBuffer → ディファードライティング → ブルーム → トーンマップ → メインRT
[サブカメラ]  → GBuffer → ディファードライティング →           トーンマップ → サブRT
                                                                                ↓
                                                                   画面上にスプライトとして合成
```

サブカメラのビューにはブルームを掛けず、メイン画面と色味を揃えるためのトーンマップだけを適用することで、描画コストを抑えています。

#### SubCameraManagerによる制御

`SubCameraManager` は `CameraSystem` に対してサブカメラの生成・破棄を指示するとともに、小窓スプライトのスライドイン・アウトアニメーションを管理します。  
ポーズ画面表示中は `SetRenderingBlocked(true)` で描画をスキップし、タイトル遷移時は `ForceEnd()` でアニメーションを省いて即時消去できるようにしました。

</details>

<details class="feature" id="危険矢印ui">
<summary>危険矢印UI</summary>

映像は[サブカメラ](#サブカメラ小窓描画)の節と同じです。

シロクマに狙われている子ペンギンをプレイヤーに知らせるため、**危険矢印UI**を実装しました。  
ターゲットがカメラのフラスタム内にいるか外にいるかで、矢印の種類と配置を自動的に切り替えます。

#### フラスタム外：edge arrow

ターゲットが画面外にいる場合、**画面中央を基点とした円の縁（半径300px）に矢印を配置**し、ターゲットの方向を指し示します。  
ターゲットのワールド座標をスクリーン座標に変換し、画面中心からの角度を `atan2` で求めて円縁上の座標と回転角を算出しています。

#### フラスタム内：overhead arrow

ターゲットが画面内にいる場合、**ターゲットの真上に下向きの矢印を配置**し、一目でどの子ペンギンが狙われているかわかるようにしました。

#### サブカメラとの連動

どちらのケースでも、最もカメラに近い攻撃対象が `SubCameraManager` を通じてサブビュー（小窓）に映し出されます。  
ただしターゲットが十分近く（距離1000未満）かつフラスタム内にいる場合は、プレイヤーが目視できる状況なのでサブビューを非表示にします。

#### DangerArrowCalcによる定数の一元管理

矢印の配置計算に使う定数（円半径・オフセット・回転角）と計算関数は `DangerArrowCalc.h` に分離しました。  
`DangerArrowSystem` と `TutorialController` の両方がこのヘッダーを参照することで、**チュートリアルの矢印と実戦の矢印が常に同じ位置・角度で表示される**ことを保証しています。

</details>

<details class="feature" id="初回操作ヒント">
<summary>初回操作ヒント</summary>

遊び方を伝えるためにチュートリアルステージを用意していましたが、本編と別の場所で操作を説明しても覚えてもらえず、かつ本編に入る前に離脱される問題がありました。そこで、**その操作を使うべき状況が初めて発生した瞬間**にボタンアイコンと短文をポップ表示する仕組みへ置き換えました。

| ヒント | 発生条件 |
|---|---|
| Y（よびもどし） | 自分の隊列がシロクマに襲われた |
| LT/RT（ウルト） | ウルトゲージが初めて満タンになった |
| B（そっと歩く） | 寝ているシロクマに近づいた |
| X（すべる） | 下り坂にさしかかった |

表示は全難易度共通で、1プレイにつき各ヒント1回だけです。「操作を知りたくなった瞬間」にだけ出るので、既に分かっているプレイヤーの邪魔になりません。

表示位置は**画面中央上部に固定**しています。当初はヒントを対象キャラクターの頭上に出そうとしましたが、動くものに追従する文字は読もうとして目で追うことになり、映像酔いの原因になります。読ませる文字は画面に固定する、というルールをここで決めました。

なお、この作業中に「そっと歩く」の到達可能距離が実質機能していないことが分かりました。ヒントの発生距離を決めるために実測したところ、走って近づくとシロクマは350前後で起きてしまい、当時の判定距離200には**そもそも到達できなかった**ためです。判定距離を600へ広げ、ヒントの発生距離と揃えました。

このヒントシステムが機能することを確認したうえで、**チュートリアルステージは削除しました**（[開発プロセス・ボツ案](#ボツにした機能)）。

</details>

### ボツにした機能

#### チュートリアルステージ

専用ステージで、かまくら・シロクマ・渦潮・子ペンギンの各タイプに近づくと解説ウィンドウが出るチュートリアルを作っていました。試遊で次の問題が分かり、ボツにしました。

- 本編と別の場所で説明されても、操作が身につかない
- 途中で飽きて、本編に入る前に離脱される
- 説明を読む間ゲームが止まり、テンポが悪い

「教えてから遊ばせる」のをやめ、「**遊んでいる最中に、必要になった瞬間だけ教える**」[初回操作ヒント](#初回操作ヒント)に置き換えました。ヒントが機能することを確かめてから、専用シーン・進行制御・解説ウィンドウ・専用アセットごと削除しています。タイトルとポーズメニューの「あそびかた」画面は別機能なので残しています。

[⇑目次に戻る](#目次)
