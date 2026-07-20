# Open 棟梁 利用ガイド (纏め者編)

2016年10月3日

## はじめに
### 本ドキュメントの対象
- Open 棟梁を用いたアプリケーション開発を行う、SE・開発者

### 本ドキュメントの概要
本ドキュメントは、「開発の纏め者」が把握しておくべき点について纏めています。「開発の纏め者」とは、適用プロジェクトの処理方式を理解した上で、開発基盤 (ベースクラス２) に共通処理を実装するタスクを担う者を指します。

### 他社所有名称に対する表示
本ドキュメントに記載の会社名・商品名は、各社の商標または登録商標です。

### ライセンス
本ドキュメントは、[クリエイティブ・コモンズ CC BY 2.1 JP ライセンス](http://creativecommons.org/licenses/by/2.1/jp/legalcode)の下で利用可能です。

> 図中の凡例：
> - 赤枠：実装必須のコードブロック
> - 赤枠 (破線)：実装に注意が必要なコードブロック
> - 青文字：任意の実装が可能なコードブロック

## 目次
[1. コンフィギュレーション ファイル、外部ファイル](#config)
- [1.1 web.Config ファイル](#webconfig)
- [1.2 app.Config ファイル](#appconfig)
- [1.3 log4net](#log4net)

[2. 共通持ち回り情報の持ち回り処理](#carryover)

[3. B層フレームワーク](#b-layer)

[4. D層フレームワーク](#d-layer)

[5. P層フレームワーク](#p-layer)
- [5.1 「画面コード親クラス２」の準備](#p-basecontroller)
- [5.2 「マスタ ページ」の準備](#p-masterpage)
- [5.3 「ユーザ コントロール」の準備](#p-usercontrol)

[6. その他](#others)

[7. P層イベント処理対応コントロール (イベント) の追加](#addevent)

> **注記（画像について）**: 本ページの図は元の Word 資料から抽出したものです。第1章のコンフィギュレーション ファイル関連の図 (図1.1-1〜図1.1.3、図1.1.5、図1.2.x など) はクリーンに抽出できなかったため、キャプションのみを記載しています。設定内容は「1b_config_parameter_list.xls」および元資料を参照してください。

# <a name="config"></a>1. コンフィギュレーション ファイル、外部ファイル
本章では、各種コンフィギュレーション ファイル、外部ファイルの設定について説明します。

各種コンフィギュレーション ファイル、外部ファイルの一覧については、「共通編」の 3.2 章：「外部ファイルの確認」を参照してください。また、フレームワークで使用するコンフィグ パラメタの一覧、デフォルト値、必須・任意、範囲などの情報については、「1b_config_parameter_list.xls」を参照してください。

## <a name="webconfig"></a>1.1 web.Config ファイル
本節では、web.config の設定について説明します。web.config ファイルは ASP.NET の動作設定を定義するファイルです。以下に、web.config ファイルの設定例を示します。

図 1.1-1　web.Config（1）

図 1.1-2　web.Config（2）

図 1.1-3　web.Config（3）

図 1.1-4　web.Config（4）

図 1.1-5　web.Config（5）

### 1.1.1 appSettings セクション
本項では、appSettings セクションの設定について説明します。appSettings セクションには、app.config ファイルへのリンクを記述します [1]。app.config ファイルへの設定の詳細は、次節で説明します。

図 1.1.1　appSettings セクション

### 1.1.2 connectionStrings セクション
本項では、web.config の connectionStrings セクションの設定について説明します。connectionStrings セクションには、DB への接続文字列を設定できます。以下は、connectionStrings セクションの実装例です。

図 1.1.2-1　connectionStrings セクションの実装例

connectionStrings セクションに設定した接続文字列は、`GetConfigParameter.GetConnectionString("（キー）")` メソッドを使用して、アプリケーションから取得できます。DBMS との接続確立のロジックは「業務コード親クラス２」の「データアクセス制御クラスの生成処理の UOC メソッド」に実装します（本ドキュメント 3.2 項：「DB 初期化処理を実装する」を参照）。

また、次のコマンドで connectionStrings セクションを暗号化できます。

1. カスタム RSA キーコンテナの名前を指定して、キーペアを作成する。  
   `> aspnet_regiis -pc "MyKeys" -exp`
2. ASP.NET の実行アカウントに、カスタム RSA キーコンテナへのアクセス許可を追加する。  
   `> aspnet_regiis -pa "MyKeys" "NT AUTHORITY\NETWORK SERVICE"`  
   ※ `"NT AUTHORITY\NETWORK SERVICE"` は、IIS6.0 での既定の ASP.NET の実行アカウント。
3. web.config ファイルに、作成した「MyKeys」カスタム RSA キーコンテナを使用して暗号化・復号化する「RsaProtectedConfigurationProvider」クラスの「MyProvider」インスタンスを追加する。

図 1.1.2-2　configProtectedData セクションを追加

4. 次のコマンドを実行して、web.config ファイルの connectionStrings セクションを暗号化する。  
   `> aspnet_regiis -pe "connectionStrings" -app "/（Webサイト名）" -prov "MyProvider"`

図 1.1.2-3　暗号化された connectionStrings セクション

複合化する場合は、`> aspnet_regiis -pd "connectionStrings" -app "/（Webサイト名）"` を実行します。その他、カスタム RSA キーコンテナのインポート・エクスポートなどの詳細は、[チュートリアル: RSA キー コンテナの作成とエクスポート](http://msdn2.microsoft.com/ja-jp/library/2w117ede.aspx) を参照してください。

### 1.1.3 sessionState セクション
本項では、web.config の sessionState セクションの設定について説明します。sessionState セクションには、セッションに関する設定ができます。

図 1.1.3　sessionState セクションの実装例

sessionState セクションの基本的な属性は、以下の 3 属性です。

表 1.1.3　sessionState セクション

|項番|属性|目的|
|:--|:--|:--|
|１|timeout|セッション状態プロバイダがセッションを終了するまでに、要求間で許容される時間 (分単位) を設定する。|
|２|cookieless|セッション ID を URL に埋め込む (true) か、cookie に格納する (false) か、を設定する。|
|３|mode|現在のセッション状態モードを設定する。|

セッション状態モードによっては、他のパラメタの設定も必要になるので注意します。開発時は、`mode="StateServer"` としておくと良いでしょう (稼動後に、色々なモードに変更できるため)。この場合、stateConnectionString 属性に、ステートサーバへの URL を設定する必要があります。参考：[セッション状態モード](http://msdn2.microsoft.com/ja-jp/library/ms178586.aspx)、[sessionState 要素](http://msdn.microsoft.com/ja-jp/library/h6bb9cz9(VS.80).aspx)。

### 1.1.4 authentication、authorization セクション
本項では、web.config の authentication セクションの設定について説明します。authentication セクションには、認証に関する設定ができます。また、このセクションを設定した後、認証済みのユーザにのみアクセスを許可するため、匿名ユーザのアクセスを拒否する authorization セクションの設定も必要になります。以下は Form 認証を使用した場合の authentication、authorization セクションの実装例です。

<img src="./images/userguide/Leaders/fig1-1-4.ja.gif" width="85%">

図 1.1.4　authentication、authorization セクションの実装例

また、Form セクションの属性の説明を以下の表 1.1.4 に示します。

表 1.1.4　Form セクション（Form 認証）

|項番|属性|目的|
|:--|:--|:--|
|１|name|認証チケットを保存するクッキーの名前に使われる。|
|２|loginUrl|ログイン フォームの URL。|
|３|defaultUrl|認証後のリダイレクトに使用する既定の URL を定義する。|
|４|timeout|チケットの有効期間 (単位：分)。|
|５|protection|クッキーの暗号化と検証の有無を指定 (推奨値は「All」)。|
|６|path|クッキーのパス (既定値は「/」)。|
|７|requireSSL|認証 Cookie を送信するために SSL 接続が必要かどうかを指定する (既定値は「false」)。|
|８|slidingExpiration|スライド式有効期限が有効かどうかを指定する (既定値・推奨値は「true」)。|
|９|enableCrossAppRedirects|アプリケーション間のフォーム認証を可能にする。|
|10|cookieless|Cookie を使用するかどうか、および Cookie の動作を定義する。|
|11|domain|フォーム認証 Cookie に設定するオプションのドメインを指定する。|

参考：[authorization 要素](http://msdn2.microsoft.com/ja-jp/library/8d82143t.aspx)、[authentication の forms 要素](http://msdn2.microsoft.com/ja-jp/library/1d3t3c61.aspx)。

### 1.1.5 その他のセクション
本項では、ASP.NET Ajax Extension や、IIS7.0 で必要になる web.config の各セクションの設定例を示します。

図 1.1.5-1　ASP.NET Ajax Extension 関係のセクションの設定例（1）

IIS7.0 で動作させる場合は、system.webServer、assemblyBinding セクションの実装が必要になります。これらの実装は、Visual Studio で自動生成されるソースを参考にします。

図 1.1.5-2　ASP.NET Ajax Extension 関係のセクションの設定例（2）

## <a name="appconfig"></a>1.2 app.Config ファイル
本節では、app.config の設定について説明します。app.config の appSettings セクションには、フレームワークや共通部品の使用するパラメタを定義します。

### 1.2.1 フレームワークで使用するパラメタ
フレームワークで使用するパラメタを以下に示します。

図 1.2.1　appSettings セクションの実装例（フレームワークで使用するパラメタ）

表 1.2.1　appSettings セクション（フレームワークで使用するパラメタ）

|項番|区分|属性|目的|
|:--|:--|:--|:--|
|１|コントロールのプレフィックス|FxPrefixOfButton|ボタン コントロール|
|１-２||FxPrefixOfLinkButton|リンクボタン コントロール|
|１-３||FxPrefixOfImageButton|イメージボタン コントロール|
|１-４||FxPrefixOfImageMap|イメージマップ コントロール|
|１-５||FxPrefixOfTextBox|テキストボックス コントロール|
|１-６||FxPrefixOfDropDownList|ドロップ ダウン リスト コントロール|
|１-７||FxPrefixOfListBox|リスト ボックス コントロール|
|１-８||FxPrefixOfRadioButton|ラジオ ボタン コントロール|
|１-９||FxPrefixOfRadioButtonList|ラジオ ボタン リスト コントロール|
|１-10||FxPrefixOfCheckBoxList|チェック ボックス リスト コントロール|
|１-11||FxPrefixOfRepeater|リピータ コントロール|
|１-12||FxPrefixOfGridView|グリッドビュー コントロール|
|１-13||FxPrefixOfListView|リストビュー コントロール|
|２|基盤画面へのパス (仮想パス)|FxErrorScreenPath|エラー画面へのパスを指定する。|
|２-２||FxYesNoMessageDialogPath|[Yes]・[No] メッセージ ダイアログへのパス。|
|２-３||FxOKMessageDialogPath|[OK] メッセージ ダイアログへのパス。|
|２-４||FxDialogFramePath|ダイアログ フレームへのパス。|
|３|アイコンへのパス (仮想パス)|FxInformationIconPath|[OK] メッセージ ダイアログの [情報] アイコン。|
|３-２||FxWarningIconPath|[OK] メッセージ ダイアログの [警告] アイコン。|
|３-３||FxErrorIconPath|[OK] メッセージ ダイアログの [エラー] アイコン。|
|３-４||FxQuestionIconPath|[Yes]・[No] メッセージ ダイアログの [？] アイコン。|
|４|デフォルトのスタイル|FxDefaultFxDialogStyle|[OK]／[Yes]・[No] メッセージ ダイアログのスタイル。|
|４-２||FxDefaultBusinessDialogStyle|業務モーダル画面のスタイル。|
|４-３||FxDefaultNormalScreenStyle|業務モードレス画面のスタイル。|
|５|機能の ON・OFF スイッチ|FxSessionTimeOutCheck|セッションタイムアウトの検出機能の有効・無効を [on]・[off] で指定する。|
|５-２||FxDoubleTransmissionCheck|二重送信の防止機能の有効・無効を [on]・[off] で指定する [2]。|
|５-３||FxRequestTicketGuidMaxQueueLength|不正操作防止機能の画面単位の操作履歴の最大数を指定する [3]。0 以下：OFF、0 より大：ON。|
|５-４||FxButtonhistoryMaxQueueLength|ボタン履歴情報を保持するキューの最大長を設定する。0 以下：OFF、0 より大：ON。|
|５-５||FxScreeenGuidMaxQueueLength|親画面別セッション領域の自動削除機能の on・off (スコープの最大数)。|
|５-６||FxWindowGuidMaxQueueLength|ウィンドウ別セッション領域の自動削除機能の on・off (スコープの最大数)。|
|６|画面遷移機能|FxScreenTransitionMode|画面遷移モードを [Transfer]、[Redirect]、[off] で設定する。|
|６-２||FxScreenTransitionCheck|画面遷移チェック機能の有効・無効を [on]・[off] で指定する。|
|７|その他の定義ファイル|FxXMLMSGDefinition|メッセージ取得機能の定義ファイル。|
|７-２||FxXMLSCDefinition|画面遷移制御機能の定義ファイル。|
|７-３||FxXMLTCDefinition|トランザクション制御機能の定義ファイル。|
|７-４||FxXMLTMProtocolDefinition|通信制御部品 (呼出プロトコル選択) の定義ファイル。|
|７-５||FxXMLTMInProcessDefinition|通信制御部品 (インプロセス呼出) の定義ファイル。|

※ デフォルト値、設定エラーとなるケースなどの詳細については、付属の「1b_config_parameter_list.xls」を参照してください。

### 1.2.2 共通部品で使用するパラメタ
共通部品で使用するパラメタを以下に示します。

図 1.2.2　appSettings セクションの実装例（共通部品で使用するパラメタ）

表 1.2.2　appSettings セクション（共通部品で使用するパラメタ）

|項番|属性|目的|
|:--|:--|:--|
|１|FxLog4NetConfFile|log4net のコンフィグファイルへのパスを指定する。|
|３|FxSqlTraceLog|SQL トレースログの出力機能を [on]・[off] で指定する。|
|４|FxSqlCacheSwitch|読み込んだ SQL をキャッシュするかどうかを [on]・[off] で指定する。|
|５|FxSqlEncoding|SQL ロード時のエンコーディングを指定する。|
|６|FxSqlCommandTimeout|コマンド タイムアウト値を指定する (秒)。|

### 1.2.3 アプリケーション（サンプル）で使用するパラメタ
アプリケーション (サンプル) で使用するパラメタを以下に示します。

図 1.2-2　appSettings セクションの実装例（共通部品で使用するパラメタ）

※ 網掛けは、テストプログラムに特化したものなので、利用しません。

図 1.2.3　appSettings セクションの実装例（アプリケーションで使用するパラメタ）

表 1.2.3　appSettings セクション（アプリケーションで使用するパラメタ）

|項番|区分|属性|目的|
|:--|:--|:--|:--|
|１|流用可能|SqlTextFilePath|SQL を保存するフォルダへのパスを設定する (流用可能)。|
|１-２||BrowserTitle|WWW ブラウザに表示されるタイトル名。|
|１-３||ScreenTransitionMethod|画面遷移制御機能が OFF の場合の画面遷移方法を指定する。|
|２|流用可能：コントロールのプレフィックス|FxPrefixOfCheckBox|チェック ボックス コントロール。|

フレームワークの処理対象となるコンテンツ ページ上のコントロール追加方法については、本ドキュメント 7 章：「P層イベント処理対応コントロール (イベント) の追加」を参照してください。

## <a name="log4net"></a>1.3 log4net
本節では、log4net の設定について説明します。本フレームワークでは、log4net によるログ出力に関する設定に XML 形式の外部ファイルを使用しています。以下は、フレームワーク付属の設定サンプルです。

### 1.3.1 アペンダの定義
本項では、log4net のアペンダ設定について説明します。アペンダにはログ出力先 (主にファイル) に紐付く各種設定を行います。設定項目には、ログの出力先、追加・上書きの設定、フィルタの設定、出力先毎の個別の設定、メッセージ フォーマットの設定などがあります。

<img src="./images/userguide/Leaders/fig1-3-1-1.ja.gif" width="85%">

<img src="./images/userguide/Leaders/fig1-3-1-1b.ja.gif" width="85%">

図 1.3.1-1　log4net の設定ファイル アペンダの定義例（1）[4]

<img src="./images/userguide/Leaders/fig1-3-1-2.ja.gif" width="85%">

図 1.3.1-2　log4net の設定ファイル アペンダの定義例（2）

サンプル プログラムの設計を流用する場合は、`SampleLogConf.xml` (ASP.NET Web アプリケーション用)、`SampleLogConfMobile.xml` (ASP.NET Mobile Web アプリケーション用)、`SampleLogConfWebService.xml` (3層アプリケーション [5] 用) ファイルをそのまま利用可能です。上記には、次の 4 つのアペンダを定義、ログ出力をしています。

- ACCESS ログ → アクセストレース ログ
- SQLTRACE ログ → SQL トレース ログ
- Operation ログ → オペレーション ログ
- SERVICE-IF ログ → サービス インターフェイス ログ

### 1.3.2 ロガーの定義
本項では、log4net のロガー設定について説明します。ロガーには、ログ出力時の動作を設定します (プログラムからは、ロガー名を使用してログ出力を行う)。設定項目には、Root ロガー・個別ロガーの定義、各ロガーとログ出力レベルの設定、各ロガーとアペンダとの対応があります。

<img src="./images/userguide/Leaders/fig1-3-2.ja.gif" width="85%">

図 1.3.2　log4net の設定ファイル ロガーの定義例

サンプル プログラムの SampleLogConf.xml ファイルでは、アペンダ毎にロガーを定義しています。

### 1.3.3 参考資料
log4net、またはその設定についての詳細は、log4net のサイト、または関連サイトを参照してください。

- [Apache log4net: Home](http://logging.apache.org/log4net/index.html) ※ ダウンロードした一式の中の「～\log4net-1.2.10\doc\release\config-examples.html」を参照
- [連載：VB で実践！ 外部コンポーネント活用術 — オープンソースのロギング・サービス「log4net」を使う](http://www.atmarkit.co.jp/fdotnet/vblab/extcompo_01/log4net_01.html)
- [[C#] log4net（1）〜(13)](http://d.hatena.ne.jp/shima111/20060621/p1)

### 1.3.4 オプション設定
本項では、log4net のオプション設定について説明します。

**＜バックアップ数が固定となるローリング＞**  
log4net では、1 系 ⇔ 2 系のローリングを代替する、バックアップ数が固定となるローリングの設定方法が Web 上の情報から発見できないことが多いですが、参考サイトで詳しく紹介されています。以下に、バックアップ数が固定となるローリングの定義例を示します。

図 1.3.4　バックアップ数が固定となるローリングの定義例

上記の設定では、サイズ 10MB 毎にローリングし、2 つのバックアップを保持します [6]（`（ログファイル名）` → 現在出力中のログ、`（ログファイル名）.1` → 過去のログバックアップ（古い）、`（ログファイル名）.2` → 過去のログバックアップ（最も古い））。日付とサイズを合わせたローリングを行う場合は、DatePattern 値に注意して設定します [7]。

**＜appender filter、logger level 設定時の動作＞**
- filter 設定：filter は無くても良い (フィルタなし)。
- logger level 設定：logger level は無くても良い (無い場合は ALL 扱い)。
- filter、logger level 設定：両方適用され、より厳しい設定が適用される。

**＜その他、特殊なオプション＞**
- **Lockingmodel タグ**：appender タグの子ノードに記述すると複数プロセスから単一のファイルにログ出力できる（ただし競合が多い場合、ログが欠落する可能性がある [8]）。type 属性：`log4net.Appender.FileAppender+ExclusiveLock`（排他ロック。デフォルト値。複数プロセスからの書き込みは不可）、`log4net.Appender.FileAppender+MinimalLock`（最小限のロック。複数プロセスから書き込み可能だが性能は劣化）。
- **ImmediateFlush タグ**：appender タグの子ノードに記述するとフラッシュ動作を制御できる。value 属性：`True`（バッファリングせず即時フラッシュ。デフォルト。クラッシュ時も全ログ出力）、`False`（バッファリング後フラッシュ。Disk I/O の負荷が軽減）。

# <a name="carryover"></a>2. 共通持ち回り情報の持ち回り処理
本章では、共通持ち回り情報の定義方法と、その持ち回り処理について説明します。

## 2.1 画面を跨って持ち回る情報
画面を跨って持ち回る情報は、`[Touryo].Infrastructure.Business.Util` 名前空間の「ユーザ情報クラス２」(MyUserInfo) に収集し、Session に格納することで持ち回ります。

- 情報設定のタイミングは、ログオン時などとする。
- 基本的に「ユーザ情報クラス２」は、1 つのシステムに対して 1 つ作成する。
- クラス名称は任意の名称に変更可能である。
- セッション タイム アウトなどでユーザ情報が消失した場合は、エラー画面に飛ばして再度ログインさせるか、Forms 認証の認証チケットや Windows 認証の実行アカウントを取得できる場合はその情報を元にユーザ情報を再生成する。

「ユーザ情報クラス２」(MyUserInfo) は雛形の提供のため、当該システムに合わせてカスタマイズします。サンプル プログラムに付属の以下のクラスの実装を参考にできます。

- セッションへの格納・取得：`UserInfoHandle` クラス
- 認証時の生成処理：ログイン画面「login.aspx」「login.aspx.cs」「Aspx_Start_login」
- 消失時の再生成：「画面コード親クラス２」(MyBaseController) のページ ロードの UOC メソッドから呼び出される「GetUserInfo」メソッド

## 2.2 B層・D層まで持ち回る情報
B・D 層まで持ち回る情報は、「引数親クラス２」・「戻り値親クラス２」に格納することで、B・D 層を跨って持ち回ります。

- 設定のタイミングは、B 層生成時などとする。
- 基本的に「引数親クラス２」・「戻り値親クラス２」は、1 つのシステムに対して 1 つずつ作成する。
- クラス名称は任意の名称に変更可能である。

以下に、「引数親クラス２」の実装のテンプレートを示します（サンプルの「MyParameterValue」クラスを参考にできます）。

<img src="./images/userguide/Leaders/fig2-2-1.ja.gif" width="85%">

図 2.2-1　「引数親クラス２」の実装のテンプレート

以下に、「戻り値親クラス２」の実装のテンプレートを示します（サンプルの「MyReturnValue」クラスを参考にできます）。

<img src="./images/userguide/Leaders/fig2-2-2.ja.gif" width="85%">

図 2.2-2　「戻り値親クラス２」の実装のテンプレート

# <a name="b-layer"></a>3. B層フレームワーク
## 3.1 「業務コード親クラス２」の準備
「業務コード親クラス２」には、次に示す B 層の共通処理を実装できます。

表 3.1　「業務コード親クラス２」に実装できる B 層の共通処理

|項番|処理|メソッド|説明項|
|:--|:--|:--|:--|
|１|DB 初期化処理|UOC_ConnectionOpen（DB 接続、閉塞チェック、分離レベル設定、トランザクション開始 .etc）|3.2 節|
|２|開始処理|UOC_PreAction（処理時間の測定、アクセス ログの出力 .etc）|3.3 節|
|３|業務処理メソッドの自動振り分け処理|UOC_DoAction（業務処理メソッドの自動振り分け処理）|3.5 節|
|４|終了処理|UOC_AfterAction（処理時間の測定、アクセス ログの出力 .etc）|3.3 節|
|５|終了処理２|UOC_AfterTransaction（トランザクション完了 (COMMIT) 後の後処理。処理時間の測定、アクセス ログの出力 .etc）|3.4 節|
|７|例外処理|UOC_ABEND（例外振替、アクセス ログ出力、エラー ログ出力 .etc）|3.6 節|

基本的に「業務コード親クラス２」は 1 つのシステムに対して 1 つ作成します（クラス名称は変更可能）。以下に実装のテンプレートを示します（サンプルの「MyFcBaseLogic」クラスを参考にできます）。

<img src="./images/userguide/Leaders/fig3-1.ja.gif" width="85%">

図 3.1　「業務コード親クラス２」の実装のテンプレート

## 3.2 「DB 初期化処理」を実装する
「DB 初期化処理」は実装必須の処理です。この処理を実装する場合、「UOC_ConnectionOpen」メソッドを「業務コード親クラス２」でオーバーライドします。この UOC メソッドには、「データアクセス制御クラス」の生成、DB 接続、閉塞チェック、分離レベル設定、トランザクション開始 .etc の処理を実装します。

<img src="./images/userguide/Leaders/fig3-2.ja.gif" width="85%">

図 3.2　「DB 初期化処理」の実装例

生成 〜 DB 接続 〜 トランザクション開始をした Dam を「SetDam」メソッドによりフレームワークの管理下に置くことで、対応するトランザクション終了 (コミット・ロールバック)・DB 切断の処理は、フレームワーク (「業務コード親クラス１」) により自動的に処理されます。

## 3.3 「B層処理の開始・終了処理」を実装する
「B層処理の開始・終了処理」は実装必須の処理です。「UOC_PreAction」、「UOC_AfterAction」メソッドを「業務コード親クラス２」でオーバーライドし、処理時間の測定、アクセス ログの出力 .etc の処理を実装します。

<img src="./images/userguide/Leaders/fig3-3.ja.gif" width="85%">

図 3.3　「B層処理の開始・終了処理」の実装例

## 3.4 「トランザクションの終了処理」を実装する
「トランザクションの終了処理」は実装必須の処理です。「UOC_AfterTransaction」メソッドを「業務コード親クラス２」でオーバーライドし、トランザクション処理の完了後に実行する (メッセージ出力・メッセージ送信などの) 処理を実装できます。

<img src="./images/userguide/Leaders/fig3-4.ja.gif" width="85%">

図 3.4　「トランザクションの終了処理」の実装例

## 3.5 業務処理メソッドの自動振り分け処理を実装する
「業務処理メソッドの自動振り分け処理」は実装必須の処理です (従来はオプション扱いでしたが、以降は推奨方式)。「UOC_DoAction」メソッドを「業務コード親クラス２」でオーバーライドします。

<img src="./images/userguide/Leaders/fig3-5.ja.gif" width="85%">

図 3.5　「業務処理メソッドの自動振り分け処理」の実装例

## 3.6 「例外処理」を実装する
「例外処理」は実装必須の処理です。以下の 3 つの「UOC_ABEND」メソッドを「業務コード親クラス２」でオーバーライドします。

表 3.6　「業務コード親クラス２」に実装できる、3 つの「UOC_ABEND」メソッド

|項番|対応する例外|メソッド シグネチャ|
|:--|:--|:--|
|１|業務例外|`UOC_ABEND(BaseParameterValue parameterValue, BaseReturnValue returnValue, BusinessApplicationException baEx)`|
|２|システム例外|`UOC_ABEND(BaseParameterValue parameterValue, BaseReturnValue returnValue, BusinessSystemException bsEx)`|
|３|その他、一般的な例外|`UOC_ABEND(BaseParameterValue parameterValue, BaseReturnValue returnValue, Exception ex)`|

これらの UOC メソッドに、例外の種類を区別して、例外振替、アクセス ログ出力、エラー ログ出力 .etc の処理を実装します。

- **業務例外の例外処理**：特徴は、処理後に例外のリスローをしない点です。ここには「アクセス ログ出力」の処理を実装できます。

<img src="./images/userguide/Leaders/fig3-5-1.ja.gif" width="85%">

図 3.5-1　「業務例外の例外処理」の実装例

- **システム例外の例外処理**：特徴は、処理後に「システム例外」をリスローする点です。ここには「エラー ログ出力」の処理を実装できます。

<img src="./images/userguide/Leaders/fig3-5-2.ja.gif" width="85%">

図 3.5-2　「システム例外の例外処理」の実装例

- **その他、一般的な例外の例外処理**：特徴は、処理後に例外のリスローをしない点です (「その他、一般的な例外」を「システム例外」・「業務例外」へ振り替えるため)。「エラー ログ出力」・「アクセス ログ出力」処理以外にも「例外振替」処理を実装できます。「業務例外」に振り替える場合は「アクセス ログ出力」を、「その他、一般的な例外」・「システム例外」に振り替える場合は「エラー ログ出力」を出力します。

<img src="./images/userguide/Leaders/fig3-5-3.ja.gif" width="85%">

図 3.5-3　「その他、一般的な例外の例外処理」の実装例

# <a name="d-layer"></a>4. D層フレームワーク
## 4.1 「データアクセス親クラス２」の準備
「データアクセス親クラス２」には、次に示す D 層の共通処理を実装できます。

表 4.1　「データアクセス親クラス２」に実装できる D 層の共通処理

|項番|処理|メソッド|
|:--|:--|:--|
|１|開始処理|UOC_PreQuery（処理時間の測定 .etc）|
|２|終了処理|UOC_AfterQuery（処理時間の測定、SQL トレース ログ出力、エラー ログ出力、例外振替 .etc）|

基本的に「データアクセス親クラス２」は 1 つのシステムに対して 1 つ作成します。以下に実装のテンプレートを示します（サンプルの「MyBaseDao」クラスを参考にできます）。

<img src="./images/userguide/Leaders/fig4-1.ja.gif" width="85%">

図 4.1　「データアクセス親クラス２」の実装のテンプレート

## 4.2 「データアクセス処理の開始・終了処理」を実装する
「データアクセス処理の開始・終了処理」は実装必須の処理です。「UOC_PreQuery」、「UOC_AfterQuery」メソッドを「データアクセス親クラス２」でオーバーライドし、処理時間の測定、SQL トレース ログ出力、エラー ログ出力、例外振替 .etc の処理を実装します。

<img src="./images/userguide/Leaders/fig4-2.ja.gif" width="85%">

図 4.2　「データアクセス処理の開始・終了処理」の実装例

# <a name="p-layer"></a>5. P層フレームワーク
## <a name="p-basecontroller"></a>5.1 「画面コード親クラス２」の準備
「画面コード親クラス２」には、次に示す P 層の共通処理を実装できます。

表 5.1　「画面コード親クラス２」に実装できる P 層の共通処理

|項番|処理|メソッド|説明項|
|:--|:--|:--|:--|
|１|初期処理 (ページ ロード処理)|UOC_CMNFormInit、UOC_CMNFormInit_PostBack（カスタム認証、権限チェック、閉塞チェック、キャッシュ無効化設定、ページ タイトルの設定、アクセス ログの出力 .etc）|5.1.1 項|
|２|P層イベント処理の前後処理：開始処理|UOC_PreAction（処理時間の測定、アクセス ログの出力 .etc）|5.1.2 項|
|３|終了処理|UOC_AfterAction（処理時間の測定、アクセス ログの出力 .etc）|5.1.2 項|
|４|画面遷移|UOC_Screen_Transition（画面遷移の方法を規定する）|5.1.3 項|
|５|終了処理２|UOC_Finally（最終処理 .etc）|－|
|６|例外処理|UOC_ABEND（メッセージ編集、共通メッセージの表示、アクセス ログ、エラー ログ出力 .etc）|5.1.4 項|
|７|マスタページ上のコントロールの共通の P層イベント処理|UOC_（マスタ ページ ファイル名）_（コントロール名）_（イベント名）|5.2.2 項|

基本的に「画面コード親クラス２」は 1 つのシステムに対して 1 つ作成します。以下に実装のテンプレートを示します（サンプルの「MyBaseController」クラスを参考にできます）。

<img src="./images/userguide/Leaders/fig5-1.ja.gif" width="85%">

図 5.1　「画面コード親クラス２」の実装のテンプレート

### 5.1.1 「ページ ロード処理」を実装する
「ページ ロード処理」は実装必須の処理です。「UOC_CMNFormInit」、「UOC_CMNFormInit_PostBack」メソッドを「画面コード親クラス２」でオーバーライドし、初回ロード時・ポストバック時を区別して、カスタム認証、権限チェック・閉塞チェック、キャッシュ無効化設定、ページ タイトルの設定、アクセス ログの出力 .etc の処理を実装します。

<img src="./images/userguide/Leaders/fig5-1-1.ja.gif" width="85%">

図 5.1.1　「ページ ロード処理」の実装例

### 5.1.2 「P層イベント処理の開始・終了処理」を実装する
「P層イベント処理の開始・終了処理」は実装必須の処理です。「UOC_PreAction」、「UOC_AfterAction」メソッドを「画面コード親クラス２」でオーバーライドし、処理時間の測定、アクセス ログの出力 .etc の処理を実装します。

<img src="./images/userguide/Leaders/fig5-1-2.ja.gif" width="85%">

図 5.1.2　「P層イベント処理の開始・終了処理」の実装例

### 5.1.3 「画面遷移処理」を実装する
「画面遷移処理」は実装必須の処理です。「UOC_Screen_Transition」メソッドを「画面コード親クラス２」でオーバーライドします。この UOC メソッドは、P 層のイベント処理が返す URL (パス) を引数に指定された状態でフレームワークから呼び出されます。この URL (パス) を使用して画面遷移をするメソッドを実装することで、画面遷移方式をシステム全体で統一できます。なお、画面遷移には、フレームワーク提供の画面遷移制御機能を利用します (詳細は「各機能編」を参照)。

<img src="./images/userguide/Leaders/fig5-1-3.ja.gif" width="85%">

図 5.1.3　「画面遷移処理」の実装例

### 5.1.4 「例外処理」を実装する
「例外処理」は実装必須の処理です。以下の 3 つの「UOC_ABEND」メソッドを「画面コード親クラス２」でオーバーライドします。

表 5.1.4-a　「画面コード親クラス２」に実装できる、3 つの「UOC_ABEND」メソッド

|項番|対応する例外|メソッド シグネチャ|
|:--|:--|:--|
|１|業務例外|`UOC_ABEND(BusinessApplicationException baEx, FxEventArgs fxEventArgs)`|
|２|システム例外|`UOC_ABEND(BusinessSystemException bsEx, FxEventArgs fxEventArgs)`|
|３|その他、一般的な例外|`UOC_ABEND(Exception ex, FxEventArgs fxEventArgs)`|

これらの UOC メソッドに、例外の種類を区別して、メッセージ編集、共通メッセージの表示、アクセス ログ出力、エラー ログ出力 .etc の処理を実装します。

- **業務例外の例外処理**：処理後に例外のリスローをしません。「業務例外」を使用した「メッセージ編集」・「共通メッセージの表示」の処理を実装できます。

<img src="./images/userguide/Leaders/fig5-1-4-1.ja.gif" width="85%">

図 5.1.4-1　「業務例外の例外処理」の実装例

- **システム例外の例外処理**：処理後に「システム例外」をリスローします。「エラー ログ出力」の処理を実装できます (エラー メッセージ表示処理は「共通エラー画面表示処理」に実装)。

<img src="./images/userguide/Leaders/fig5-1-4-2.ja.gif" width="85%">

図 5.1.4-2　「システム例外の例外処理」の実装例

- **その他、一般的な例外の例外処理**：処理後にリスローします。「エラー ログ出力」の処理を実装できます。

<img src="./images/userguide/Leaders/fig5-1-4-3.ja.gif" width="85%">

図 5.1.4-3　「その他、一般的な例外の例外処理」の実装例

- **「共通エラー画面表示処理」の実装**：前述の「システム例外の例外処理」、「その他、一般的な例外の例外処理」から呼び出される「共通エラー画面表示処理」については、サンプルの「TransferErrorScreen」メソッドを参考にできます。

<img src="./images/userguide/Leaders/fig5-1-4-4.ja.gif" width="85%">

図 5.1.4-4　「共通エラー画面表示処理」の実装例

また、ASP.NET まで抜けた例外に関しては、「Global.asax」の「Application_Error」イベント ハンドラで例外をキャッチして「共通エラー画面」を起動することもできます。

- **「共通エラー画面」**：開発時の「開発用共通エラー画面」は、サンプル付属の「ErrorScreen.aspx」「ErrorScreen.aspx.cs」「Aspx_Common_ErrorScreen」をそのまま使用できます。

<img src="./images/userguide/Leaders/fig5-1-4-5.ja.gif" width="70%">

図 5.1.4-5　「開発用共通エラー画面」

この「開発用共通エラー画面」は、例外のメッセージ ID・メッセージ、対象 URL・スタック トレース、HTTP リクエストに含まれる Form 情報のキーと値、HTTP セッションに含まれる Session 情報のキーと値、を出力するなど、デバッグが容易になるよう工夫されています。本番環境に移行する際には、この「共通エラー画面表示処理」を修正し、「開発用共通エラー画面」を「本番用共通エラー画面」に置き換える必要があります [9]（基盤の処理を壊さないように注意）。

<img src="./images/userguide/Leaders/fig5-1-4-6.ja.gif" width="85%">

図 5.1.4-6　「エラー画面のコードビハインド」

- **ユーザ向けのメッセージを生成・表示する共通処理の実装箇所**を以下の表 5.1.4-b に纏めます。

表 5.1.4-b　ユーザ向けのメッセージを生成・表示する共通処理の実装箇所

|項番|例外|メッセージ内容／実装箇所|
|:--|:--|:--|
|１|業務例外|リトライ可能な例外のメッセージ (業務画面に出力)。「画面コード親クラス２」の「業務例外の例外処理」の UOC メソッド。|
|２|システム例外|リトライ不可能な例外のメッセージ (共通エラー画面に出力)。「MyBaseController」の「TransferErrorScreen」メソッド、「Global.asax」の「Application_Error」イベント ハンドラ、「共通エラー画面」。|
|３|その他、一般的な例外|リトライ不可能な例外のメッセージ (共通エラー画面に出力)。「MyBaseController」の「TransferErrorScreen」メソッド、「Global.asax」の「Application_Error」イベント ハンドラ、「共通エラー画面」。|

メッセージを生成・表示する共通処理を実装するには、メッセージ取得機能として提供している `[Touryo].Infrastructure.Framework.Util` 名前空間の「GetMessage」クラスを使用します (詳細は「各機能編」を参照)。

## <a name="p-masterpage"></a>5.2 「マスタ ページ」の準備
「マスタ ページ」は、各画面から共通のデザインやボタン配置を抜き出し、共通化する目的で作成します。基本的に 1 つのシステムに対して複数作成可能です (モジュール名称は変更可能)。

### 5.2.1 「マスタ ページ」を実装する
以下に「マスタ ページ」の実装のテンプレートを示します。マスタ ページは入れ子にすることも可能ですが、ルートのマスタ ページは必ず下記のように実装する必要があります (Contentplaceholder の数や配置はユーザが自由に変更できます)。

<img src="./images/userguide/Leaders/fig5-2-1-1.ja.gif" width="85%">

図 5.2.1　「マスタ ページ」の実装のテンプレート 1

下記は、コード ビハインド ファイル (コード ファイル) のテンプレートです。

<img src="./images/userguide/Leaders/fig5-2-1-2.ja.gif" width="85%">

図 5.2.1　「マスタ ページ」の実装のテンプレート 2

### 5.2.2 「マスタ ページ上のコントロールの共通イベント処理」を実装する
「マスタ ページ上のコントロールの共通イベント処理」を実装するには、以下の手順に従います。

1. 「マスタ ページ」上にコントロール ([prefix] 任意の文字列) を配置する。
2. UOC メソッドを実装する。
    - 「画面コード親クラス２」上に UOC メソッド `UOC_（マスタ ページ ファイル名）_[prefix]任意の文字列_（イベント名）` を実装する。
    - 「マスタ ページ」上に UOC メソッド `UOC_[prefix]任意の文字列_（イベント名）` を実装する。

- **「マスタ ページ」上にコントロールを配置**（ボタンのカスタム コントロールを選択した場合の例）

<img src="./images/userguide/Leaders/fig5-2-2-1.ja.gif" width="85%">

図 5.2.2-1　「マスタ ページ」上のコントロールの実装例

- **UOC メソッドを実装**：コントロール イベントのイベント ハンドラのシグネチャは `protected string イベント ハンドラ名(FxEventArgs fxEventArgs)` とします。例外として、GridView の RowUpdating／RowDeleting／PageIndexChanging／Sorting イベントは、もう一つのイベント引数としてオリジナルの EventArgs を取り、`protected string イベント ハンドラ名(FxEventArgs fxEventArgs, EventArgs e)` となります。
    - 「画面コード親クラス２」上に UOC メソッドを実装（マスタ ページ ファイル名＝「TestScreen.master」の場合）

<img src="./images/userguide/Leaders/fig5-2-2-2.ja.gif" width="85%">

図 5.2.2-2　「画面コード親クラス２」上のイベントハンドラの実装例

- 「マスタ ページ」上に UOC メソッドを実装

<img src="./images/userguide/Leaders/fig5-2-2-3.ja.gif" width="85%">

図 5.2.2-3　「マスタ ページ」上のイベントハンドラの実装例

## <a name="p-usercontrol"></a>5.3 「ユーザ コントロール」の準備
「ユーザ コントロール」は、各画面から共通のデザインやボタン配置を抜き出し、共通化する目的で作成します。基本的に 1 つのシステムに対して複数作成可能です (モジュール名称は変更可能)。

### 5.3.1 「ユーザ コントロール上のコントロールの共通イベント処理」を実装する
以下の手順に従います。

1. 「ユーザ コントロール」上にコントロール ([prefix] 任意の文字列) を配置する。
2. UOC メソッドを実装する。
    - 「画面コード親クラス２」上に UOC メソッド `UOC_（ユーザ コントロール名）_[prefix]任意の文字列_（イベント名）` を実装する。
    - 「ユーザ コントロール」上に UOC メソッド `UOC_[prefix]任意の文字列_（イベント名）` を実装する。

- **「ユーザ コントロール」上にコントロールを配置**（ボタンのカスタム コントロールを選択した場合の例）

<img src="./images/userguide/Leaders/fig5-3-1-1.ja.gif" width="85%">

図 5.3.1-1　「ユーザ コントロール」上のコントロールの実装例

- **UOC メソッドを実装**（シグネチャは 5.2.2 と同様）
    - 「画面コード親クラス２」上に UOC メソッドを実装（ユーザ コントロール名＝「sampleControl1」の場合）

<img src="./images/userguide/Leaders/fig5-3-1-2.ja.gif" width="85%">

図 5.3.1-2　「画面コード親クラス２」上のイベントハンドラの実装例

- 「ユーザ コントロール」上に UOC メソッドを実装

<img src="./images/userguide/Leaders/fig5-3-1-3.ja.gif" width="85%">

図 5.3.1-3　「ユーザ コントロール」上のイベントハンドラの実装例

# <a name="others"></a>6. その他
## 6.1 例外クラスのメッセージ ID、メッセージ定義クラス
システム固有の例外に「業務例外」・「システム例外」がありますが、これらの例外の種類は、クラスを派生させるのではなく、メッセージ ID・メッセージにより定義します。例外の種類を定義する場合、`[Touryo].Infrastructure.Business` 名前空間に、「業務例外」は「MyBusinessApplicationExceptionMessage」クラス、「システム例外」は「MyBusinessSystemExceptionMessage」クラスを作成し、これにメッセージ ID・メッセージを定義します。

<img src="./images/userguide/Leaders/fig6-1-1.ja.gif" width="85%">

図 6.1-1　「業務例外」のメッセージ ID・メッセージを定義するクラス

図 6.1-2　「業務例外」をスロー

<img src="./images/userguide/Leaders/fig6-1-3.ja.gif" width="85%">

図 6.1-3　「システム例外」のメッセージ ID・メッセージを定義するクラス

図 6.1-4　「システム例外」をスロー

メッセージを外部ファイルで管理したい場合は、「メッセージ取得機能」を併用します (詳細は「各機能編」を参照)。

## 6.2 二重送信防止時のローディング ダイアログ
二重送信防止機能を有効にしている場合に、ポストバック (ASP.NET 2.0 AJAX Extensions の部分更新用のポストバックを含む) 後、指定時間以上レスポンスが無い場合、下記のローディング ダイアログが表示されます。

<img src="./images/userguide/Leaders/fig6-2.ja.gif" width="50%">

図 6.2　ローディング ダイアログ

このローディング ダイアログの表示までの待ち時間、UI (見た目) .etc を変更する場合は、JavaScript ファイルを直接修正する必要があります。以下に修正箇所を示します。

表 6.2　ローディング ダイアログ表示の変更と、対応する修正箇所

|項番|変更点|修正対象のファイル／修正箇所|
|:--|:--|:--|
|１|表示までの待ち時間|`~\root\programs\C#\Samples\WebApp_sample\ProjectX_sample\Framework\Js\common.js`。Fx_OnSubmit メソッド中の setTimeout メソッドに指定されるパラメタ (ミリ秒)。また Fx_DisplayProgressDialog メソッドを設定しなければ、ローディング ダイアログは表示されなくなる。|
|２|UI (見た目)|`~\root\programs\C#\Samples\WebApp_sample\ProjectX_sample\Framework\Js\common.js`。Fx_InitProgressDialog メソッド中で生成される DIV エレメントの各種プロパティ。|

## 6.3 キーイベント抑止機能のカスタマイズ
キーイベント抑止機能は、ie_key_event.js へのリンクにより自動的に有効になります。これには、Enter によるサブミットの抑止、BackSpace による戻る操作の無効化、alt キー ＋ ← / → による戻る操作の無効化、右クリック (コンテキスト メニュー表示) の抑止、ショートカット／ファンクションキーと画面上のボタンのマップ (テンプレート) が実装されています。このうち「右クリック抑止」や「ショートカット／ファンクションキーのマップ」を行う場合は、JavaScript ファイルを直接修正 (カスタマイズ) します。

表 6.3　キーイベント抑止機能の修正箇所

|項番|変更点|修正対象のファイル／修正箇所|
|:--|:--|:--|
|１|右クリック (コンテキスト メニュー表示) を抑止する|`~\root\programs\C#\Samples\WebApp_sample\ProjectX_sample\Framework\Js\ie_key_event.js`。「右クリック（コンテキスト メニュー表示）を抑止」とコメントされた部分の下部のコードのコメントアウトを外す。|
|２|ショートカットや、PF キーと画面上のボタンをマップ|`~\root\programs\C#\Samples\WebApp_sample\ProjectX_sample\Framework\Js\ie_key_event.js`。コメント部の下部のコード (テンプレート) に実装を追加する（「PF キーに画面上のボタンをマップする実装テンプレート」「独自ショートカット (ctrl + shift + 〇キー) の実装テンプレート」）。|

# <a name="addevent"></a>7. P層イベント処理対応コントロール (イベント) の追加
「共通編」で説明した通り、本フレームワークの P 層イベント処理機能は、下記コントロールのイベント (9 つ) に対応しています [10]。

表 7　P層イベント処理機能に対応するコントロール イベント

|項番|コントロール|イベント|
|:--|:--|:--|
|１|ボタン|クリック イベント|
|２|リンクボタン||
|３|イメージボタン||
|４|イメージマップ||
|５|テキストボックス|テキスト チェンジド イベント|
|６|ドロップダウンリスト|セレクト インデックス チェンジド イベント|
|７|リストボックス||
|８|ラジオボタン|チェック チェンジド イベント|
|９|ラジオボタンリスト|セレクト インデックス チェンジド イベント|
|10|チェックボタンリスト||
|11|リピータ|アイテム コマンド イベント|
|12|グリッドビュー|ロウ コマンド／セレクト インデックス チェンジド／ロウ アップデーティング／ロウ デリーティング イベント|
|13|グリッドビュー|ページ プロパティ チェンジド／アイテム アップデーティング／アイテム デリーティング／アイテム コマンド イベント|

しかし、プロジェクトによっては上記より多くのイベントを使用する場合があります。イベントを追加するには、業務フレームワーク (Business) 名前空間の「画面コード親クラス２」に、P 層イベント処理機能の拡張処理を実装します (サンプルの「MyBaseController」クラスを参考にできます。サンプルでは、チェックボタン コントロールのチェック チェンジ イベントに対応させています)。

まず初めに、「画面コード親クラス２」の「ページ ロード処理」から、次のシーケンスで「イベント追加処理」の「MyBaseController」クラスの「addControlEvent」メソッドを呼び出します。

<img src="./images/userguide/Leaders/fig7-1.ja.gif" width="85%">

図 7-1　「イベント追加処理」を「画面コード親クラス２」の「ページ ロード処理」から呼び出す

「addControlEvent」メソッドには、「MyCmnFunction」クラスの「GetCtrlAndSetClickEventHandler」メソッドを呼び出す実装が必要になります (最新版では「GetCtrlAndSetClickEventHandler2」メソッドを使用)。以下は、CheckBox コントロールの CheckedChanged イベントを P 層イベント処理機能の対応コントロール イベントに追加する処理の例です。

はじめに「共通 (集約) イベント ハンドラ」が、コントロール イベント毎に必要になります。「BaseController」クラスに存在すれば流用可能ですが、存在しない場合は「MyBaseController」クラスに次のような実装が必要になります。

<img src="./images/userguide/Leaders/fig7-2.ja.gif" width="85%">

図 7-2　「共通（集約）イベント ハンドラ」の実装例

ここでは、「イベント処理の共通メソッド」や「イベント処理の UOC メソッド」に渡す「イベント ハンドラの共通引数」を生成し、「画面コード親クラス１」の「イベント処理の共通メソッド」(「BaseController」クラスの「CMN_Event_Handler」メソッド) を呼び出します。以降の処理はフレームワーク側で処理されるため、既存のコントロールのイベントと同様の方法で P 層イベント処理を実装・処理できるようになります。

<img src="./images/userguide/Leaders/fig7-3-1.ja.gif" width="85%">

図 7-3　「イベント追加処理」の実装例（1）

「GetCtrlAndSetClickEventHandler2」メソッドを使用する場合は、次のような実装になります。

<img src="./images/userguide/Leaders/fig7-3-2.ja.gif" width="85%">

図 7-3　「イベント追加処理」の実装例（2）

ここから呼び出される「MyCmnFunction」クラスの「GetCtrlAndSetClickEventHandler」メソッドは、ページ上のコントロールを再帰的に取得し、イベントに対応する「共通 (集約) イベント ハンドラ」に登録します。

<img src="./images/userguide/Leaders/fig7-4-1.ja.gif" width="85%">

図 7-4　「イベント追加処理」の実装例（1）

「GetCtrlAndSetClickEventHandler2」メソッドには、次のような実装が必要になります。

<img src="./images/userguide/Leaders/fig7-4-2.ja.gif" width="85%">

図 7-4　「イベント追加処理」の実装例（2）

## 脚注
1. app.config ファイルへのリンクを記述する（`<appSettings file="app.config">`）。
2. 二重送信の防止機能。
3. 不正操作防止機能の画面単位の操作履歴の最大数。
4. log4net の設定ファイルのアペンダ定義例。
5. 3層アプリケーション（サービス インターフェイス経由）。
6. サイズ 10MB 毎にローリングし、2 つのバックアップを保持する。
7. 日付とサイズを合わせたローリングを行う場合は DatePattern 値に注意する。
8. 競合が多い場合、ログが欠落する可能性がある。
9. 本番環境では「開発用共通エラー画面」を「本番用共通エラー画面」に置き換える。
10. 「共通編」の 2.2.4 項も参照。

－以上－
