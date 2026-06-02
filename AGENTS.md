# novel2hermes — OpenCode 移植版

## このプロジェクトの目的

[novel2hermes_jp](https://github.com/kgmkm/novel2hermes_jp)（Hermes Agent スキル）を OpenCode で動作するよう再構築したもの。日本語小説の企画・執筆・推敲をエージェントワークフローとして実行する。

## アーキテクチャ（novel2hermes_jp からの変更点）

| Hermes Agent 機能 | OpenCode での対応 |
|---|---|
| `fact_store` (vecmemori) | 未実装 — プロジェクト内 `.md` ファイルが正規原典。ファイル読み書きで代替する |
| `session_search` | OpenCode の履歴検索で代替 |
| `memory` (built-in) | OpenCode の知識グラフ（memory tools）で代替 |
| `/compress` | OpenCode に同等機能なし — エージェント自身がコンテキスト管理する |
| `hermes chat -q -m MODEL --provider` | OpenCode の `opencode` CLI または task カテゴリ切り替えで代替 |

## 前提ツール（インストール済み）

**全て `~/vecmemori/.venv/` にインストール済み。** `source ~/vecmemori/.venv/bin/activate` で有効化。

| ツール | 状態 | 補足 |
|---|---|---|
| **vecmemori** | ✅ `~/vecmemori/` | FTS5 + ruri-v3 日本語埋め込み（1.2GBモデル実済） |
| **hermes-fake-moa** | ✅ `~/.hermes/skills/hermes-fake-moa/` | SKILL.md 完備 |
| **Python 3.12** | ✅ システム標準 | |
| **uv** | ✅ 0.11.16 | |
| **fugashi + unidic-lite** | ✅ vecmemori venv 内 | MeCab不要（fugashi単独動作） |
| **ruri-v3-310m** | ✅ `~/.cache/vecmemori/models/` | 768次元日本語埋め込み |

### 制約

- **`sudo` 要パスワード** — `mecab` パッケージ（システム apt）は未インストール。fugashi + unidic-lite で代替済み。システム MeCab が必要なら `sudo apt install -y mecab mecab-ipadic-utf8 python3-mecab` を手動実行
- **GPU (GTX 1050 Ti) 動作確認済み** — CC 6.1 に対し `torch 2.12.0+cu126`（CUDA 12.6 版）で GPU 利用可能。ただし CC 6.1 は FP16/ Tensor Core 非対応のため、推論自体は動くが高速化は限定的
- **vecmemori API**: `MemoryStore.add_fact()` / `FactRetriever.search()` で操作。結果は `dict`（`.content`, `.category`, `.score` 等のキー）

## ディレクトリ構造（企画作成後に生成）

```
{project-root}/
├── AGENTS.md              ← このファイル
├── proposal.md             ← 企画書
├── character/              ← キャラ設定（1ファイル1キャラ or 1バージョン）
├── worldbuilding/          ← 世界観設定
├── plot/                   ← プロット（1ファイル1章）
└── novel/                  ← 執筆原稿（リビジョン番号付き）
```

- `.md` ファイルが**正規原典**（人間の編集用）
- vecmemori は AI の**一次情報取得手段**（高速検索・矛盾検出用）だが、OpenCode では利用任意
- 人間が `.md` を編集したら、エージェントに「設定ファイルを更新しました」と伝える（ファイル再読込と vecmemori 同期のトリガー）

## ワークフロー（鉄則：順序厳守）

### 1. 企画フェーズ（世界観 → キャラ → プロットの順）
- `proposal.md` 作成（タイトル・ジャンル・あらすじ・テーマ・感情曲線・アウトライン）
- ディレクトリ作成: `mkdir -p character plot novel worldbuilding`
- 世界観保存 → キャラ詳細シート作成（36項目テンプレート） → プロット保存
- **企画なしに執筆しない。世界なくしてキャラは決まらない。**

### 2. 執筆フェーズ
- 執筆前に vecmemori 検索で設定確認（`.md` 全読込は非推奨 — トークン消費大）
- 三人称過去形。キャラの口調は一貫させる
- 五感ローテーション: シーンごとに視覚以外の感覚を2つ以上
- 比喩: シーンごとに1〜2個。クリシェ回避
- 執筆後、新設定・伏線を `.md` に追記

### 3. 推敲フェーズ
- 論理整合性・文体・時代考証・読者視点の4軸
- 複数LLMによるMoA推敲が効果的（`hermes-fake-moa` 必須）
- 推敲時の情報取得も vecmemori 優先。`.md` 全読込不要

## 主要な参照ファイル

`~/novel2hermes_jp/references/` 以下に全ワークフロー詳細がある:

| ファイル | 内容 | いつ読むか |
|---|---|---|
| `planning-workflow.md` | 企画フェーズ（1-1〜1-6） | 企画開始時 |
| `writing-workflow.md` | 執筆（2-1〜2-3） | 執筆開始時 |
| `revision-workflow.md` | 推敲（Phase A/B/C + MoA） | 推敲時 |
| `moa-manual-orchestration.md` | MoAモデル選択・プロバイダ・実行コマンド | MoA実行時 |
| `character-template.md` | 36項目キャラ詳細シート | キャラ作成時 |
| `fact-store-reference.md` | vecmemori 操作全アクション | vecmemori操作時 |
| `metaphor-guide.md` | 比喩ガイド | 執筆時任意 |
| `sensory-rotation.md` | 五感ローテーション | 執筆時任意 |
| `illustration-guide.md` | 挿絵生成（ComfyUI/GPT-Image連携） | 挿絵生成時 |
| `project-init.md` | vecmemori セットアップ | 初回セットアップ時 |
| `scripts/list-models.py` | 全プロバイダのモデル一覧出力 | MoAモデル選定時 |

## テスト

```bash
# プロジェクトルートから
python3 -m pytest tests/ -v
# または単一テスト
python3 -m pytest tests/test_xxx.py -v -k "test_name"
```

（テストフレームワークはプロジェクト進化に応じて確定。初期は `pytest` 想定。）

## スタイル規約

- **文体**: 三人称過去形（キャラの口調は一貫）
- **五感**: 各シーン視覚＋2感覚以上
- **比喩**: 1シーン1〜2個。クリシェ禁止、作品世界内の媒体から選択
- **キャラ名初出**: ふりがな必須（例: `灯（あかり）`）
- **括弧**:  `「」`（台詞）、`『』`（強調/作品タイトル）、`（）`（補足/心内）
- **禁止**: 著作権侵害、差別的表現、時代錯誤語彙

## セットアップ（初回のみ）

```bash
# vecmemori
git clone https://github.com/iwaan10000vr/vecmemori.git ~/vecmemori
cd ~/vecmemori
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -e ".[hermes,ja]"

# 日本語埋め込みモデル（ruri-v3-310m、約1.2GB）
source .venv/bin/activate
hf download cl-nagoya/ruri-v3-310m --local-dir ~/.cache/vecmemori/models/ruri-v3-310m

# hermes-fake-moa（MoA推敲用）
mkdir -p ~/.hermes/skills
git clone https://github.com/kgmkm/hermes-fake-moa.git ~/.hermes/skills/hermes-fake-moa
```

### vecmemori の基本操作

```bash
source ~/vecmemori/.venv/bin/activate
python3 -c "
from vecmemori import FactRetriever, MemoryStore
store = MemoryStore(db_path='facts.db')
store.add_fact('内容', category='character')
retriever = FactRetriever(store=store)
results = retriever.search('検索クエリ')
"
```

## 参考リポジトリ

- `~/novel2hermes_jp/` — オリジナル Hermes Agent スキル（全ワークフローの正規原典）
- `https://github.com/kgmkm/hermes-fake-moa` — MoA 並列実行スキル
