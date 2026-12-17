---
title: データフィードのDMA データ
description: データフィード内のNielsen DMA データに対する今後の変更と、組織がNielsenのライセンスを持っている場合にDMA データを引き続き受け取る方法について説明します。
feature: Data Feeds
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: b8734a57-d5fb-44a8-8ee1-65225cecaeae
    internal-label: Data configuration and collection
subfeature_v2:
  - id: ede9f3ba-4ee4-4497-9d8e-e9da5848bda0
    internal-label: Data feeds
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b7bde4b2df8a34316d8c55ed2a42f8c3fdbeec89
workflow-type: tm+mt
source-wordcount: '442'
ht-degree: 1%
---
# データフィードのDMA データ

Nielsenは、データフィードに関する指定市場地域（DMA）データのライセンス条件を更新しました。 **2027年3月31日**&#x200B;以降、データフィード内のイベントレベル DMA データは、組織がNielsenと直接ライセンス契約を結んでいる場合にのみ入力されます。 この変化はビジネスプロセスに影響を与える可能性があります。

>[!IMPORTANT]
>
>既存のデータパイプラインの変更には、計画が必要な場合があります。 DMA データに対するダウンストリームの依存関係を検証し、必要に応じて、2027年3月31日（PT）までにNielsenのライセンスプロセスを完了して、データの混乱を回避します。 [&#x200B; データフィードでDMA データを受信し続ける](#keep-receiving-dma-data)を参照してください。

## 現状 {#changing}

2027年3月31日以降、次のデータフィード列は、Nielsenと直接ライセンス契約を結んでいる組織にのみ入力されます。

* `geo_dma`
* `m_geo_dma`

直接ライセンス契約を結んでいない組織では、既存のフィード設定とスキーマが引き続き機能するように、これらの列はデータフィードに残ります。 ただし、新しく配信されたデータフィードファイルでは、これらの列にはDMA値ではなく空の文字列（`""`）が含まれます。

## 何が変更されているのか {#not-changing}

* Analysis Workspace、Data Warehouseおよびスケジュール済みレポートの&#x200B;**DMA データ：**&#x200B;これらのツールのDMA データは影響を受けません。 Nielsenを引き続き使用するために、追加のライセンスは必要ありません。
* **以前に配信されたデータフィードファイル：** 2027年3月31日より前に配信されたデータフィードファイルには、引き続きDMA値が含まれます。 配信後にファイルが変更されることはありません。

## データフィードでDMA データを受信し続ける {#keep-receiving-dma-data}

組織がデータフィードにDMA データを必要とするかどうかを判断し、必要な場合は、2027年3月31日以降もDMA データを受信し続けるには、次の手順を実行します。

### 手順1:DMA データを使用するかどうかを決定する

組織でデータフィードを使用する方法を確認し、ダウンストリームプロセスまたはクエリが`geo_dma`列または`m_geo_dma`列に依存しているかどうかを判断します。

* DMA データを使用している場合は、[手順2](#obtain-license)に進みます。
* DMA データが必要ない場合は、これらの列が空の場合にデータフィードが正しく機能することを確認してください。

### 手順2:Nielsenからライセンスを取得する {#obtain-license}

ユースケースのDMA データのライセンスについて詳しくは、Nielsen担当者にお問い合わせいただくか、[nielsendma@nielsen.com](mailto:nielsendma@nielsen.com)までお問い合わせください。

サービスの中断を回避するために、2027年3月31日（PT）よりかなり前にこのプロセスを開始します。

### 手順3:AdobeでNielsen ライセンスを確認する

Nielsenとの契約が完了したら、[&#x200B; カスタマーケアにお問い合わせください](https://experienceleague.adobe.com/ja?support-solution=Analytics#support)。 次に、Adobeを使用して、組織のDMA データを有効にします。

DMA データを有効にすると、新しく配信されたデータフィードファイルに`geo_dma`列と`m_geo_dma`列が引き続き入力されます。

この変更が実装にどのような影響を与えるか質問がある場合は、Adobeのアカウントチームにお問い合わせください。
