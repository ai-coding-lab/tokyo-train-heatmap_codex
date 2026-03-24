# Breath of Tokyo Trains Codex - アーキテクチャ

## ディレクトリ構成

```text
tokyo-train-heatmap_codex/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── doc/
│   └── ARCHITECTURE.md
└── src/
    ├── index.html
    ├── summary.html
    ├── narration-script.json
    └── data/
        ├── congestion_data.json
        ├── tokyo_geography.json
        └── tokyo_rails.geojson
```

## 使用ライブラリ

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| Runtime | Vanilla JavaScript | ES2020+ | Animation, data loading, control logic |
| Rendering | Canvas API | Native | Rail map, glow layers, particles, HUD effects |
| Styling | CSS3 | Native | Portrait layout, neon HUD, summary animations |
| Map Background | Stadia Maps Alidade Smooth Dark | Raster | Retina dark basemap backdrop |
| Server | Nginx | Alpine | Static file hosting |
| Container | Docker Compose | v2 | Local launch on port `8887` |

## コンテナレベルデータフロー

```mermaid
flowchart LR
    Browser["Mobile Browser / Desktop Browser"]
    Nginx["Nginx Container :8887"]
    App["index.html / summary.html"]
    Rail["tokyo_rails.geojson"]
    Geo["tokyo_geography.json"]
    Congestion["congestion_data.json"]
    Narration["narration-script.json"]
    Stadia["Stadia Maps raster tiles"]

    Browser -->|HTTP GET| Nginx
    Nginx --> App
    Nginx --> Rail
    Nginx --> Geo
    Nginx --> Congestion
    Nginx --> Narration
    App -->|fetch| Rail
    App -->|fetch| Geo
    App -->|fetch| Congestion
    App -->|fetch raster tiles| Stadia
```

## モジュールレベルデータフロー

```mermaid
flowchart TB
    Load["loadData()"]
    Prep["preprocessRailData()"]
    Group["group lines by operator+line"]
    Tiles["primeMapTiles()"]
    State["state"]
    Time["getLineCongestion()"]
    Camera["updateCameraTarget()"]
    Render["animate()"]
    Bg["drawBackground() / drawMapBackdrop()"]
    Rails["drawRailNetwork()"]
    Fx["drawPulseRings() / drawScanline()"]
    Hud["updateHud()"]
    Controls["setupControls()"]

    Load --> Prep
    Prep --> Group
    Group --> Tiles
    Tiles --> State
    Controls --> State
    State --> Time
    State --> Camera
    Time --> Render
    Camera --> Render
    Render --> Bg
    Render --> Rails
    Render --> Fx
    Render --> Hud
```

## 状態遷移図

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Running: datasets loaded
    Running --> Locked: user scrubs timeline
    Locked --> Running: play pressed
    Running --> Paused: tap canvas
    Paused --> Running: tap canvas

    state Running {
        [*] --> Calm
        Calm --> MorningRush: 07:00-09:00
        MorningRush --> Daytime: after 09:00
        Daytime --> EveningRush: 17:00-20:00
        EveningRush --> Night: after 20:00
        Night --> Calm: after midnight
    }
```

## 実装メモ

- 投影は東京圏向けの単純な線形投影を使い、カメラの平行移動とズームだけを掛ける。
- 路線は `operator + line` 単位に集約し、`peak` 混雑率に加えて路線ごとの時間位相と朝夕バイアスで負荷差を作る。
- 背景は Stadia Maps の `Alidade Smooth Dark` ラスタタイルを敷き、その上に地形線とベース路線を重ねる。
- 描画負荷を下げるため、feature 単位ではなく路線グループ単位で描画し、エフェクトもパルスとスキャンラインに絞る。
- `summary.html` は JavaScript に依存せず、CSS/SVG アニメーションのみで 5 秒以内に全要素を提示する。
