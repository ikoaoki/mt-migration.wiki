## CatEntries
記事一覧の中で、特定のカテゴリの記事だけを表示、特定のカテゴリの記事を非表示にするプラグイン。

MT6では動作しない。

### 特定のカテゴリに属する記事を表示する
    <MTCatEntries include="犬,猫">
      <li><a href="<MTEntryPermalink>"><MTEntryTitle></a></li>
    </MTCatEntries>

#### MT6に書き換え
    <MTEntries category="犬 OR 猫">
      <li><a href="<MTEntryPermalink>"><MTEntryTitle></a></li>
    </MTEntries>

-----

### 特定のカテゴリに属する記事を表示しない
    <MTCatEntries exclude="猫">
      <li><a href="<MTEntryPermalink>"><MTEntryTitle></a></li>
    </MTCatEntries>

#### MT6に書き換え
    <MTEntries category="NOT 猫">
      <li><a href=""><MTEntryTitle></a></li>
    </MTEntries>

-----

### 特定のカテゴリ（複数）に属する記事を表示しない
    <MTCatEntries exclude="猫,犬">
      <li><a href="<MTEntryPermalink>"><MTEntryTitle></a></li>
    </MTCatEntries>

#### MT6に書き換え
    <MTEntries category="NOT (猫 OR 犬)">
      <li><a href=""><MTEntryTitle></a></li>
    </MTEntries>

