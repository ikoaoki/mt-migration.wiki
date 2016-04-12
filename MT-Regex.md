## MT Regex Plugin
正規表現が使えるようになるプラグイン。

### 特定の単語を含む時に表示
     <MTEntries>
     <MTIfMatches pattern="m/インコ/">
      <MTEntryBody>
      </MTIfMatches>
     </MTEntries>

    <MTRegexDefine name="match1">m/インコ/</MTRegexDefine>
    <MTEntries>
     <MTIfMatches pattern="match1">
      <MTEntryBody>
     </MTIfMatches>
    </MTEntries>

#### MT6に書き換え
##### MTIf のみで
    <MTEntries>
     <MTIf tag="EntryBody" like="インコ">
      <MTEntryBody>
     </MTIf>
    </MTEntries>

##### MTSetVarBlock と MTIf で
    <MTEntries>
     <MTSetVarBlock name="match1"><MTEntryBody></MTSetVarBlock>
     <MTIf name="match1" like="インコ">
      <MTEntryBody>
     </MTIf>
    </MTEntries>

---

### 特定の投稿者の記事のみを表示
     <MTEntries>
     <MTIfMatches var="EntryAuthor" pattern="m/bird/">
      <MTEntryBody>
     </MTIfMatches>
     </MTEntries>

#### MT6に書き換え
      <MTEntries author="bird">
       <MTEntryTitle>
      </MTEntries>

---

### 特定の投稿者の記事のみを表示したくない
       <MTEntries>
       <MTIfNotMatches var="EntryAuthor" pattern="m/bird/">
        <MTEntryBody>
        </MTIfNotMatches>
       </MTEntries>

#### MT6に書き換え
        <MTEntries>
        <MTUnless tag="EntryAuthor" eq="bird">
         <$MTEntryTitle$>(<MTEntryAuthor>)
        </MTUnless>
        </MTEntries>