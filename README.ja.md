# サイバーセキュリティ・ポートフォリオ

**個人開発・技術研究 · [junya17](https://github.com/junya17)**

[English](README.md)

ネットワーク観測、デジタルフォレンジック、画像プライバシー、OS内部解析、ローカルAI分析を題材に、セキュリティ技術を研究・実装しています。観測可能な事実、再現できる実験、明示したセキュリティ上の制約を重視しています。

> 個人の研究・学習プロジェクトであり、本番用として認証された製品ではありません。テスト結果は各リポジトリに記録された開発時の結果で、第三者監査ではありません。

## 主要プロジェクト

| プロジェクト | 研究・開発領域 | 状態（2026-12-27） |
|---|---|---|
| [JUN AI Security Box](https://github.com/junya17/jun-security-box) | ネットワーク監視・署名・AI | v0.3.0 RC |
| [JUN Image Inspector](https://github.com/junya17/jun-image-inspector) | 画像プライバシー・来歴検証 | v1.1.0 |
| [JUN Memory Lab](https://github.com/junya17/jun-memory-lab) | ARM64・仮想メモリ・プロセス解析 | main v0.2、[v0.3 PR #1](https://github.com/junya17/jun-memory-lab/pull/1) レビュー中 |
| [JUN WiFi Lab](https://github.com/junya17/jun-wifi-lab) | 無線ネットワーク観測 | v0.5.0 |
| [JUN RAW Forensics](https://github.com/junya17/jun-raw-forensics) | RAW画像フォレンジック | v0.1.0 |

状態・バージョンは参照日時点のREADME・PRを根拠に掲載し、タグ付き正式リリースや商用導入とは区別しています。

## 1. JUN AI Security Box

[ソース・構成・検証](https://github.com/junya17/jun-security-box) · [CI記録](https://github.com/junya17/jun-security-box/actions/runs/51006853147)

- **目的：** 所有または監視許可のあるネットワーク上のARP近隣情報の異常を調査する。
- **技術：** Python、FastAPI、SQLite、Ed25519、SHA-256、Ollama/Qwen、Docker Compose、GitHub Actions。
- **機能：** 署名付き信頼設定、公開鍵フィンガープリント検証、ルール検知、再起動後も継続するイベント管理・重複抑制、ハートビート、ヘルスチェック、架空データによる隔離デモ。AIは調査の補助に限定し、端末登録や遮断の権限を付与しない。
- **価値：** 設定の改変検知、ログに基づく調査、AIと決定権限の分離。
- **検証：** README記載の19テストスクリプト成功、Python 3.11/3.12・Docker CI成功、合成データで改変拒否・復旧等を確認。
- **改善余地：** ARPは偽装可能で、異常は攻撃の証明ではない。認証のないダッシュボードは外部公開しない。実LANでの長期検証、独立監査、イベント相関、保存期間、誤検知評価を改善する。

## 2. JUN Image Inspector

[ソース・検証](https://github.com/junya17/jun-image-inspector)

- **目的：** JPEGの公開前に個人情報や来歴を調べ、原本を保護する。
- **技術：** Python、FastAPI、ExifTool、c2patool、JPEG/JUMBF/MPF構造解析、SHA-256、画素・ICC整合性比較。
- **機能：** EXIF/XMP/IPTC/GPS検査、選択的削除、C2PA署名と証明書信頼性の区別、バイナリ比較、対応HDR Gain Map情報の解析、原本保護、入力検証、C2PA／MPFのfail-closed保護。
- **価値：** EXIF以外に残る情報の調査、来歴の保護とプライバシーの両立。
- **検証：** v1.1.0 README記載の回帰17/17、HDR API入力4/4、JPEGクリーニング回帰6/6、原本整合性・改変保護検査。初期Gitleaks・pip-auditは対象の検出なし、Bandit High/Medium各0、Low 8件。
- **改善余地：** JPEG限定、形式・HDR解析の範囲に制約あり。C2PAの欠如はAI未使用を意味せず、署名有効でも画像の真実性は保証しない。不正形式のテスト、デコード隔離、プライバシーレポートを強化する。

## 3. JUN Memory Lab

[ソース](https://github.com/junya17/jun-memory-lab) · [v0.3レビューPR](https://github.com/junya17/jun-memory-lab/pull/1)

- **目的：** ARM64、仮想メモリ、プロセス分離、防御機構をシミュレーションとmacOSの読み取り専用実測につなげる。
- **技術：** JavaScript ES Modules、HTML/CSS、シェル、Node.jsテスト、vm_stat/sysctl/memory_pressure、v0.3のvmmap。
- **main v0.2：** 命令実行、MMU/TLB、ページ権限、スタック・ヒープ、NX/ASLR/PAC概念モデル、集約メモリ統計とスナップショット比較。
- **開発中v0.3：** PID別RSS/VSZ、時系列、明示的な履歴入出力、プロセス識別・再起動・欠測を考慮した増加傾向の検出、アドレス・ファイルパスを表示しないvmmap領域と権限集約。
- **価値：** 権限境界の理解と、測定値に基づくプロセス調査の基礎。
- **検証：** v0.2のARM64 Macでの収集・インポート確認はREADME記載。v0.3 PRはNode/シェル検証と合成データのブラウザ動作確認を記録している。
- **改善余地：** v0.3は参照日時点で未マージ。macOS実機のプロセス収集・vmmap挙動は未検証。メモリ増加だけではリークや攻撃を断定できない。実機と権限制約を検証してからマージする。

## 4. JUN WiFi Lab

[ソース・計算モデル](https://github.com/junya17/jun-wifi-lab)

- **目的：** 無線接続の信号・チャネル・時間変化を計測し、原因調査を支援する。
- **技術：** Python、CoreWLAN、FastAPI、SQLite、pytest、JavaScript。
- **機能：** RSSI/ノイズ/SNR、周辺チャネル・帯域重複推定、遅延・損失・速度計測、30秒間隔の観測履歴、ルールベースの異常イベント、時系列グラフ。スキャン結果にSSID/BSSIDを保存しない設計。
- **価値：** 通信環境のベースライン把握、信号の異常と障害の切り分け。
- **検証：** 計算・チャネル重複・推薦・スナップショット・モックAPIテスト、macOS CIの記載あり。
- **改善余地：** 推定重複電力は実測干渉やエアタイムではない。検知結果だけで攻撃や原因を確定しない。再現性のある測定とセキュリティ診断を発展させる。

## 5. JUN RAW Forensics

[ソース・解析モジュール](https://github.com/junya17/jun-raw-forensics)

- **目的：** 書き換え可能なメタデータとは別に、RAWのセンサーデータの物理・統計的特性を研究する。
- **技術：** Python、統計・信号処理、FFT、SHA-256、CLI、JSON。
- **機能：** センサー統計・ヒストグラム・エントロピー、Bayer配列、量子化、ノイズ、空間相関、周波数・残差解析、JSONレポート。原本のハッシュ検証、読み取り専用配列、上書き防止、分析モジュール障害の分離。
- **価値：** 画像フォレンジックの研究と証拠保全、再現性。
- **検証：** READMEに71件の自動テストと成功バッジを記載。
- **改善余地：** 真正・改変・AI生成の自動分類器ではない。統計的異常は改変の証明にならない。カメラ別参照データ、科学的な評価、不明なRAWを扱うデコーダの隔離を進める。

## 画像メタデータのプライバシー研究

Lightroomで異なる経路から書き出した画像のメタデータログを比較した探索的研究では、EXIFの一部撮影情報がなくても、XMP/IPTCに情報が残るケースを観察しました。C2PA関連情報は片方のログにはあり、もう片方では出力に見当たりませんでした。

これはログレベルの観察で、画像本体やC2PA署名の独立検証、SNSの判定ロジックの因果解明ではありません。書き出し条件や解像度が異なるため、今後は同じ元画像・編集・画質の対照実験を行います。

EXIFだけでなくXMP、IPTC、埋め込みサムネイル、文書IDなども確認し、原本を保存した上で公開用コピーの個人情報を最小化します。来歴やAI編集の表示は誠実に扱います。

## OS関連の補足プロジェクト

| リポジトリ | 内容・制約 |
|---|---|
| [Inside My Computer](https://github.com/junya17/inside-my-computer) | C/libproc、Python/FastAPI、CanvasによるmacOSスレッドCPU・状態観測。初期試作でサンプリングと権限制約あり。 |
| [MINI EDR for macOS](https://github.com/junya17/mini-edr-macos) | Pythonによるプロセス起動・終了、PID/PPID等の観測。学習用で脅威検知・遮断は未実装。 |
| [JUNYA System Monitor](https://github.com/junya17/junya-system-monitor) | psutil/rich、vm_statによる資源監視。v0.5。資源指標だけでセキュリティ異常は断定できない。 |

## 実践した技術

| 領域 | 作品・技術 |
|---|---|
| バックエンド | Python、FastAPI、REST API、SQLite |
| 暗号・信頼境界 | Ed25519、SHA-256、公開鍵フィンガープリント、C2PA |
| セキュリティ観測 | ARP、RSSI/SNR、イベント永続化、時系列・異常検知 |
| OS・低レイヤ | ARM64、MMU/TLB、メモリ権限、C/libproc |
| フォレンジック | JPEG構造・メタデータ、RAW統計、原本保全 |
| AI開発 | ローカルLLMとルールベース判定の分離 |
| 開発・検証 | Git/GitHub、PR、Docker、CI、自動テスト、再現手順 |

## 今後のロードマップ

- Memory Lab v0.3のmacOS実機検証・権限制限の確認・PRレビュー。
- Security Boxのデモ再現性、イベント相関、保管期間、誤検知評価。
- Image Inspectorの異常入力・来歴検証、匿名化した研究サンプルの追加。
- WiFi Labの測定条件付きデータとRAW Forensicsの参照データ・対照実験の充実。
- 日英ドキュメント、構成図、再現手順の改善。

## 利用範囲と実績の区別

監視は所有または許可されたシステム・ネットワークに限定します。公開するログ・レポートに秘密情報や識別可能なネットワーク情報・非公開画像を載せないでください。

本番導入、第三者監査、実際の攻撃阻止、脆弱性報告、商用利用者数などを実績として主張していません。各アプリの検証内容・制約はリンク先を参照してください。2026年12月27日時点の公開資料に基づくポートフォリオです。

[GitHub Profile](https://github.com/junya17)
