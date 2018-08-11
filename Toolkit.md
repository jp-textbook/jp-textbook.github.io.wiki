# Poorman’s Linked Data Toolkit

Turtle形式のRDFデータを、MS Excel、MS Word、テキストエディタのみで作成する方法です。教科書LODのほとんどのリソースはこの方法を使って作成しています。ここでは、そのやり方を紹介します。

## 1.1 基本的な作成の流れ

基本的なやり方としては、以下のような流れになります。

* 1行を1レコードとみなし、いくつかのセルの値を &（文字列結合演算子）でつなげていく
* 出力には、列をコピーし、MS Wordへペーストします (Excel to word)
* MS Word を全コピーし、テキストエディタにペーストします (Word to Text)
* テキストエディタで、文字コードUTF-8で、Turtleファイルとして、保存します（例： “filename.ttl”） (Turtle)

## 例：学校のRDF

作成の流れについて、次の「学校」のRDFを例にとって、順を追って説明します。

![学校のRDF](https://user-images.githubusercontent.com/1328499/43992688-d57384f2-9dbc-11e8-99b1-28e41fa3e803.png)

```turtle
@prefix schema: <http://schema.org/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
<https://w3id.org/jp-textbook/school/小学校> a <https://w3id.org/jp-textbook/School>;
  schema:name "小学校"@ja;
  schema:name "しょうがっこう"@ja-Hira;
  schema:name "Elementary School"@en;
  owl:sameAs <http://ja.dbpedia.org/resource/小学校>.
```
ここに挙げたのは、「小学校」の部分のみを抜き出したものです。全ttlは[school-20180713.ttl]( https://w3id.org/jp-textbook/school-20180713.ttl)を参照してください。また、図は、[RDFグラフの視覚化 Turtle, Microdata, JSON-LD, RDF/XML, TriG](https://www.kanzaki.com/works/2009/pub/graph-draw)を使って作成しています。

## Exelで1行1レコードのデータを作成します。

![Excel（1行1レコードのデータ）の画面](https://user-images.githubusercontent.com/1328499/43992838-87d7ac98-9dbf-11e8-92ed-13e05ff0c27b.png)

1行目は、「小学校」の情報が入力されており、2行目は「中学校」、3行目は「高等学校」の情報が入力されています。
このように、1行に1レコードを入力します。
1列目は日本語の名称、2列目は名称のふりがな表記、3列目は英語名称を入力しています。
