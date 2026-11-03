# Open 棟梁 利用ガイド (エージェント編)

## はじめに
### 本ドキュメントの対象
- Open 棟梁を用いたアプリケーション開発に、コーディングエージェントの利用を検討しているマネージャ、SE・開発者
- Open 棟梁を用いたアプリケーション開発を、コーディングエージェントで行う SE・開発者

### 本ドキュメントの概要
本ドキュメントは、Open 棟梁用のエージェントスキルを使用して、コーディングエージェントによる Open 棟梁アプリケーションの実装が可能であることを示す内容について纏めています。

### 他社所有名称に対する表示
本ドキュメントに記載の会社名・商品名は、各社の商標または登録商標です。

## 概要
- **エージェントスキル**  
  [OpenTouryoCodingAgentAssets](https://github.com/OpenTouryoProject/OpenTouryoCodingAgentAssets)
- **テンプレート**  
  [VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)  
  上記エージェントスキルをインストール済みのテンプレートです。
- **生成コード例 (実装可能)**  
  [VerifyCaSkillsForOT](https://github.com/OpenTouryoProject/VerifyCaSkillsForOT)  
  上記テンプレートを使用して生成した、実装可能であることを示すコードです。

## 検証の流れ
テンプレート ([VerifyCodingAgentSkillsForOtTemplate](https://github.com/NetDevInfraWGinOSSConsortium/VerifyCodingAgentSkillsForOtTemplate)) には、エージェントスキル ([OpenTouryoCodingAgentAssets](https://github.com/OpenTouryoProject/OpenTouryoCodingAgentAssets)) がインストール済みです。  
このテンプレートを使用してコーディングエージェントを実行すると、[VerifyCaSkillsForOT](https://github.com/OpenTouryoProject/VerifyCaSkillsForOT) のようなコードが生成できます。

### 前提
テンプレートの README に記載された前提は以下の通りです (使用時は当該環境に書き換えます)。
- コーディングエージェントとモデル
- .NET は net48、netxx.x が前提
- [Open 棟梁](https://github.com/OpenTouryoProject/OpenTouryo)のブランチ (既定は develop)
- [OpenTouryoCodingAgentAssets](https://github.com/OpenTouryoProject/OpenTouryoCodingAgentAssets) から最新スキルをインストール
- [LocalServicesOnDocker](https://github.com/NetDevInfraWGinOSSConsortium/LocalServicesOnDocker) で DB (ローカル・サービス) を起動しておく

### プロンプト
docs の plan、spec を参照するため、以下のような非常に短いプロンプトだけで実行できます。  
各プロンプトは、`docs\prompt\検証プロンプト.md` の該当箇所を実行するものです。

| 区分 | 内容 | 対象サンプル |
|---|---|---|
| セットアップ > 基本 (Core) | サンプルのセットアップ | MVC_Sample、MVC_Sample_Core、WebForms_Sample、2CSClientWin_sample、WSClientWin_sample |
| セットアップ > 基本 (Transform) | WebForms_Sample の 2 層化、最小化、ベース 2 のカスタマイズ (OLE、ODBC 削除) | WebForms_Sample ほか |
| アプリ実装 > マスタ | マスタ・テーブルのバッチ更新 | 上記 5 サンプル |
| アプリ実装 > トランザクション1 | トランザクション・テーブルのバッチ更新 | 上記 5 サンプル |
| アプリ実装 > トランザクション2 | トランザクション・テーブルの条件検索一覧からの詳細・更新 | 上記 5 サンプル |
| アプリ実装 > トランザクション3 | トランザクション2 の詳細画面への明細・更新の追加 | 上記 5 サンプル |

- マスタ、トランザクション1～3 は、それぞれ手順 1-5 を実行します。
- トランザクション2 では、ProgramID に受注管理の prefix `Ord` を使用します (例: OrdListSearch、OrdBusiness)。
- トランザクション3 は、トランザクション2 に明細を追加実装するもので、同じ ProgramID を使用します (例: OrdDetailedView)。
- 任意の追加 (追加1: WinForms / WPF のクライアント系サンプル、追加2: バッチ / CLI 系サンプル) も、同様にセットアップできます。
