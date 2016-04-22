## Recent Images
投稿した記事から画像の一覧を抜き出す。

MT6でも動作確認。

### 記事から画像だけを抜き出して表示する
    <MTRecentImages>
      <a href="<MTRecentImageEntryUrl>">
        <img src="<MTRecentImageThumb>" width="<MTRecentImageThumbW>" height="<MTRecentImageThumbH>">
        <MTRecentImageEntryTitle>
      </a>
    </MTRecentImages>

上記の書き方で、記事に挿入されている記事とその記事タイトル名に、記事へのリンクが貼られた状態の一覧が出てくる。

#### MT6に書き換え
    <MTEntries>
      <MTIf tag="EntryAssets">
        <a href="<MTEntryPermalink>">
          <MTEntryAssets type="image"><img src="<MTAssetThumbnailURL height="90">"></MTEntryAssets>
          <MTEntryTitle>
        </a>
      </MTIf>
    </MTEntries>

この書き方で、記事に挿入されている画像の最新の一件とその記事タイトル名に、記事へのリンクが貼られた状態の一覧が出てくる。
