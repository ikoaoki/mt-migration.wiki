## MTTagInvoke
MTタグのアトリビュート（属性値）で、MTタグを使えるようになるプラグイン。MT3系でのみ。
0.9から1.0にバージョンアップ時に、MTTagNameからMTTagInvokeNameなどにこのプラグインのタグの名前が変更されている。

### 同じカテゴリーの記事一覧を出す
    <MTTagInvoke tag_name="MTEntries">

      <MTTagInvokeAttribute name="category"><MTEntryCategory></MTTagInvokeAttribute>
      <MTTagInvokeAttribute name="sort_order">ascend</MTTagInvokeAttribute>

      <MTTagInvokeContent>
        <a href="<MTEntryPermalink>"><MTEntryTitle></a>
      </MTTagInvokeContent>

    </MTTagInvoke>

#### MT6に書き換え
    <MTSetVarBlock name="category"><MTEntryCategory></MTSetVarBlock>

    <MTEntries category="$category">
      <a href="<MTEntryPermalink>"><MTEntryTitle></a>
    </MTEntries>
