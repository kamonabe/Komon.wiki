# Komon 利用ガイド（導入・運用・スクリプト解説）

本ページでは、Komonを使い始めるにあたっての導入手順、運用方法、各スクリプトの役割などを包括的に解説します。

---

## ✅ 推奨動作環境

- OS: AlmaLinux 9.x（他のRHEL系でも可）
- Python: 3.10〜3.12
- 必要モジュール:
  - `psutil`
  - `PyYAML`
  - `requests`

```bash
pip install -r requirements.txt
```

---

## 🚀 初期導入手順

```bash
git clone https://github.com/kamonabe/Komon.git
cd Komon
bash init.sh
komon initial
komon advise
```

- `init.sh`: 初期フォルダ・ファイルを生成します。
- `komon initial`: 設定テンプレートや説明ファイルを確認できます。
- `komon advise`: CLIで実行可能な改善提案と警戒通知が表示されます。

---

## 🧠 各スクリプトの役割（概要）

| スクリプト | 用途 |
|------------|------|
| `main.py` | CPU/メモリ/ディスクの使用率を監視し、通知します |
| `main_log_monitor.py` | ログ行数の急増を検知します |
| `main_log_trend.py` | 過去ログの傾向を比較し、トレンド変化を通知します |
| `advise.py` | CLIで対話的にアドバイスを提供します（主に手動確認用） |
| `initial.py` | 初期設定ガイド・ファイル生成を行います |
| `komon_guide.py` | 簡易的な Komon の使い方説明を出力します |

---

## 🔍 これから追加予定のセクション（今後分離予定）

- 使用履歴ファイルの構造（`history/usage_history.json` など）
- 通知設定の詳細とカスタマイズ（Slack/Webhook/メール）
- Komonの思想とこだわり（軽量・最小限・静かなアラート）
- よくある質問とトラブルシューティング（FAQ形式）

---

今後、内容が増えてきたらセクションごとにサブページ化して整理する予定です。
