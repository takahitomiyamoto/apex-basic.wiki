# 初級 Lv. 2

データベースのレコードを取得してログに出力する Apex クラスを書いてみましょう。

## 問題

次の要件を満たす Apex クラスを作成しましょう。

- クラス名: AccountDao
  - 修飾子: public with sharing
    - メソッド名: selectAccounts
      - 修飾子: public
      - 引数: Integer count (レコード件数)
      - 戻り値の型: void
      - 作成日が最も古い取引先(Account)レコードを引数で指定した件数だけ抽出する。
      - ループ文で 1 件ずつ取り出し、取引先名(Name)と説明(Description)をログに出力する。
      - 出力例
        ```log
        Name: xxx | Description: xxx
        ```

書いたコードの動作を確認しましょう。

- Developer Console の上のメニューの「Debug」 > 「Open Execute Anonymous Window」をクリックする。
- 次のコードを書く。

  ```java
  AccountDao dao = new AccountDao();
  dao.selectAccounts(5);
  ```

- 「Open Log」をチェックし、「Execute」をクリックする。
- 「Debug Only」をチェックし、ログを確認する。

## 解答

### コード

- [AccountDao.cls](https://github.com/takahitomiyamoto/apex-basic/blob/master/force-app/main/default/classes/AccountDao.cls)

### 実行結果

```log
|DEBUG|Name: Edge Communications | Description: Heritage Account
|DEBUG|Name: Burlington Textiles Corp of America | Description: Heritage Account
|DEBUG|Name: Pyramid Construction Inc. | Description: Heritage Account
|DEBUG|Name: Dickenson plc | Description: Heritage Account
|DEBUG|Name: Grand Hotels & Resorts Ltd | Description: Heritage Account
```

---

<--
[前に戻る](https://github.com/takahitomiyamoto/apex-basic/wiki/Beginner-Level-1)
|
[次に進む](https://github.com/takahitomiyamoto/apex-basic/wiki/Beginner-Level-3)
-->
