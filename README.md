# Phase 2
既存GitHub Pagesリポジトリに phase2/index.html を追加。既存 index.html は変更しない。
Cloudflare Workersで新規Workerを作り、worker.mjs の内容を貼り付けてデプロイ。
Settings > Variables and Secrets に OPENAI_API_KEY (secret), DEVICE_TOKEN (secret, 長いランダム文字列), ALLOWED_ORIGIN (例 https://username.github.io、パスなし) を登録。任意で STT_MODEL, LLM_MODEL を変更可能。
OpenAI APIの課金設定が必要。Worker URLと端末トークンをページに入力。公開リポジトリに秘密を置かない。
まずテキスト入力試験、次にマイク試験。自動ロックなし、Safariを前面に。音声はRAMのみ、送信失敗時破棄。停止時は残りの区間を送信する。認識全文はRAMに最大5分、抽出記録はlocalStorage。期限切れはページ起動中または再起動時に削除。期限なしの指示は完了まで残る。外部API側の保持は別。来客を含め同意を得て使用。
試験: 雑談、提案のみ、承諾、変更、取消、指示、日付のみ、無音、Wi-Fi切断。話者識別やテレビ除外は未保証。音量VADは環境音に反応する。API実通信とiPad実機は未検証。Phase 1のAudioWorkletではなく互換性優先のScriptProcessorを暫定採用。
