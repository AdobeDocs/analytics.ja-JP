---
description: Analysis Workspaceで貢献度分析レポートを実行する方法について説明します。
title: 貢献度分析の実行
role: User, Admin
exl-id: 20d1ba8d-3e4e-4702-ae28-5eb6bf00847b
feature: Anomaly Detection
TQID: 'https://experienceleague.adobe.com/gRnQxBkxEqtDdZ-zbgeg4Oe0MweTmqKwtThl3NYPpgs'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: c153fd90-23e1-4614-81d3-3cc7571227f7
    internal-label: Analysis Workspace
  - id: f73667dc-d296-4875-8975-ac3fdc3adc42
    internal-label: Dashboards
  - id: b3f03848-ae12-48b2-8aab-cad18567eb32
    internal-label: Metrics
subfeature_v2:
  - id: b0a1f9d5-5795-42a3-a6d0-bd0e2748fd06
    internal-label: Components
  - id: dcae653e-62c6-4cc8-84e6-ee110b848296
    internal-label: Visualizations
  - id: e38cbddc-1633-4cd5-bed5-9f289f2a6029
    internal-label: Panels
  - id: c67272a6-888e-425e-9e97-a87304637eed
    internal-label: Anomaly Detection
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 9a50beeb0aa51cf9f4baf212566947c14029ce8e
workflow-type: tm+mt
source-wordcount: '554'
ht-degree: 9%
---
# 貢献度分析の実行

[貢献度分析](/help/analyze/analysis-workspace/c-anomaly-detection/anomaly-detection.md#contribution-analysis) は、Adobe Analytics で異常値と見なされた結果に貢献した要因を発見するために設計された、集中的な機械学習プロセスです。 目的は、ユーザーが焦点となる領域や追加の分析の機会を、通常よりもはるかに迅速に見つけられるよう支援することです。

>[!NOTE]
>
>貢献度分析は、日次の精度を持つデータに対してのみサポートされます。

貢献度分析を実行する手順は次のとおりです。

1. プロジェクトで貢献度分析を呼び出します。

   ![貢献度分析の実行](assets/run-contribution-analysis.png)

   1. 行のビジュアライゼーションで、1日当たりの精度を持つフリーフォームテーブルに基づいて、異常データポイントを選択します。 ポップアップから、**[!UICONTROL 分析]**&#x200B;を選択します。
   1. 1日当たりの詳細を含むフリーフォームテーブルで、任意の行のコンテキストメニューから「**[!UICONTROL 貢献度分析を実行]**」を選択します。 異常が表示されない行に対して分析を実行することもできます。
   1. 毎日の粒度を持つフリーフォームテーブルで、異常を示す行に：
      1. インジケーター◥をSelectします。
      1. ![&#x200B; アラート &#x200B;](/help/assets/icons/Alert.svg) **[!UICONTROL 異常値が検出されました]** ダイアログから、「**[!UICONTROL 貢献度分析を開く]**」を選択します。



1. （オプション）分析の範囲を[&#x200B; ディメンションを除く](#exclude-dimensions)で絞り込むことができます（したがって、速度を上げることができます）。

   ![貢献度分析からディメンションを除外](assets/excluding-dimensions.png)

1. Select **[!UICONTROL 貢献度分析を実行]**。

1. 貢献度分析が処理されるまでお待ちください。 レポートスイートのサイズやディメンションの数によっては、処理に膨大な時間がかかることがあります。 貢献度分析では、ディメンションごとに上位5万件の項目について分析を実行します。 残りの[貢献度分析トークン &#x200B;](anomaly-detection.md#contribution-analysis-tokens)の数についても通知されます。

   ![貢献度分析を実行中](assets/contribution-analysis-executing.png)

1. Analysis Workspaceは、このプロジェクト内で新しい&#x200B;**[!UICONTROL 貢献度分析]** パネルを直接読み込みます。

   ![貢献度分析パネル &#x200B;](assets/contribution-analysis.png)

   * [要約番号](/help/analyze/analysis-workspace/visualizations/summary-number-change.md)のビジュアライゼーション。
   * 月別トレンドの[行](/help/analyze/analysis-workspace/visualizations/line.md) ビジュアライゼーション。
   * この異常値に貢献する上位アイテムを表示する&#x200B;**[!UICONTROL 上位アイテム]** [&#x200B; フリーフォームテーブル &#x200B;](/help/analyze/analysis-workspace/visualizations/freeform-table/freeform-table.md)は、[貢献度スコア &#x200B;](/help/analyze/analysis-workspace/c-anomaly-detection/anomaly-detection.md#contribution-analysis)でソートされています。 追加の列には、問題の指標と、コンテキストを提供する&#x200B;**[!UICONTROL ユニーク訪問者]**&#x200B;指標が表示されます。

   * **[!UICONTROL 生成セグメント （上位アイテムクラスター）]** [&#x200B; フリーフォームテーブル &#x200B;](/help/analyze/analysis-workspace/visualizations/freeform-table/freeform-table.md)は、貢献度スコア、異常値の発生、異常指標に貢献する全体的な割合に基づいて、上位アイテムの関連付けを識別します。 この関連付けは、オーディエンスセグメント（貢献度セグメント 1、貢献度セグメント 2など）としてキャプチャされます。 Select ![情報](/help/assets/icons/Info.svg)を使用して、セグメントが構成されている上位アイテムを含む、セグメントの定義を表示します。


1. 貢献度分析はAnalysis Workspaceの一部となったため、フリーフォームのテーブルコンテキストメニューから様々な機能を利用して、分析をさらに有意義なものにすることができます。

   * [各ディメンション項目を別のディメンションごとに分類](/help/analyze/analysis-workspace/components/dimensions/t-breakdown-fa.md)
   * [1つ以上の行をトレンドにしています](/help/analyze/analysis-workspace/home.md#section_34930C967C104C2B9092BA8DCF2BF81A)
   * [新しいビジュアライゼーションを追加](/help/analyze/analysis-workspace/visualizations/freeform-analysis-visualizations.md)
   * [&#x200B; アラートの作成](/help/components/alerts/alerts-overview.md)
   * [セグメントの作成または比較：](/help/analyze/analysis-workspace/c-panels/c-segment-comparison/segment-comparison.md)

>[!NOTE]
>
>分析された異常値は、貢献度分析内の青い点と、それにリンクされたインテリジェントアラートプロジェクトで強調表示されます。 このハイライトは、分析中の異常をより明確に示します。


## ディメンションを除外

貢献度分析からいくつかのディメンションを除外することができます。 例えば、ブラウザーやハードウェア関連のディメンションは気にせず、それらを削除して分析を高速化する必要があります。

除外されたディメンションを管理するには、次の手順に従います。

* 不要なディメンションを&#x200B;**[!UICONTROL 除外ディメンション]** パネルにドラッグし、**[!UICONTROL デフォルトとして設定]**&#x200B;をクリックしてリストを保存します。

* Select **[!UICONTROL すべてを消去]**&#x200B;して最初からやり直してください。

* Select ![&#x200B; ディメンション &#x200B;](/help/assets/icons/Dimensions.svg)でコンテキストメニューを表示し、![CrossSize400](/help/assets/icons/CrossSize400.svg)を使用して、選択した除外ディメンションをリストから削除します。

  ![](assets/excluded-dimensions-list.png)

除外するディメンションを変更したら、**[!UICONTROL 貢献度分析を実行]**&#x200B;をもう一度選択します。

