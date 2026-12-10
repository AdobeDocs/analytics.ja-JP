---
title: 様々なボット除外方法の比較
description: ボットを除外する様々な方法を比較できます。
exl-id: c54ba98a-b396-479e-bfe8-dc6211b26f61
role: Admin
feature: Bot Removal
TQID: 'https://experienceleague.adobe.com/lbb7D0NNvtqw-65JRgT-K7I1k0lBw2ekfcoOTAmbQi0'
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
  - id: b069d60e-95f3-44d6-95a8-ddc862a4bc38
    internal-label: Reports
subfeature_v2:
  - id: ec140990-1570-4311-94d4-2d6b38511bbe
    internal-label: Bot removal
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 3212b6e570278c2c9143306303cf9e949bc2fd52
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 39%
---
# 様々なボット除外方法の比較

次の表は、ボットを除外する方法と、ボット同士の比較方法を示しています。

| メソッド | ボットルール | IP アドレスで除外 | 顧客属性 | セグメント化 | サードパーティのスコアリング + セグメント化 | Edge Network bot score + Segmentation | 実行時にボットのサーバーコールを抑制する | カスタム DB VISTA ルール |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **データの除外方法の説明** | ユーザーエージェント、IP アドレス、またはIP アドレス範囲に基づいて除外 | IP アドレス | ECIDをボットとして識別する顧客属性のフラグ | ボットの動作に基づいて既知のボットを識別するAnalytics セグメントの条件 | [Perimeter X](https://www.perimeterx.com)または[Akamai Bot Manager](https://www.akamai.com/jp/ja/products/security/bot-manager.jsp)などのサードパーティは、各ページビューにボットになる可能性に関するスコアを割り当てます。 スコアが Analytics に送信され、スコアに基づき、セグメントを使用してデータをフィルタリングすることができます。 | データストリームボット検出は、Edge Networkを介して送信される各イベントにボットスコアを追加します。 処理ルールはスコアをeVarにコピーし、セグメントを使用してスコアに基づいてデータをフィルタリングできます。 [Edge Network ボットスコアの使用](/help/admin/tools/manage-rs/edit-settings/general/bot-removal/bot-removal.md#edge-bot-score)を参照してください。 | クライアントサイドのロジックにより、Analytics サーバーコールがボットに対して実行されなくなります。 | VISTA ルールは、特定の条件を満たすボットから別のレポートスイートにトラフィックを移動します。 |
| **ボット名はレポートに使用できますか？** | はい | いいえ | いいえ | いいえ | いいえ | はい、ボット名もeVarにマッピングする場合 | いいえ | はい |
| **ボットが訪問しているページを確認できますか？** | はい | いいえ | いいえ | いいえ | はい | はい | いいえ | はい |
| **ボットのサーバー呼び出しコストが発生しますか？** | はい | はい | はい | はい | はい | はい | いいえ | はい |
| **データフィードでボットデータを利用できますか？** | いいえ | いいえ | はい | いいえ | はい | はい | いいえ | はい |
| **実際のサーバーコールと同じようにボットトラフィックをレポートできますか？** | いいえ | いいえ | はい | はい | はい | はい | いいえ | いいえ |
| **データセットからデータをさかのぼって削除できますか？** | いいえ | いいえ | はい、宣言されたIDが実装されると | ○ | はい、スコアが実装されたら削除できます | はい、スコアがeVarにマッピングされると | いいえ | いいえ |
| **条件の「ユニーク数」制限の対象になりますか？** | いいえ | いいえ | いいえ | はい | いいえ | いいえ | いいえ | いいえ |
| **追加費用の対象になりますか？** | いいえ | いいえ | 分析SKUによって異なります | いいえ | はい | いいえ | いいえ | はい – VISTA ルールの実装と保守にかかるコスト |
