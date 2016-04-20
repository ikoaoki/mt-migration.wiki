## FilterCategories
特定のカテゴリーを表示/非表示にするプラグイン。

MT6で動作確認。

### 特定のカテゴリーを非表示にする
    <MTCategories>
      <MTFilterCategories exclude="犬|猫">
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a>
      </MTFilterCategories>
    </MTCategories>

#### MT6に書き換え
    <MTCategories>
      <MTUnless tag="CategoryLabel" like="犬|猫">
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a><
      </MTUnless>
    </MTCategories>

-----

### 特定のカテゴリーを表示する
    <MTCategories>
      <MTFilterCategories include="鳥">
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a>
      </MTFilterCategories>
    </MTCategories>

#### MT6に書き換え
    <MTCategories>
      <MTIf tag="CategoryLabel" like="犬|猫">
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a><
      </MTIf>
    </MTCategories>

-----
