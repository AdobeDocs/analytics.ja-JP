---
description: 従来の Analytics ユーザー管理システムから Admin Console へユーザーを移行します。
title: Adobe ID 用 Analytics ユーザーアカウントの移行
feature: Admin Tools
exl-id: 198367a1-8156-4cc3-af8a-d92c61699eda
role: Admin
TQID: https://experienceleague.adobe.com/bD-qiEI3KbDBNe4aO01-MqzjoZ-OMcGAnd9vnMTBmZs
product_v2:
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
feature_v2:
  - id: ff9b434a-2221-4df7-81d1-5bcbf5f80bce
    internal-label: Admin Tools
subfeature_v2:
  - id: d124af73-4061-4b84-9063-ae2b60f2c1f3
    internal-label: User management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: c2ae876122715b4fa6367326dc23479dd9648021
workflow-type: tm+mt
source-wordcount: '405'
ht-degree: 75%
---
# Analytics ユーザーアカウントの Adobe ID への移行

従来の Analytics ユーザー管理システムから Admin Console へユーザーを移行します。

>[!NOTE]
>
>CX Enterpriseにログインしていない管理者がUser ID Migration Toolにアクセスしようとすると、CX Enterprise ログインページにリダイレクトされます。

1. **[!UICONTROL Analytics]**／**[!UICONTROL 管理者]**／**[!UICONTROL ユーザー ID の移行]**&#x200B;に移動します。

   ![](/help/admin/tools/user-management/user-migration/assets/migration-progress.png)

   ユーザー ID の移行ページには、*移行の進行状況*&#x200B;および&#x200B;*ユーザー情報*&#x200B;の 2 つのセクションがあります。

## 移行の進行状況

<table id="table_F9F1CFF762C745E198CB075A02BA2DDA"> 
   <thead> 
   <tr> 
      <th colname="col1" class="entry"> フェーズ </th> 
      <th colname="col2" class="entry"> 説明 </th> 
   </tr>
   </thead>
   <tbody> 
   <tr> 
      <td colname="col1"> <p>移行完了 </p> </td> 
      <td colname="col2"> <p>ユーザーは招待を受け入れました。 </p> </td> 
   </tr> 
   <tr> 
      <td colname="col1"> <p>無効なレガシーログイン </p> </td> 
      <td colname="col2"> <p>会社IDを使用した従来のログインは無効になっています。 Adobe IDまたはEnterprise IDを使用して、CX Enterpriseにアクセスできるようになりました。 すべてのユーザーがこのフェーズに達すると、移行が完了します。 </p> <p>移行時には、従来のログインは無効になります。 ユーザーは <span class="filepath"> experiencecloud.adobe.com</span> にリダイレクトされ、Adobe IDまたは Enterprise ID を使用してログインする必要があります。 </p> </td> 
   </tr> 
   </tbody> 
   </table>

## ユーザー情報

ユーザー情報は、組織内のユーザーをドメイン名で区切って示します。

<table id="table_3822E27AF81E4A188562FEB5131548A5"> 
<thead> 
<tr> 
   <th colname="col1" class="entry"> 要素 </th> 
   <th colname="col2" class="entry"> 説明 </th> 
</tr>
</thead>
<tbody> 
<tr> 
   <td colname="col1"> <p>ドメイン </p> </td> 
   <td colname="col2"> <p>ドメインは、現在のAnalytics ユーザーベースのメール IDに固有です。 複数の組織が 1 つのドメインの所有権を申請することはできません。また、ドメインの所有権を申請できるのはシステム管理者のみです。 詳しくは、<a href="https://helpx.adobe.com/jp/enterprise/help/request-access-to-claimed-domain.html">所有権を申請したドメインへのアクセスをリクエストする</a>を参照してください。 </p> </td> 
</tr> 
<tr> 
   <td colname="col1"> <p>所有権を申請したドメイン </p> </td> 
   <td colname="col2"> <p>ユーザーを Enterprise または Federated ID として移行する場合はシステム管理者であり、かつ、ユーザーを移行する前に Adobe Admin Console から利用可能なドメインの所有権を申請する必要があります。 詳しくは<a href="https://helpx.adobe.com/jp/enterprise/help/identity.html">こちら</a>。 </p> <p>Enterprise または Federated ID 用のドメインの所有権を申請しない場合は、この手順をスキップして、ユーザーを Adobe ID として移行します。 ID タイプについて詳しくは、<a href="https://helpx.adobe.com/jp/enterprise/help/identity.html">こちら</a>を参照してください。 </p> </td> 
</tr> 
</tbody> 
</table>

1. 移行するユーザー ID を含むドメインを探し、「**[!UICONTROL 移行が必要]**」の下で「**[!UICONTROL ユーザーを選択]**」をクリックします。
1. [!DNL Users] ページで、移行するユーザーを選択し、「**[!UICONTROL 移行]**」をクリックします。

   「**[!UICONTROL 移行]**」をクリックすると、ユーザーに招待が送信されます（移行開始）。ユーザーは招待を受け入れる必要があります。 このアクションにより、ユーザー ID が「移行完了」に変わります。 その後、`[!DNL my.omniture.com].` への従来のアクセスをオフにすることができます。

   ![](/help/admin/tools/user-management/user-migration/assets/user-info.png)

1. ユーザーを移行する ID タイプを Adobe ID または Enterprise ID として指定します。

   ユーザー移行後、「移行ステータス」列のステータスが「*`Not Initiated`*」から「*`Migrated`*」に変わります。

   「*`Failed`*」が表示された場合は、アイコンの上にマウスポインターを合わせると、移行失敗の理由に関する説明が表示されます。
