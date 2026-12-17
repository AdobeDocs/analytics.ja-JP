---
title: 現在の Adobe Analytics リリースノート
description: 現在の Adobe Analytics リリースノートを表示
feature: Release Notes
exl-id: 97d16d5c-a8b3-48f3-8acb-96033cc691dc
TQID: 'https://experienceleague.adobe.com/yw30Yij2NBaeuWFqxD4-VH1Hysf8dxOpxHUwsFCYEw8'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: eb9732ab-8232-4b21-bc4c-89de86dbe4d7
    internal-label: Integrations
  - id: fd307ce7-56f5-4ee3-af68-a7833ff6e85e
    internal-label: API
  - id: a421fb65-2c82-457a-921c-28c46b697a39
    internal-label: Analytics basics
subfeature_v2:
  - id: d89ba969-e026-48bf-927e-e9df2f1e34f3
    internal-label: Release notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 63fd2c99dcb3dd4abc07c1a49ce7cae813c5d929
workflow-type: tm+mt
source-wordcount: '2173'
ht-degree: 23%
---
# 最新のAdobe Analytics リリースノート（2026年10月～12月）

**最終更新**: 2026年12月16日（PT）

これらのリリースノートは、2026年10月のリリース期間をカバーしています。 Adobe Analytics リリースは、[継続的な配信モデル](releases.md)に基づいて動作します。このモデルにより、機能のデプロイメントに対する、よりスケーラブルかつ段階的なアプローチが可能になります。 したがって、これらのリリースノートは月に数回更新されます。 リリースノートを定期的に確認してください。

## 新機能または機能強化 {#features}

