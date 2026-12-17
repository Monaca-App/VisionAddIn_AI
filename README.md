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

> [!TIP]
> **GPU もクラウドも Python も不要！いつもの業務 PC ＋ Excel だけで「最先端の AI 外観検査」を今日からスタート！**  
> **VisionAddIn_AI** を導入すると、学習済みの **ONNX モデル（`.onnx`）** を完全オフラインのローカル CPU 上で推論し、従来のルールベース検査では難しかった **微細なキズ・汚れ・はんだ不良・成形バリ・異物** を自動分類して Excel 成績書へ記録できます。  
> まだ ONNX モデルをお持ちでない方でも、モデル未配置時に自動稼働する **内蔵外観異常検知フォールバック** を搭載しているため、導入したその日から AI 検査フローを体験できます。

**VisionAddIn_AI** は、Excel 外観自動化アドイン **[VisionAddIn](https://github.com/Monaca-App/VisionAddIn)** 上で動作する **ONNX Runtime による外観 AI 推論・異常検知専用アドオン（`VisionAnalysis.AI.dll`）** です。

> [!NOTE]
> **公開ステータスおよび利用前提**  
> 本アドオンは実装完了済み（Active / v0.9.7）の選択購入型アドオンです。  
> [VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn) 上で動作します（対応ライセンスファイル：`VisionAddIn_AI.License`、ライセンス未配置時は 10 分間の期間限定試用モードで動作）。詳しい手順・AI 検査を成功させる鉄則・オフライン評価方法は **[AI 取扱説明書](./Manual/AI/AI取扱説明書.Md)** 、システム設計仕様は **VisionAddIn設計仕様書.md** をご参照ください。

---

## 🌟 導入メリット（Before / After）

| 比較項目 | 導入前（熟練者の目視官能検査） | 導入後（VisionAddIn_AI 導入） |
| :--- | :--- | :--- |
| **属人化・判定ブレ** | 「キズか模様か」の判断がベテランの勘と体調に依存 | 学習済みモデルと信頼度スコア（`OK:0.98` / `NG:0.91`）で標準化 |
| **導入コスト・開発負担** | 専用 AI 検査装置や GPU サーバ・Python 開発に数百万円かかる | 通常 PC の CPU＋Excel マクロ 1 行で ONNX 推論を即稼働 |
| **セキュリティ・維持費** | クラウド AI は画像送信リスクと月額・従量課金が発生 | 完全オフライン実行のため社外送信ゼロ・ランニングコスト 0 円 |

---

## 🏭 こんな現場・業務におすすめ（活用シーン）

| 現場・業務 | 検出できる不良の例 | 活用のポイント |
| :--- | :--- | :--- |
| **電子基板・はんだ付け外観検査** | はんだブリッジ、未はんだ、いもはんだ、フラックス汚れ | 対象ランドごとに ROI を切り出して微小不良を高精度分類 |
| **金属・樹脂・塗装面の表面検査** | 引っかきキズ、打痕、異物付着、塗装ムラ、成形バリ | 学習時と同一露出・照明角度を固定して安定判定 |
| **食品・包装・ラベルの外観検査** | シールシワ、印字汚れ、袋の噛み込み、破損 | 信頼度しきい値（`P3`）を高めに設定して見逃しを防止 |
| **モデル準備前の先行検証** | 暗転・過露出・赤異常領域・無地欠損 | モデル未配置のまま内蔵フォールバックで即座にフロー確認 |

---

## ✨ 主な機能・特徴

1. **完全オフライン・ローカル CPU 完結の `Microsoft.ML.OnnxRuntime` 動的連携 ＋ 内蔵フォールバック**
   * `ExternalVisionSdkResolver` により実行環境に配置された `Microsoft.ML.OnnxRuntime` を動的解決してローカル CPU 推論を実行。モデルや SDK が未配置の環境でも内蔵の外観異常判定ロジック（輝度平均・標準偏差・暗部率・赤支配率解析）へ自動フォールバックします。
2. **外部 AI ランタイムを本体から完全分離**
   * ONNX Runtime への静的依存を本体・アドオンに持たず動的解決する構成のため、AI 推論を必要としない他 PC や他アドインの環境を一切肥大化させません。
3. **信頼度しきい値判定 ＆ NG エビデンス自動保全連携**
   * 推論クラス名と信頼度（例：`OK:0.98` / `SCRATCH:0.87`）を結果セルへ返却し、`Cam_PasteToCell` によるアノテーション画像貼付や [DBAddIn](https://github.com/Monaca-App/DBAddIn) への自動登録へシームレスに連携します。

---

## 🚀 最短 3 ステップ導入イメージ ＆ マクロ記述例

1. **学習済み ONNX モデル（`.onnx`）を配置する（未配置でも内蔵フォールバックでテスト可）**
2. **推論対象の表面エリアに ROI を登録する**
3. **Excel シートから `Vis_OnnxInfer` を実行するだけ！**

```csv
,SEQUENCE, 010, Cam_Open, "FILE:.\TestImages"
,SEQUENCE, 020, Cam_SetROI, "ROI_SURFACE", "0.20,0.20,0.60,0.60"
,SEQUENCE, 030, Cam_Capture
,SEQUENCE, 040, Vis_OnnxInfer, "ROI_SURFACE", ".\models\defect_v1.onnx", "0.85"
,SEQUENCE, 050, Cam_PasteToCell, "B10", "320,240"
,SEQUENCE, 060, Cam_Close
```

* **良品時のセル出力例**: `OK:0.98` ／ `GOOD:0.96`
* **不良時のセル出力例**: `NG:0.91` ／ `SCRATCH:0.89`

---

## 🔌 提供コマンド仕様

| コマンド名（別名） | 引数（Param 1 〜 Param 3） | 結果セル戻り値 | 主な用途 |
| :--- | :--- | :--- | :--- |
| **`Vis_OnnxInfer`**<br>（別名：`Vis_InferAI`） | `P1`: ROI 名<br>`P2`: ONNX モデルパス（`.onnx`、未配置時は内蔵異常検知フォールバック）<br>`P3`: 最小信頼度しきい値（`0.0〜1.0`、既定 `0.50`） | `クラス名:信頼度`（例：`OK:0.98`） | 学習済み ONNX モデルによる外観良品／不良品分類・異常検知 |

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

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn_AI/raw/main/Setup/VisionAddIn_AI_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_AI_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_AI/raw/main/Setup/VisionAddIn_AI_Setup.zip)）が直接ダウンロードされます。展開後、`VisionAnalysis.AI\setup.exe`（または `VisionAnalysis.AI.Setup.msi`）を実行してください。

> [!IMPORTANT]
> **導入前提**  
> 本エクステンションを利用するには、事前に **[VisionAddIn 本体](https://github.com/Monaca-App/VisionAddIn)** （`Vision.Setup` および `VisionAddIn.Setup`）をインストールしておく必要があります。

### 配布アーカイブ（本リポジトリ `Setup/` 配下）

* **アーカイブ**: [`Setup/VisionAddIn_AI_Setup.zip`](https://github.com/Monaca-App/VisionAddIn_AI/raw/main/Setup/VisionAddIn_AI_Setup.zip)（収録内容: `VisionAnalysis.AI/setup.exe`, `VisionAnalysis.AI/VisionAnalysis.AI.Setup.msi`）

### 導入ステップ

1. **Microsoft Excel** および **Vision** をすべて終了します。
2. ダウンロードした **`VisionAddIn_AI_Setup.zip`** を展開し、 **`VisionAnalysis.AI/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.AI.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。Windows SmartScreen の警告が表示された場合は、「詳細情報」→「実行」をクリックして続行してください。
   * ※ 拡張 DLL は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` へ、サンプル資材は `C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\VisionAddIn\AI\AI\` へ配置されます。
3. インストール完了後、Excel（または `Vision.exe`）を起動し、`Vis_OnnxInfer` コマンドが利用可能であることを確認します。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca VisionAnalysis.AI`** を選択してアンインストールしてください。

---

## 💳 ライセンス・購入プラン（VisionAddIn_AI）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時は、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに 10 分間の期間限定版として動作します（10 分超過後は未保有機能のみスルー／ロック）。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥196,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ai) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥17,600** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ai) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥6,000** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ai) |

* ※ **ライセンスファイル名**: `VisionAddIn_AI.License`
* ※ **推奨配置先**: `%USERPROFILE%\Desktop\Monaca\License\VisionAddIn_AI.License`（または `%USERPROFILE%\Desktop\Monaca\VisionAddIn_AI.License`、`VisionEmulator` と共用可能）
* ※ **ライセンス形態**: 1 ユーザー / 1 PC（ノードロック方式：`PC名` および `ログインユーザー名` に紐づけ。ご購入前の `whoami` 確認手順は [VisionAddIn 本体 README](https://github.com/Monaca-App/VisionAddIn) をご参照ください）

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **本体製品ページ**: [VisionAddIn - Excel 検査工程・外観自動化アドイン](https://github.com/Monaca-App/VisionAddIn)
* **詳細マニュアル**: [AI 取扱説明書](./Manual/AI/AI取扱説明書.Md)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
