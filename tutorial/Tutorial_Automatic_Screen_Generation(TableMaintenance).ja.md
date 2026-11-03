# Open 棟梁チュートリアル (テーブルメンテナンス画面自動生成編)

2015年2月14日

## はじめに
### 本ドキュメントの目的
本チュートリアルでは、以下のことをご紹介します。
- Open 棟梁の **テーブルメンテナンス画面自動生成** 機能を使った開発の流れ
- クラスの作り方
- 設定ファイルの作り方
- ツールの使い方
- 動作確認方法

なお、**テーブルメンテナンス画面** とは、単一画面に CRUD 処理 (Create(Insert), Read(Select), Update, Delete 処理) を行う画面を言います。

### 本ドキュメントの対象
Open 棟梁を用いた ASP.NET アプリケーション開発で、単一テーブルに対するテーブルメンテナンス画面の生成を検討している SE および開発者を対象とします。

### 本ドキュメントの概要
本チュートリアルでは、Visual Studio 2015 向け Open 棟梁テンプレート・ベースに付属のサンプルプログラムを題材とし、単一テーブルに対するテーブルメンテナンス画面の自動生成手順を、順を追って説明します。

### 他社所有名称に対する表示
本ドキュメントに記載の会社名・商品名は、各社の商標または登録商標です。

