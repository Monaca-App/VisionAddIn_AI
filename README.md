<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn_AI - ONNX 外観 AI 推論・異常検知アドオン

👉 [← VisionAddIn 統合本体に戻る](https://github.com/Monaca-App/VisionAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VisionAddIn%20Addon-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

**VisionAddIn_AI** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **ONNX Runtime による外観 AI 推論・異常検知専用アドオン（`VisionAnalysis.AI.dll`）** です。

ルールベースのしきい値調整だけでは判定が難しい微細な傷・汚れ・はんだ不良・成形バリ・異物などの外観検査に対して、PyTorch や TensorFlow 等で学習・エクスポートした標準 **ONNX モデル（`.onnx`）** をローカル CPU 上で高速推論し、判定クラス名と信頼度スコアを標準 `.xlsx` ワークシートへ自動転記します。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_AI.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳細マニュアルは **[AI 取扱説明書](./Manual/AI/AI取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## ✨ 主な機能・特徴

1. **完全オフライン・ローカル CPU 完結の `Microsoft.ML.OnnxRuntime` 動的連携 ＋ 内蔵フォールバック**
   * `ExternalVisionSdkResolver` により実行環境に配置された `Microsoft.ML.OnnxRuntime` を動的解決して完全オフラインでローカル CPU 推論を実行でき、SDK 未配置環境でも内蔵の外観異常判定ロジックへ自動フォールバックします。外部クラウド AI API へ検査画像を送信しないため、機密性の高い開発試作品や閉域ネットワークの工場ラインでも安心して導入できます。
2. **外部 AI ランタイムを本体から完全分離**
   * ONNX Runtime への静的依存を本体・アドオンに持たず動的解決する構成のため、AI 推論を必要としない他 PC や他アドインの環境を一切肥大化させません。
3. **信頼度しきい値判定 ＆ NG エビデンス自動保全連携**
   * 推論クラス名と信頼度（例：`OK:0.98` / `SCRATCH:0.87`）を結果セルへ返却し、NG 判定時のアノテーション画像保存や DB 登録へシームレスに連携します。

---

## 🔌 提供コマンド仕様

| コマンド名 | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_OnnxInfer`** | `P1`: ROI 名<br>`P2`: ONNX モデルパス（`.onnx`）<br>`P3`: 信頼度しきい値（任意） | `クラス名:信頼度` | 学習済み ONNX モデルによる外観良品／不良品分類・異常検知 |

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit 推奨) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版) |
| **必須本体** | [VisionAddIn](https://github.com/Monaca-App/VisionAddIn) |
| **使用エンジン** | `Microsoft.ML.OnnxRuntime`（`ExternalVisionSdkResolver` による動的解決）＋ 内蔵外観異常判定フォールバック（外部 API 不要） |
| **対応ライセンス** | `VisionAddIn_AI.License`（未配置時は 10 分間試用モード対応） |

---

## 🔗 VisionAddIn 機能別アドオン・ラインナップ

| フェーズ | アドオン名 | 提供コマンド | ページ |
| :---: | :--- | :--- | :---: |
| **Phase 1** | **`VisionAddIn_Barcode`** | `Vis_ReadBarcode`（QR / 1D・2D 読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Barcode) |
| **Phase 1** | **`VisionAddIn_Color`** | `Vis_CheckColor`（LED 点灯色・点滅判定） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Color) |
| **Phase 1** | **`VisionAddIn_Inspect`** | `Vis_CheckPresence` / `Vis_DiffCheck`（部品有無・差分） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Inspect) |
| **Phase 2** | **`VisionAddIn_7Seg`** | `Vis_Read7Seg`（7 セグ数値読取） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_7Seg) |
| **Phase 2** | **`VisionAddIn_Ocr`** | `Vis_Ocr`（液晶・銘板 OCR） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Ocr) |
| **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim`（寸法・角度計測） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **Phase 3** | **`VisionAddIn_AI`** *(本ページ)* | `Vis_OnnxInfer`（ONNX 外観 AI 推論） | 本ページ |

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
