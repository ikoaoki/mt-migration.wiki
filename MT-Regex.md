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
#### 一人の投稿者のみ
    <MTEntries>
     <MTIfNotMatches var="EntryAuthor" pattern="m/bird/">
      <MTEntryBody>
      </MTIfNotMatches>
     </MTEntries>

#### 複数の投稿者
    <MTEntries>
     <MTIfNotMatches var="EntryAuthor" pattern="m/(brad|ben|mena)/i">
      <MTEntryBody>
     </MTIfNotMatches>
    </MTEntries>


#### MT6に書き換え
#### 一人の投稿者のみ
        <MTEntries>
        <MTUnless tag="EntryAuthor" eq="bird">
         <$MTEntryTitle$>(<MTEntryAuthor>)
        </MTUnless>
        </MTEntries>

#### 複数の投稿者
<MTEntries>
 <MTUnless tag="EntryAuthor" like="^(dog|cat)">
  <$MTEntryTitle$>(<MTEntryAuthor>)
 </MTUnless>
</MTEntries>

---
