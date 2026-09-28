# 試験公開中のSPARQLエンドポイントの使い方

SPARQLエンドポイントは以下のURLからアクセスできます（試験公開中）: https://dydra.com/masao/jp-textbook/@query

## 表形式のデータを得る方法

1. SPARQLエンドポイントのリンクをたどります。
2. 右上の入力フォームにSPARQL文を入力します。
3. 「Run」ボタンをクリックします。
4. 右下に表形式で表示されるのでコピーします
5. Excelにペーストします。

## jsonデータを得る方法

1. SPARQLエンドポイントのリンクをたどります。
2. 「Endpoint URL」をクリックします。
3. ポップアップウインドウが出てくるので、そこに表示されるURLをコピーします。( https://dydra.com/masao/jp-textbook/sparql )
5. そのURLをウェブブラウザにペーストします。
6. そのURLの後ろに ?query= を入力します( https://dydra.com/masao/jp-textbook/sparql?query= )。
7. 実行したいSPARQL文(注：SPARQL文中に # がある場合は、 %23 に置換したもの)をその後ろにペーストしEnterキーを押します。
9. すると、json でデータが表示されます。
10. ブラウザ上で右クリックして「名前を付けて保存」としてファイルとして保存します。

## jsonデータをCSVやTSVに変換する方法(jqコマンドを使用する方法）

jqコマンドを使う方法が簡単です。インストールして使います。

使い方は、https://matthewlincoln.net/2015/06/04/jq-and-sparql.html を参照します。
（csvにするやり方が書いてあります）

TSVにする場合は、`@csv`を`@tsv`にすればよい。

```sh
jq -r '.head.vars as $fields | ($fields | @tsv), (.results.bindings[] | [.[$fields[]].value] | @tsv)' sparql.json > sparql.tsv
```

## jsonデータをTSVに変換する方法（rubyを使う方法）

以下のようなruby を実行します（ワンライナーコマンドです）。

この例は、file.json ファイルをTSVとして標準出力するものです。

```ruby
ruby -rjson -e 'd=JSON.load(ARGF);d["results"]["bindings"].each do |e| puts [ e["s"]["value"], e["textbook"]["value"], e["page"]["value"], e["title"]["value"], e["unit1"] ? e["unit1"]["value"] : "", e["unit2"] ? e["unit2"]["value"] : "", e["unit3"] ? e["unit3"]["value"] : "", e["unit4"] ? e["unit4"]["value"] : "" ].join("\t");end' file.json
```

### このrubyを実行したときのSPARQLの例

（注：SPARQL文中に # がある場合は、 %23 に置換すること）

```ttl
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX textbook: <https://w3id.org/jp-textbook/>
PREFIX schema: <http://schema.org/>

SELECT * WHERE {
?s a textbook:TeachingUnit.
?s textbook:school textbook:school\/小学校.
?s textbook:authorizedYear "2023"^^<http://www.w3.org/2001/XMLSchema#gYear>.
?s schema:name ?title.
?s schema:workExample/schema:isPartOf ?textbook .
?s schema:workExample/schema:pagination ?page .
 optional { ?s textbook:unit1 ?unit1 }.
 optional { ?s textbook:unit2 ?unit2 }.
 optional { ?s textbook:unit3 ?unit3 }.
 optional { ?s textbook:unit4 ?unit4 }.
} LIMIT 10
```

　（LIMIT 10 を消せば全部出力されます）

### このrubyを実行したときのjson の例

```json
{ "head": { "vars": [ "page", "s", "textbook", "title", "unit1", "unit2", "unit3", "unit4" ] },
   "results": {
   "bindings": [
 { "page": {"type":"literal", "value":"43"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000000972"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/308"},
     "title": {"type":"literal", "value":"気をつけよう"} },
 { "page": {"type":"literal", "value":"26"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000001031"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/310"},
     "title": {"type":"literal", "value":"歯の成長"} },
 { "page": {"type":"literal", "value":"28"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000000950"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/507"},
     "title": {"type":"literal", "value":"ヒヤリハット"} },
 { "page": {"type":"literal", "value":"85"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000001078"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/511"},
     "title": {"type":"literal", "value":"心と体のＳＯＳ"} },
 { "page": {"type":"literal", "value":"33"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000001042"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/510"},
     "title": {"type":"literal", "value":"熱中症に注意"} },
 { "page": {"type":"literal", "value":"17"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000000966"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/308"},
     "title": {"type":"literal", "value":"スマートフォン・タブレットと生活のリズム"} },
 { "page": {"type":"literal", "value":"21"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000000941"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/307"},
     "title": {"type":"literal", "value":"明るさと目のけんこう"} },
 { "page": {"type":"literal", "value":"43"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000000933"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/506"},
     "title": {"type":"literal", "value":"胸骨圧迫とAED"} },
 { "page": {"type":"literal", "value":"69"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000001073"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/511"},
     "title": {"type":"literal", "value":"たばこのけむりの中の有害物質と警告表示"} },
 { "page": {"type":"literal", "value":"15"},
     "s": {"type":"uri", "value":"https://w3id.org/jp-textbook/AB100000001029"},
     "textbook": {"type":"uri", "value":"https://w3id.org/jp-textbook/小学校/2023/保健/310"},
     "title": {"type":"literal", "value":"スマートフォンなどの使い方と生活のリズム"} } ] } }
```

## クエリ例

### 教科書のタイトル数を抽出する

```sparql
select (count(*) as ?count) where { 
?s a <https://w3id.org/jp-textbook/Textbook>
} 
```

### 現行の学習指導要領に対応した教科書一覧を出力する

```ttl
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX textbook: <https://w3id.org/jp-textbook/>
PREFIX schema: <http://schema.org/>

SELECT ?s ?title ?publisher ?subject (GROUP_CONCAT(?grade; SEPARATOR=", ") AS ?grades)
WHERE {
  ?s a textbook:Textbook .
  ?s schema:publisher ?publisher .
  ?s schema:name ?title .
  ?s textbook:subject ?subject .
  ?s textbook:curriculum ?curriculum .
  FILTER(
    ?curriculum IN (
      <https://w3id.org/jp-textbook/curriculum/小学校/2020>,
      <https://w3id.org/jp-textbook/curriculum/中学校/2021>,
      <https://w3id.org/jp-textbook/curriculum/高等学校/2022>
    )
  )
  OPTIONAL { ?s textbook:grade ?grade . }
}
GROUP BY ?s ?title ?publisher ?subject
```

### 使用年度が2024年度の小学校の教科書のタイトル数を抽出する

```sparql
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX t: <https://w3id.org/jp-textbook/>
PREFIX nier: <http://dl.nier.go.jp/library/vocab/>

SELECT (COUNT(*) AS ?count)
WHERE {
  ?s a <https://w3id.org/jp-textbook/Textbook> .
  ?s t:school <https://w3id.org/jp-textbook/school/小学校> .
  ?s t:usageYear "2024"^^xsd:gYear .
}
```

### 教科書単元タイトルに特定の文字列を含むものを抽出する

以下、「川」の箇所に他の文字列を入れたり、正規表現で条件を書いたりすれば、抽出内容を変えられます。

```sparql
select * where { 
  ?s a <https://w3id.org/jp-textbook/TeachingUnit>.
  ?s <http://schema.org/name> ?name.
  FILTER (regex(?name, "川"))
} 
```

### 教科書の対応学年のように複数プロパティに分かれているものをカンマ区切りでまとめて抽出する

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX textbook: <https://w3id.org/jp-textbook/>
PREFIX schema: <http://schema.org/>
select *
where {
  {
  SELECT ?s (GROUP_CONCAT(?grade; SEPARATOR=", ") AS ?grades)
  WHERE {
  ?s a textbook:Textbook .
  ?s textbook:grade ?grade .
  } GROUP BY ?s
  }
?s schema:publisher ?publisher .
?s schema:name ?title .
?s textbook:subject ?subject .
} LIMIT 10
```


### 特定検定年(2023)の特定学校種別(小学校)の教科書単元（大単元、小単元、中単元）を抽出する

```sparql
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX textbook: <https://w3id.org/jp-textbook/>
PREFIX schema: <http://schema.org/>

SELECT * WHERE {
?s a textbook:TeachingUnit.
?s textbook:school textbook:school\/小学校.
?s textbook:authorizedYear "2023"^^<http://www.w3.org/2001/XMLSchema#gYear>.
?s schema:name ?title.
?s schema:workExample ?example.
?example schema:isPartOf ?textbook.
?example schema:pagination ?page.

 optional { ?s textbook:unit1 ?unit1 }.
 optional { ?s textbook:unit2 ?unit2 }.
 optional { ?s textbook:unit3 ?unit3 }.
 optional { ?s textbook:unit4 ?unit4 }.
}
```

### 教科書と編修趣意書とで対応する教科（または種目）が異なるものを抽出する

種目編：
```sparql
PREFIX t: <https://w3id.org/jp-textbook/>
select ?subject ?csubject ?s ?c where {
?s a t:Textbook.
?s t:school t:school\/小学校.
?s t:subject ?subject.
?c a t:CompilingProspectus.
?c t:textbook ?s.
?c t:subject ?csubject.
filter (?csubject != ?subject)
}
```

教科編：
```Sparql
PREFIX t: <https://w3id.org/jp-textbook/>
select ?subject ?csubject ?s ?c where {
?s a t:Textbook.
?s t:subjectArea ?subject.
?c a t:CompilingProspectus.
?c t:textbook ?s.
?c t:subjectArea ?csubject.
filter (?csubject != ?subject)
}
```

### 教科書とその教科書の編修趣意書の指導要領対照表のPDFページを抽出する

```sparql
PREFIX textbook: <https://w3id.org/jp-textbook/>
PREFIX schema: <http://schema.org/>
select ?t ?url ?page where { 
?t a textbook:Textbook.
?c textbook:textbook ?t.
?c schema:hasPart ?chap.
?chap textbook:chapterType textbook:CPMappingACTable.
?chap schema:pagination ?page.
?c schema:url ?url.
} limit 10
```

### 教科書記号と編修趣意書の科目名での異なりを見つける

（教科書記号に「基」が含まれるのに、編修趣意書の種目名に「基礎」が含まれないもの）
```sparql
PREFIX t: <https://w3id.org/jp-textbook/>
PREFIX nier: <http://dl.nier.go.jp/library/vocab/>
select ?item ?s where {
?s a t:Textbook.
?s t:curriculum <https://w3id.org/jp-textbook/curriculum/高等学校/2022>.
?s t:item/nier:recordID ?item.
?s t:textbookSymbol ?symbol.
filter strends(?symbol, "基").
MINUS {
?s t:subject ?subject.
filter contains(str(?subject), "基礎").
}
}
```


### 教科書と編修趣意書とで発行者略称が異なるものを抽出する

```sparql
PREFIX t: <https://w3id.org/jp-textbook/>
select * where {
?c a t:CompilingProspectus.
?c t:textbook ?t.
?t <http://schema.org/publisher> ?p.
?c t:publisherAbbreviation ?cabbr.
?p t:publisherAbbreviation ?pabbr.
filter (?cabbr != ?pabbr)
}
```

### 編修趣意書リソースのうち、単元情報と紐づいていないものを抽出する

（特定の検定年(2020)のものに絞って実行）
```
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX schema: <http://schema.org/>
PREFIX textbook: <https://w3id.org/jp-textbook/>

SELECT * WHERE {
  # 編集趣意書のリソースを取得
  ?s a textbook:CompilingProspectus.
  ?s textbook:authorizedYear "2020"^^<http://www.w3.org/2001/XMLSchema#gYear>.
  # 単元情報リソースが存在しないものをフィルタ
  FILTER NOT EXISTS {
    ?unit dct:source ?s .
  }
}
limit 10
```

### 特定の指導要領細目の下位階層の細目リソースを全て抽出する

```sparql
PREFIX schema: <http://schema.org/>
PREFIX cs: <https://w3id.org/jp-cos/>
select * where { 
cs:8322203210000000 schema:hasPart+ ?child.
?child cs:sectionNumberHierarchy ?sectionnumbers.
?child cs:sectionText ?sectiontext.
} ORDER BY ASC(?child)
```

### 高校の教科と種目一覧を出力する

2022年の高等学校学習指導要領に対応する「種目名（日本語）」、「種目順」、「種目URI」、「教科名（日本語）」、「教科順」、「教科URI」「共通か専門か」を出力する。


```sparql
PREFIX t: <https://w3id.org/jp-textbook/>
PREFIX qb: <http://purl.org/linked-data/cube#>

SELECT ?nameS ?no ?s ?nameSA ?areaNo ?area ?type
WHERE {
  ?s a <https://w3id.org/jp-textbook/curriculum/Subject> .
  ?s qb:order ?no .
  ?s t:subjectType ?type .
  ?s <http://schema.org/name> ?nameS .
  FILTER(lang(?nameS) = "ja")
  ?area t:hasSubject ?s .
  ?area qb:order ?areaNo .
  ?area <http://schema.org/name> ?nameSA .
  FILTER(lang(?nameSA) = "ja")

  VALUES ?type {
    <https://w3id.org/jp-textbook/curriculum/高等学校/2022/Common>
    <https://w3id.org/jp-textbook/curriculum/高等学校/2022/Special>
  }
}
ORDER BY ?type ?areaNo ?no

```

### 小学校や中学校の教科と種目一覧を出力する

2020年の小学校学習指導要領に対応する「種目名（日本語）」、「種目順」、「種目URI」、「教科名（日本語）」、「教科順」、「教科URI」を出力する。

```SPARQL
PREFIX t: <https://w3id.org/jp-textbook/>
PREFIX qb: <http://purl.org/linked-data/cube#>

SELECT ?nameS ?no ?s ?nameSA ?areaNo ?area
WHERE {
  ?s a <https://w3id.org/jp-textbook/curriculum/Subject> .
  ?s qb:order ?no .
  ?s <http://schema.org/name> ?nameS .
  FILTER(lang(?nameS) = "ja") .

  ?area t:hasSubject ?s .
  ?area qb:order ?areaNo .
  ?area <http://schema.org/name> ?nameSA .
  FILTER(lang(?nameSA) = "ja") .

  <https://w3id.org/jp-textbook/curriculum/小学校/2020> t:hasSubjectArea ?area .
}
ORDER BY ?areaNo ?no
```
中学校は、
`<https://w3id.org/jp-textbook/curriculum/小学校/2020>`を`<https://w3id.org/jp-textbook/curriculum/中学校/2021>`にするとよい