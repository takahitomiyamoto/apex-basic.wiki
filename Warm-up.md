# クイックスタート: Apex

演習問題へ入る前に、簡単な Apex クラスを書いてみましょう。
Trailhead と同じ内容なので、バッジも獲得できます。

```java
public class OlderAccountsUtility {
}
```

```java
public class OlderAccountsUtility {
  public static void updateOlderAccounts() {
    Account[] oldAccounts = [
      SELECT Id, Description
      FROM Account
      ORDER BY CreatedDate ASC
      LIMIT 5
    ];
    for (Account acct : oldAccounts) {
        acct.Description = 'Heritage Account';
    }
    update oldAccounts;
  }
}
```

## 対象の Trailhead

- [クイックスタート: Apex](https://trailhead.salesforce.com/ja/content/learn/projects/quickstart-apex)

---

<<---
[前に戻る](https://github.com/takahitomiyamoto/apex-basic/wiki/Prerequisite)
|
[次に進む](https://github.com/takahitomiyamoto/apex-basic/wiki/Exercises)
--->>
