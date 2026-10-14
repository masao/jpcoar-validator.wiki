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
## <a name="jpcoar_element_not_found">jpcoar要素がみあたりません</a> [_jpcoar_element_not_found_]

トップ要素`<jpcoar:jpcoar>`が見当たりません。
JPCOARスキーマに対応したメタデータを入力していることを確認してください。

## <a name="positiveInteger">整数型の値を入れるべき要素内容に整数値以外が含まれます</a> [_positiveInteger_]

JPCOARスキーマの一部の要素では、整数値を入力することになっている要素がいくつか存在します。
この制約を満たさない場合、このエラーとなります。

具体的には、以下の項目の値はすべて整数値とすべきとなっています：

* [``jpcoar:numPages``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/28)（ページ数）
* [``jpcoar:pageStart``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/29)（開始ページ）
* [``jpcoar:pageEnd``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/30)（終了ページ）
* [``jpcoar:conferenceSequence``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.2)（会議情報・回次）
* [``startYear``, ``startMonth``, ``startDay``, ``endYear``, ``endMonth``, ``endDay``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.4)（会議情報・開催期間における各属性）, 

## <a name="soueceIdentifierVocab">収録物識別子の識別子種別に非対応の値が指定されています</a> [_soueceIdentifierVocab_]

[``jpcoar:sourceIdentifier``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/24)要素（収録物識別子）の種類を示す ``identifierType`` 属性に指定できる値は以下の4つのみが許可されています： `PISSN`, `EISSN`, `ISSN`, `NCID`

## <a name="funder_name_not_available">助成機関名が記述されていません</a> [_funder_name_not_available_]

