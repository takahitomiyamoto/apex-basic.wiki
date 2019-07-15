# 準備運動

演習問題へ入る前に、簡単な Apex クラスを書いてみましょう。
Trailhead と同じ内容なので、ついでにバッジも獲得できます。

## 問題

次の要件を満たす Apex クラスを作成しましょう。

- クラス名: OlderAccountsUtility
- 修飾子: public
  - メソッド名: updateOlderAccounts
  - 修飾子: public static
  - 戻り値の型: void
    - 作成日が最も古い 5 件の取引先(Account) レコードを抽出する。
    - ループ文で 1 件ずつ取り出し、説明(Description) 項目の値を "Heritage Account" とする。
    - レコードを更新する。

作成完了したら、Trailhead Playground にログインして、結果を確認しましょう。

- 歯車マーク > 「Developer Console」をクリックする。
- 上のメニューの「Debug」 > 「Open Execute Anonymous Window」をクリックする。
- 次のコードを書く。

  ```java
  OlderAccountsUtility.updateOlderAccounts();
  ```

- 下の「Query Editor」をクリックする。
- 次の SOQL を書いて、「Execute」をクリックする。

  ```sql
  SELECT Id, Description FROM Account ORDER BY CreatedDate ASC LIMIT 5
  ```

- 説明(Description) 項目の値がすべて "Heritage Account" になっていることを確認する。

## 解答

> [OlderAccountsUtility.cls](https://github.com/takahitomiyamoto/apex-basic/blob/master/force-app/main/default/classes/OlderAccountsUtility.cls)

## 対象の Trailhead

- [クイックスタート: Apex](https://trailhead.salesforce.com/ja/content/learn/projects/quickstart-apex)

---

<<---
[前に戻る](https://github.com/takahitomiyamoto/apex-basic/wiki/Prerequisite)
|
[次に進む](https://github.com/takahitomiyamoto/apex-basic/wiki/Exercises)
--->>
