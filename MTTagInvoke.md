## MTTagInvoke
MTタグのアトリビュート（属性値）で、MTタグを使えるようになるプラグイン。MT3系でのみ。<br>
0.9から1.0にバージョンアップ時に、MTTagNameからMTTagInvokeNameなどにこのプラグインのタグの名前が変更されている。<br>
MTクラウドでは動作しない。

### 個別エントリーで同じカテゴリーの記事一覧を出す
    <MTTagInvoke tag_name="MTEntries">

      <MTTagInvokeAttribute name="category"><MTEntryCategory></MTTagInvokeAttribute>
      <MTTagInvokeAttribute name="sort_order">ascend</MTTagInvokeAttribute>
      <MTTagInvokeAttribute name="lastn">15</MTTagInvokeAttribute> <MTTagInvokeContents>

      <MTTagInvokeContent>
        <a href="<MTEntryPermalink>"><MTEntryTitle></a>
      </MTTagInvokeContent>

    </MTTagInvoke>

#### MT6に書き換え
    <MTSetVarBlock name="category"><MTEntryCategory></MTSetVarBlock>

    <MTEntries category="$category" sort_order="ascend" lastn="15">
      <a href="<MTEntryPermalink>"><MTEntryTitle></a>
    </MTEntries>