| 機能と説明 | [ロールアウト開始](releases.md) | [一般公開](releases.md) |
| ----------- | ---------- | ---- |
| **Adobe Analytics MCP サーバーの読み取り専用アクセス許可**<br/>&#x200B;管理者は、ユーザーにAdobe Analytics MCP サーバーへの読み取り専用アクセス権を付与できるようになりました。 新しい[!UICONTROL MCP読み取り専用アクセス &#x200B;]権限アイテムでは、プロジェクト、セグメント、計算指標を作成せずに、すべての読み取り専用ツールにアクセスできます。<p>既存の[!UICONTROL MCP アクセス &#x200B;]権限項目の名前が[!UICONTROL MCP フルアクセス &#x200B;]に変更されました。 この権限を持つユーザーは、コンポーネントの作成、変更、削除を行うツールを含む、すべてのツールにアクセスできます。</p><p>詳しくは、Adobe Analytics MCP サーバーのドキュメントの[権限の設定](https://developer.adobe.com/analytics-mcp/docs/guides/permissions)を参照してください。</p> | | 2026年10月6日（PT） |
| **ジャーニーキャンバス：パーセンテージの比較**<br/> ジャーニーを前の期間と比較する際に、新しい[!UICONTROL &#x200B; パーセンテージの比較] オプションを有効にして、各ノード、矢印、フォールアウトのパーセンテーションポイントの変化を表示できるようになりました。 これは、ノード間のリテンションやフォールアウトなどのレートを比較する場合に便利です。ジャーニーのユーザー数が日付範囲によって異なる場合でも、比較は正確に保たれます。<p>詳しくは、[ジャーニーキャンバスのビジュアライゼーションの設定](/help/analyze/analysis-workspace/visualizations/journey-canvas/configure-journey-canvas.md#configure-visualization-settings)の「パーセンテージの比較」を参照してください。</p> | | 2026年10月19日（PT） |
| **ビジュアライゼーションの簡潔な凡例ラベル**<br/> ビジュアライゼーションの凡例ラベルを短くできるようになりました。一目で見分けることができます。 [!UICONTROL 簡潔なラベル &#x200B;]設定では、すべてのラベルが共有する指標、セグメント、ディメンション項目、日付範囲名を削除することで、1つのラベルを他のラベルと区別する情報にインテリジェントに焦点を当てています。<p>簡潔なラベルを使用しない場合、すべての凡例ラベルは共有名を繰り返します。これにより、ホバーでのみ違いが表示される長いラベルが作成される場合があります。</p><p>簡潔なラベルはデフォルトでオフになっており、積み重ねバージョンを含むエリア、バー、コンボ、ドーナツ、ヒストグラム、水平バー、線、ベンのビジュアライゼーションで使用できます。</p><p>詳しくは、[簡潔ラベル &#x200B;](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md#concise-labels)を参照してください。</p> | | 2026年10月29日（PT） |
| **コンポーネントとプロジェクトの説明を自動的に生成する** <br/> ディメンション、指標、計算指標、セグメント、日付範囲の説明を自動的に生成できるようになりました。 これにより、Workspace ユーザーは、特に大規模なコンポーネントライブラリを持つ組織で、使用するコンポーネントを理解できます。 <p>1つのコンポーネントに対して説明を生成したり、同時に多くのコンポーネントに対して説明を生成したりできます。 詳しくは、[説明の自動生成](/help/analyze/analysis-workspace/components/add-component-descriptions.md#automatically-generate-descriptions)を参照してください。</p><p>また、[&#x200B; プロジェクトを保存](/help/analyze/analysis-workspace/build-workspace-project/save-projects.md)するとき、または[&#x200B; プロジェクト情報と設定](/help/analyze/analysis-workspace/build-workspace-project/create-projects.md#project-info-settings)からWorkspace プロジェクトの説明を生成することもできます。</p> | 2026年10月29日（PT） | 2026年11月18日（PT） |
| Data Warehouse レポートの&#x200B;**分類データの機能強化**<br/>&#x200B;分類データがData Warehouse レポートでより正確になりました。 これらの改善により、Data Warehouse レポートに次の違いが見られる場合があります。<ul><li>**以前に分類値を見た空白の値**：分類値が分類セットから削除されると、Data Warehouseに空白が正しく表示されるようになりました。 以前は、削除された分類値が後のレポートに表示され続ける可能性がありました。</li><li>**より完全な分類値**：以前は、Data Warehouseに表示された分類値は、複数の異なる分類値の1つだけでした。 Data Warehouseに各値が表示されるようになりました。</li><li>**分類値は、Analysis Workspaceで異なる方法で表される場合があります（非一般的）**: Data Warehouseでは、関連付けられたすべての分類値を表示できますが、Analysis Workspaceでは1つの値を表示できます。 その結果、Data WarehouseとAnalysis Workspaceの間で分類値が異なる場合があります。</li></ul><p>詳しくは、[Data Warehouseの分類ディメンション &#x200B;](/help/export/data-warehouse/component-support.md#classifications)を参照してください。</p> | 2026年10月14日（PT） | 「Generative AI tool deployment - internal study |
| **Data Warehouse セグメントのスペースの処理を改善**<br/> Analysis Workspaceとより密接に連携するために、Data Warehouseはセグメント値にスペースを保持するようになりました。 これには、値の先頭、中央、または末尾のスペースが含まれます。<p>以前、Data Warehouseは次のようにスペースを処理していました。</p><ul><li>セグメント値の先頭と末尾のスペースが削除されました。</li><li>単語の間のスペースは、「contains」演算子の区切り文字として扱われていたため、各単語は個別の値として評価されました。</li><li>スペースのみを含む値は、「contains」演算子では無視されました。</li></ul><p>この変更の結果、セグメントを使用する一部のData Warehouse レポートでは、異なる結果が返される場合があります。 セグメントでスペースを含む値を使用する場合は、これらのレポートが期待する結果を返すことを確認します。</p><p>詳しくは、「[&#x200B; セグメント値のスペース &#x200B;](/help/components/segmentation/seg-reference/seg-operators.md#spaces)」を参照してください。</p> | | 2027年1月4日（PT） |
| **Adobe Brand Visibilityとの統合**<br/> Adobe Adobe Brand Visibilityを組織のAdobe Analyticsデータと連携させて、AIを活用した発見が、web サイトの実際のエンゲージメントとビジネスの成果にどのように結びつくのかを測定できます。<p>（ドキュメントのリンクは以下を参照。）</p> | | TBD <br/> （当初は2026年10月に計画） |
| **CX Enterprise Coworker: Coworker ChatでのAdobe Analytics データの分析** <br/>Adobe CX Enterprise Coworker Chatでは、以前はAnalysis Workspaceでのみ可能だった高度なデータ分析を実行できるようになりました。 Coworker Chatは、Adobe Adobe Analyticsレポートスイートのデータにアクセスし、そのデータを検索して、自然言語プロンプトへの回答を得ることができます。<p>詳しくは、Adobe CX Enterprise Coworker ドキュメントの「[同僚チャットでデータを分析](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/data-insights/analytics-overview)」を参照してください。</p> | 2026年10月2日（PT） | 2026年10月29日（PT）<p>（当初は2026年9月25日に予定）</p> |
| **CX Enterprise Coworker: Adobe Analytics データの根本原因の分析**<br/> Coworker Chatでは、指標が変更されたことをレポートするだけでなく、Adobe Analytics レポートスイートで指標が変更された理由を調査できるようになりました。 「火曜日に売上が急増した理由」など、既知の期間における既知の指標の変化について質問すると、同僚のチャットは、変化に貢献したディメンションとセグメントを明らかにします。<p>詳しくは、Adobe CX Enterprise Coworker ドキュメントの[&#x200B; ビジネスパフォーマンスの概要](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/data-insights/business-performance/business-performance)を参照してください。</p> | 2026年10月13日（PT） | 2026年10月29日（PT） |
| **CX Enterprise Coworker: Analysis Workspaceでビジュアライゼーションを開く**<br/> Coworker ChatでAdobe Analytics データからビジュアライゼーションを作成する際に、新しいAnalysis Workspace プロジェクトで開いて、より詳細な分析と詳細な制御を行えるようになりました。 <p>詳しくは、Adobe CX Enterprise Coworker ドキュメントの「[Analysis Workspaceでビジュアライゼーションを開く](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/data-insights/analytics-chat#open-a-visualization-in-analysis-workspace)」を参照してください。</p> | 2026年10月13日（PT） | 2026年10月29日（PT） |
| **CX Enterprise Coworker: Customer Journey Analyticsへのプロジェクトの移行**<br/> Coworkerを使用して、Adobe Analytics プロジェクトとその関連コンポーネントをCustomer Journey Analyticsに移行できるようになりました。 Coworkerは、プロジェクト内のディメンションと指標がCustomer Journey Analytics データビューにマッピングされていることを検証し、マッピングされていないものをマッピングしてから、Customer Journey Analyticsでプロジェクトを再作成します。 [!UICONTROL &#x200B; コンポーネント移行]権限を持つユーザーは、管理者でない場合でも、共同作業者とプロジェクトを移行できます。 <p>以前は、Adobe Analytics ユーザーインターフェイスまたはAdobe Analytics 2.0 APIでのみプロジェクトを移行できました。</p><p>詳しくは、Adobe CX Enterprise Coworker ドキュメントの「[Adobe Analytics プロジェクトをCustomer Journey AnalyticsにCoworker](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/use-cases/data-insights/intelligent-implementation-and-administration/migrate-projects-aa-cja)と共に移行する」を参照してください。</p> | 2026年10月26日（PT） | 2026年10月29日（PT） |

### Adobe Analytics の修正点

<!--This is currently through Dec 11 @3:24pm-->

**Activity Map**: AN-510096、AN-503091、AN-496222、AN-493863、AN-494351
**Analysis Workspace**: AN-512027, AN-506723, AN-509075, AN-509084, AN-506166, AN-503554, AN-504059, AN-504714, AN-503131, AN-503120, AN-497754, AN-496202, AN-496176, AN-499785, AN-492837, AN-493675, AN-514215, AN-514246, AN-514354, AN-468343, AN-454991 468242 467910 510057, AN – 動詞，AN – 動詞
**分類**: AN-512607, AN-506741, AN-508162, AN-507906, AN-507909, AN-508517, AN-506222, AN-500535, AN-504169, AN-504585, AN-503092, AN-502917, AN-501788, AN-501783, AN-503575, AN-503860, AN-503165, AN-500962, AN-498807, AN-496198, AN-495622, AN-495205 495819 495341 499745 496967 490948 493498 498821 498768 498556 510527 509709 506799 512661 498926 496836 467069 466014 493538 406222 349920 510479 514768 504243 512641 514649 496741 406130, AN-, AN-O AN-⌥, AN-⌥, AN-⌥, AN-⌥, AN-⌥, AN-⌥, AN-⌥, AN-⌥, AN-, AN-⌥, AN-, AN-, AN-⌥, AN-⌥, AN-⌥, AN-⌥, AN-, AN-⌥, AN-, AN-⌥, AN-⌥, AN-⌥, AN-
**データフィードとData Warehouse**: AN-518742, AN-512188, AN-509486, AN-506156, AN-507875, AN-508572, AN-503189, AN-504152, AN-504273, AN-494765, AN-511676, AN-514109, AN-510039, AN-517925, AN-514104, AN-514133, AN-435001, AN-438439, AN-441914, AN-512233, AN-504171 502897 503551, AN-, AN-
**移行**: AN-504339、AN-505417
**書き出し**: AN-505906、AN-502102、AN-497063
**Report Builder**: AN-507040、AN-503623、AN-498671、AN-496203、AN-495591、AN-499565、AN-499494、AN-502100、AN-513348、AN-452887、AN-441864、AN-377504
**レポート**: AN-497784、AN-502251、AN-498998、AN-493268、AN-494748、AN-451383、AN-519210
**レポートスイート**: AN-512625、AN-506697、AN-495181、AN-499750、AN-510645、AN-502121、AN-466966
**スケジュール済みレポート**: AN-512029、AN-498635、AN-494373、AN-493900
**セグメント化**: AN-501768、AN-504667、AN-510436、AN-510285、AN-513289、AN-458284、AN-463078
**その他**: AN-511521, AN-508173, AN-508526, AN-510535, AN-504260, AN-502125, AN-501895, AN-504002, AN-498558, AN-497014, AN-495628, AN-499726, AN-499399, AN-510733

### Adobe Analytics 管理者向けの重要な注意事項 {#admin}

| 通知 | 追加日付または更新日付 | 説明 |
| --- | --- | --- |
| **データフィードのDMA データに対する今後の変更** | 2026年12月15日（PT） | Nielsenは、データフィードに関する指定市場地域（DMA）データのライセンス条件を更新しました。 2027年3月31日（PT）以降、データフィードの`geo_dma`列と`m_geo_dma`列は、Nielsenと直接ライセンス契約を結んでいる組織にのみ入力されます。 **&#x200B;**&#x200B;その他のすべての組織では、既存のフィード設定が引き続き機能するように、これらの列はデータフィードに残りますが、新しく配信されたファイルに空の文字列（`""`）が含まれています。<p>この変更は、Analysis Workspace、Data Warehouse、スケジュール済みレポートのDMA データには影響しません。 2027年3月31日より前に配信されたデータフィードのファイルは変更されません。</p><p>お客様の組織がデータフィードのDMA データに依存している場合は、中断を避けるために、2027年3月31日（PT）より前にNielsenのライセンスプロセスを開始してください。</p><p>Nielsen ライセンスを取得した後に組織のDMA データを有効にする方法など、詳細については、「[&#x200B; データフィードのDMA データ &#x200B;](/help/export/analytics-data-feed/c-df-contents/dma-data.md)」を参照してください。</p> |

### 提供終了（EOL）に関する注意事項 {#eol}

| EOL 対象の製品または機能 | 追加日付または更新日付 | 説明 |
| --- | --- | --- |
| **レガシー Report Builder** | 2025年6月18日（PT） | 従来のReport Builder アドインは、2026年6月に廃止されました。 すべてのユーザーは、従来のワークブックから[新しい Report Builder](/help/analyze/report-builder/rb-overview.md) へのアップグレードを開始する必要があります。 新しい Report Builder は、Adobe Analytics と Customer Journey Analytics の両方のお客様が利用できます。 [ほぼ同等の機能パリティ](/help/analyze/report-builder/convert-workbooks.md#unsupported)に加えて、多くの新しい便利な機能を利用でき、UI が強化されています。 アップグレードプロセスを容易にするために、新しい Report Builder には、ワークブックの簡単なコンバージョン機能が含まれています。 新しい Report Builder は、Microsoft Store を通じてアドインとしてのみ使用できます。 多くの組織では、ユーザーにアドインを提供できるようにするために、内部の承認プロセスが必要です。 このプロセスに時間を割いて、今すぐ組織との連携を開始し、EOL までにワークブックをアップグレードできるように十分な時間を確保してください。 |
| **Adobe Analytics API（バージョン 1.4）** | 2024年7月17日（PT） | **2026**&#x200B;年8月31日（PT）に、次のAnalytics Legacy API サービスが提供終了し、シャットダウンされました。これらのサービスを使用して構築された統合は機能しなくなります。<ul><li>Adobe Analytics API（バージョン 1.4）</li><li>Adobe Analytics WSSE 認証</li></ul><p>Adobe Analytics API（バージョン 1.4）を使用する統合は [Adobe Analytics 2.0 API](https://developer.adobe.com/analytics-apis/docs/2.0/) に移行する必要があり、WSSE 統合は [Adobe Developer Console](https://developer.adobe.com/console) の OAuth ベースの認証プロトコルに移行する必要があります。</p><p>よくある質問への回答と詳細なガイダンスについては、[Adobe Analytics 1.4 API EOL FAQ](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol/) を参照してください。</p> |

## AppMeasurement

AppMeasurement リリースの最新のアップデートについて詳しくは、[AppMeasurement リリースノート](https://github.com/adobe/appmeasurement/releases)を参照してください。

## 延期された機能

| 機能と説明 | [ロールアウト開始](releases.md) | [一般公開](releases.md) |
| -----------|-----------|-----------|
| **ストリーミングメディアサービス：スケジュールデータのサポート** <br/>過去のライブストリーミングメディアコンテンツのスケジュールされたデータをアップロードして、閲覧者数をより簡単かつ正確に追跡できるようになりました。<p>以下は、スケジュールデータのアップロードでサポートされるライブコンテンツの例です。</p><ul><li>FAST（広告付き無料テレビ）プラットフォーム</li><li>ローカルストリーム</li><li>ライブスポーツ</li></ul><p>スケジュールデータをアップロードすると、アップロードファイルで指定した時間帯に放送された個々の番組の閲覧者数データを追跡できます。 特定のトピックやプログラムセグメントの閲覧者数データを収集することもできます。</p><p>これらの機能は、ストリーミングメディアコレクションの実装方法に関係なく使用できます。</p><p>以前は、ライブコンテンツを分析する際に、特定のセッションを特定のプログラムに正確に紐付けることが難しく、特定のセッションを個々のトピックやプログラムセグメントに紐付けることはできませんでした。</p><p>詳しくは、「[&#x200B; ライブコンテンツを追跡するためのスケジュールデータのアップロード &#x200B;](https://experienceleague.adobe.com/ja/docs/media-analytics/using/media-use-cases/track-schedule-data)」を参照してください。</p> | 2025年10月29日（PT） | 未定<p>（当初は2025年10月29日に予定）</p> |


>[!MORELIKETHIS]
>
>* [2026年の以前のリリースノート &#x200B;](/help/release-notes/2026.md)
>* [Customer Journey Analytics リリースノート](https://experienceleague.adobe.com/docs/analytics-platform/using/releases/latest.html?lang=ja)
>* [ストリーミングメディアサービスのリリースノート](https://experienceleague.adobe.com/ja/docs/media-analytics/using/release-notes/release-notes)
>* [Adobe CX Enterprise 製品](https://business.adobe.com/jp/products/adobe-experience-cloud-products.html)の最新のリリース更新

