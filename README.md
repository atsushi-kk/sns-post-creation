# SNS投稿作成スキル（sns-post-creation）

Claude Code 用の SNS 投稿作成スキル。Instagram / TikTok / X / Threads / YouTube に対応。

「**誰に・何を・どうやって届けるか**」を突き詰めるための判断軸とワークフローを提供する。

## 概要

- **大原則**：SNS投稿作成の本質と5つの前提
- **3つのワークフロー**：媒体特性別に分類
  - A: Instagram / TikTok（縦型ショート動画＋画像）
  - B: X / Threads（テキスト中心）
  - C: YouTube（横長動画＋ショート動画）
- **リファレンス**：アカウント設計、主な投稿目的、ターゲットにとっての価値
- **媒体別ゲーム性**：5媒体それぞれのアルゴリズム・特性・伸びる型

## 対応媒体・フォーマット

| 媒体 | 対応フォーマット |
|---|---|
| Instagram | リール / フィード／カルーセル / ストーリーズ |
| TikTok | ショート動画 |
| X | 単発ツイート（テキスト/画像/動画）/ スレッド |
| Threads | 単発投稿（テキスト/画像/動画） |
| YouTube | 横長動画 / ショート動画 |

## インストール

Claude Code の skills ディレクトリにクローンする：

```bash
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/atsushi-kk/sns-post-creation.git
```

Claude Code を再起動すると、`sns-post-creation` スキルが認識されます。

## 使い方

Claude Code のセッション中に SNS 投稿作成に関する依頼をすると、自動的にスキルが呼び出されます。

例：

- 「Instagram のリール投稿を考えて」
- 「TikTok でバズる動画の構成を作りたい」
- 「YouTube のサムネと台本を作って」
- 「X でこの商品を訴求する投稿を作って」

## 構成

```
sns-post-creation/
├── SKILL.md                  # スキル本体（大原則・5つの前提・ワークフロー）
├── references/
│   ├── account-design.md     # アカウント設計
│   ├── post-purposes.md      # 主な投稿目的
│   └── value-types.md        # ターゲットにとっての価値
└── platforms/
    ├── instagram.md          # Instagramのゲーム性
    ├── tiktok.md             # TikTokのゲーム性
    ├── x.md                  # Xのゲーム性
    ├── threads.md            # Threadsのゲーム性
    └── youtube.md            # YouTubeのゲーム性
```

## ライセンス

[MIT License](LICENSE)
