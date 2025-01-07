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

## jsonデータをTSVに変換する方法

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
?s <http://purl.org/linked-data/cube#order> ?order .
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