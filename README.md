# Podcast 自動パイプライン（Imagine This… → 日本語訳）

- 対象: BCG「Imagine This…」(Captivate RSS)
- 処理: RSS検知 → 音声DL → 英語文字起こし（OpenAI） → 日本語要約/翻訳/イディオム抽出（ChatGPT） → Assistants API Vector Store に格納
- プロジェクトID: podcast日本語訳

## 使い方（GitHub Actions）
1. このフォルダ一式を新規GitHubリポジトリにアップロード
2. GitHubの `Settings > Secrets and variables > Actions > New repository secret` で以下を追加：
   - `OPENAI_API_KEY` : あなたのOpenAI APIキー
3. コミット後、ワークフローは 30分おきに自動実行（手動実行も可）

## ローカルで試す場合（任意）
```bash
pip install -r requirements.txt
cp .env.template .env
# .env を開いて OPENAI_API_KEY を貼り付け
python main.py
```
