# 初級 Lv. 1

データベースにレコードを 1 件登録する Apex クラスを書いてみましょう。

## 問題

次の要件を満たす Apex クラスを作成しましょう。

- クラス名: TestDataFactory
  - 修飾子: public
    - メソッド名: insertAccount
      - 修飾子: public static
      - 戻り値の型: void
      - 引数: String name (取引先名)
      - 引数に指定した名前の取引先(Account)レコードを登録する。

書いたコードの動作を確認しましょう。

- Developer Console の上のメニューの「Debug」 > 「Open Execute Anonymous Window」をクリックする。
- 次のコードを書く。

  ```java
  TestDataFactory.insertAccount('Demo');
  ```

- 「Open Log」をチェックし、「Execute」をクリックする。
- 「Query Editor」をクリックする。
- 次の SOQL を書く。

  ```sql
  SELECT Name FROM Account WHERE Name = 'Demo'
  ```

- 「Execute」をクリックする。
- レコードが 1 件取得できることを確認する。

## 解答

### コード

- [TestDataFactory.cls](https://github.com/takahitomiyamoto/apex-basic/blob/master/force-app/main/default/classes/TestDataFactory.cls)

### 実行結果

| Name |
| :--- |
| Demo |

---

<--
[前に戻る](https://github.com/takahitomiyamoto/apex-basic/wiki/Exercises)
|
[次に進む](https://github.com/takahitomiyamoto/apex-basic/wiki/Beginner-Level-2)
-->
