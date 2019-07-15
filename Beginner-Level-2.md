# 演習問題

## 初級 Lv. 1

データベースを操作する Apex クラスを書いてみましょう。Trailhead と同じ内容なので、ついでにバッジも獲得できます。

### 問題

次の要件を満たす Apex クラスを作成しましょう。

- クラス名: OlderAccountsUtility
  - 修飾子: public
    - メソッド名: updateOlderAccounts
      - 修飾子: public static
      - 戻り値の型: void
      - 作成日が最も古い 5 件の取引先(Account) レコードを抽出する。
      - ループ文で 1 件ずつ取り出し、説明(Description) 項目の値を "Heritage Account" とする。
      - レコードを更新する。

書いたコードの動作を確認しましょう。

- Developer Console の上のメニューの「Debug」 > 「Open Execute Anonymous Window」をクリックする。
- 次のコードを書く。

  ```java
  OlderAccountsUtility.updateOlderAccounts();
  ```

- 「Open Log」をチェックし、「Execute」をクリックする。
- 「Query Editor」をクリックする。
- 次の SOQL を書く。

  ```sql
  SELECT Name, Description FROM Account ORDER BY CreatedDate ASC LIMIT 5
  ```

- 「Execute」をクリックする。
- 説明(Description) 項目の値がすべて "Heritage Account" になっていることを確認する。

### 解答

#### コード

> [OlderAccountsUtility.cls](https://github.com/takahitomiyamoto/apex-basic/blob/master/force-app/main/default/classes/OlderAccountsUtility.cls)

#### SOQL 実行結果

> | Name                                | Description      |
> | :---------------------------------- | :--------------- |
> | Edge Communications                 | Heritage Account |
> | Burlington Textiles Corp of America | Heritage Account |
> | Pyramid Construction Inc.           | Heritage Account |
> | Dickenson plc                       | Heritage Account |
> | Grand Hotels & Resorts Ltd          | Heritage Account |

### 対象の Trailhead

> [クイックスタート: Apex](https://trailhead.salesforce.com/ja/content/learn/projects/quickstart-apex)

---

## 初級 Lv. 2

### 問題

### 解答

#### コード

- []()

#### SOQL 実行結果

### 対象の Trailhead

- []()

---

<--
[前に戻る](https://github.com/takahitomiyamoto/apex-basic/wiki/Beginner-Level-1)
|
[次に進む](https://github.com/takahitomiyamoto/apex-basic/wiki/Next-Step)
-->

---

_... 以下、現在工事中です。お楽しみに。 ..._

↓↓↓

## 初級 Lv. 3

### 参考

- [Find and Fix Bugs with Apex Replay Debugger](https://trailhead.salesforce.com/ja/content/learn/projects/find-and-fix-bugs-with-apex-replay-debugger)
- [Debugging, Testing, and Deploying Apex](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_debug_test_deploy.htm)

## 中級 Lv. 1

## 中級 Lv. 2

ガバナ制限を実際に起こしてみましょう。

### 参考

- [Apex Transactions and Governor Limits](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_intro.htm)
- [Security](https://developer.salesforce.com/developer-centers/security/)

## 中級 Lv. 3

## 上級 Lv. 1

### 参考

- [Design Without Limits](https://developer.salesforce.com/docs/atlas.en-us.salesforce_limits_practices.meta/salesforce_limits_practices/limits_intro.htm)

## 上級 Lv. 2

### 参考

- [Best Practices for Deployments with Large Data Volumes](https://developer.salesforce.com/docs/atlas.en-us.salesforce_large_data_volumes_bp.meta/salesforce_large_data_volumes_bp/ldv_deployments_introduction.htm)

## 上級 Lv. 3

---

<--
[前に戻る](https://github.com/takahitomiyamoto/apex-basic/wiki/Beginner-Level-1)
|
[次に進む](https://github.com/takahitomiyamoto/apex-basic/wiki/Next-Step)
-->