[``jpcoar:fundingReference``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23)（助成情報）を記載する際は、[``jpcoar:funderName``](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名）の記述が必須となっていますが、メタデータ内にこの機関名の記述が見当たりません。

助成機関名称が記述され、出力されているか確認してください。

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
* [dc:rights](https://schema.irdb.nii.ac.jp/ja/schema/2.0/6)（権利情報）
* [jpcoar:rightsHolderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.2)（権利者名）
* [jpcoar:subject](https://schema.irdb.nii.ac.jp/ja/schema/2.0/8)（主題）
* [datacite:description](https://schema.irdb.nii.ac.jp/ja/schema/2.0/9)（内容記述）
* [dc:publisher](https://schema.irdb.nii.ac.jp/ja/schema/2.0/10)（出版者）
* [jpcoar:publisherName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.1)（出版者名）
* [jpcoar:publisherDescription](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.2)（出版注記）
* [dcndl:location](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.3)（出版地）
* [dcterms:date](https://schema.irdb.nii.ac.jp/ja/schema/2.0/13)（日付（リテラル））
* [jpcoar:relatedTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20-.2)（関連名称）
* [dcterms:date](https://schema.irdb.nii.ac.jp/ja/schema/2.0/21)（時間的範囲）
* [jpcoar:funderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名）
* [jpcoar:fundingStream](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.4)（プログラム情報）
* [jpcoar:awardTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.6)（研究課題名）
* [jpcoar:sourceTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/25)（収録物名）
* [dcndl:degreeName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/32)（学位名）
* [jpcoar:degreeGrantorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34)（学位授与機関名）
* [jpcoar:conferenceName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.1)（会議名）
* [jpcoar:conferenceSponsor](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.3)（主催機関）
* [jpcoar:conferenceDate](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.4)（開催期間）
* [jpcoar:conferenceVenue](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.5)（開催会場）
* [jpcoar:conferencePlace](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.6)（開催地）
* [dcndl:edition](https://schema.irdb.nii.ac.jp/ja/schema/2.0/36)（版） 
* [dcndl:volumeTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/37)（部編名）
* [dcterms:extent](https://schema.irdb.nii.ac.jp/ja/schema/2.0/39)（大きさ）
* [jpcoar:format](https://schema.irdb.nii.ac.jp/ja/schema/2.0/40)（物理的形態）
* [jpcoar:holdingAgentName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/41-.2)（所蔵機関名）
* [jpcoar:contributorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.1-.1)（提供機関名）
* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.3)（タイトル（カタログ））
* [datacite:description](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.4)（内容記述（カタログ））
* [jpcoar:subject](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.5)（主題（カタログ））
* [jpcoar:license](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.6)（ライセンス（カタログ））
* [dc:rights](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.7)（権利情報）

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
* [jpcoar:relatedTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20)（関連名称）
* [jpcoar:funderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.2)（助成機関名）
* [jpcoar:awardTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.6)（研究課題名）
* [jpcoar:sourceTitle](https://schema.irdb.nii.ac.jp/ja/schema/2.0/25)（収録物名）
* [dcndl:degreeName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/32)（学位名）
* [jpcoar:degreeGrantorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34)（学位授与機関名）
* [jpcoar:conferenceName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.1)（会議名）
* [jpcoar:conferenceSponsor](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.3)（主催機関）
* [jpcoar:conferenceVenue](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.5)（開催会場）
* [jpcoar:conferencePlace](https://schema.irdb.nii.ac.jp/ja/schema/2.0/35-.6)（開催地）
* [jpcoar:holdingAgentName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/41-.2)（所蔵機関名）
* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.3)（タイトル（カタログ））

## <a name="xmllang_nojapanese_with_yomi">`xml:lang`属性においてヨミが記述されているにも関わらず、基の日本語データが記述されていません</a> [_xmllang_nojapanese_with_yomi_]

`xml:lang`属性において `ja-Latn`（ヨミ・ローマ字表記）か `ja-Kana`（ヨミ・カナ表記）のいずれかが存在するにも関わらず、 `ja` （日本語表記）をもつ内容が存在しないときにでるエラーです。
`ja`（日本語表記）をもつ要素が追加されているか確認してください。

例えば、以下の要素項目では、ヨミ項目がある場合には日本語表記（`ja`）の要素があることが必要です：

* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/1)（タイトル）
* [jpcoar:creatorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.2)（作成者姓名）
* [jpcoar:creatorAlternative](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.5)（作成者別名）
* [jpcoar:contributorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.2)（寄与者姓名）
* [jpcoar:contributorAlternative](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.5)（寄与者別名）
* [jpcoar:rightsHolderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.2)（権利者名）
* [dc:title](https://schema.irdb.nii.ac.jp/ja/schema/2.0/44-.3)（タイトル（カタログ））

## <a name="no_creator_in_thesis">学位論文に対するメタデータにおいて作成者の情報が記述されていません</a> [_no_creator_in_thesis_]

[`dc:type`](https://schema.irdb.nii.ac.jp/ja/schema/2.0/15)（資源タイプ）として「学位論文」（博士論文、修士論文、学士論文のいずれか）を登録した際に、[`jpcoar:creator`](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3)（作成者）内容が登録されていない場合に出るエラーです。

作成者情報が正しく入力されているか確認してください。

## <a name="nameidentifier_content_is_uri">名称識別子の記述がURI形式で行われています</a> [_nameidentifier_content_is_uri_]

原則として、[作成者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.1)、[所属機関識別子（作成者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.1)、[寄与者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.1)、[所属機関識別子（寄与者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.1)、[権利者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.1)、[学位授与機関識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34-.1)で使われる`jpcoar:nameIdentifier`要素の内容には URI 表記を用いないこととなっています（所属機関識別子の `ROR` を除く）。

URI表記は `nameIdentifierURI` 属性に出力することが予定されています。
たとえば、ORCID識別子の場合、以下のように、要素内容は「0000-0001-0002-0003」を、nameIdentifierURI属性は「https://orcid.org/0000-0001-0002-0003」といった出力が想定されています：

```xml
<jpcoar:nameIdentifier
    nameIdentifierScheme="ORCID"
    nameIdentifierURI="https://orcid.org/0000-0001-0002-0003">0000-0001-0002-0003</jpcoar:nameIdentifier>
```

## <a name="nameIdentifierScheme_obsolete">名称識別子の記述スキームに非推奨の値が記述されています</a> [_nameIdentifierScheme_obsolete_]

原則として、[作成者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.1)、[所属機関識別子（作成者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.1)、[寄与者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.1)、[所属機関識別子（寄与者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.1)、[権利者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.1)などで使われている`jpcoar:nameIdentifier`要素における `nameIdentifierScheme` に指定できる値のうち、以下の値は非推奨になっています。

* [作成者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.1)・[寄与者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.1)・[権利者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.1):
  * `NRID` → `e-Rad_Researcher`へ統合
  * `kakenhi` → `e-Rad_Researcher`へ統合
* [所属機関識別子（作成者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.1)・[所属機関識別子（寄与者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.1):
  * `GRID` → `ROR`へ統合
  * `kakenhi` → `ROR`を利用

## <a name="nameIdentifier_mismatch">名称識別子の値の形式に誤りがあります</a> [_nameIdentifier_mismatch_]

[作成者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.1)、[所属機関識別子（作成者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.1)、[寄与者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.1)、[所属機関識別子（寄与者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.1)、[権利者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.1)、[学位授与機関識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34-.1)などで使われている`jpcoar:nameIdentifier`要素の値が所定の様式を満たしていません。

たとえば、`e-Rad_Researcher`は8桁の数字列、`ORCID`は16桁の数値列（含むチェック）をハイフン文字で連結した値などといった形式を満たす必要があります。
余分な空白が付いていないかなども含めて、正確に文字列の形式を確認してください。

## <a name="nameIdentifierURI_mismatch">名称識別子のURIの形式に誤りがあります</a> [_nameIdentifierURI_mismatch_]

[作成者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.1)、[所属機関識別子（作成者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.6-.1)、[寄与者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.1)、[所属機関識別子（寄与者）](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.6-.1)、[権利者識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.1)、[学位授与機関識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34-.1)などで使われている`jpcoar:nameIdentifier`要素の属性 `nameIdentifierURI` に記述された値が所定の形式を満たしていません。

たとえば、`ORCID`識別子の場合は https://orcid.org/ に続けて16桁の英数字列をハイフンでつないだURI、`ISNI`識別子の場合は https://isni.org/isni/ に続けて16桁の英数字列をくわえたURIを指定するなど、所定の形式になっているか確認してください。

## <a name="no_comma_creator">姓名の記述の際に姓名を区切るカンマが記述されていません</a> [_no_comma_creator_]

個人名称を記述する [jpcoar:creatorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/3-.2)（作成者姓名）、[jpcoar:contributorName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.2)（寄与者姓名）、[jpcoar:rightsHolderName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/7-.2)（権利者名）などの要素の値においては、姓名を区別するため、姓と名を `, `（半角カンマ＋半角スペース）で区切ることが推奨されています。
この要件を満たしていないためにでる警告です。

なお、機関名称を示す属性値 `nameType="Organizational"` が指定されている場合は、この警告は表示しませんが、そうした指定をしていない団体名に対してはこの警告が表示される場合があります。その場合は可能であれば、機関名称を示す属性値 `nameType="Organizational"` を指定するようにしましょう。

## <a name="yomi_not_needed">姓・名の各要素にヨミの情報が記述されています</a> [_yomi_not_needed_]

著者や訳者の姓と名を記載する要素 `jpcoar:familyName` および `jpcoar:givenName` 要素において、カナもしくはローマ字によるヨミ情報が記述されている場合にでる警告です。

[作成者姓](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.3), [作成者名](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.4), [寄与者姓](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.3), [寄与者名](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4-.4)においては、日本語のヨミは記述しないこととなっています。

## <a name="contributor_type_not_found">寄与者の種類が記述されていません</a> [_contributor_type_not_found_]

寄与者を表現する [`jpcoar:contributor`](https://schema.irdb.nii.ac.jp/ja/schema/2.0/4) 要素の属性 `contributorType` が記載されていないことに関する警告です。

この属性には、寄与者の種類を示す適切な値を統制語のなかから選択する（もし適切なものが無ければ`Other`を記述する）ことが推奨されています。

## <a name="access_rights_without_rdf_resource">アクセス権の種類を示すURIが記述されていません</a> [_access_rights_without_rdf_resource_]

アクセス権を表現する `dcterms:accessRights` 要素において、その種類を示す属性 `rdf:resource` には、その内容に応じて以下のいずれかのURIを入力する必要があります：

* http://purl.org/coar/access_right/c_f1cf (embargoed access)
* http://purl.org/coar/access_right/c_14cb (metadata only access)
* http://purl.org/coar/access_right/c_abf2 (open access)
* http://purl.org/coar/access_right/c_16ec (restricted access)

## <a name="access_rights_wrong_uri">アクセス権の種類を示すURIに誤りがあります</a> [_access_rights_wrong_uri_]

アクセス権を表現する `dcterms:accessRights` 要素において、その種類を示す属性 `rdf:resource` には、その内容に応じて以下のいずれかのURIを入力する必要があります：

* http://purl.org/coar/access_right/c_f1cf (embargoed access)
* http://purl.org/coar/access_right/c_14cb (metadata only access)
* http://purl.org/coar/access_right/c_abf2 (open access)
* http://purl.org/coar/access_right/c_16ec (restricted access)

誤ったURIが出力されている場合、このエラーがでます。

## <a name="access_rights_mismatch">アクセス権の種類を示すURIに誤りがあります</a> [_access_rights_mismatch_]

アクセス権を表現する `dcterms:accessRights` 要素において、その種類を示す属性 `rdf:resource` には、その内容に応じて以下のいずれかのURIを入力し、要素の値にはその意味を表現する文字列を記述する必要があります：

* http://purl.org/coar/access_right/c_f1cf (embargoed access)
* http://purl.org/coar/access_right/c_14cb (metadata only access)
* http://purl.org/coar/access_right/c_abf2 (open access)
* http://purl.org/coar/access_right/c_16ec (restricted access)

このURIと文字列のペアに誤りがある場合、このエラーがでます。

## <a name="embargoed_access_no_available_date">エンバーゴ付きアクセス権のメタデータにおいて利用可能日が記述されていません</a> [_embargoed_access_no_available_date_]

アクセス権を表現する `dcterms:accessRights` 要素の値が `embargoed access` である場合には、[datacite:date](https://schema.irdb.nii.ac.jp/ja/schema/2.0/12)（日付）要素に属性値 `dateType="Available"` （利用開始日）を指定した日付を記述する必要があります。

## <a name="rights_resource_uri_missing">Creative Commonsライセンスが指定されているにもかかわらず、URIが指定されていません</a> [_rights_resource_uri_missing_]

権利情報を表現する [dc:rights](https://schema.irdb.nii.ac.jp/ja/schema/2.0/6)要素において、Creative Commonsライセンスが指定・記述されていますが、該当するライセンス情報を指定するURIが記入されていません。

ライセンス情報がURIをもつ場合、rdf:resourceにHTTP URI形式で記入し、再利用の条件を明示することを推奨されています。

たとえば「Creative Commons Attribution 4.0 International」の場合 https://creativecommons.org/licenses/by/4.0/deed.en といったURI指定ができます。

## <a name="publisher_name_not_found">出版者情報が記載されているにもかかわらず、出版者名が記述されていません</a> [_publisher_name_not_found_]

出版者情報を表現する [jpcoar:publisher](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11)（出版者情報）要素があるにも関わらず、[jpcoar:publisherName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.1)（出版者名）要素が存在しない場合にでる警告です。

[jpcoar:publisherDescription](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.2)（出版者注記）、[dcndl:location](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.3)（出版地）、[dcndl:publicationPlace](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.4)（出版地（国名コード））を記入する場合は、本項目を入力することが推奨されています。

## <a name="format_iso3166_1">出版地（国名コード）がISO 3166-1 alpha-3形式になっていません</a> [_format_iso3166_1_]

[dcndl:publicationPlace](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.4)（出版地（国名コード））の値がISO 3166-1 alpha-3形式となっていません。
この国名コード以外の記述は [dcndl:location](https://schema.irdb.nii.ac.jp/ja/schema/2.0/11-.3)（出版地） 要素として表現することとなっています。

[ISO 3166-1 alpha-3](https://ja.wikipedia.org/wiki/ISO_3166-1)は原則、3桁の英大文字です。例えば、`JPN`, `USA`, `GBR`などといった形式になっているか確認してください。

## <a name="format_version">バージョン情報の記述形式が正しくありません</a> [_format_version_]

コンテンツ内容の[バージョン情報](https://schema.irdb.nii.ac.jp/ja/schema/2.0/16)やファイルの[バージョン情報](https://schema.irdb.nii.ac.jp/ja/schema/2.0/43-.5)を表現する `jpcoar:version` 要素の値がバージョン番号を表現する数字列となっていません。

この要素の値は、たとえば `10.3.2` といった数字列とピリオドから構成されるバージョン番号を表現する文字列であることが推奨されています。
`version 2.3`といった表現は非推奨です。

## <a name="coar_version_type_mismatch">出版タイプの記述に誤りがあります</a> [_coar_version_type_mismatch_]

[oaire:version](https://schema.irdb.nii.ac.jp/ja/schema/2.0/17)（出版タイプ）要素の値、もしくは、`rdf:resource`属性のURI値が正しく指定されていない場合にでる警告です。

[出版タイプ](https://schema.irdb.nii.ac.jp/ja/schema/2.0/17)要素の値は統制語彙なので、これらに該当するものが記述されているか確認してください。

## <a name="identifier_type_mismatch">識別子の形式に誤りがあります</a> [_identifier_type_mismatch_]

[jpcoar:identifier](https://schema.irdb.nii.ac.jp/ja/schema/2.0/18)（識別子）や [jpcoar:sourceIdentifier](https://schema.irdb.nii.ac.jp/ja/schema/2.0/24)（収録物識別子）、[jpcoar:relatedIdentifier](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20-.1)（関連識別子）などにおいて記述された識別子は、一定の形式での記述が必要です。
この警告は、その形式記述に誤りが含まれた場合に出力されます。

たとえば、識別子の種類が`DOI`であれば `https://doi.org/10.` から始まるURI文字列ですし、`HDL`（Handle）であれば `http://hdl.handle.net/` から始まるURI文字列となります。

また、[jpcoar:identifierRegistration](https://schema.irdb.nii.ac.jp/ja/schema/2.0/19)（ID登録）要素における場合は、{prefix}/{suffix} という形式になります。
たとえば、 `10.18926/AMO/54590` といった文字列形式になっているかを確認してください。

## <a name="identifier_type_pmid">識別子として「PMID」は現在のところ非対応です</a> [_identifier_type_pmid_]

[jpcoar:identifierRegistration](https://schema.irdb.nii.ac.jp/ja/schema/2.0/19)（ID登録）要素の属性 `identifierTpe` への値 `PMID` の指定は現在、非対応となっています。

`JaLC`, `Crossref`, `DataCite`のいずれかを指定していることを確認してください。

## <a name="identifier_registration_doi_mismatch">DOI登録に記述したDOIがメタデータ識別子として記述されていません</a>

[jpcoar:identifierRegistration](https://schema.irdb.nii.ac.jp/ja/schema/2.0/19)（ID登録）要素で、当該メタデータに対して登録したDOI識別子は、[jpcoar:identifier](https://schema.irdb.nii.ac.jp/ja/schema/2.0/18)（識別子）においても記述することが推奨されています。

[jpcoar:identifierRegistration](https://schema.irdb.nii.ac.jp/ja/schema/2.0/19)（ID登録）要素では[jpcoar:identifier]は `{prefix}/{suffix}`形式で、(https://schema.irdb.nii.ac.jp/ja/schema/2.0/18)（識別子）要素では`https://doi.org/{prefix}/{suffix}`のURI形式で記述する必要があるなど、記述すべき形式が異なる点にも留意してください。

## <a name="identifier_type_obsolete">非推奨の識別子が記述されています</a> [_identifier_type_obsolete_]

[jpcoar:relatedIdentifeir](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20-.1)（関連識別子）や
[jpcoar:funderIdentifier](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.1)（助成機関識別子）、
[jpcoar:sourceIdentifeir](https://schema.irdb.nii.ac.jp/ja/schema/2.0/24)（収録物識別子）の属性 `identifierType` において、非推奨となっている識別子が指定されています。

[関連識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20-.1)では `ISSN`, `NAID` の2種類が非推奨です。前者は `PISSN`または`EISSN`の使用が推奨され、後者は `CRID`での記述に置き換えることが推奨されます。

[収録物識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/24)でも、`ISSN`の使用が非推奨で、`PISSN`または`EISSN`の使用が推奨されています。

[助成機関識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.1)では、`GRID`の使用が非推奨です。`ROR`に置き換えることが推奨されています。

## <a name="vor_relation_not_found">関連情報に出版者版の情報が記述されていません</a> [_vor_relation_not_found_]

「出版社版」以外の情報が掲載されているにもかかわらず、出版社版への関連情報が記述されていない場合にでる警告です。

[oaire:version](https://schema.irdb.nii.ac.jp/ja/schema/2.0/17)において `VoR` 等の「出版社版」以外の情報を登録した場合、[jpcoar:relation](https://schema.irdb.nii.ac.jp/ja/schema/2.0/20)（関連情報）要素において、`relationType="isVersionOf"` 属性付きで、出版社版への情報を記述することが推奨されています。

## <a name="award_number_format_error">研究課題番号の記述形式が推奨形式と異なります</a> [_award_number_format_error_]

[jpcoar:awardNumber](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.5)（研究課題番号）の記述における番号形式が `JGN` で期待されている書式と異なります。
原則、`JGN`に基づく研究課題番号は `JP1234567890` のような `JP`から始まる英数字文字列になります。

## <a name="award_number_type_not_supported">研究課題番号の種別に非推奨の値が記述されています</a> [_award_number_type_not_supported_]

[jpcoar:awardNumber](https://schema.irdb.nii.ac.jp/ja/schema/2.0/23-.5)（研究課題番号）要素の種類を示す属性 `awardNumberType` に非対応の値が記述されています。
この属性の値には `JGN` (Japan Grant Number) 以外は対応していません。

## <a name="volume_unnecessary_chars">巻号情報に不要な語句が含まれています</a> [_volume_unnecessary_chars_]

[jpcoar:volume](https://schema.irdb.nii.ac.jp/ja/schema/2.0/26)（巻）および [jpcoar:issue](https://schema.irdb.nii.ac.jp/ja/schema/2.0/27)（号）の要素には、巻号の情報を可能な範囲でアラビア数字に置き換えて記述することが推奨されています。

「2002号」や「Vol.18」のように、余計な文字列を付加して記述している場合に、この警告がでます。

## <a name="dissertation_details_not_found">学位論文に必要な詳細情報の一部が記述されていません</a> [_dissertation_details_not_found_]

博士学位論文を掲載する際は、
[jpcoar:dissertationNumber](https://schema.irdb.nii.ac.jp/ja/schema/2.0/31)（学位授与番号）,
[jpcoar:degreeName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/32)（学位名）,
[jpcoar:dateGranted](https://schema.irdb.nii.ac.jp/ja/schema/2.0/33)（学位授与年月日）,
[jpcoar:degreeGrantor](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34)（学位授与機関）の情報を漏れなく記述することが推奨されています。

特に、学位規則改正（2013年4月1日）以降に授与された博士論文を登録する場合は必須となっています。

## <a name="dissertation_number_format">学位授与番号の記述形式が異なります</a> [_dissertation_number_format_]

博士学位論文を掲載する際は、[dcndl:dissertationNumber](https://schema.irdb.nii.ac.jp/ja/schema/2.0/31)（学位授与番号）の値は「甲第5384号」のような形式で記述することが推奨されています。
この形式にあわない場合にでる警告です。

## <a name="degree_name_english">学位名の英語名が記述されていません</a> [_degree_name_english_]

博士学位論文を掲載する際は、[dcndl:degreeName](https://schema.irdb.nii.ac.jp/ja/schema/2.0/32)（学位名）の値は「博士（工学）」のような日本語表記にくわえて、国際流通に鑑みて、英語名称（`xml:lang="en"`属性を付ける）を記述することが推奨されています。

英語名称が記述されていない場合にでる警告です。

## <a name="degree_grantor_kakenhi_missing">学位授与機関の情報に科研費機関番号が記述されていません</a> [_degree_grantor_kakenhi_missing_]

[学位授与機関識別子](https://schema.irdb.nii.ac.jp/ja/schema/2.0/34-.1)の`nameIdentifierScheme`属性に `kakenhi` 以外の値が指定されています。

学位授与機関識別子には、「科研費機関番号」以外を指定することはできません。
特に、学位規則改正（2013年4月1日）以降に授与された博士論文には、学位授与機関の科研費機関番号の記入が必須となっています。

## <a name="original_language_format">原文の言語の記述形式に誤りがあります</a> [_original_language_format_]

[dcndl:originalLanguage](https://schema.irdb.nii.ac.jp/ja/schema/2.0/38)（原文の言語）要素は、ISO-639-3 言語コードにより記述することが推奨されています。

`eng` や `jpn` といった3桁英数字以外での記述がされている場合に、この警告が表示されます。

## <a name="objecttype_not_found"></a><a name="objectype_not_found">本文URLの種類を示すobjectTypeが記述されていません</a> [_objecttype_not_found_]

[jpcoar:URI](https://schema.irdb.nii.ac.jp/ja/schema/2.0/43-.1)（本文URI）を記述する際は、その本文の種類を示す属性`objectType`をあわせて記述することが推奨されています。

この属性`objectType`が記述されていない場合に、この警告がでます。

## <a name="mimetype_format">ファイルフォーマットの記述形式に誤りがあります</a> [_mimetype_format_]

[jpcoar:mimeType](https://schema.irdb.nii.ac.jp/ja/schema/2.0/43-.2)（ファイルフォーマット）要素を記述する際は、IANA に登録されている MIME メディアタイプから選択して記述することが推奨されています。

`application/pdf`や`text/plain`などのMIMEメディアタイプの形式に即していない値が記述されている場合に、この警告がでます。

## <a name="extent_format">ファイルサイズの情報にアラビア数字が含まれていません</a> [_extent_format_]

[jpcoar:extent](https://schema.irdb.nii.ac.jp/ja/schema/2.0/43-.3)（サイズ）要素は、数値はアラビア数字を半角で記入することが推奨されています。

半角英数字列を含まない記述がある場合に、念のため、この警告をだしています。

