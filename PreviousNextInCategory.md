## PreviousNextInCategory
エントリーが所属するカテゴリの前後の記事を表示するプラグイン。

MT3で使えていた元作者phil ringnaldaのページからは既にDLできない。<br>
荒木氏の改訂版はMT4.1以降に対応。MT6での挙動も確認。MT3では動作しない。
http://www.koikikukan.com/archives/2008/11/18-005555.php

### エントリーが所属するカテゴリの前後の記事を表示する
    <MTEntryPreviousInCategory>
      <a href="<MTEntryPermalink>"><MTEntryTitle></a>
    </MTEntryPreviousInCategory>
    <a href="<MTEntryPermalink archive_type="Category">"><MTEntryCategory></a>
    <MTEntryNextInCategory>
      <a href="<MTEntryPermalink>"><MTEntryTitle></a>
    </MTEntryNextInCategory>

#### MT6に書き換え
    <MTEntryPrevious by_category="1">
      <a href="<MTEntryPermalink>"><MTEntryTitle></a>
    </MTEntryPrevious>
    <a href="<MTEntryPermalink archive_type="Category">"><MTEntryCategory></a>
    <MTEntryNext by_category="1">
      <a href="<MTEntryPermalink>"><MTEntryTitle></a>
    </MTEntryNext>