### ライセンス
本ドキュメントは、[クリエイティブ・コモンズ CC BY 2.1 JP ライセンス](http://creativecommons.org/licenses/by/2.1/jp/legalcode)の下で利用可能です。

## Table of Contents
[1. Open棟梁の概要](#summary)

[2. 環境設定](#environment)

[3. 本チュートリアルでの演習課題について](#about)

[4. 演習 1: テーブルメンテナンス画面自動生成機能の基本的な使い方](#exercise1)

[5. 演習 2: 主キーおよびタイムスタンプ列のカスタマイズ](#exercise2)

[6. 演習 3: 関連チェックおよび自動採番処理の実装](#exercise3)

[7. 付録: 生成された画面のカスタマイズ](#appendix)

# <a name="summary"></a>1. Open棟梁の概要
Open 棟梁は、.NET 用のアプリケーションフレームワークです。Open 棟梁は、.NET Framework 4.6 以上を対象に、C/S(Windows Forms, WPF)、Web(ASP.NET)、RIA(Silverlight) など、さまざまなアプリケーションで利用できます。

Open 棟梁のクラス構成図を図 1-1 に示します。

<img src="./images/tutorial/TABLEMAINTENANCE/ClassDiagram.ja.png" width="75%" >

図 1-1　Open 棟梁のクラス構成図

本チュートリアルでは、テーブルメンテナンス画面自動生成機能を使って、テーブルメンテナンス画面を生成する方法を説明します。テーブルメンテナンス画面自動生成機能の概要を、以下に示します。

<img src="./images/tutorial/TABLEMAINTENANCE/TableMaintainance.png" width="50%" >

# 2. <a name="environment"></a>環境設定
本チュートリアルでは、以下の環境を前提としています。

- 開発環境
    - IDE
        - Visual Studio 2015 (Express Edition も利用できます)
    - アプリケーション フレームワーク
        - Open 棟梁テンプレート・ベース (Visual Studio 2015 用)
- 実行環境
    - ランタイム
        - .NET Framework 4.6
    - Web サーバー
        - IIS Express
    - DB
        - SQL Server Express 2008 R2
- その他
    - OS
        - Windows 7

あらかじめ、[マイクロソフトのサイト](https://msdn.microsoft.com/ja-jp/library/e2h7fzkw.aspx)などを参考に、Visual Studio をインストールしておいてください。

次に、Open 棟梁テンプレート・ベース、データベースをセットアップします。

1. [GitHub](https://github.com/OpenTouryoProject/OpenTouryo) で [Download ZIP] ボタンを押下して OpenTouryo.zip を入手し、これを解凍して root ディレクトリを Open 棟梁テンプレート・ベースとして取得します。

1. root フォルダにある Readme.md の手順に従って、Open 棟梁テンプレート・ベースとサンプルデータベースのセットアップを行います。

> **注記**
> - Open 棟梁テンプレート・ベースとデータベースのセットアップは、[エージェント編](./UserGuide_Agent.ja)のリポジトリ ([VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)) のプロンプト (`.\docs\prompt\検証プロンプト.md の セットアップ > 基本 の Core、Transform を実行して下さい。`) で行うこともできます。
> - 現行版は Visual Studio 2015 用ではないため、セットアップ手順を含め、本チュートリアルの手順と一部異なる場合があります。適宜読み替えてください。


1. 以下のコマンドを実行し、テスト用テーブルを作成します。

    ```bat
    "C:\Program Files\Microsoft SQL Server\100\Tools\Binn\SQLCMD.EXE" -S localhost\SQLExpress -E -d Northwind -i "C:\root\files\resource\Sql\sqlserver\ScreenAutoGen\CreateTable.sql"
    ```

# <a name="about"></a>3. 本チュートリアルでの演習課題について
本チュートリアルでは、Visual Studio 2015 向け Open 棟梁テンプレート・ベースに付属のサンプルプログラムにテーブルメンテナンス画面自動生成機能で生成した画面・ロジックを追加・改修する形で演習を行います。サンプルプログラムの構成を図 3-1 に、チュートリアルの画面遷移図を図 3-2 に示します。

<img src="./images/tutorial/TABLEMAINTENANCE/ConfigurationDiagram.ja.png" width="75%">

図 3-1 サンプルプログラムの構成図

<img src="./images/tutorial/TABLEMAINTENANCE/ScreenTransitionDiagram.png" width="50%" >

図 3-2　サンプルプログラムの画面遷移図

# <a name="exercise1"></a>4. 演習 1: テーブルメンテナンス画面自動生成機能の基本的な使い方
まず、この章ではテーブルメンテナンス画面自動生成機能の基本的な使い方をご紹介します。

## 4.1 Products テーブルのメンテナンス画面の自動生成
### 4.1.1 D 層定義情報ファイルの生成
1. `C:\root\programs\C#\Frameworks\DaoGen_Tool\bin\Debug\DaoGen_Tool.exe` を実行し、D 層自動生成ツールを起動します。

1. 「ステップ1」画面で、以下のようにデータベース情報を設定し、「取得」をクリックします。
    - データプロバイダー: SQL Server Client
    - 接続文字列: Data Source=localhost\SQLExpress;Initial Catalog=Northwind;Integrated Security=true;
    - スキーマ情報: 概要情報

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_1.png" width="50%" >

1. 接続文字列等の情報に誤りがなければ、「DBMSのスキーマ情報の表示（概要情報）ダイアログ」が表示されます。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_2.png" width="25%" >

    本ダイアログが表示されたことを確認し、「閉じる」ボタンをクリックして、ダイアログを閉じます。

1. 「テーブル一覧の取得」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_3.png" width="25%" >

    テーブル名称に関する注意を促すダイアログが表示されますが、「OK」ボタンをクリックして閉じてください。

1. Northwind データベースのテーブル／ビューがリストに表示されます。本チュートリアルでは、「Products」「Categories」「Supplier」テーブルを使用します。これらのテーブル以外を選択して、「削除」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_4.png" width="50%" >

1. リスト内の項目が、以下の図のようになったことを確認し、「ロード」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_5.png" width="50%" >

1. 「D層定義情報を生成」ボタンが活性化されますので、出力エンコーディングとして「utf-8」を選択し、「D層定義情報を生成」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_6.png" width="25%" >

    D 層定義情報ファイルの保存ダイアログが表示されますので、`C:\root\Info.csv` にファイルを保存します。

1. D 層定義情報ファイルが正常に生成できたことを示すダイアログが表示されますので、「OK」ボタンをクリックして閉じます。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_7.png" width="15%" >

### 4.1.2 SQL ファイル、Dao クラス、テーブルメンテナンス画面の生成
1. 「STEP2へ遷移」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_8.png" width="25%" >

1. 「ステップ2」画面が表示されますので、以下のように値を設定し、「プログラムを生成する」ボタンをクリックします。
    - D 層定義情報ファイル: C:\root\Info.csv
    - ソーステンプレートフォルダ: C:\root\files\tools\DGenTemplates
    - 出力ファイル: C:\root
    - 上記以外はデフォルトのまま

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_9.png" width="50%" >

1. 「オプション」ボタンをクリックします。

1. 「オプション」画面で、以下のようにプロパティを設定し、「OK」ボタンをクリックします。
    - データプロバイダー: SQL Server Client
    - テーブルメンテナンス画面を生成します: チェックを入れる

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_9_2.png" width="50%" >

1. 「プログラムを生成する」ボタンをクリックします。

1. Dao、SQL ファイルが正常に生成できたことを示すダイアログが表示されますので、「OK」ボタンをクリックして閉じます。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_10.png" width="15%" >

1. `C:\root` フォルダ以下に、Dao ファイル、SQL ファイルが生成されていることを確認します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_1_11.png" width="50%" >

    【注意】Open 棟梁では、SQL ファイルとして、拡張子が `.sql` のファイルと、`.xml` のファイルがある。（詳しくは Open 棟梁の説明書をご覧ください）

### 4.1.3 SQL ファイル、Dao クラス、テーブルメンテナンス画面の配置
1. 自動生成された SQL ファイル (.sql and .xml) を `C:\root\files\resource\Sql` にコピーします。

1. 次に、Dao クラスとテーブルメンテナンス画面を配置します。
    1. Visual Studio で、`C:\root\programs\C#\Samples\WebApp_sample\WebForms_Sample\WebForms_Sample.sln` を開きます。

    1. ソリューション エクスプローラーで、自動生成された `ProductsTableAdapter.cs` を `App_Code\sample\3TierTableAdapter` にコピーします。

    1. ソリューション エクスプローラーで、自動生成された `DaoCategories.cs` および `DaoSuppliers.cs` の Dao クラスを `App_Code\sample\Dao` にコピーします。

    1. ソリューション エクスプローラーで、自動生成された `ProductsConditionalSearch.aspx`、`ProductsConditionalSearch.aspx.cs`、`ProductsDetail.aspx`、`ProductsDetail.aspx.cs`、`ProductsSearchAndUpdate.aspx`、`ProductsSearchAndUpdate.aspx.cs` のテーブルメンテナンス画面を `Aspx\sample\3Tier` にコピーします。

## 4.2 Products テーブルのメンテナンス画面のカスタマイズ
自動生成されたテーブルメンテナンス画面のカスタマイズ方法を説明します。

### 4.2.1 単項目チェックの追加
既定では、テーブルメンテナンス画面は、Open 棟梁に付属のカスタムコントロールである WebCustomTextBox を使います。WebCustomTextBox には、単項目チェック処理が実装されています。ここでは、生成された画面項目に単項目チェックを追加する方法を説明します。

1. Visual Studio で `ProductConditionalSearch.aspx` および `ProductsSearchAndUpdate.aspx` を開きます。

1. 任意のテキストボックスを選択します。

1. プロパティウィンドウで、単項目チェック用のプロパティを設定します。たとえば、「IsDate」プロパティを「true」にすると、入力された値が日付かどうかのチェックが行われます。

1. チェック結果を確認するイベントハンドラを実装します。

    ```cs
    // 一括チェック処理
    List<CheckResult> rets = new List<CheckResult>();
    if (CmnCheckFunction.HasErrors(this, rets))
    {
        foreach (CheckResult ret in rets)
        {
            this.TextBox1.Text += ret.CtrlName +"\r\n";
            foreach (string s in ret.CheckErrorInfo)
            {
                this.TextBox1.Text += "・" + s + "\r\n";
            }
        }
    }
    ```

### 4.2.2 外部キー列のコントロールをドロップダウンリストに変更する
既定では、すべての列が編集可能になっています。しかし、外部キー列は自由に編集させるのではなく、親テーブルの値から選ばせるようにする必要があります。

1. Visual Studio で、`ProductConditionalSearch.aspx` および `ProductsSearchAndUpdate.aspx` を開きます。

1. 「SupplierID」列と「CategoryID」列のコントロールを、ドロップダウンリストに変更します。
    1. 「SupplierID」列と「CategoryID」列のコントロールを探します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_2_1.png" width="50%" >

    「SupplierID」列と「CategoryID」列のコントロールは、「AND = 条件」エリア、「AND Like 条件」エリア、「OR = 条件」、「OR Like 条件」エリアの 4 つのエリアに実装されています。たとえば、「AND = 条件」エリアには以下のように実装されています。

        ```html
        <tr>
            <td>SupplierID</td>
            <td><cc1:WebCustomTextBox ID="txtSupplierID_And" runat="server"></cc1:WebCustomTextBox></td>
        </tr>
        <tr>
            <td>CategoryID</td>
            <td><cc1:WebCustomTextBox ID="txtCategoryID_And" runat="server"></cc1:WebCustomTextBox></td>
        </tr>
        ```

    1. WebCustomTextBox コントロールを WebCustomDropDownList に変更します。

        ```html
        <tr>
            <td>SupplierID</td>
            <td><cc1:WebCustomDropDownList ID="ddlSupplierID_And" runat="server" AutoPostBack="false"/></td>
        </tr>
        <tr>
            <td>CategoryID</td>
            <td><cc1:WebCustomDropDownList ID="ddlCategoryID_And" runat="server" AutoPostBack="false"/></td>
        </tr>
        ```

        <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_2_2.png" width="25%" >

    1. 同様に、「AND Like 条件」エリア、「OR = 条件」エリア、「OR Like 条件」エリアの WebCustomTextBox コントロールも、WebCustomDropDownList に変更します。

1. 次に、マスターデータを取得するプログラムを実装します。

    **【注意】**  
    **Supplier** テーブルと **Categories** テーブルのデータを取得するプログラムは、すでに `App_Code\sample\Business\GetMasterData.cs` に実装されています。この項では、すでに実装されたプログラムを示します。実際の開発では、この `GetMasterData.cs` を参考に、マスターデータを取得するプログラムを実装する必要があります。

    ```cs
    /// <summary>マスタデータ・ロード部品</summary>
    public class GetMasterData : MyFcBaseLogic
    {
        /// <summary>業務処理を実装</summary>
        /// <param name="parameterValue">引数クラス</param>
        private void UOC_Invoke(_3TierParameterValue parameterValue)
        { //メソッド引数にBaseParameterValueの派生の型を定義可能。

            // 戻り値クラスを生成して、事前に戻り値に設定しておく。
            _3TierReturnValue returnValue = new _3TierReturnValue();
            this.ReturnValue = returnValue;

            // ↓業務処理-----------------------------------------------------
         // データアクセス クラスを生成する
            DaoSuppliers daoSuppliers = new DaoSuppliers(this.GetDam());
            // 全件参照
            DataTable dt1 = new DataTable();
            daoSuppliers.D2_Select(dt1);
            // データアクセス クラスを生成する
            DaoCategories daoCategories = new DaoCategories(this.GetDam());
            // 実行
            DataTable dt2 = new DataTable();
            daoCategories.D2_Select(dt2);
            // 戻り値を戻す
            returnValue.Obj = new DataTable[] { dt1, dt2 };
            // ↑業務処理-----------------------------------------------------
        }
    }
    ```

1. `ProductConditionalSearch.aspx.cs` と `ProductsSearchAndUpdate.aspx.cs` に、取得したマスターデータを返す、以下のプロパティを作成します。

    ```cs
    #region マスタ・データの設定用プロパティ
    /// <summary>DropDownList生成用のプロパティ</summary>
    public DataTable ddldsdt_Suppliers
    {
        set
        {
            Session["ddldsdt_SupplierID"] = value;
        }
        get
        {
            return (DataTable)Session["ddldsdt_SupplierID"];
        }
    }
    /// <summary>DropDownList生成用のプロパティ</summary>
    public DataTable ddldsdt_Categories
    {
        set
        {
            Session["ddldsdt_CategoryID"] = value;
        }
        get
        {
            return (DataTable)Session["ddldsdt_CategoryID"];
        }
    }
    #endregion
    ```

1. `ProductConditionalSearch.aspx.cs` と `ProductsSearchAndUpdate.aspx.cs` の `UOC_FormInit` メソッドに、取得したマスターデータをドロップダウンリストにバインドさせる処理を実装します。

    ```cs
    #region マスタ・データのロードと設定

    // 引数クラスを生成
    // 下位（Ｂ・Ｄ層）は、テスト クラスを流用する
    _3TierParameterValue parameterValue = new _3TierParameterValue(this.ContentPageFileNoEx, "FormInit_PostBack", "Invoke", "SQL", this.UserInfo);

    // B層を生成
    GetMasterData getMasterData = new GetMasterData();

    // 業務処理を実行
    _3TierReturnValue returnValue = (_3TierReturnValue)getMasterData.DoBusinessLogic((BaseParameterValue)parameterValue, DbEnum.IsolationLevelEnum.ReadCommitted);
    DataTable[] dts = (DataTable[])returnValue.Obj;
    DataTable dt = null;
    DataRow dr = null;

    // daoSuppliers
    _3TierEngine.CreateDropDownListDataSourceDataTable(dts[0], "SupplierID", "CompanyName", out dt, "value", "text");

    // 空の値
    dr = dt.NewRow();
    dr["value"] = "";
    dr["text"] = "empty";
    dt.Rows.Add(dr);
    dt.AcceptChanges();

    this.ddlSupplierID_And.DataValueField = "value";
    this.ddlSupplierID_And.DataTextField = "text";
    this.ddlSupplierID_And.SelectedValue = "";
    this.ddlSupplierID_And.DataSource = dt;
    this.ddlSupplierID_And.DataBind();

    this.ddldsdt_Suppliers = dt;

    // daoCategories
    _3TierEngine.CreateDropDownListDataSourceDataTable(dts[1], "CategoryID", "CategoryName", out dt, "value", "text");

    // 空の値
    dr = dt.NewRow();
    dr["value"] = "";
    dr["text"] = "empty";
    dt.Rows.Add(dr);
    dt.AcceptChanges();

    this.ddlCategoryID_And.DataValueField = "value";
    this.ddlCategoryID_And.DataTextField = "text";
    this.ddlCategoryID_And.SelectedValue = "";
    this.ddlCategoryID_And.DataSource = dt;
    this.ddlCategoryID_And.DataBind();

    this.ddldsdt_Categories = dt;

    #endregion
    ```

1. Visual Studio で、`ProductConditionalSearch.aspx` を開きます。

1. 以下のように、**SupplierID** と **CategoryID** の WebCustomTextBox を、WebCustomDropDownList に変更します。

    ```html
    <asp:TemplateField SortExpression="SupplierID">
        <ItemTemplate>
            <cc1:WebCustomDropDownList ID="ddlSupplierID" runat="server" AutoPostBack="false" ReadOnly="true" DataSource="<%# this.ddldsdt_Suppliers %>" DataValueField="value" DataTextField="text" SelectedValue='<%# Bind(Container.DataItem, "SupplierID") %>'/>
        </ItemTemplate>
    </asp:TemplateField>
    <asp:TemplateField SortExpression="CategoryID">
        <ItemTemplate>
            <cc1:WebCustomDropDownList ID="ddlCategoryID" runat="server" AutoPostBack="false" ReadOnly="true" DataSource="<%# this.ddldsdt_Categories %>" DataValueField="value" DataTextField="text" SelectedValue='<%# Bind(Container.DataItem, "CategoryID") %>'/>
        </ItemTemplate>
    </asp:TemplateField>
    ```

1. 同様に、以下のように `ProductsSearchAndUpdate.aspx` の **SupplierID** と **CategoryID** の WebCustomTextBox を、WebCustomDropDownList に変更します。(バッチ更新を可能にするために、ここでは ReadOnly プロパティを false にしています)

    ```html
    <asp:TemplateField SortExpression="SupplierID">
        <ItemTemplate>
            <cc1:WebCustomDropDownList ID="ddlSupplierID" runat="server" AutoPostBack="false" ReadOnly="false" DataSource="<%# this.ddldsdt_Suppliers %>" DataValueField="value" DataTextField="text" SelectedValue='<%# Bind(Container.DataItem, "SupplierID") %>'/>
        </ItemTemplate>
    </asp:TemplateField>
    <asp:TemplateField SortExpression="CategoryID">
        <ItemTemplate>
            <cc1:WebCustomDropDownList ID="ddlCategoryID" runat="server" AutoPostBack="false" ReadOnly="false" DataSource="<%# this.ddldsdt_Categories %>" DataValueField="value" DataTextField="text" SelectedValue='<%# Bind(Container.DataItem, "CategoryID") %>'/>
        </ItemTemplate>
    </asp:TemplateField>
    ```

1. `ProductConditionalSearch.aspx` と `ProductsSearchAndUpdate.aspx` の、btnSearch ボタンのイベントハンドラを修正します。
    1. `txtSupplierID_XXX` コントロールと `txtCategoryID_And` コントロールを参照しているコードを探します。

    1. このコードを、`ddlSupplierID_XXX` コントロールと `ddlCategoryID_XXX` を参照するように修正します。"XXX" は、検索方法を示す文字列が入ります。検索条件には、**AND = 条件**、**AND Like 条件**、**OR = 条件**、**OR Like 条件**があります。たとえば、**AND = 条件** の検索方法については、以下のようにコードを修正します。

        ```cs
        // andEqualSearchConditions.Add("SupplierID", this.txtSupplierID_And.Text);
        // andEqualSearchConditions.Add("CategoryID", this.txtCategoryID_And.Text);
        andEqualSearchConditions.Add("SupplierID",this.ddlSupplierID_And.SelectedValue);  
        andEqualSearchConditions.Add("CategoryID", this.ddlCategoryID_And.SelectedValue);
        ```

    1. 同様に、**AND Like 条件**、**OR = 条件**、**OR Like 条件**の検索方法についても、コードを修正します。

### 4.2.3 検索条件の削除と追加
開発者は、検索条件を削除、追加できます。

まずは、検索条件を削除する方法です。
1. Visual Studio で、`ProductConditionalSearch.aspx` と `ProductsSearchAndUpdate.aspx` を開きます。

1. 対応するコントロールを削除します。たとえば、**UnitPrice** 列に対する検索条件を削除する場合、以下のコードを削除します。以下のコードの中で、XX には検索方法に合わせて **And**、**AndLike**、**Or**、**OrLike** が入ります。

    ```html
    <tr>
        <td>UnitPrice</td>
        <td>
            <cc1:WebCustomTextBox ID="txtUnitPrice_XX" runat="server"></cc1:WebCustomTextBox>
        </td>
    </tr>
    ```

1. Visual Studio で `ProductConditionalSearch.aspx.cs` と `ProductsSearchAndUpdate.aspx.cs` を開きます。

1. **UnitPrice** に関連したコードを削除します。

    ```cs
    andEqualSearchConditions.Add("UnitPrice", this.txtUnitPrice_And.Text);
    ```

次は、検索条件を追加する方法です。

1. Visual Studio で `ProductConditionalSearch.aspx` と `ProductsSearchAndUpdate.aspx` を開きます。

1. 対応するコントロールを追加します。たとえば、**UnitPrice** 列に対する検索条件を追加する場合、以下のコードを追加します。以下のコードの中で、XX には検索方法に合わせて **And**、**AndLike**、**Or**、**OrLike** が入ります。

    ```html
    <tr>
        <td>UnitPrice</td>
        <td>
            <cc1:WebCustomTextBox ID="txtUnitPrice_XX" runat="server"></cc1:WebCustomTextBox>
        </td>
    </tr>
    ```

1. Visual Studio で `ProductConditionalSearch.aspx.cs` と `ProductsSearchAndUpdate.aspx.cs` を開きます。

1. **UnitPrice** に関連したコードを追加します。

    ```cs
    andEqualSearchConditions.Add("UnitPrice", this.txtUnitPrice_And.Text);
    ```

さらに、Open 棟梁のテンプレートベースにあるサンプルコードを参考に、任意の検索条件を追加することができます。

    ```cs
    //// ElseSearchConditions
    //Dictionary<string, object> ElseSearchConditions = new Dictionary<string, object>();
    //ElseSearchConditions.Add("myp1", 1);
    //ElseSearchConditions.Add("myp2", 40);
    //Session["ElseSearchConditions"] = ElseSearchConditions;
    //Session["ElseWhereSQL"] = "AND [ProductID] BETWEEN @myp1 AND @myp2";
    ```

### 4.2.4 主キー列及びタイムスタンプ列の挙動のカスタマイズ
テーブルメンテナンス画面自動生成機能は、以下の 2 つを前提としています。
- 主キー列の値は自動採番されること
- 各テーブルには、楽観的排他処理用のタイムスタンプ列を持たない

そのため、デフォルトでは、自動生成される INSERT 文には主キー列が含まれません。また、自動生成される UPDATE 文や DELETE 文にも、タイムスタンプ列は含まれません。もし当該テーブルがこれらの条件を満たさない場合、主キー列やタイムスタンプ列の挙動をカスタマイズする必要があります。

ここで、Products テーブルはこれらの条件を満たします。そのため、生成された画面のカスタマイズは不要です。カスタマイズの必要性や、カスタマイズ内容については、7 章をご覧ください。この項では、主キー列の表示のカスタマイズ方法のみご紹介します。カスタマイズ方法の詳細については、5.2 節をご覧ください。

1. Visual Studio で `Aspx\sample\3Tier\ProductsSearchAndUpdate.aspx.cs` を開きます。

1. `SetControlReadOnly` メソッドを検索し、主キー列に対する挙動を変更します。(主キー列の値が自動採番される場合は、入力項目を読み取り専用にし、背景をグレーアウトする)

    ```cs
    /// <summary>編集可否の制御</summary>
    /// <param name="readOnly">読取専用プロパティ</param>
    private void SetControlReadOnly(bool readOnly)
    {
            // 編集可否
            // ReadOnly
            // 主キー
            this.txtProductID.ReadOnly = true;
            // 主キー以外
            this.txtProductName.ReadOnly = readOnly;
            this.txtSupplierID.ReadOnly = readOnly;
            this.txtCategoryID.ReadOnly = readOnly;
            this.txtQuantityPerUnit.ReadOnly = readOnly;
            ・・・
            // 背景色
            // BackColor
            System.Drawing.Color backColor;
            if (readOnly)
            {
                    backColor = System.Drawing.Color.LightGray;
            }
            else
            {
                    backColor = System.Drawing.Color.Empty;
            }
            // 主キー
            this.txtProductID.BackColor = System.Drawing.Color.LightGray;
            // 主キー以外
            this.txtProductName.BackColor = backColor;
            this.txtSupplierID.BackColor = backColor;
            this.txtCategoryID.BackColor = backColor;
            this.txtQuantityPerUnit.BackColor = backColor;
            ・・・
    }
    ```

### 4.2.5 動作確認
1. Visual Studio で `web.config` を開きます。

1. `connectionStrings` セクションを確認し、接続文字列が正しいことを確認します。

    ```xml
    <connectionStrings>
        <!-- SQL Server / SQL Client用 -->
        <add name="ConnectionString_SQL" connectionString="Data Source=localhost\sqlexpress;Initial Catalog=Northwind;Integrated Security=True;"/>
    </connectionStrings>
    ```

1. スタートメニューの「プログラムとファイルの検索」から、`services.msc` を実行します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_1.png" width="25%" >

1. 「サービス」画面で、**ASP.NET 状態サービス** を右クリックして「開始」を選択します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_2.png" width="25%" >

1. **ASP.NET 状態サービス**の状態が「開始」になったことを確認します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_3.png" width="25%" >

1. Visual Studio で、`Aspx\start\menu.aspx` を右クリックして、「スタート ページに設定」を選択します。

1. アプリケーションをデバッグ実行します。

1. ブラウザが起動し、ログイン画面が表示されますので、以下のように値を入力し、「ログイン」ボタンをクリックします。
    - ユーザID: 任意の文字列 (空文字は不可)
    - パスワード: 任意の文字列 (空文字でもよい)

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_4.png" width="25%" >

1. 「一覧→更新」リンクをクリックし、`ProductsConditionSearch.aspx` 画面を表示します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_5.png" width="25%" >

1. SupplierID と CategoryID のコントロールがドロップダウンリストに変わっていることを確認します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_6.png" width="50%" >

1. SupplierID のドロップダウンリストに、Suppliers テーブルのレコードが表示されることを確認します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_7.png" width="25%" >

1. 同様に、CategoryID のドロップダウンリストに、Categories テーブルのレコードが表示されることを確認します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_2_5_8.png" width="25%" >

## 4.3 生成された画面の動作確認
### 4.3.1 ProductsConditionalSearch 画面の動作確認
1. 4.2.5 項を参考にアプリケーションをデバッグ実行し、`ProductsConditionalSearch.aspx` を表示します。

1. 何も入力せずに「上記の条件で検索」ボタンをクリックし、全レコードが表示されることを確認します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_1_1.png" width="50%" >

1. 検索条件を入力して「上記の条件で検索」ボタンをクリックします。デフォルトでは、入力された検索条件は、順番に結合されます。
    1. 「AND = 検索」を使用する (入力された検索条件が「列１ = 条件１ AND 列２ = 条件２…」のように結合される) 場合は、「AND = 条件」エリアのテキストボックスに検索条件を入力します。

        <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_1_2.png" width="50%" >

    1. 「AND = 検索」と「OR = 検索」を使用する (入力された検索条件が「列１ = 条件１ AND 列２ = 条件２ OR 列３ = 条件３…」のように結合される) 場合は、「AND = 条件」エリアおよび「OR = 条件」のテキストボックスに検索条件を入力します。ここで、スペースで区切って条件を指定することで、複数の値を指定することができます。

        <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_1_3.png" width="50%" >

    1. 「OR Like 検索」を使用する (入力された検索条件が「列１ Like 条件１ OR 列２ Like 条件２…」のように結合される) 場合は、「OR Like 条件」エリアのテキストボックスに検索条件を入力します。ここで、検索条件にはワイルドカードを使用できます。

        <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_1_4.png" width="50%" >

### 4.3.2 ProductsDetail 画面の動作確認
1. 4.2.5 項を参考にアプリケーションをデバッグ実行し、`ProductsDetail.aspx` を表示します。

1. 新しいレコードを挿入する場合は、「レコードを追加する。」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_2_1.png" width="50%" >

1. 既存のレコードを更新または削除する場合は、「上記の条件で検索」ボタンをクリックし、該当レコードの「選択」ボタンをクリックします。デフォルトでは、すべてのテキストボックスが読み取り専用になっています。レコードを更新する場合は、「編集を可能にする」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_2_2.png" width="50%" >

### 4.3.3 ProductsSearchAndUpdate 画面の動作確認
1. 4.2.5 項を参考にアプリケーションをデバッグ実行し、`ProductsSearchAndUpdate.aspx` を表示します。`ProductsSearchAndUpdate.aspx` では、複数レコードに対するバッチ更新ができます。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_3_1.png" width="50%" >

1. レコードを更新する場合は、値を更新して「更新」リンクをクリックします。レコードを削除する場合は「削除」リンクをクリックします。「更新」または「削除」リンクをクリックすると、「下記の結果セットをバッチ更新する」ボタンが有効になります。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_4_3_3_2.png" width="50%" >

1. 「下記の結果セットをバッチ更新する」ボタンをクリックして、変更内容をバッチ更新します。

# <a name="#exercise2"></a>5. 演習 2: 主キー列およびタイムスタンプ列のカスタマイズ
この章では、「my_table」テーブルを使用して、主キー列およびタイムスタンプ列の挙動をカスタマイズする方法を紹介します。「my_table」は複合キーおよび楽観的排他処理用のタイムスタンプ列を持ちます。

## 5.1 my_table テーブルのメンテナンス画面の自動生成
### 5.1.1 D 層定義ファイルの生成
4.1.1. 項を参考に、my_table テーブルに対する D 層定義ファイルを生成します。

### 5.1.2 SQL ファイル、Dao クラス、テーブルメンテナンス画面の生成
4.1.2 項を参考に、SQL ファイル、Dao クラス、テーブルメンテナンス画面を生成します。ここで、タイムスタンプ列に対するプロパティを設定する必要があります。

このチュートリアルでは、「タイムスタンプ列名」テキストボックスに "Timestamp" と入力します。

<img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_5_1_2_1.png" width="50%" >

**【注意】**  
my_table テーブルのタイムスタンプ列は、timestamp 型です。timestamp 型の列は自動的に更新されるため、「更新方法」テキストボックスには何も入力する必要がありません。もし、タイムスタンプ列が自動更新されない場合は、「更新方法」テキストボックスに更新方法を入力します。たとえば、タイムスタンプ列が datetime 型の場合は、「更新方法」テキストボックスには "SYSDATETIME()" と入力します。

### 5.1.3 SQL ファイル、Dao クラス、テーブルメンテナンス画面の配置
4.1.3 項を参考に、SQL ファイル、Dao クラス、テーブルメンテナンス画面を配置します。

## 5.2 my_table テーブルのメンテナンス画面のカスタマイズ
### 5.2.1 メニューのカスタマイズ
1. Visual Studio で `C:\root\programs\C#\Samples\WebApp_sample\WebForms_Sample\WebForms_Sample.sln` を開きます。

1. ソリューション エクスプローラーから `Aspx\start\menu.aspx` を開き、以下のコードを追加します。

    ```html
    ● my_tableサンプル（３層データバインド・テスト）<br />
         ・ <a href="/WebForms_Sample/Aspx/sample/3Tier/my_tableConditionalSearch.aspx">一覧→更新</a><br />
         ・ <a href="/WebForms_Sample/Aspx/sample/3Tier/my_tableSearchAndUpdate.aspx">一覧＆更新</a><br /><br />
    ```

### 5.2.2 主キー列およびタイムスタンプ列の挙動のカスタマイズ
1. ソリューション エクスプローラーから `Aspx\sample\3Tier\my_tableConditionalSearch.aspx` を開きます。

1. 検索条件から、タイムスタンプ列に対するコントロールを削除します。

    ```html
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_And" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ・・・
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_And_Like" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ・・・
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_OR" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ・・・
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_OR_Like" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ```

1. グリッドのタイムスタンプ列を非表示にします。

    ```html
    <ItemTemplate>
            <cc1:WebCustomTextBox ReadOnly="true" Visible="false" ID="txtTimestamp" runat="server" Text='<%# Bind("Timestamp") %>'></cc1:WebCustomTextBox>
    </ItemTemplate>
    ```

    **【注意】**  
    上記のテキストボックスは楽観的排他処理で使用しますので、このコントロールは削除しないでください。

1. ソリューション エクスプローラーから `my_tableConditionalSearch.aspx.cs` を開きます。

1. `gvwGridView1_SelectedIndexChanging` メソッドに、以下のコードが生成されていることを確認します。

    ```cs
    // タイムスタンプ列
    if(dt.Rows[e.NewSelectedIndex]["Timestamp"].GetType() != typeof(System.DBNull))
    {
        PrimaryKeyAndTimeStamp.Add("Timestamp", dt.Rows[e.NewSelectedIndex]["Timestamp"]);
    }
    Session["PrimaryKeyAndTimeStamp"] = PrimaryKeyAndTimeStamp;
    ```

次に、`my_tableDetail.aspx` をカスタマイズします。
1. ソリューション エクスプローラーから `my_tableDetail.aspx` を開きます。

1. テーブル内のタイムスタンプ列を非表示にします。

    ```html
    <tr style="display:none">
            <td>Timestamp</td>
            <td><cc1:WebCustomTextBox ID="txtTimestamp" runat="server"></cc1:WebCustomTextBox></td>
    </tr>
    ```

1. ソリューション エクスプローラーから `my_tableDetail.aspx.cs` を開きます。

1. `UOC_btnInsert_Click` メソッドを以下のようにカスタマイズします。
    - 主キー列が Identity 列 (自動採番列) ではないため、主キー列に対するコードを追加する
    - タイムスタンプ列が自動的に更新されるため、タイムスタンプ列に対するコードを削除する

    ```cs
    // 追加値（TimeStamp列は外す。主キーは採番方法次第。
    parameterValue.InsertUpdateValues = new Dictionary<string, object>();
    parameterValue.InsertUpdateValues.Add("ID", this.txtID.Text);
    parameterValue.InsertUpdateValues.Add("ID2", this.txtID2.Text);
    parameterValue.InsertUpdateValues.Add("Val", this.txtVal.Text);
    //parameterValue.InsertUpdateValues.Add("Timestamp", this.txtTimestamp.Text);
    ```

1. 同様に、以下のように `UOC_btnUpdate_Click` メソッドをカスタマイズします。

    ```cs
    // 更新値（TimeStamp列は外す。主キーは採番方法次第。
    parameterValue.InsertUpdateValues = new Dictionary<string, object>();
    parameterValue.InsertUpdateValues.Add("Val", this.txtVal.Text);
    //parameterValue.InsertUpdateValues.Add("Timestamp", this.txtTimestamp.Text);
    ```

1. もし主キー列が Identity 列 (自動採番列) の場合は、`SetControlReadOnly` メソッドをカスタマイズします。このチュートリアルでは、my_table テーブルの主キーは Identity 列 (自動採番列) ではないため、カスタマイズは不要です。

    ```cs
    /// <summary>編集可否の制御</summary>
    /// <param name="readOnly">読取専用プロパティ</param>
    private void SetControlReadOnly(bool readOnly)
    {
            // 編集可否
            // ReadOnly
            // 主キー
            this.txtID.ReadOnly = false; // true;
            this.txtID2.ReadOnly = false; // true;
            // 主キー以外
            this.txtVal.ReadOnly = readOnly;
            this.txtTimestamp.ReadOnly = readOnly;
            // 背景色
            // BackColor
            System.Drawing.Color backColor;
            if (readOnly)
            {
                    backColor = System.Drawing.Color.LightGray;
            }
            else
            {
                    backColor = System.Drawing.Color.Empty;
            }
            // 主キー
            this.txtID.BackColor = backColor; // System.Drawing.Color.LightGray;
            this.txtID2.BackColor = backColor; // System.Drawing.Color.LightGray;
            // 主キー以外
            this.txtVal.BackColor = backColor;
            this.txtTimestamp.BackColor = backColor;
    }
    ```

次に、`my_tableSearchAndUpdate.aspx` をカスタマイズします。
1. ソリューション エクスプローラーから `my_tableSearchAndUpdate.aspx` を開きます。

1. 検索条件から、タイムスタンプ列に関連するコントロールを削除します。

    ```html
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_And" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ・・・
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_And_Like" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ・・・
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_OR" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ・・・
    <!--<tr>
        <td>Timestamp</td>
        <td>
            <cc1:WebCustomTextBox ID="txtTimestamp_OR_Like" runat="server">
            </cc1:WebCustomTextBox>
        </td>
    </tr>-->
    ```

1. グリッドのタイムスタンプ列を非表示にします。

    ```html
    <ItemTemplate>
            <cc1:WebCustomTextBox ReadOnly="true" Visible="false" ID="txtTimestamp" runat="server" Text='<%# Bind("Timestamp") %>'></cc1:WebCustomTextBox>
    </ItemTemplate>
    ```

    **【注意】**  
    上記のテキストボックスは楽観的排他処理で使用しますので、このコントロールは削除しないでください。

1. ソリューション エクスプローラーから `my_tableSearchAndUpdate.aspx.cs` を開きます。

1. `UOC_btnBatUpd_Click` メソッドに、タイムスタンプ列を追加するようにカスタマイズします。

    ```cs
    // 主キー列
    parameterValue.AndEqualSearchConditions.Add("ID", "");
    parameterValue.AndEqualSearchConditions.Add("ID2", "");

    // タイムスタンプ列
    parameterValue.AndEqualSearchConditions.Add("Timestamp", "");
    ```

## 5.3 動作確認
### 5.3.1 my_tableDetail 画面の動作確認
1. 4.2.5 項を参考にアプリケーションをデバッグ実行し、`my_tableDetail.aspx` を表示します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_5_3_1_1.png" width="50%" >

1. 「レコードを追加する」ボタンをクリックして、以下の値で新規レコードを追加します。
    - ID: 2
    - ID2: 3
    - Val: 4

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_5_3_1_2.png" width="50%" >

1. 楽観的排他処理の動作を確認するために、以下のコマンドを実行します。(別の人がそのレコードを更新したケースを想定)

    ```bat
    "C:\Program Files\Microsoft SQL Server\100\Tools\Binn\SQLCMD.EXE" -S localhost\SQLExpress -E -d Northwind -Q "UPDATE [my_table] SET [Val] = '6' WHERE [ID]=2 AND [ID2]=3;"
    ```

1. 先ほど追加したレコードの「選択」ボタンをクリックします。

1. 「Val」列の値を編集して、「編集結果で更新する」ボタンをクリックします。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_5_3_1_3.png" width="50%" >

1. 「0件更新しました」というメッセージが表示されることを確認します。先ほどの手順で、別の人がレコードを更新しました。そのときにタイムスタンプ列が更新されましたので、更新処理に失敗します。(楽観的排他処理が正常に動作している)

### 5.3.2 my_tableSearchAndUpdate 画面の動作確認
1. 4.2.5 項を参考にアプリケーションをデバッグ実行し、`my_tableSearchAndUpdate.aspx` を表示します。

1. 5.3.1 項を参考に、こちらでも楽観的排他処理の動作を確認します。

# <a name="exercise3"></a>6. 演習 3: 関連チェックと自動採番プログラムの実装
この章では、関連チェックと自動採番プログラムを実装する方法をご紹介します。

1. Visual Studio で、`App_Code\sample\Business` フォルダーに、`My3TierEngine.cs` という名前のクラスを新規作成します。

1. `My3TierEngine.cs` を以下のように実装します。

    ```cs
    //**********************************************************************************
    //* クラス名                ：My3TierEngine
    //* クラス日本語名    ：三層データバインドの関連チェック・自動採番用の業務コードクラス
    //*
    //* 作成者                    ：xxxx
    //* 更新履歴                ：
    //*
    //*    日時                更新者                        内容
    //*    ----------    ----------------    -------------------------------------------------
    //*    201x/xx/xx    xxxx　xxxx                新規作成
    //**********************************************************************************

    // System
    using System;
    using System.IO;
    using System.Data;
    using System.Text;
    using System.Collections;
    using System.Collections.Generic;

    // 業務フレームワーク
    using Touryo.Infrastructure.Business.Business;
    using Touryo.Infrastructure.Business.Common;
    using Touryo.Infrastructure.Business.Dao;
    using Touryo.Infrastructure.Business.Exceptions;
    using Touryo.Infrastructure.Business.Presentation;
    using Touryo.Infrastructure.Business.Util;

    // フレームワーク
    using Touryo.Infrastructure.Framework.Business;
    using Touryo.Infrastructure.Framework.Common;
    using Touryo.Infrastructure.Framework.Dao;
    using Touryo.Infrastructure.Framework.Exceptions;
    using Touryo.Infrastructure.Framework.Presentation;
    using Touryo.Infrastructure.Framework.Util;
    using Touryo.Infrastructure.Framework.Transmission;

    // 部品
    using Touryo.Infrastructure.Public.Db;
    using Touryo.Infrastructure.Public.IO;
    using Touryo.Infrastructure.Public.Log;
    using Touryo.Infrastructure.Public.Str;
    using Touryo.Infrastructure.Public.Util;

    /// <summary>
    /// My3TierEngineの概要の説明です
    /// </summary>
    public class My3TierEngine : _3TierEngine
    {
        /// <summary>コンストラクタ</summary>
        public My3TierEngine()
        {
            // TODO: コンストラクター ロジックをここに追加します
        }

        #region 固定の実装
        /// <summary>baseを呼ぶ</summary>
        /// <param name="parameterValue">引数クラス</param>
        protected override void UOC_SelectRecord(_3TierParameterValue parameterValue)
        {
            base.UOC_SelectRecord(parameterValue);
        }
        /// <summary>baseを呼ぶ</summary>
        /// <param name="parameterValue">引数クラス</param>
        protected override void UOC_UpdateRecord(_3TierParameterValue parameterValue)
        {
            base.UOC_UpdateRecord(parameterValue);
        }
        /// <summary>baseを呼ぶ</summary>
        /// <param name="parameterValue">引数クラス</param>
        protected override void UOC_DeleteRecord(_3TierParameterValue parameterValue)
        {
            base.UOC_DeleteRecord(parameterValue);
        }
        /// <summary>baseを呼ぶ</summary>
        /// <param name="parameterValue">引数クラス</param>
        protected override void UOC_BatchUpdate(_3TierParameterValue parameterValue)
        {
            base.UOC_BatchUpdate(parameterValue);
        }
        #endregion

        /// <summary>三層データバインドの関連チェック・自動採番</summary>
        /// <param name="parameterValue">引数クラス</param>
        protected override void UOC_RelatedCheck(_3TierParameterValue parameterValue)
        {
            // TODO: 関連チェック・自動採番 ロジックをここに追加します
        }
    }
    ```

1. 関連チェックや自動採番プログラムは、`UOC_RelatedCheck` メソッドに実装します。ここで、`_3TierParameterValue` クラスの引数が有効です。(本チュートリアルでは、実装箇所のみをご紹介し、関連チェックや自動採番プログラムの実装方法についてはご紹介しません。)

1. `UOC_RelatedCheck` メソッドにブレークポイントを設置します。

    <img src="./images/tutorial/TABLEMAINTENANCE/ScreenCapture_6_1.png" width="25%" >

1. `my_tableDetail.aspx.cs` を開き、`UOC_btnUpdate_Click` メソッドおよび `UOC_btnDelete_Click` メソッドで、`_3TierEngine` クラスを参照しているコードを検索します。

    ```cs
    // B layer Initialize
    _3TierEngine b = new _3TierEngine();
    ```

1. 上記のコードを、以下のように修正します。(参照するクラスを `My3TierEngine` に変更する)

    ```cs
    // B layer Initialize
    My3TierEngine b = new My3TierEngine();
    ```

1. `my_tableDetail.aspx` をスタートページに設定し、アプリケーションをデバッグ実行します。

1. 更新処理時に、`UOC_RelatedCheck` メソッドでブレークすることを確認します。

# <a name="appendix"></a>7. 付録: 生成された画面のカスタマイズ
## 7.1 主キー列やタイムスタンプ列の挙動のカスタマイズ
この節では、主キー列やタイムスタンプ列のカスタマイズ内容についてご紹介します。

- 主キー列  
生成された画面は、主キー列は Identity 列または Sequence などによって自動採番されることを想定しています。
    - Identity 列や Sequence を使用する場合
        - 4.2.4 項を参考に、主キー列のテキストボックスを読み取り専用にして、背景をグレーアウトします。
    - Identity 列や Sequence を使用しない場合
        - 5.2.2 項を参考に、主キー列の値を入力するか、自動採番プログラムを実装します。

- タイムスタンプ列
    - 楽観的排他処理用のタイムスタンプ列が存在しない場合
        - カスタマイズは不要です。
    - 楽観的排他処理用のタイムスタンプ列が存在する場合
        - 画面 (.aspx ファイル)
            - 5.2.2 項を参考に、検索条件からタイムスタンプを削除し、タイムスタンプ列を非表示にします。
        - コードビハインド (.aspx.cs ファイル)
            - 5.2.2 項を参考に、タイムスタンプ列を追加します。
            - タイムスタンプ列の値が自動更新される場合
                - レコードの追加や更新のときに、タイムスタンプの値を入力しないでください。
            - タイムスタンプ列の値が自動更新されない場合
                - レコードの追加や更新のときに、タイムスタンプの値を入力します。

## 7.2 その他のカスタマイズ内容
その他、以下のようなカスタマイズも可能です。

- 検索条件を減らす
    - 画面 (.aspx ファイル) から、減らしたい検索条件の列のテキストボックスを削除します。また、コードビハインド (.aspx.cs ファイル) からも、減らしたい検索条件の列に関連するコードを削除します。
- 検索条件を増やす
    - 画面 (.aspx ファイル) に任意のテキストボックスを追加し、コードビハインド (.aspx.cs ファイル) に関連するコードを実装します。
- 単項目チェックを追加する
    - 4.2.1 項を参考に、プロパティグリッドからチェック属性を設定します。
- 外部キー用に、テキストボックスをドロップダウンリストに変更する
    - 4.2.2 項を参考に、画面 (.aspx ファイル) のテキストボックスをドロップダウンリストに変更し、コードビハインド (.aspx.cs ファイル) の関連するコードを修正します。
