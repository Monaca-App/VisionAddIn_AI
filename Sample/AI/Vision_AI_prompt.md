# 拡張サンプルガイド：VisionAnalysis.AI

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