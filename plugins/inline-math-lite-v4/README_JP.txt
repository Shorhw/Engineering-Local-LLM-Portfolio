Inline Math Lite V4 (試用版)

1. V2/V3の試用コマンド画面を閉じる。LM Studioを起動しQwen3 4Bだけをロード。
2. TEST_RUN.batを実行。モデル選択欄の dev/local/inline-math-lite-v4 を選択。
3. 新規チャットで複素関数について質問。数式とThinkingの動作を確認。
4. 成功した場合のみ、試用を終了してINSTALL.batを実行。

V2の補正処理を維持。Thinkingはoffを初期値とし、Qwen3のソフトスイッチ /no_think を推論用の質問コピーに追加する。onは /think、inheritは追加なし。これは強制的なJinja変数変更ではないので、Thinkingが完全に停止する保証はない。思考を隠す処理ではない。
Generatorの設定欄にTemperature 0.3、Top P 0.9、Top K 20を用意。空欄ならモデルのデフォルト。既存プリセットの値を自動取得する仕組みではないため必要なら手動で同じ値にする。
受け取ったチャットのシステムメッセージは維持。もし含まれていない場合のみ、System prompt fallbackに入力した既存プリセットの文章を使用。元のチャットやモデル設定をファイル上で変更しない。
追加モデルのロードなし。MCP/RAGとの実機併用は未検証。

削除: 通常のQwen3に戻し、試用画面を閉じる。正式インストール済みならLM Studioを終了し、OPEN_PLUGIN_FOLDER.batで開いた場所のinline-math-lite-v4だけを削除。存在しない場合は他のフォルダを削除しない。

検証: Node 22で補正・設定・模擬生成48件合格。SDKの再取得ができなかったためV4のSDK型検査・登録テスト・Windows実機試験は未実施。V2と同じSDK 1.4.0を指定。
参考: https://lmstudio.ai/docs/typescript/api-reference/llm-prediction-config-input
