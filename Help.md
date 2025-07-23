# ヘルプ

## <a name="no_metadataFormat">メタデータ形式の一覧に対応していません</a> [_no_metadataFormat_]

OAI-PMHにおけるリクエスト ListMetadataFormats が、対応すべきメタデータ形式名を一つも返しませんでした。

OAI-PMH仕様では、すくなくとも `oai_dc` には対応するよう求められています。

## <a name="jpcoar_unsupported">JPCOARメタデータ形式に対応していません</a> [_jpcoar_unsupported_]

ListMetadataFormats リクエストに対する応答として JPCOAR2 メタデータ形式が含まれていませんでした。

JPCOARスキーマ2.0対応の場合は名前空間URI https://github.com/JPCOAR/schema/blob/master/2.0/ となるメタデータ形式に対応していることを示す必要があります。

## <a name="not_success_http">HTTPリクエストにエラーを返します</a> [_not_success_http_]

サーバへのHTTPアクセスができませんでした。

サーバ接続にエラーが無いか確認してください。

## <a name="parse_error">XMLデータが不正です</a> [_parse_error_]

XMLデータにエラーが含まれており、ただしくパースできませんでした。

XMLデータが正しく出力されているか確認してください。

## <a name="zero_listrecords">ListRecordsリクエストの結果が0件です<a> [_zero_listrecords_]

レコード一覧を取得しようとする ListRecords リクエストの結果として返すXMLレコードが0件でした。

ただしく結果を返すパラメータを指定しているか確認してください。

## <a name="no_jpcoar_namespace">名前空間URIが違います</a> [_no_jpcoar_namespace_]

サーバが返すXMLレコードの名前空間URIは、正式なURI https://github.com/JPCOAR/schema/blob/master/2.0/ と異なるものとなっています。

正式なURIが指定されたレコードになっているか確認するようにしてください。
典型的には、以下のように冒頭の ``<jpcoar:jpcoar>``要素内の ``xmlns:jpcoar`` 属性に当該URIが指定されているはずです：

```xml
<jpcoar:jpcoar xmlns:jpcoar="https://github.com/JPCOAR/schema/blob/master/2.0/"
...
```

## <a name="positiveInteger">整数型の値を入れるべき要素内容に整数値以外が含まれます</a> [_positiveInteger_]

JPCOARスキーマの一部の要素では、整数値を入力することになっている要素がいくつか存在します。
この制約を満たさない場合、このエラーとなります。

具体的には、以下の項目の値はすべて整数値とすべきとなっています：

* [``jpcoar:numPages``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/28)（ページ数）
* [``jpcoar:pageStart``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/29)（開始ページ）
* [``jpcoar:pageEnd``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/30)（終了ページ）
* [``jpcoar:conferenceSequence``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.2)（会議情報・回次）
* [``startYear``, ``startMonth``, ``startDay``, ``endYear``, ``endMonth``, ``endDay``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.4)（会議情報・開催期間における各属性）, 

※ただし、多くの場合、無視しても差し支えないと思います。
（あくまで個人的な意見として…）特に開始ページ・終了ページの項目については、この制約が有害と思われるため、スキーマ定義のほうを改訂したほうが良いと思います。

## <a name="soueceIdentifierVocab">収録物識別子の識別子種別に非対応の値が指定されています</a> [_soueceIdentifierVocab_]

[``jpcoar:sourceIdentifier``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/24)要素（収録物識別子）の種類を示す ``identifierType`` 属性に指定できる値は以下の4つのみが許可されています： `PISSN`, `EISSN`, `ISSN`, `NCID`

## <a name="funder_name_not_available">助成機関名が記述されていません</a> [_funder_name_not_available_]

