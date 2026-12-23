# PowerPlatform-PowerApps-PowerAutomate-Dataverse-UnboundAction-ShareAndAssign

Dataverse アクション（バインドされていないアクション）を Power Automate クラウドフローから呼び出して、レコードの共有／レコードの割り当てを行う

---

<br><br><br><br>

## ソリューション

| ファイル | 内容 |
| :--- | :--- |
| `Solutions/ShareAssign_1_1_0_0.zip` | 現在のバージョン。`Solutions/src/` はこの zip を `pac solution unpack` で展開したもの |
| `Solutions/ShareAssign_1_0_0_0.zip` | 以前のバージョン |

### 取り込み

1. `ShareAssign_1_1_0_0.zip` を取り込みます。取り込みの途中で、Dataverse と Office 365 Outlook の接続を選びます。
2. 環境変数 `ShareAssign 管理者のメール` (`ya_shareassign_adminmail`) に、フローが失敗したときに知らせる宛先を入れます。`-` のままなら通知しません。
3. アプリを使う人に、`Topic` と `共有の記録` を読み書きできるセキュリティロールを付けます。共有する人には `Topic` の共有の権限、割り当てる人には割り当ての権限も必要です。

### フロー

どのフローも、対象の `Topic` の ID とユーザーの ID を入力で受け取ります。見つからない ID のときは、何も変えずに終わります。

| フロー | 動作 |
| :--- | :--- |
| レコードの共有（GrantAccess） | 行を共有します。渡す権限は読み取りだけで、`編集を許可する` と `共有を許可する` を「はい」にしたときだけ権限を加えます。すでにこのフローで共有した相手なら、`ModifyAccess` で権限を置き換えます |
| レコードの共有の取り消し（RevokeAccess） | 共有を取り消します |
| レコードの割り当て（Update） | 行の所有者を変えます |

- Dataverse の操作は、フローの所有者ではなく、実行した人の権限で行います。自分が共有できない行を、フローを使って共有することはできません。
- 途中で失敗すると、環境変数の宛先に、実行の詳細へのリンクを付けたメールを送ります。見つからない ID で終わったときは送りません。

### アプリ

キャンバスアプリ `Topics` で、`Topic`、共有先、渡す権限を選んで `[共有する]` を押すと、確認の後に共有します。`[取り消す]` で共有を取り消します。どちらも、上のフローを呼び出し、成功か失敗かを画面の上に表示します。

共有の一覧には、テーブル `共有の記録` の行が出ます。この行は、フローが共有と取り消しのたびに書き換えます。Dataverse の標準の画面など、ほかの方法で行った共有と取り消しは、一覧に反映されません。

> [!NOTE]
> バージョン 1.0.0.0 のアプリは、`Environment.GrantAccess` を式から直接呼び出していました。2026 年 12 月に試したところ、この式は `grantee.Principal` のエラーで失敗しました。アプリが持つアクションの定義では、`PrincipalAccess` の項目が `AccessMask` だけで、共有先を表す `Principal` がありません。このため、1.1.0.0 ではフローから呼び出します。

---

<br><br><br><br>

## GrantAccess unbound action

<br><br><br>

### Target

```plaintext
# 接頭辞_論理名の複数形(共有するレコードのGUID)
pre_tablenames(GUID)

例:
ya_applications(11111111-1111-1111-1111-111111111111)
```

<br><br><br>

### PrincipalAccess

次の例は、指定できる権限をすべて並べたものです。実際には、必要な権限だけを指定します。

```json
{
  "AccessMask": "ReadAccess,WriteAccess,AppendAccess,AppendToAccess,CreateAccess,DeleteAccess,ShareAccess,AssignAccess",
  "Principal": {
    "@{string('@odata.type')}": "Microsoft.Dynamics.CRM.systemuser",
    "systemuserid": "<Systemuser GUID>"
  }
}
```

<br><br>

#### [AccessRights Enum (Microsoft.Crm.Sdk.Messages)](https://learn.microsoft.com/en-us/dotnet/api/microsoft.crm.sdk.messages.accessrights?view=dataverse-sdk-latest)

| Name           | Value  | Description                                                                        |
|----------------|--------|------------------------------------------------------------------------------------|
| None           | 0      | No access. Value = 0x00.                                                           |
| ReadAccess     | 1      | The right to read the specified type of record. Value = 0x01.                      |
| WriteAccess    | 2      | The right to update the specified record. Value = 0x02.                            |
| AppendAccess   | 4      | The right to append the specified record to another object. Value = 0x04.          |
| AppendToAccess | 16     | The right to append another record to the specified object. Value = 0x10.          |
| CreateAccess   | 32     | The right to create a record. Value = 0x20.                                        |
| DeleteAccess   | 65536  | The right to delete the specified record. Value = 0x10000.                         |
| ShareAccess    | 262144 | The right to share the specified record. Value = 0x40000.                          |
| AssignAccess   | 524288 | The right to assign the specified record to another user or team. Value = 0x80000. |

<br><br>

#### [アクセス権間の依存関係](https://learn.microsoft.com/ja-jp/power-apps/developer/data-platform/security-access-rights#dependencies-between-access-rights)

| 操作                                           | 必要なアクセス権                                                                                                                                                                    |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| レコードを作成して、そのレコードの所有者になる | CREATE、READ                                                                                                                                                                        |
| レコードの共有                                 | SHARE。 共有操作を実行するユーザーにはこのアクセス権が必要です。 <br> READ。 共有操作を実行するユーザーにはこのアクセス権が必要です。レコードが共有されているユーザーにも必要です。 |
| レコードの割り当て                             | ASSIGN、WRITE、READ                                                                                                                                                                 |
| レコードを追加する                             | WRITE、READ、APPENDTO                                                                                                                                                               |
| レコードを追加する                             | WRITE、READ、APPEND                                                                                                                                                                 |

<br><br><br>

---

Copyright (c) 2025 YA-androidapp(https://github.com/yzkn) All rights reserved.
