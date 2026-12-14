<div align="center">

<a href="https://trade-information.com/">
  <img src="assets/header.gif" alt="Kamimura Yuki。Laravel で投資分析サイトを公開" width="100%">
</a>

<img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+JP&weight=600&size=22&duration=2800&pause=700&color=67E8F9&center=true&vCenter=true&width=980&height=48&lines=%E7%94%BB%E9%9D%A2%E3%81%AB%E5%BC%B5%E3%82%8A%E4%BB%98%E3%81%8B%E3%81%AA%E3%81%84%E3%80%81%E5%A4%9C5%E5%88%86%E3%81%AE%E6%A0%AA%E5%BC%8F%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF;1%E6%97%A51%E5%9B%9E%E6%9B%B4%E6%96%B0%E3%80%82%E3%83%87%E3%82%A4%E3%83%88%E3%83%AC%E3%81%AF%E4%B8%8D%E8%A6%81%E3%81%A7%E3%81%99;%E4%BC%9A%E5%93%A1%E7%99%BB%E9%8C%B2%E3%81%AF%E7%84%A1%E6%96%99%E3%81%A7%E3%81%99;%E3%81%99%E3%81%B9%E3%81%A6%E3%81%AE%E5%9F%BA%E6%9C%AC%E6%A9%9F%E8%83%BD%E3%82%92%E7%84%A1%E6%96%99%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%81%BE%E3%81%99" alt="画面に張り付かない、夜5分の株式チェック">

<br>

<a href="https://trade-information.com/"><img alt="trade-information" src="https://img.shields.io/badge/LIVE-trade--information-2DD4BF?style=for-the-badge&logo=laravel&logoColor=0b1220"></a>
<a href="https://github.com/key-pro/streamlit"><img alt="FX dashboard" src="https://img.shields.io/badge/FX-Streamlit-67E8F9?style=for-the-badge&logo=python&logoColor=0b1220"></a>
<a href="https://github.com/key-pro/PDF_Integration_App"><img alt="PDF" src="https://img.shields.io/badge/PDF-Integration-94A3B8?style=for-the-badge&logo=adobeacrobatreader&logoColor=0b1220"></a>

<br><br>

<img src="https://skillicons.dev/icons?i=laravel,php,python,django,docker,mysql,react,ts,java,swift&theme=dark" alt="Laravel, PHP, Python, Django, Docker, MySQL, React, TypeScript, Java, Swift">

<img src="assets/marquee.gif" alt="Laravel、PHP、Python、Streamlit、Django、Docker、React、TypeScript、Java が流れる" width="100%">
<img src="assets/equalizer.gif" alt="高低が入れ替わるバー" width="100%">

</div>

Kamimura Yuki です。  
知っている会社の株価を、仕事終わりの夜5分で見比べられるようにしています。公開しているサイトは Laravel、分析用の画面は Python で作っています。現在、iPhone / iPad 向け iOS版アプリの開発も進めています。

<div align="center">

<img src="assets/features.gif" alt="夜5分、終値、対円レート、会員機能、銘柄一覧、分析ツール100種が切り替わる" width="100%">

</div>

## 公開中のサイト

