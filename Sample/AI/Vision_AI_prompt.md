# 拡張サンプルガイド：VisionAnalysis.AI

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 概要
ローカル ONNX モデルによる AI 外観検査サンプル です。同梱の `TestImages/` を使用することで、実機カメラ不要で動作検証できます。

## 同梱ファイル
* `Vision_AI.csv`: `VisionAnalysis.AI` 向けシーケンス定義
* `Vision_AI.vemu.xml`: `VisionEmulator` 読込用 2 ステップ回帰パック（ポート `18107`）
* `models/defect_v1.onnx`: 動作確認用プレースホルダモデル（非空 ONNX ヘッダ；未注入時は内蔵異常判定へフォールバック）
* `TestImages/`: 良品（`01_ok.png`）・不良（`02_ng.png`）合成テスト画像

## 実行手順
1. `Vision.exe` の「フォルダを開く」から `TestImages` フォルダを選択して撮像・判定を確認します。
2. `VisionEmulator.exe` を使用する場合は `Vision_AI.vemu.xml` を読み込んで配信を開始します。

## 実運用時のモデル差し替え手順
* 同梱の `models/defect_v1.onnx` はファイル存在・非空チェックを通過させるためのプレースホルダです。実運用時は学習済みの `.onnx` モデルファイルで `models/defect_v1.onnx` を上書き差し替え（または `Vision_AI.csv` の `Vis_OnnxInfer` 第 2 引数でモデルパスを指定）し、ONNX Runtime 推論ランナーを接続して使用してください。

## 参照ドキュメント・準拠規格

* **最優先参照**: Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md
* **個別コマンドリファレンス**: Manual/Apr/VisionAddIn/{Cam,Read,Inspect,AI}/*.Md
* **規約マスター**: Apr/rule/サンプル生成規約.md

## システム絶対制約（全製品共通）

* 日本語標準、.csv は **Shift-JIS（CP932・BOM なし）＋ CRLF**、.md / .xml は **UTF-8 with BOM ＋ CRLF** で保存すること。
* PARAM 6 大鉄則、PARAM 行と SEQUENCE 行の **空行 1 行区切り**、独立行コメント原則、正式コマンド名（Cam_* / Vis_*）厳守、相対パス（FILE:.\TestImages, .\models\*.onnx 等）厳守。

## 対象仕様および入力ソース・COMMAND 設計仕様

* **入力ソース・画像前提**: VisionEmulator（Vision_AI.vemu.xml、127.0.0.1:18107）または同梱 TestImages/（良品・不良品画像および必要に応じサイドカーテキスト／ONNX モデル）を使用。
* **主要スクリプト**: Vision_AI.csv（基準比較・色判定・読取・計測・AI 推論・セル貼付フロー）。

## 出力チェックリスト・検証要件

* SeqAnalyzer check エラー 0 件、.csv Shift-JIS+CRLF、.vemu.xml XML パースエラー 0 件、RelativeImagePath 実在確認、実機カメラなしでの正常系・異常注入系再現合格を確認すること。
