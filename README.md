# Breath of Tokyo Trains Codex

東京圏の主要鉄道路線の混雑データを、24時間のタイムラプスとして可視化する縦長Webアプリケーションです。朝夕のラッシュをネオンの脈動として描きます。

## Quick Start

```bash
docker compose up -d
```

`http://localhost:8887` でメインアプリを開けます。

## Contents

- `src/index.html`: メインのヒートマップ体験
- `src/summary.html`: 動画冒頭向けの要約ページ
- `src/narration-script.json`: ナレーション生成用メタデータ
- `doc/ARCHITECTURE.md`: 構成とデータフロー

## Data Sources

- 国土交通省 国土数値情報 鉄道データ `N02-23`
- 国土交通省 都市鉄道混雑率調査 `令和6年度`