**[trade-information](https://trade-information.com/)** は、画面の題は「投資分析（夜5分の投資分析ラボ）」、ロゴの横は「夜5分」です。画面に張り付かない、夜5分の株式チェックです。デイトレのノイズを外し、終値・日足・比較・マクロ指標で読む、登録不要の株式チェックです。会社名やコードを入れると、終値・騰落・日足・配当・100株（米国株は1株）の必要資金まで登録なしで出ます。2026年に Laravel 13（PHP 8.5）で公開しました。売買の推奨ではありません。維持・運営には広告配信（Google AdSense）と任意の[投げ銭（開発支援）](https://trade-information.com/tip)を使っています。支援の有無で、公開の分析機能は変わりません。表示言語は8言語（日本語・[英語](https://trade-information.com/en)・中国語（簡体/繁体）・韓国語・スペイン語・フランス語・ドイツ語）に対応しています。

### 非会員機能（登録・ログイン不要）

ログインなしで開けます。終値のチャートと比較、計算、為替、マクロ指標、テクニカル分析まで公開しています。数字の出典と更新タイミングは[データの見方](https://trade-information.com/desk)にまとめています。

| 機能 | 仕様・できること |
| --- | --- |
| 世界マーケット相場 | 日米主要株価指数・先物・為替・暗号資産・コモディティ・債券利回りを網羅した相場ボード（日経平均、TOPIX、日経平均先物、東証グロース250、NYダウ、S&P500、NASDAQ100、SOX指数、ドル円、ユーロ円、ユーロドル、BTC/USD、WTI原油、金先物、米10年債利回り、日10年債利回り）。グリッド表示とヒートマップ表示の切替、リアルタイム連動、市場カテゴリ別フィルタ（日本市場、米国市場、為替・暗号資産、商品・金利）、各指数のミニスパークラインチャート、為替ペアから個別詳細への直接連携に対応 |
| 見出し | 外部RSSが取れたときだけ出す。取れないときは「いま表示できる見出しはありません」。売買の見通しや架空のニュースは出さない |
| 夜5分マイトレイ & 夜のクイック投資電卓 | 登録不要。5分フォーカス・タイマー、連続チェック記録、最大8銘柄の仮ピン留めができる「夜5分マイトレイ」と、買付・目標利益・PER適正値・新NISA複利節税試算ができる「夜のクイック投資電卓」をブラウザ上で利用可能 |
| [日米セクターヒートマップ](https://trade-information.com/heatmap) & [スクリーナー](https://trade-information.com/screener) | 東証主要業種・米国S&P500（GICS 11セクター）の「セクター強弱ヒートマップ」、業種別資金フロー、市場内部環境（マーケット・ブレス／25日騰落レシオ）、新NISA長期成長・東証PBR1倍改革・連続増配・押し目候補など300種類のプリセットと5軸重み付け抽出ができる「マルチ条件銘柄スクリーナー」、決算・配当カレンダー |
| 銘柄一覧・検索 | [14,624銘柄](https://trade-information.com/Meigara)（[日本株](https://trade-information.com/Meigara/jp)・[米国株](https://trade-information.com/Meigara/us)・世界主要市場の株式・ETF・投資信託・株価指数・仮想通貨・コモディティ）を企業名・日本語名・英語別名・証券コード（ティッカー）から検索（検索欄は `/` キー、ヘッダーは ⌘K）。資産クラス別フィルタ、38市場（アジア12・南北アメリカ6・欧州14・オセアニア2・中東3・アフリカ1）の国別フィルタ、テーマ別クイック絞り込み |
| 終値・騰落チェック & 今夜の終値 | その日の取引が終わったときの終値と前日比騰落を表示（取得不可時は「終値なし」）。一覧の値動き集計（上昇・下落・変わらず、平均騰落率、最大上昇・下落）。トップには代表銘柄の終値に加え、予算逆算ポートフォリオ試算、配当スノーボール（12ヶ月配当カレンダー）、30秒レベル診断、終値だけで答える問いを並べる |
| 全銘柄の株価・配当・割安度プレビュー | トヨタ 7203、三菱UFJ 8306、NTT 9432、Apple AAPL、Microsoft MSFT をはじめ、登録されている全銘柄についてログイン不要で終値、日足チャート（終値推移・高値/安値）、スマート銘柄スコープ、配当利回り、PER、PBR、100株（米国株は1株）の必要資金・年間配当目安を確認可能。[1ページ要約](https://trade-information.com/try/7203)（`/try/銘柄コード`）もある |
| [分析ラボ](https://trade-information.com/lab)・[定量検証ラボ](https://trade-information.com/lab/quant)・[アノマリー因果ラボ](https://trade-information.com/lab/anomaly-lunar) | 日足に特化した公開の分析ハブ。今夜の終値スクリーナー、日足テクニカル戦略のバックテスト（勝率・プロフィットファクター・最大ドローダウン）＆モンテカルロ確率分布試算、前日確定月相の調和回帰・プラセボ検定と100種カレンダー統計（曜日・TOM・ゴトー日・SQ週・季節性）を公開 |
| [銘柄比較](https://trade-information.com/compare) | 最大4銘柄を並べ、株価・騰落・配当・PER・PBR・ROEを登録なしで見比べられる。5軸マルチファクター重ね合わせレーダー診断（割安性・収益性・配当魅力・財務健全性・モメンタム）、300種の2社比較プリセット、URLコード指定（`?symbols=...`）に対応。並びの保存だけ会員向け |
| [経済指標連動分析](https://trade-information.com/economic) | 金利・インフレ率・雇用統計・為替などのマクロ指標とセクター・銘柄感応度を、登録なしで確認できるマクロ分析 |
| [テクニカル分析300手法（株式）](https://trade-information.com/tools/technical-300) | 12カテゴリ300手法の確定日足終値一括スキャナー。トレンド・オシレーター・出来高・ボラティリティ・構造ライン・マルチ期間・リスク耐性・夜5分終値OSを網羅し、共線性4系統独立監査を出力 |
| [外国為替レート（FX）](https://trade-information.com/FX) | 主要通貨ペアの対円レート・円換算早見・金利感応度・日足チャートを登録なしで確認。[全通貨一覧](https://trade-information.com/FX/Full_var)と[為替テクニカル分析300手法](https://trade-information.com/FX/USDJPY/technical-300)（12カテゴリ300手法一括スキャン・共線性4系統独立監査）も公開。詳細の保存は会員向け |
| [資金計画（ポジションプラン）](https://trade-information.com/plan) | 投資資金・許容リスク・エントリー価格・損切り水準から適正株数を試算。勝率×R倍数の期待値と連敗耐性、ケリー基準・連敗生存ロット計算機に対応。計算は登録不要、ウォッチへの水準保存だけ会員向け |
| [資産・FIREラボ](https://trade-information.com/simulator) | 登録不要。[FIRE達成年数シミュレーター](https://trade-information.com/simulator/fire)（4%ルール）、[新NISA 1,800万円枠シミュレーター](https://trade-information.com/simulator/nisa)（非課税 vs 特定口座）、[配当スノーボール試算](https://trade-information.com/simulator/snowball)（増配率×再投資複利・12ヶ月配当カレンダー）、株価・配当ショック耐性ストレス試算 |
| [300種類の投資計算ツール](https://trade-information.com/tools) | 登録なしで計算できる。[配当目標逆算電卓](https://trade-information.com/tools/dividend-goal)、[新NISA非課税メリット試算](https://trade-information.com/tools/nisa-merit)、[損切り・リスクリワード＆適正株数](https://trade-information.com/tools/risk-reward)のほか、18種の対話型ミニ電卓（つみたて複利軌道、新NISA残量リボン、損切り・利確ラダー、YOC成長メーター、税引後手取りシールド等）を搭載。無料の基本は8〜16種（初心者／NISA）、上位50〜300種はプラン対象 |
| [市場取引ルール・NISA解説](https://trade-information.com/Tradingrules) | 今夜の市場状況、日本株（前場・後場・大引け・単元株・値幅制限・呼び値・T+2受渡）と米国株（冬時間/夏時間・現地T+1受渡）の取引時間、新NISA、税制、FXの基本、日米の銘柄コード体系 |
| [ガイド（全500本）](https://trade-information.com/guide)・[データの見方](https://trade-information.com/desk) | [基本的な使い方](https://trade-information.com/guide/how-to)、[日足チャートの見方](https://trade-information.com/guide/daily-chart)、[投資用語集（全500語）](https://trade-information.com/guide/glossary)、[よくある質問](https://trade-information.com/guide/faq)、4トラック全500本の独自解説記事。データの更新タイミング（日本株16:30頃／米国株・海外株・為替は翌朝07:00頃）と一次出典（JPX/TSE・金融庁・国税庁・EDINET・TDnet・SEC EDGAR・BOJ・FRB等） |
| 表示カスタマイズ・発見性・SEO・AI対応 | 昼（ライト）と夜（ダーク）のテーマ切替。[目的別投資モード](https://trade-information.com/modes)（初心者・NISA・中級者・上級者・マスター）と[見方診断](https://trade-information.com/mode/hear)（3問）。PC向けデスク帯・モバイル向けボトムドックバー。[サイトマップ](https://trade-information.com/sitemap)、XMLサイトマップ・インデックス（`/sitemap-index.xml` / `/sitemap.xml`）、RSS 2.0（`/feed.xml`）・JSON Feed 1.1（`/feed.json`）、ARDマニフェスト（`/.well-known/ard.json`）、A2A Agent Card（`/.well-known/agent-card.json`）、API Catalog（`/.well-known/api-catalog`）、AIエージェント向け `llms.txt` / `llms-full.txt` / 8言語版 `llms-*.txt`、TDM Reservation（`/tdmrep.json`）、パンくず、JSON-LD |
| [無料プランと有料プラン](https://trade-information.com/plans) | 無料は初心者・NISA（自動課金なし）。中級は月額 1,980円（年額 19,800円）、上級は月額 2,980円（年額 29,800円）として案内。特商法では、サブスクの開始時期は未定で、現在は定期課金・自動更新の決済は発生しないと記載 |
| 投げ銭（開発支援）・お知らせ・規約 | 任意の[投げ銭](https://trade-information.com/tip)（PayPal。クレジットカード / デビット / PayPal残高。100円〜100,000円、プリセット 500 / 1,000 / 3,000 / 5,000円。維持ゴールとサポーターボード）。[お知らせ](https://trade-information.com/announcements)（iOSアプリ開発開始）、[運営者情報](https://trade-information.com/about)（運営名義はメイプルシステム開発）、[利用規約](https://trade-information.com/terms)、[プライバシーポリシー](https://trade-information.com/privacypolicy)、[免責事項](https://trade-information.com/disclaimer)、[特定商取引法に基づく表記](https://trade-information.com/tokushoho)、お問い合わせ |

### 会員機能（無料登録・要ログイン）

会員登録は無料です。パスワードは使わず、メールのログインリンク（マジックリンク）、パスキー（WebAuthn / FIDO2 生体認証）、または Google アカウントでログインできます。ウォッチ・保有・メモなど、保存して戻る機能です。比較の並び保存と為替詳細も会員向けです。PCI DSS v4.0 およびクレジットカード不正利用防止対策ガイドラインに準拠した多層防御（不審IP遮断・クレジットマスター防御、2FA本人確認、本人確認情報管理・使い捨てメール排除、連続失敗時のアカウント/IP自動ロック、新規端末ログイン通知メール、属性・行動リスクスコア分析、SHA-256デバイスフィンガープリント検知）を実装しています。

| 機能 | 仕様・できること |
| --- | --- |
| ウォッチリスト | 気になる銘柄を登録・管理。カスタムタグ付け、目標株価・損切りラインの記録、「今夜の確認（Tonight）」フラグ、CSVエクスポート、比較への連携 |
| ポートフォリオ（保有記録） | 保有銘柄の株数・取得単価・現在価格・タグを記録し、評価損益や取得金額割合を自動計算。CSVインポート／エクスポート |
| 投資メモ | 購入理由、目標価格・見直し価格、決算や取引の気付きを保存 |
| 比較の並び保存・資金計画の水準保存 | 公開の比較画面と資金計画の計算結果を、会員だけ手元に残せる |
| 為替詳細 | 公開の対円レート・日足に加え、詳細分析の保存は会員向け |
| マイページ・データ管理 | 今夜の確認状況、ウォッチ・保有・メモのサマリー（メイプルによる要約）、本人確認・パスキー・端末フィンガープリント、データの一括エクスポート。管理者には会員管理・支援金履歴・セキュリティ監視（ClamAV・不正IP遮断解除）・全体告知・銘柄一括管理 |

株価は1日に1回更新します。日本株は平日の夕方（16:30頃、取引終了後）に反映され、取引の途中の気配は含みません。この1日分を、日足と呼びます。日本株以外の株価と、通貨の交換レートも、その日の終わりの値段（終値）を翌朝（日本時間 07:00頃）に更新しています。板情報や分足は出していません。このサイトは、1日の終わりの値段を見る場所です。投資助言や、売買の勧誘は行いません。

投げ銭（サイト運営支援）は任意の都度決済です。PayPal（残高、または VISA / Mastercard / JCB / American Express などのカード）で、100円から 100,000円まで指定できます。会員機能や投資助言の対価ではありません。使途は、毎晩の株価・FXデータ取得API、サーバー維持、機能開発です。公開を選ぶとサポーターボードへニックネームと応援メッセージが載ります。[特定商取引法に基づく表記](https://trade-information.com/tokushoho)を置いています。

<img src="assets/divider.gif" alt="" width="100%">

## 分析用に作った画面

**[FX 為替マーケットダッシュボード](https://github.com/key-pro/streamlit)** は、Streamlit で作った手元用の分析画面です。`yfinance` から為替を取り、26通貨ペアをタイルで並べます。各タイルには価格、変動率、スパークラインがあり、そこから詳細へ進めます。米国株版は `main_us_stocks.py` から起動します。データには約15〜20分の遅れがあります。

| 分類 | 見られるもの |
| --- | --- |
| トレンド | SMA(20/50)、EMA(20)、ボリンジャーバンド、一目均衡表、DMI/ADX、パラボリックSAR、エンベロープ |
| オシレーター | RSI(14)、MACD、ストキャスティクス、サイコロジカルライン、RCI、移動平均乖離率、ヒストリカル・ボラティリティ |
| そのほか | ローソク足、フィボナッチ、ダブルボトム / ダブルトップや三尊の目視用表示、ダークとライトの切替 |

通貨ペアは、メジャー、クロス円、ユーロクロス、その他の4グループです。画面は `utils` でデータ取得と指標計算、`components` でチャートとゲージに分けています。

## 手元で使うツール

**[PDF統合ソフト](https://github.com/key-pro/PDF_Integration_App)**  
Tkinter の画面に PDF をドロップすると、ファイル名の数字順に並べて1つに結合します。PyInstaller で exe にできます。

**[Django + Docker](https://github.com/key-pro/Django_docker)**  
株価の取得と、scikit-learn による回帰を Django REST framework に載せた構成です。MySQL、Gunicorn、Docker Compose で動かします。

## 技術の使い分け

| 用途 | 技術 |
| --- | --- |
| 公開サイト | Laravel 13、PHP 8.5、MySQL、Alpine.js、Tailwind CSS。公的機関・市場データの独自取得パイプライン。パスワードレス認証（メールリンク、WebAuthn パスキー、Google OAuth）および PCI DSS v4.0 準拠の多層セキュリティ（デバイスフィンガープリント、属性・行動リスク分析、ClamAV連携）。PayPal による投げ銭決済、Google AdSense 広告配信。8言語多言語化、A2A / ARD / llms.txt 準拠 |
| モバイルアプリ（開発中） | Swift、SwiftUI、iOS / iPadOS（iPhone/iPad対応アプリを正式開発中） |
| 分析画面 | Python、Streamlit、pandas、Plotly、yfinance |
| API と実行環境 | Django REST framework、Docker、MySQL |
| 画面の基礎 | React、TypeScript、styled-components、Java |

<img src="assets/divider.gif" alt="" width="100%">

## これまで

| 時期 | 内容 |
| --- | --- |
| 2022 | Django でブログ（[firstProject](https://github.com/key-pro/firstProject)）と、アカウント・カテゴリ付きの写真投稿（[photoProject](https://github.com/key-pro/photoProject)）。[React + TypeScript](https://github.com/key-pro/react-typescript-app) の画面演習。Java で[電卓](https://github.com/key-pro/java-calculator)、[デスクトップアプリ](https://github.com/key-pro/java_application)、[Web システム](https://github.com/key-pro/java_websystem)。[Video.js](https://github.com/key-pro/Video.js-Yes-improvement) の改善前後を並べた比較 |
| 2024 | Todo、メモ、電卓、ゲームを PHP / Python / JavaScript / C# で書き分け（[Training_data_2024](https://github.com/key-pro/Training_data_2024)）。株価アプリを Django と Docker に載せる |
| 2025 | PDF を結合するデスクトップアプリ。FX と米国株の Streamlit ダッシュボード |
| 2026 | [trade-information](https://trade-information.com/) を Laravel 13（PHP 8.5）でリリース。画面の題は投資分析（夜5分の投資分析ラボ）、ロゴの横は夜5分。終値・日足・比較・マクロ指標を登録なしで見る株式チェック。14,624銘柄、38市場、夜5分マイトレイ・クイック投資電卓、5軸マルチファクター銘柄比較レーダー（300種比較プリセット）、日米セクターヒートマップ＆マルチ条件スクリーナー（300プリセット）、分析ラボ・定量検証ラボ（モンテカルロ試算）・アノマリー月相因果ラボ、テクニカル分析300手法（株式・FX）、経済指標連動分析、FX、資金計画、資産・FIREラボ、投資計算ツール300種、解説記事500本・投資用語集500語を公開。8言語対応・A2A/ARD/`llms.txt` 対応。ウォッチ・保有・メモなど保存して戻る機能は無料会員。初心者・NISAは無料、中級・上級は有料プランとして案内（特商法上、定期課金の開始は未定）。iOSアプリ（iPhone/iPad対応）の開発を正式開始。Google AdSense と PayPal 投げ銭で運営 |

<div align="center">

<img src="https://raw.githubusercontent.com/key-pro/key-pro/output/github-contribution-grid-snake-dark.svg" alt="コントリビューションをなぞるスネーク" width="100%">

<img src="https://github-readme-stats.vercel.app/api?username=key-pro&show_icons=true&include_all_commits=true&locale=ja&hide_border=true&bg_color=060a12&title_color=67e8f9&icon_color=2dd4bf&text_color=e2e8f0" alt="GitHub stats" height="170">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=key-pro&layout=compact&locale=ja&hide_border=true&langs_count=6&bg_color=060a12&title_color=67e8f9&text_color=e2e8f0" alt="Top languages" height="170">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:060a12,100:22d3ee&height=80&section=footer&fontSize=1&text=&desc=" alt="" width="100%">

</div>
