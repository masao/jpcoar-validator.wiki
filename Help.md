# ヘルプ

## <a name="no_metadataFormat">メタデータ形式の一覧に対応していません</a>

OAI-PMHにおけるリクエスト ListMetadataFormats が、対応すべきメタデータ形式名を一つも返しませんでした。

OAI-PMH仕様では、すくなくとも `oai_dc` には対応するよう求められています。

## <a name="jpcoar_unsupported">JPCOARメタデータ形式に対応していません</a>

ListMetadataFormats リクエストに対する応答として JPCOAR2 メタデータ形式が含まれていませんでした。

JPCOARスキーマ2.0対応の場合は名前空間URI https://github.com/JPCOAR/schema/blob/master/2.0/ となるメタデータ形式に対応していることを示す必要があります。

## <a name="not_success_http">HTTPリクエストにエラーを返します</a>

サーバへのHTTPアクセスができませんでした。

サーバ接続にエラーが無いか確認してください。

## <a name="parse_error">XMLデータが不正です</a>

XMLデータにエラーが含まれており、ただしくパースできませんでした。

XMLデータが正しく出力されているか確認してください。

## <a name="zero_listrecords">ListRecordsリクエストの結果が0件です<a>

レコード一覧を取得しようとする ListRecords リクエストの結果として返すXMLレコードが0件でした。

ただしく結果を返すパラメータを指定しているか確認してください。

## <a name="no_jpcoar_namespace">名前空間URIが違います</a>

サーバが返すXMLレコードの名前空間URIは、正式なURI https://github.com/JPCOAR/schema/blob/master/2.0/ と異なるものとなっています。

正式なURIが指定されたレコードになっている確認するようにしてください。
典型的には、以下のように、冒頭の ``<jpcoar>``要素内の ``xmllns:jpcoar`` 属性に当該URIが指定されているはずです：

```xml
<jpcoar:jpcoar xmlns:jpcoar="https://github.com/JPCOAR/schema/blob/master/2.0/"
...
```

## <a name="positiveInteger">整数型の値を入れるべき要素内容に整数値以外が含まれます</a>

JPCOARスキーマの一部の要素では、整数値を入力することになっている要素がいくつか存在します。
この制約を満たさない場合、このエラーとなります。

具体的には、以下の項目の値はすべて整数値とすべきとなっています： [``jpcoar:numPages``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/28)（ページ数）, [``jpcoar:pageStart``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/29)（開始ページ）, [``jpcoar:pageEnd``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/30)（終了ページ）, [``jpcoar:conferenceSequence``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.2)（会議情報・回次）, [``startYear``, ``startMonth``, ``startDay``, ``endYear``, ``endMonth``, ``endDay``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.4)（会議情報・開催期間における各属性）, 

※ただし、多くの場合、無視しても差し支えないようです。
（あくまで非公式見解ですが…）この制約にはあまり意味が無いので、スキーマ定義を改訂したほうが良いと思います。

## <a name="soueceIdentifierVocab">収録物識別子の識別子種別に非対応の値が指定されています</a>

[``jpcoar:sourceIdentifier``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/24)要素における ``identifierType`` 属性に指定できる値は以下の4つのみが許可されています： PISSN, EISSN, ISSN, NCID

## <a name="funder_name_not_available">助成機関名が記述されていません</a>

[``jpcoar:fundingReference``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23)（助成情報）を記載する際は、[``jpcoar:funderName``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名）の記述が必須となっていますが、記述が見当たりません。

## <a name="xmllang_not_found">``xml:lang``属性が記載されていません</a>

JPCOARにおいて、多言語の記述が可能な要素の多くでは、言語を明示的に記述しておくことが推奨されています。

例えば、以下の要素では、言語指定が推奨されています：

* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/1)（タイトル）
* [dcterms:alternative](https://schema.irdb.nii.ac.jp/ja/schema/2.0/2)（その他のタイトル）
* [jpcoar:creatorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.2)（作成者姓名）
* 

## <a name="xmllang_duplicated">重複した``xml:lang``属性が記述されています</a>


## <a name="xmllang_nojapanese_with_yomi">``xml:lang`属性においてヨミが記述されているにも関わらず、基の日本語データが記述されていません</a>


## <a name="no_creator_in_thesis">学位論文に対するメタデータにおいて作成者の情報が記述されていません</a>

## <a name="nameidentifier_content_is_uri">名称識別子の記述がURI形式で行われています</a>


## <a name="nameIdentifierScheme_obsolete">名称識別子の記述スキームに非推奨の値が記述されています</a>

NRID", "kakenhi", "GRID

## <a name="nameIdentifier_mismatch">名称識別子の値の形式に誤りがあります</a>


## <a name="nameIdentifierURI_mismatch">名称識別子のURIの形式に誤りがあります</a>


## <a name="no_comma_creator">姓名の記述の際に姓名を区切るカンマが記述されていません</a>


## <a name="yomi_not_needed">姓・名の要素にヨミの情報が記述されています</a>


## <a name="contributor_type_not_found">寄与者の種類が記述されていません</a>


## <a name="access_rights_without_rdf_resouce">アクセス権の種類を示すURIが記述されていません</a>


## <a name="embargoed_access_no_available_date">エンバーゴ付きアクセス権のメタデータにおいて利用可能日が記述されていません</a>

## <a name="publisher_name_not_found">出版者情報が記載されているにもかかわらず、出版者名が記述されていません</a>

## <a name=""></a>