# Open 棟梁チュートリアル (3 層 C/S アプリケーション (C#) 編)

2014年11月27日

## はじめに
### 本ドキュメントの目的
本チュートリアルでの演習に沿ってサンプルプログラムを開発することで、Open 棟梁を用いた場合の開発の流れ・クラスの作成方法・各種定義ファイルの作成方法・ツールの使用方法・実行結果の確認方法等を習得することを目的としています。

### 本ドキュメントの対象
Open 棟梁を用いた 3 層 C/S アプリケーション開発を検討している SE・開発者

### 本ドキュメントの概要
本チュートリアルでは、Open 棟梁テンプレート・ベース (Visual Studio 2015 用) に付属のサンプルプログラムを題材とし、Open 棟梁を用いた場合の開発の流れを、順を追って説明します。

### 他社所有名称に対する表示
本ドキュメントに記載の会社名・商品名は、各社の商標または登録商標です。

### ライセンス
本ドキュメントは、[クリエイティブ・コモンズ CC BY 2.1 JP ライセンス](http://creativecommons.org/licenses/by/2.1/jp/legalcode)の下で利用可能です。

## 目次
[1. Open棟梁の概要](#summary)

[2. 環境設定](#environment)

[3. 本チュートリアルでの演習課題について](#about)

[4. 演習](#exercise)

# <a name="summary"></a>1. Open棟梁の概要
Open 棟梁は、.NET 用のアプリケーションフレームワークです。Open 棟梁は、.NET Framework 4.6 以上を対象に、C/S(Windows Forms, WPF)、Web(ASP.NET)、RIA(Silverlight) など、さまざまなアプリケーションで利用できます。

Open棟梁のクラス構成図を図 1?1 に示します。

<img src="./images/tutorial/3CS/ClassDiagram.ja.png" width="75%" >

図 1?1　Open棟梁のクラス構成図

本チュートリアルでは、図 1?1 のクラス構成図に従い、開発者が実装する画面クラス・業務ロジッククラス・DB アクセスクラスの作成方法を、順を追って説明します。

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
    - DB
        - SQL Server Express 2008 R2
- その他
    - OS
        - Windows 7
    - 開発言語
        - C#

あらかじめ、[マイクロソフトのサイト](https://msdn.microsoft.com/ja-jp/library/e2h7fzkw.aspx)などを参考に、Visual Studio をインストールしておいてください。

次に、Open 棟梁テンプレート・ベース、データベースをセットアップします。

1. [GitHub](https://github.com/OpenTouryoProject/OpenTouryo) で [Download ZIP] ボタンを押下して OpenTouryo.zip を入手し、これを解凍して root ディレクトリを Open 棟梁テンプレート・ベースとして取得します。

1. root フォルダにある Readme.md の手順に従って、Open 棟梁テンプレート・ベースとサンプルデータベースのセットアップを行います。

> **注記**
> - Open 棟梁テンプレート・ベースとデータベースのセットアップは、[エージェント編](./UserGuide_Agent.ja)のリポジトリ ([VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)) のプロンプト (`.\docs\prompt\検証プロンプト.md の セットアップ > 基本 の Core、Transform を実行して下さい。`) で行うこともできます。
> - 現行版は Visual Studio 2015 用ではないため、セットアップ手順を含め、本チュートリアルの手順と一部異なる場合があります。適宜読み替えてください。


# <a name="about"></a>3. 本チュートリアルでの演習課題について
本チュートリアルでは、Open 棟梁テンプレート・ベースに付属のサンプルプログラムに、画面・ロジックを追加する形で演習を行っていきます。サンプルプログラムの構成を図 3?1 に、チュートリアルの画面遷移図を図 3?2 に示します。

<img src="./images/tutorial/3CS/ConfigurationDiagram.ja.png" width="75%">

図 3?1　サンプルプログラムの構成

本チュートリアルでは、DB アクセスクラス (DAO: Data Access Object) として、以下に示す 3 種類のクラスを作成します。各クラスの詳細については、Open 棟梁の利用ガイド（ベターユース、FAQ 編）をご覧ください。

|DB アクセスクラス|説明|
|:--|:--|
|自動生成 DAO|Open 棟梁付属の D 層自動生成ツールにより生成する DAO クラス。テーブル・ビューに対する単純な CRUD 処理を行う場合に利用する。|
|共通 DAO|Open 棟梁提供の DAO クラス。複数テーブルを結合した結果を取得する場合など、D 層自動生成ツールで自動生成できない処理を行う場合に利用する。|
|DAO 集約クラス|D 層部分のファサードクラス。1 トランザクションで複数 DAO クラスを利用する場合に、B 層からのリクエストを集約させる場合に利用する。|

<img src="./images/tutorial/3CS/ScreenTransitionDiagram.ja.png" width="50%">

図 3?2　サンプルプログラムの画面遷移図

# <a name="exercise"></a>4. 演習
Open 棟梁を用いた開発の流れを、順を追って説明します。

## 4.1 サーバー側アプリケーションの起動
1. `C:\root\programs\C#\Samples\3CS_sample\3CSClientWin_sample\3CSClientWin_sample.sln` を開きます。

1. Visual Studio が起動し、Open 棟梁テンプレート・ベース（Visual Studio 2015 用）に付属のサンプルプログラムが開かれていることを確認してください。  
<img src="./images/tutorial/3CS/ScreenCapture_4_1_1.png" width="25%" >

## 4.2 引数クラス・戻り値クラスの作成
### 4.2.1 引数クラスの作成
1. Visual Studio のソリューション エクスプローラーで `Common` フォルダを選択し、ツールバーの「プロジェクト(P)」-「クラスの追加(C)」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_3_1_1.png" width="25%" >

1. `OrderParameterValue.cs` という名前のクラスを追加します。

1. 以下のコードを `OrderParameterValue.cs` に追加し、Open 棟梁が提供するクラスをインポートします。

    ```cs
    using Touryo.Infrastructure.Business.Util;
    using Touryo.Infrastructure.Business.Common;
    ```

1. `OrderParameterValue` クラスの宣言部分を以下のように修正し、Open 棟梁の「引数親クラス 2」を継承させます。

    ```cs
    [Serializable]
    public class OrderParameterValue : MyParameterValue
    ```

    **【注意】**  
    ネットワーク越しにオブジェクトを送信できるよう、`Serializable` 属性が必要です。

1. `OrderParameterValue` クラスのコンストラクタを以下のように修正します。

    ```cs
    public OrderParameterValue(string screenId, string controlId, string methodName, string actionType, MyUserInfo user) : base(screenId, controlId, methodName, actionType, user)
    {
    }
    ```

1. 画面から業務ロジックに渡す値として、`OrderParameterValue` クラスに以下のフィールドを追加します。

    ```cs
    /// <summary>注文 ID</summary>
    public string OrderId;

    /// <summary>注文情報（サマリ）</summary>
    public System.Data.DataTable Orders;

    /// <summary>注文情報（明細）</summary>
    public System.Data.DataTable OrderDetails;
    ```

### 4.2.2 戻り値クラスの作成
1. 4.2.1 項と同じように、`Common` フォルダに、`OrderReturnValue.cs` という名前のクラスを追加します。

1. 以下のコードを `OrderReturnValue.cs` に追加し、Open 棟梁が提供するクラスをインポートします。

    ```cs
    using Touryo.Infrastructure.Business.Common;
    ```

1. `OrderReturnValue` クラスの宣言部分を以下のように修正し、Open 棟梁の「戻り値親クラス 2」を継承させます。

    ```cs
    [Serializable]
    public class OrderReturnValue : MyReturnValue
    ```

    **【注意】**  
    ネットワーク越しにオブジェクトを送信できるよう、`Serializable` 属性が必要です。

1. 画面に返す値として、`OrderReturnValue` クラスに以下のフィールドを追加します。

    ```cs
    /// <summary>注文情報（サマリ）</summary>
    public System.Data.DataTable Orders;

    /// <summary>注文情報（明細）</summary>
    public System.Data.DataTable OrderDetails;
    ```

## 4.3 D 層の作成
### 4.3.1 ツールによる自動生成
テーブル・ビューに対する単純な CRUD 処理を行うデータアクセスクラス、SQL ファイルについては、Open 棟梁付属の D 層自動生成ツールで自動生成が可能です。

1. `C:\root\programs\C#\Frameworks\DaoGen_Tool\bin\Debug\DaoGen_Tool.exe` を実行し、D 層自動生成ツールを起動します。

1. 以下のように値を設定し、「取得」ボタンをクリックします。
    - データプロバイダ: SQL Server Client
    - 接続文字列: Data Source=localhost\SQLExpress;Initial Catalog=Northwind;Integrated Security=true;
    - プルダウン: 概要情報

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_1.png" width="50%" >

1. 接続文字列等の情報に誤りがなければ、「DBMSのスキーマ情報の表示（概要情報）ダイアログ」が表示されます。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_2.png" width="25%" >

    本ダイアログが表示されたことを確認し、「閉じる」ボタンをクリックして、ダイアログを閉じます。
1. 「テーブル一覧の取得」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_3.png" width="50%" >

    テーブル名称に関する注意を促すダイアログが表示されますが、「OK」ボタンをクリックして閉じてください。
1. Northwind データベース内のテーブル／ビューがリストに表示されます。本チュートリアルでは Orders テーブルと Order Details テーブルのみ使用しますので、Orders テーブル、Order Details テーブル以外を選択して、「削除」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_4.png" width="50%" >

1. リスト内の項目が、Orders テーブルと Order Details テーブルのみになったことを確認し、「ロード」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_5.png" width="50%" >

1. 「D層定義情報を生成」ボタンが活性化されますので、出力エンコーディングとして「utf-8」を選択し、「D層定義情報を生成」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_6.png" width="50%" >

    D 層定義情報ファイルの保存ダイアログが表示されますので、`C:\root\Info.csv` にファイルを保存します。

1. D 層定義情報ファイルが正常に生成できたことを示すダイアログが表示されますので、「OK」ボタンをクリックして閉じます。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_7.png" width="15%" >

1. 「STEP2へ遷移」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_8.png" width="50%" >

1. 「ステップ2」画面が表示されますので、以下のように値を設定し、「プログラムを生成する」ボタンをクリックします。
    - D 層定義情報ファイル: C:\root\Info.csv
    - ソーステンプレートフォルダ: C:\root\files\tools\DGenTemplates
    - 出力ファイル: C:\root
    - 上記以外はデフォルトのまま

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_9.png" width="50%" >

1. Dao、SQL ファイルが正常に生成できたことを示すダイアログが表示されますので、「OK」ボタンをクリックして閉じます。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_10.png" width="15%" >

1. `C:\root` フォルダ以下に、Dao ファイル、SQL ファイルが生成されていることを確認します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_11.png" width="50%" >

    【注意】Open 棟梁では、SQL ファイルとして、拡張子が `.sql` のファイルと、`.xml` のファイルがあります。（詳しくは Open 棟梁の説明書をご覧ください）

1. 自動生成した Dao クラスをサンプルプログラムに含めるため、Visual Studio でサンプルプログラムを開き、`WSServer_sample` プロジェクトの `Dao` フォルダを選択し、ツールバーの「プロジェクト(P)」-「既存の項目の追加(G)」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_1_12.png" width="25%" >

1. 既存項目の追加ダイアログで、`C:\root\DaoOrders.cs` と `C:\root\DaoOrder_Details.cs` ファイルを選択し、「追加(A)」ボタンをクリックします。

1. `C:\root` フォルダ直下に生成された SQLファイル・XMLファイルを、`C:\root\files\resource\Sql` フォルダに移動します。

1. D 層自動生成ツールを終了します。

### 4.3.2 SQL ファイルの作成
D 層自動生成ツールでは、単純な CRUD 処理を行う Dao クラスや SQL ファイルを生成できます。しかし、複数のテーブルを結合 (JOIN) させる SQL など、単純な CRUD 処理ではない SQL は、個別に作成する必要があります。

1. `C:\root\files\resource\Sql` フォルダに、`SelectOrders.sql` ファイルを作成します。

1. `SelectOrders.sql` に、以下の SQL 文を記述します。

    ```sql
    SELECT
      Orders.OrderID, Customers.CompanyName, Customers.ContactName, Employees.LastName As EmployeeLastName, Employees.FirstName As EmployeeFirstName, Orders.OrderDate
    FROM
      Orders
        INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID
        INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
    ```

### 4.3.3 DAO 集約クラスの作成
本チュートリアルでは、以下の 3 つの Dao クラスを使用します。
- DaoOrders
    - Orders テーブルへのアクセス用
- DaoOrder_Details
    - Order Details テーブルへのアクセス用
- CmnDao (Open 棟梁の共通 Dao)
    - 4.3.2 項で作成した SQL ファイルを使用したアクセス用

これらの Dao クラスの呼び出しを制御し、業務ロジッククラス (B 層クラス) に対する窓口 (ファサード) となる、DAO 集約クラスを作成します。

1. Visual Studio のソリューション エクスプローラーで、`Dao` フォルダを選択し、ツールバーの「プロジェクト(P)」-「クラスの追加(C)」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_3_1_1.png" width="25%" >

1. `ConsolidatedLayerD.cs` という名前のクラスを追加します。

1. 以下のコードを `ConsolidatedLayerD.cs` に追加し、Open 棟梁が提供するクラス、および 4.2 節で作成した引数・戻り値クラスをインポートします。

    ```cs
    //  Open棟梁
    using Touryo.Infrastructure.Business.Dao;
    using Touryo.Infrastructure.Public.Db;

    // 引数・戻り値クラス
    using WSIFType_sample;
    ```

1. `ConsolidatedLayerD` クラスの宣言部分を以下のように修正し、Open 棟梁の「DAO 集約親クラス」を継承させます。

    ```cs
    public class ConsolidatedLayerD : BaseConsolidateDao
    ```

1. `ConsolidatedLayerD` クラスに、以下のようにコンストラクタを作成します。

    ```cs
    public ConsolidatedLayerD(BaseDam dam) : base(dam) { }
    ```

1. `ConsolidatedLayerD` クラスに、注文情報一覧を取得する `GetOrders` メソッドを作成します。

    ```cs
    public OrderReturnValue GetOrders(OrderParameterValue orderParameter)
    {
      // 戻り値クラスを作成する
      OrderReturnValue returnValue = new OrderReturnValue();

      // 共通 DAO を作成する (SQL ファイルとして、4.3.2 項で作成したファイルを使用する)
      CmnDao dao = new CmnDao(this.Dam);
      dao.SQLFileName = "SelectOrders.sql";

      // 結果格納用の DataTable
      System.Data.DataTable table = new System.Data.DataTable();

      // DB から注文情報一覧を取得し、DataTable に格納する
      dao.ExecSelectFill_DT(table);

      // 戻り値クラスに注文情報一覧を格納し、B 層クラスに返す
      returnValue.Orders = table;
      return returnValue;
    }
    ```

1. 同様に、注文 ID をもとに、注文情報の詳細を取得する `GetOrderById` メソッドを作成します。

    ```cs
    public OrderReturnValue GetOrderById(OrderParameterValue orderParameter)
    {
      // 戻り値クラスを作成する
      OrderReturnValue returnValue = new OrderReturnValue();

      // 自動生成した D 層クラスのインスタンスを生成する
      DaoOrders orderDao = new DaoOrders(this.Dam);
      DaoOrder_Details orderDetailsDao = new DaoOrder_Details(this.Dam);

      // 注文情報、注文詳細情報を格納するための DataTable
      System.Data.DataTable orderTable = new System.Data.DataTable();
      System.Data.DataTable orderDetailsTable = new System.Data.DataTable();

      // パラメータを設定する
      orderDao.PK_OrderID = orderParameter.OrderId;
      orderDetailsDao.PK_OrderID = orderParameter.OrderId;

      // 注文 ID をもとに注文情報を検索する
      orderDao.D2_Select(orderTable);
      orderDetailsDao.D2_Select(orderDetailsTable);

      // 戻り値クラスに結果セットを格納し、B 層クラスに返す
      returnValue.Orders = orderTable;
      returnValue.OrderDetails = orderDetailsTable;
      return returnValue;
    }
    ```

1. 同様に、画面で入力した注文情報を DB に反映する `UpdateOrder` メソッドを作成します。

    ```cs
    public OrderReturnValue UpdateOrder(OrderParameterValue orderParameter)
    {
      // 戻り値クラスを作成する
      OrderReturnValue returnValue = new OrderReturnValue();

      // 自動生成した D 層クラスのインスタンスを生成する
      DaoOrders orderDao = new DaoOrders(this.Dam);
      DaoOrder_Details orderDetailsDao = new DaoOrder_Details(this.Dam);

      // 注文情報、注文詳細情報を格納するための DataTable
      System.Data.DataTable orderTable = orderParameter.Orders;
      System.Data.DataTable orderDetailsTable = orderParameter.OrderDetails;

      // レコードの状態を確認し、修正されていたら DB を更新する
      if (orderTable.Rows[0].RowState == System.Data.DataRowState.Modified)
      {
        // 注文情報（サマリ）更新用のパタメータを設定する
        orderDao.PK_OrderID = orderTable.Rows[0]["OrderId"];
        orderDao.Set_OrderDate_forUPD = orderTable.Rows[0]["OrderDate"];
        orderDao.Set_RequiredDate_forUPD = orderTable.Rows[0]["RequiredDate"];
        orderDao.Set_ShippedDate_forUPD = orderTable.Rows[0]["ShippedDate"];
        orderDao.Set_ShipVia_forUPD = orderTable.Rows[0]["ShipVia"];
        orderDao.Set_Freight_forUPD = orderTable.Rows[0]["Freight"];
        orderDao.Set_ShipName_forUPD = orderTable.Rows[0]["ShipName"];
        orderDao.Set_ShipAddress_forUPD = orderTable.Rows[0]["ShipAddress"];
        orderDao.Set_ShipCity_forUPD = orderTable.Rows[0]["ShipCity"];
        orderDao.Set_ShipRegion_forUPD = orderTable.Rows[0]["ShipRegion"];
        orderDao.Set_ShipPostalCode_forUPD = orderTable.Rows[0]["ShipPostalCode"];
        orderDao.Set_ShipCountry_forUPD = orderTable.Rows[0]["ShipCountry"];

        // 注文情報（サマリ）を更新する
        orderDao.D3_Update();
      }

      foreach (System.Data.DataRow row in orderDetailsTable.Rows)
      {
        // レコードの状態を確認し、修正されていたら DB を更新する
        if (row.RowState == System.Data.DataRowState.Modified)
        {
          // 注文情報（明細）更新用のパラメータを設定する
          orderDetailsDao.PK_OrderID = row["OrderId"];
          orderDetailsDao.PK_ProductID = row["ProductId"];
          orderDetailsDao.Set_UnitPrice_forUPD = row["UnitPrice"];
          orderDetailsDao.Set_Quantity_forUPD = row["Quantity"];
          orderDetailsDao.Set_Discount_forUPD = row["Discount"];

          // 注文情報（明細）を更新する
          orderDetailsDao.D3_Update();
        }
      }

      // 戻り値クラスをB層クラスに返す（更新処理のため、戻り値はなし）
      return returnValue;
    }
    ```

## 4.4 B層の作成
1. Visual Studio のソリューション エクスプローラーで、`Business` フォルダを選択し、ツールバーの「プロジェクト(P)」-「クラスの追加(C)」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_3_1_1.png" width="25%" >

1. `OrdersLogic.cs` という名前のクラスを追加します。

1. 以下のコードを `OrdersLogic.cs` に追加し、Open 棟梁が提供するクラス、引数・戻り値クラス、D 層クラスをインポートします。。

    ```cs
    // 業務フレームワーク
    using Touryo.Infrastructure.Business.Business;
    using Touryo.Infrastructure.Business.Common;
    using Touryo.Infrastructure.Business.Dao;
    using Touryo.Infrastructure.Business.Exceptions;
    using Touryo.Infrastructure.Business.Presentation;
    using Touryo.Infrastructure.Business.Util;
    using Touryo.Infrastructure.Business.RichClient.Asynchronous;
    using Touryo.Infrastructure.Business.RichClient.Business;
    using Touryo.Infrastructure.Business.RichClient.Presentation;

    // フレームワーク
    using Touryo.Infrastructure.Framework.Business;
    using Touryo.Infrastructure.Framework.Common;
    using Touryo.Infrastructure.Framework.Dao;
    using Touryo.Infrastructure.Framework.Exceptions;
    using Touryo.Infrastructure.Framework.Presentation;
    using Touryo.Infrastructure.Framework.Util;
    using Touryo.Infrastructure.Framework.Transmission;
    using Touryo.Infrastructure.Framework.RichClient.Presentation;

    // 部品
    using Touryo.Infrastructure.Public.Db;
    using Touryo.Infrastructure.Public.IO;
    using Touryo.Infrastructure.Public.Log;
    using Touryo.Infrastructure.Public.Str;
    using Touryo.Infrastructure.Public.Util;

    // 引数・戻り値クラス
    using WSIFType_sample;

    // DAO クラス
    using WSServer_sample.Dao;
    ```

1. `OrdersLogic` クラス宣言部分を以下のように修正し、Open 棟梁の「業務親クラス 2」を継承させます。

    ```cs
    public class OrdersLogic : MyFcBaseLogic
    ```

1. `OrdersLogic` クラスに、注文情報一覧取得用の `UOC_GetOrders` メソッド・注文 ID をもとに注文情報の詳細を取得するための `UOC_GetOrderById` メソッド・注文情報更新用の `UOC_UpdateOrder` メソッドを作成します。ただし、DAO クラスの呼び出しは DAO 集約クラスが行いますので、B 層クラスは、P 層クラスと DAO 集約クラスの中継のみを行います。

    ```cs
    private void UOC_GetOrders(OrderParameterValue orderParameter)
    {
      // DAO 集約クラスを生成する
      ConsolidatedLayerD facade = new ConsolidatedLayerD(this.GetDam());

      // 注文情報一覧を取得する
      OrderReturnValue returnValue = facade.GetOrders(orderParameter);

      // 戻り値クラスを返す
      this.ReturnValue = returnValue;
    }

    private void UOC_GetOrderById(OrderParameterValue orderParameter)
    {
      // DAO 集約クラスを生成する
      ConsolidatedLayerD facade = new ConsolidatedLayerD(this.GetDam());

      // 注文情報の詳細を取得する
      OrderReturnValue returnValue = facade.GetOrderById(orderParameter);

      // 戻り値クラスを返す
      this.ReturnValue = returnValue;
    }

    private void UOC_UpdateOrder(OrderParameterValue orderParameter)
    {
      // DAO 集約クラスを生成する
      ConsolidatedLayerD facade = new ConsolidatedLayerD(this.GetDam());

      // 注文情報をDBに登録する
      OrderReturnValue returnValue = facade.UpdateOrder(orderParameter);

      // 戻り値クラスを返す
      this.ReturnValue = returnValue;
    }
    ```

    【注意】Open 棟梁の「業務親クラス 2」である `MyFcBaseLogic3CS` クラスを継承した B 層クラスでは、P 層から呼び出されるメソッド名は `UOC_xx` (xx は任意) とする必要があります。P 層から ”xx” の部分をパラメータとして渡すことで、Open 棟梁により `UOC_xx` メソッドに処理が振り分けられます。(後述)

## 4.5 サービスインタフェースの作成
### 4.5.1 サービスインタフェース プロジェクトの起動
1. `C:\root\programs\C#\Frameworks\Infrastructure\ServiceInterface\ASPNETWebService\ASPNETWebService.sln` を開きます。

1. Visual Studio が起動し、Open 棟梁テンプレート・ベース（Visual Studio 2015 用）に付属のサンプルプログラムが開かれていることを確認してください。  

### 4.5.2 参照設定の更新
1. ソリューションエクスプローラーで、`ASPNETWebService` プロジェクトを右クリックし、「参照の追加」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_5_2_1.png" width="25%" >

1. `C:\root\programs\C#\Samples\WS_sample\WSServer_sample\bin\Release` フォルダーの、`WSIFType_sample.dll` および `WSServer_sample.dll` への参照を追加します。

### 4.5.3 Open 棟梁の設定ファイルの修正
1. `C:\root\files\resource\XML\TMInProcessDefinition.xml` を開きます。

1. `TMInProcessDefinition.xml` ファイルの `Transmission id="testWebService"` を検索し、属性を以下のように修正します。

    ```xml
    <Transmission id="testWebService" assemblyName="WSServer_sample" className="WSServer_sample.Business.OrdersLogic" />
    ```

    **【注意】**  
    上記のように修正することで、P 層クラスからサービスインタフェースに、ID 値 "testWebService" を送信すると、サービスインタフェースは上記の設定をもとに、B 層クラスをロードします。(詳しくは、Open 棟梁のユーザーガイドを参照してください)

### 4.5.4 アプリケーション構成ファイルの確認
1. Visual Studio のソリューション エクスプローラーで、 `ASPNETWebService` プロジェクトの `web.config` を開きます。

1. `connectionStrings` セクションを確認し、接続文字列が正しいことを確認します。

    ```xml
    <connectionStrings>
      <!-- SQL Server / SQL Client用 -->
      <add name="ConnectionString_SQL" connectionString="Data Source=localhost\sqlexpress;Initial Catalog=Northwind;Integrated Security=True;"/>
    </connectionStrings>
    ```

### 4.5.5 サービスインタフェースの URL の確認
1. ソリューションエクスプローラーで、`ASPNETWebService` プロジェクトの `ServiceForFx.asmx` を右クリックし、「ブラウザで表示」を選択します。

1. ブラウザが起動し、`ServiceForFx.asmx` が表示されることを確認します。ブラウザのアドレスバーに表示される URL を控えておきます。

## 4.6 クライアント側アプリケーションの起動
1. `C:\root\programs\C#\Samples\WS_sample\WSClient_sample\WSClientWin_sample\WSClientWin_sample.sln` を開きます。

1. Visual Studio が起動し、Open 棟梁テンプレート・ベース（Visual Studio 2015 用）に付属のサンプルプログラムが開かれていることを確認してください。  

## 4.7 P 層の作成
### 4.7.1 Open 棟梁の設定ファイルの確認
1. ソリューションエクスプローラーで、`TMProtocolDefinition.xml` を開きます。

1. `TMProtocolDefinition.xml` で、以下の設定を検索し、`url` 属性の値が、4.5.3 項で確認したサービスインタフェースの URL と一致していることを確認します。

    ```xml
    <Transmission id="testWebService" protocol="2" url="http://localhost:8888/ASPNETWebService/ServiceForFx.asmx" timeout="60" />
    ```

    **【注意】**  
    ここで、`id` 属性の値は、4.5.3 項で指定した値と一致させる必要があります。`id` 属性の値をもとに、P 層クラスはサービスインタフェースにアクセスし、サービスインタフェースは業務ロジッククラスをロードします。(詳しくは、Open 棟梁のユーザーガイドを参照してください)

### 4.7.2 注文情報一覧画面の作成
1. Visual Studio のツールバーから、「プロジェクト(P)」-「Windows フォームの追加(F)」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_2_1_1.png" width="25%" >

1. `OrdersForm.cs` という名前の、新しい Windows フォームを追加します。

1. `OrdersForm.cs` に、以下の図のように Button コントロールと DataGridView コントロールを追加します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_2_1_2.png" width="50%" >

    追加した Button と DataGridView には、それぞれ以下のようにプロパティを設定します。
    - Button
        - Name: btnShowOrderDetail
        - Text: 注文情報の詳細を表示する
    - DataGridView
        - AllowUserToAddRows: false
        - AllowUserToDeleteRows: false

    【注意】コントロール名のプレフィックス (”btn” など) を適切に設定しないと、Open 棟梁からコントロールが正しく認識されません。(詳しくは Open 棟梁の利用ガイド (纏め者編) をご覧ください)

### 4.7.3 注文詳細情報画面の作成
1. 4.7.2 項と同じように、注文の詳細情報を表示する Windows フォームを作成します。ここでは、フォームの名前は `OrderDetailsForm.cs` としてください。

1. `OrderDetailsForm.cs` に、以下の図のように Label コントロールを 2 つ、DataGridView コントロールを 2 つ、Button コントロールを 1 つ追加します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_2_2_1.png" width="50%" >

    追加したコントロールには、それぞれ以下のようにプロパティを設定します。
    - Label (上部)
        - Text: 注文情報 (サマリ)
    - Label (下部)
        - Text: 注文情報 (明細)
    - Button
        - Name: btnUpdateOrder
        - Text: 修正内容を反映
    - DataGridView (2 つとも)
        - AllowUserToAddRows: false
        - AllowUserToDeleteRows: false

### 4.7.4 注文情報一覧画面のコードビハインドの実装
1. Visual Studio のソリューション エクスプローラーで、`OrdersForm.cs` ファイルを右クリックし、「コードの表示(C)」を選択します。

    <img src="./images/tutorial/3CS/ScreenCapture_4_7_1_1.png" width="25%" >

1. 以下のコードを `OrdersForm.cs` に追加し、Open 棟梁が提供するクラス、引数・戻り値クラス、B 層クラスをインポートします。

    ```cs
    // 業務フレームワーク
    using Touryo.Infrastructure.Business.Business;
    using Touryo.Infrastructure.Business.Common;
    using Touryo.Infrastructure.Business.Dao;
    using Touryo.Infrastructure.Business.Exceptions;
    using Touryo.Infrastructure.Business.Presentation;
    using Touryo.Infrastructure.Business.Util;
    using Touryo.Infrastructure.Business.RichClient.Asynchronous;
    using Touryo.Infrastructure.Business.RichClient.Presentation;

    // フレームワーク
    using Touryo.Infrastructure.Framework.Business;
    using Touryo.Infrastructure.Framework.Common;
    using Touryo.Infrastructure.Framework.Dao;
    using Touryo.Infrastructure.Framework.Exceptions;
    using Touryo.Infrastructure.Framework.Presentation;
    using Touryo.Infrastructure.Framework.Util;
    using Touryo.Infrastructure.Framework.Transmission;
    using Touryo.Infrastructure.Framework.RichClient.Business;
    using Touryo.Infrastructure.Framework.RichClient.Presentation;

    // 部品
    using Touryo.Infrastructure.Public.Db;
    using Touryo.Infrastructure.Public.IO;
    using Touryo.Infrastructure.Public.Log;
    using Touryo.Infrastructure.Public.Str;
    using Touryo.Infrastructure.Public.Util;

    // 引数・戻り値クラス
    using WSIFType_sample;
    ```

1. `OrdersLogic` クラス宣言部分を以下のように修正し、Open 棟梁の「画面親クラス 2」を継承させます。

    ```cs
    public partial class OrdersForm : MyBaseControllerWin
    ```

1. 画面起動時に注文情報の一覧を表示させるため、`OrdersForm` クラスの `UOC_FormInit` メソッドを以下のようにオーバーライドします。

    ```cs
    protected override void UOC_FormInit()
    {
      // 引数クラスを生成
      OrderParameterValue param = new OrderParameterValue(this.Name, "", "GetOrders", "SQL", MyBaseControllerWin.UserInfo);

      // 戻り値クラスを生成
      OrderReturnValue returnValue;

      // Ｂ層呼出し
      CallController call = new CallController("");
      returnValue = (OrderReturnValue)call.Invoke("testWebService", param);

      // DataGridView をクリア
      this.dataGridView1.DataSource = null;

      if (returnValue.ErrorFlag == true)
      {
        // エラーメッセージを表示する
        MessageBox.Show("ErrorMessageID:" + returnValue.ErrorMessageID + "\r\n"
          + "ErrorMessage:" + returnValue.ErrorMessage + "\r\n"
          + "ErrorInfo:" + returnValue.ErrorInfo + "\r\n");
      }
      else
      {
        // 注文情報一覧を DataGridView に表示する
        this.dataGridView1.DataSource = returnValue.Orders;

        // DataGridView を編集不可にする
        this.dataGridView1.ReadOnly = true;
      }
    }
    ```

1. 次に、ボタン押下時に注文情報詳細画面を表示するためのメソッドを追加します。

    ```cs
    protected void UOC_btnShowOrderDetail_Click(RcFxEventArgs eventArgs)
    {
      if (this.dataGridView1.SelectedRows.Count == 0)
      {
        // DataGridView の行が選択されていない場合は、エラーメッセージを表示する
        MessageBox.Show("行が選択されていません");
        return;
      }

      // 注文情報詳細画面を生成する
      OrderDetailsForm orderDetailsForm = new OrderDetailsForm();

      // 注文情報一覧画面に、注文情報詳細画面を所有させる
      orderDetailsForm.Owner = this;

      // 注文情報詳細画面を表示する
      orderDetailsForm.Show();
    }
    ```

1. 注文情報一覧から、選択されている注文 ID を返すプロパティを作成します。

    ```cs
    public string SelectedOrderId
    {
      get
      {
        if (this.dataGridView1.SelectedRows.Count == 0)
        {
          // 行が選択されていない場合は null を返す
          return null;
        }
        else
        {
          // 選択されている注文 ID を返す
          return this.dataGridView1.SelectedRows[0].Cells[0].Value.ToString();
        }
      }
    }
    ```

### 4.7.5 注文情報詳細画面のコードビハインドの実装
1. 4.7.4 項を参考に、注文情報詳細画面 (`OrderDetailsForm`) も、必要な型情報をインポートし、Open 棟梁の「業務親クラス 2」を継承させます。

1. 画面起動時に注文情報の詳細を表示させるため、`OrderDetailsForm` クラスの `UOC_FormInit` メソッドを以下のようにオーバーライドします。

    ```cs
    protected override void UOC_FormInit()
    {
      // 引数クラスを生成
      OrderParameterValue param = new OrderParameterValue(this.Name, "", "GetOrderById", "SQL" MyBaseControllerWin.UserInfo);
      param.OrderId = ((OrdersForm)this.Owner).SelectedOrderId;

      // 戻り値クラスを生成
      OrderReturnValue returnValue;

      // Ｂ層呼出し
      CallController call = new CallController("");
      returnValue = (OrderReturnValue)call.Invoke("testWebService", param);

      // DataGridView をクリア
      this.dataGridView1.DataSource = null;
      this.dataGridView2.DataSource = null;

      if (returnValue.ErrorFlag == true)
      {
        // エラーメッセージを表示する
        MessageBox.Show("ErrorMessageID:" + returnValue.ErrorMessageID + "\r\n"
          + "ErrorMessage:" + returnValue.ErrorMessage + "\r\n"
          + "ErrorInfo:" + returnValue.ErrorInfo + "\r\n");
      }
      else
      {
        // 注文情報（サマリ）の表示
        this.dataGridView1.DataSource = returnValue.Orders;

        // 特定の列を編集不可にする
        this.dataGridView1.Columns["OrderId"].ReadOnly = true;
        this.dataGridView1.Columns["CustomerId"].ReadOnly = true;
        this.dataGridView1.Columns["EmployeeId"].ReadOnly = true;

        // 注文情報（明細）の表示
        this.dataGridView2.DataSource = returnValue.OrderDetails;

        // 特定の列を編集不可にする
        this.dataGridView2.Columns["OrderId"].ReadOnly = true;
        this.dataGridView2.Columns["ProductId"].ReadOnly = true;
      }
    }
    ```

1. 次に、ボタン押下時に注文情報を DB に反映させるためのメソッドを追加します。

    ```cs
    protected void UOC_btnUpdateOrder_Click(RcFxEventArgs eventArgs)
    {
      // グリッドの値を取得する
      DataTable orderTable = (DataTable)this.dataGridView1.DataSource;
      DataTable orderDetailTable = (DataTable)this.dataGridView2.DataSource;

      // 引数クラスを生成
      OrderParameterValue param = new OrderParameterValue(this.Name, "", "UpdateOrder", "SQL", MyBaseControllerWin.UserInfo);

      // 業務ロジックに引数としてグリッドの値を渡す
      param.Orders = orderTable;
      param.OrderDetails = orderDetailTable;

      // 戻り値クラスを生成
      OrderReturnValue returnValue;

      // Ｂ層呼出し
      CallController call = new CallController("");
      returnValue = (OrderReturnValue)call.Invoke("testWebService", param);

      if (returnValue.ErrorFlag == true)
      {
        // エラーメッセージを表示する
        MessageBox.Show("ErrorMessageID:" + returnValue.ErrorMessageID + "\r\n"
          + "ErrorMessage:" + returnValue.ErrorMessage + "\r\n"
          + "ErrorInfo:" + returnValue.ErrorInfo + "\r\n");
      }
      else
      {
        // 結果（正常系）
        MessageBox.Show("正常に DB を更新しました。");
      }
    }
    ```

## 4.8 動作確認
### 4.8.1 サービスインタフェースの起動
1. Visual Studio で、`C:\root\programs\C#\Frameworks\Infrastructure\ServiceInterface\ASPNETWebService\ASPNETWebService.sln` を開きます。

1. アプリケーションをデバッグ実行します。

1. `ServiceForFx.asmx` がブラウザーに表示されることを確認します。

### 4.8.2 スタートアップ画面の変更
サンプルプログラムを起動すると、既定ではサンプルプログラムが提供している画面が表示されます。これを、注文情報一覧画面 (`OrdersForm.cs`) が表示されるように変更します。

1. Visual Studio のソリューション エクスプローラーで、`Program.cs` ファイルを開きます。

1. `Program.cs` で、`Application.Run` メソッドを実行している箇所を検索し、その部分を、以下のように注文情報一覧画面が起動時に表示されるようにします。

    ```cs
    // 業務画面の表示（業務の開始）
    Application.Run(new OrdersForm());
    ```

### 4.8.3 クライアント側アプリケーションのデバッグ実行
1. Viaual Studio で、`C:\root\programs\C#\Samples\WS_sample\WSClient_sample\WSClientWin_sample\WSClientWin_sample.sln` を開きます。

1. アプリケーションをデバッグ実行します。

1. スプラッシュ画面が表示された後、ログイン画面が表示されますので、以下のように入力し、「ログイン」ボタンをクリックします。
    - 上部のテキストボックス: 空でない任意の文字列
    - 下部のテキストボックス: 任意の文字列 (空でもよい)

    <img src="./images/tutorial/3CS/ScreenCapture_4_9_2_1.png" width="25%" >

1. 注文情報一覧画面が表示され、注文情報がグリッドに表示されていることを確認します。どこかの行を選択し、「注文詳細の情報を表示する」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_9_2_2.png" width="50%" >

1. 注文情報の詳細が表示されますので、画面上で修正したい箇所を編集します。(ただし、OrderId 列、CustomerId 列、Employee 列、ProductId 列は編集できません) 編集終了後、「修正内容を反映」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_9_2_3.png" width="50%" >

1. 正常にDBを更新したというメッセージが表示されることを確認し、「OK」ボタンをクリックします。

    <img src="./images/tutorial/3CS/ScreenCapture_4_9_2_4.png" width="25%" >

1. 以下のコマンドを実行し、修正した内容で DB の値が更新されていることを確認します。なお、以下のコマンドの中で【選択した注文番号】の箇所は、先ほど選択した注文番号 (OrderID) に置き換えてください。

    ```bat
    "C:\Program Files\Microsoft SQL Server\100\Tools\Binn\SQLCMD.EXE" -S localhost\SQLExpress -E -d Northwind -Q "Select * From Orders Inner Join [Order Details] On Orders.OrderId=[Order Details].OrderId Where Orders.OrderId=【選択した注文番号】"
    ```

### 4.8.4 トレースログの確認
1. `C:\root\files\resource\Log\ACCESS_WS.yyyy-mm-dd.log` をメモ帳などで開きます。(yyyy-mm-dd には、実行日付が入ります)

1. `OrdersForm`、`OrderDetailsForm` へのアクセスがトレースとして記録されていることを確認します。(以下はトレースログを抜粋したものです。`Login` 画面、`OrdersForm` 画面、`OrderDetailsForm` 画面がそれぞれトレースされていることが分かります)

    ```txt
    [2012/11/06 09:50:44,019],[INFO ],[9],,user01,pc01,----->>,OrdersForm,,GetOrders,
    [2012/11/06 09:50:54,054],[INFO ],[9],,user01,pc01,<<-----,OrdersForm,,GetOrders,,10033,141
    [2012/11/06 09:51:42,024],[INFO ],[5],,user01,pc01,----->>,OrderDetailsForm,,GetOrderById,
    [2012/11/06 09:51:42,712],[INFO ],[5],,user01,pc01,<<-----,OrderDetailsForm,,GetOrderById,,687,31
    [2012/11/06 09:52:17,335],[INFO ],[9],,user01,pc01,----->>,OrderDetailsForm,,UpdateOrder,
    [2012/11/06 09:52:18,127],[INFO ],[9],,user01,pc01,<<-----,OrderDetailsForm,,UpdateOrder,,791,0
    [2012/11/06 09:52:23,514],[INFO ],[9],,user01,pc01,----->>,OrderDetailsForm,,GetOrderById,
    [2012/11/06 09:52:23,700],[INFO ],[9],,user01,pc01,<<-----,OrderDetailsForm,,GetOrderById,,186,16
    ```

1. `C:\root\files\resource\Log\SQLTRACE_WS.yyyy-mm-dd.log` をメモ帳などで開きます。(yyyy-mm-dd には、実行日付が入ります)

1. Orders テーブル・Order Details テーブルに対する SQL 文がトレースとして記録されていることを確認します。（以下は SQL トレースログから、SELECT 文の実行ログを抜粋したものです）

    ```txt
    [2012/11/06 09:50:54,052],[INFO ],[9],7947,31,[commandText]:SELECT Orders.OrderID, Customers.CompanyName, Customers.ContactName, Employees.LastName As EmployeeLastName, Employees.FirstName As EmployeeFirstName, Orders.OrderDate FROM Orders INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID  [commandParameter]:
    [2012/11/06 09:51:42,411],[INFO ],[5],273,0,[commandText]: -- DaoOrders_D2_Select -- 2012/11/5 日立 太郎 SELECT [OrderID], [CustomerID], [EmployeeID], [OrderDate], [RequiredDate], [ShippedDate], [ShipVia], [Freight], [ShipName], [ShipAddress], [ShipCity], [ShipRegion], [ShipPostalCode], [ShipCountry] FROM [Orders] WHERE [OrderID] = @OrderID  [commandParameter]:OrderID=10248,
    [2012/11/06 09:51:42,712],[INFO ],[5],212,0,[commandText]: -- DaoOrder_Details_D2_Select -- 2012/11/5 日立 太郎 SELECT [OrderID], [ProductID], [UnitPrice], [Quantity], [Discount] FROM [Order Details] WHERE [OrderID] = @OrderID  [commandParameter]:OrderID=10248,
    ```
