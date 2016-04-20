## FilterCategories
特定のカテゴリーを表示/非表示にするプラグイン。
MTFilterCategoriesタグは、MTCategoriesタグ内でのみ使え、<MTArchiveType archice_type="Category">タグ内では使えないようです。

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
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a>
      </MTIf>
    </MTCategories>

-----

### 現在のカテゴリアーカイブではカテゴリ一覧に表示しない
    <MTCategories>
      <MTFilterCategories exclude_archive_cat="1">
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a>
      </MTFilterCategories>
    </MTCategories>

#### MT6に書き換え
    <MTIfArchiveType archive_type="Category">

     <MTSetVarBlock name="category"><MTCategoryLabel></MTSetVarBlock>

    <MTCategories>
    <MTUnless tag="CategoryLabel" like="$category">
        <a href="<MTCategoryArchiveLink>"><MTCategoryLabel></a>
      </MTUnless>
    </MTCategories>

    </MTIfArchiveType>