[``jpcoar:fundingReference``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23)（助成情報）を記載する際は、[``jpcoar:funderName``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名）の記述が必須となっていますが、メタデータ内にこの機関名の記述が見当たりません。

## <a name="xmllang_not_found">``xml:lang``属性が記載されていません</a> [_xmllang_not_found_]

JPCOARにおいて、多言語での内容記述が可能な要素の多くで、言語を明示的に記述しておくことが推奨されています。

いずれかの要素において `xml:lang` 属性が記述されていない要素が存在する場合に、この警告が表示されます。

例えば、以下の要素では、言語指定が推奨されています：

* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/1)（タイトル）
* [dcterms:alternative](https://schema.irdb.nii.ac.jp/ja/schema/2.0/2)（その他のタイトル）
* [jpcoar:creatorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.2)（作成者姓名）
* [jpcoar:familyName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.3)（作成者姓）
* [jpcoar:givenName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.4)（作成者名）
* [jpcoar:creatorAlternative](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.5)（作成者別名）
* [jpcoar:affiliationName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.2)（所属機関名）
* [jpcoar:contributorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.2)（寄与者姓名）
* [jpcoar:familyName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.3)（寄与者姓）
* [jpcoar:givenName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.4)（寄与者名）
* [jpcoar:contributorAlternative](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.5)（寄与者別名）
* [jpcoar:affiliationName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.2)（所属機関名）
* [dc:rights](https://schema.irdb.nii.ac.jp/ja/schema/2.0/6)（権利情報） **
* [jpcoar:rightsHolderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.2)（権利者名）
* [jpcoar:subject](https://schema.irdb.nii.ac.jp/ja/schema/2.0/8)（主題）**
* [datacite:description](https://schema.irdb.nii.ac.jp/ja/schema/2.0/9)（内容記述） **
* [dc:publisher](https://schema.irdb.nii.ac.jp/ja/schema/2.0/10)（出版者） **
* [jpcoar:publisherName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.1)（出版者名） **
* [jpcoar:publisherDescription](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.2)（出版注記） **
* [dcndl:location](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.3)（出版地） **
* [dcterms:date](https://schema.irdb.nii.ac.jp/ja/schema/2.0/13)（日付（リテラル）） **
* [jpcoar:relatedTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20)（関連名称） **
* [dcterms:date](https://schema.irdb.nii.ac.jp/ja/schema/2.0/21)（時間的範囲） **
* [jpcoar:funderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名） **
* [jpcoar:fundingStream](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.4)（プログラム情報） **
* [jpcoar:awardTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.6)（研究課題名） **
* [jpcoar:sourceTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/25)（収録物名） **
* [dcndl:degreeName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/25)（学位名） **
* [jpcoar:degreeGrantorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34)（学位授与機関名） **
* [jpcoar:conferenceName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.1)（会議名） **
* [jpcoar:conferenceSponsor](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.3)（主催機関） **
* [jpcoar:conferenceDate](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.4)（開催期間） **
* [jpcoar:conferenceVenue](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.5)（開催会場） **
* [jpcoar:conferencePlace](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.6)（開催地） **
* [dcndl:edition](https://schema.irdb.nii.ac.jp/ja/schema/2.0/36)（版） **
* [dcndl:volumeTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/37)（部編名） **
* [dcterms:extent](https://schema.irdb.nii.ac.jp/ja/schema/2.0/39)（大きさ） **
* [jpcoar:format](https://schema.irdb.nii.ac.jp/ja/schema/2.0/40)（物理的形態） **
* [jpcoar:holdingAgentName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/41-.2)（所蔵機関名） **
* [jpcoar:contributorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.1-.1)（提供機関名） **
* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.3)（タイトル（カタログ）） **
* [datacite:description](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.4)（内容記述（カタログ）） **
* [jpcoar:subject](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.5)（主題（カタログ）） **
* [jpcoar:license](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.6)（ライセンス（カタログ）） **
* [dc:rights](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.7)（権利情報） **

## <a name="xmllang_duplicated">重複した``xml:lang``属性が記述されています</a> [_xmllang_duplicated_]

同一言語の項目は1回のみしか記述できない項目に、項目内容の記述言語を示す`xml:lang`属性を複数回重複した言語として記述してしまっています。

記述言語の情報が正しいものになっているか確認する必要があります。

例えば、以下の要素項目では、重複した言語指定が非推奨となっています：

* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/1)（タイトル）
* [jpcoar:creatorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.2)（作成者姓名）
* [jpcoar:familyName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.3)（作成者姓）
* [jpcoar:givenName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.4)（作成者名）
* [jpcoar:affiliationName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.2)（所属機関名）
* [jpcoar:contributorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.2)（寄与者姓名）
* [jpcoar:familyName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.3)（寄与者姓）
* [jpcoar:givenName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.4)（寄与者名）
* [jpcoar:affiliationName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.2)（所属機関名）
* [jpcoar:relatedTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20)（関連名称） **
* [jpcoar:funderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名） **
* [jpcoar:awardTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.6)（研究課題名） **
* [jpcoar:sourceTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/25)（収録物名） **
* [dcndl:degreeName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/25)（学位名） **
* [jpcoar:degreeGrantorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34)（学位授与機関名） **
* [jpcoar:conferenceName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.1)（会議名） **
* [jpcoar:conferenceSponsor](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.3)（主催機関） **
* [jpcoar:conferenceVenue](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.5)（開催会場） **
* [jpcoar:conferencePlace](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.6)（開催地） **
* [jpcoar:holdingAgentName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/41-.2)（所蔵機関名） **
* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.3)（タイトル（カタログ）） **

## <a name="xmllang_nojapanese_with_yomi">`xml:lang`属性においてヨミが記述されているにも関わらず、基の日本語データが記述されていません</a> [_xmllang_nojapanese_with_yomi_]

`xml:lang`属性において `ja-Latn`（ヨミ・ローマ字表記）か `ja-Kana`（ヨミ・カナ表記）のいずれかが存在するにも関わらず、 `ja` （日本語表記）をもつ内容が存在しないときにでるエラーです。

値として`ja`（日本語表記）をもつ要素が追加されているか確認してください。

## <a name="no_creator_in_thesis">学位論文に対するメタデータにおいて作成者の情報が記述されていません</a> [_no_creator_in_thesis_]

[`dc:type`](https://schema.irdb.nii.ac.jp/ja/schema/2.0/15)（資源タイプ）として「学位論文」（博士論文、修士論文、学士論文のいずれか）を登録した際に、[`jpcoar:creator`](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3)（作成者）内容が登録されていない場合に出るエラーです。

作成者情報が正しく入力されているか確認してください。

## <a name="nameidentifier_content_is_uri">名称識別子の記述がURI形式で行われています</a> [_nameidentifier_content_is_uri_]

原則として、[作成者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.1)、[寄与者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.1)、[所属機関識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.1)、[権利者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.1)、(https://schema.irdb.nii.ac.jp/ja/schema/2.0/34-.1)などで使われている`jpcoar:nameIdentifier`要素の内容には URI 表記を用いないこととなっています。

URI表記は `nameIdentifierURI` 属性のほうに出力することが予定されています。たとえば、ORCID識別子の場合、以下のような出力が想定されています：

```xml
<jpcoar:nameIdentifier nameIdentifierScheme="ORCID" nameIdentifierURI="https://orcid.org/0000-0001-0002-0003">0000-0001-0002-0003</jpcoar:nameIdentifier>
```

## <a name="nameIdentifierScheme_obsolete">名称識別子の記述スキームに非推奨の値が記述されています</a> [_nameIdentifierScheme_obsolete_]

NRID
kakenhi
GRID

## <a name="nameIdentifier_mismatch">名称識別子の値の形式に誤りがあります</a> [_nameIdentifier_mismatch_]


## <a name="nameIdentifierURI_mismatch">名称識別子のURIの形式に誤りがあります</a> [_nameIdentifierURI_mismatch_]



## <a name="no_comma_creator">姓名の記述の際に姓名を区切るカンマが記述されていません</a> [_no_comma_creator_]


## <a name="yomi_not_needed">姓・名の要素にヨミの情報が記述されています</a> [_yomi_not_needed_]


## <a name="contributor_type_not_found">寄与者の種類が記述されていません</a> [_contributor_type_not_found_]


## <a name="access_rights_without_rdf_resouce">アクセス権の種類を示すURIが記述されていません</a> [_access_rights_without_rdf_resouce_]


## <a name="embargoed_access_no_available_date">エンバーゴ付きアクセス権のメタデータにおいて利用可能日が記述されていません</a> [_embargoed_access_no_available_date_]

## <a name="publisher_name_not_found">出版者情報が記載されているにもかかわらず、出版者名が記述されていません</a> [_publisher_name_not_found_]

## <a name="format_iso3166_1">出版地（国名コード）がISO 3166-1 alpha-3形式になっていません</a> [_format_iso3166_1_]


## <a name="format_version">バージョン情報の記述形式が正しくありません</a> [_format_version_]

## <a name="coar_version_type_mismatch">出版バージョンの記載に誤りがあります</a> [_coar_version_type_mismatch_]

## <a name="identifier_type_mismatch">識別子の形式に誤りがあります</a> [_identifier_type_mismatch_]


## <a name="identifier_type_pmid">識別子として「PMID」は現在のところ非対応です</a> [_identifier_type_pmid_]

## <a name="identifier_registration_doi_mismatch">DOI登録に記述したDOIがメタデータ識別子として記述されていません</a>


## <a name="identifier_type_obsolete">非推奨の識別子が記述されています</a> [_identifier_type_obsolete_]


## <a name="award_number_format_error">研究課題番号の記述形式が推奨形式と異なります</a> [_award_number_format_error_]


## <a name="award_number_type_not_supported">研究課題番号の種別に非推奨の値が記述されています</a> [_award_number_type_not_supported_]

## <a name="volume_unnecessary_chars">巻号情報に不要な語句が含まれています</a> [_volume_unnecessary_chars_]

## <a name="dissertation_details_not_found">学位論文に必要な詳細情報の一部が記述されていません</a> [_dissertation_details_not_found_]


## <a name="dissertation_number_format">学位授与番号の記述形式が異なります</a> [_dissertation_number_format_]


## <a name="degree_name_english">学位名の英語名が記述されていません</a> [_degree_name_english_]

## <a name="degree_grantor_kakenhi_missing">学位授与機関の情報に科研費機関番号が記述されていません</a> [_degree_grantor_kakenhi_missing_]

## <a name="original_language_format">原文の言語の記述形式に誤りがあります</a> [_original_language_format_]


## <a name="objectype_not_found">本文URLの種類を示すobjectTypeが記述されていません</a> [_objectype_not_found_]

## <a name="mimetype_format">ファイルフォーマットの記述形式に誤りがあります</a> [_mimetype_format_]


## <a name="extent_format">ファイルサイズの情報にアラビア数字が含まれていません</a> [_extent_format_]


 


