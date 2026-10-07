# 教科書LODのロードマップ

教科書の書誌情報は、国立教育政策研究所教育図書館の蔵書情報のデータが入力されたタイミングでLOD化しています。
教科書編修趣意書の情報は、[教科書編修趣意書](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1364484.htm)でPDF公開されるタイミングで順次LOD化しています。
新しいものを優先的にLOD化しています。

以下の表の「教科書」は[教科書](https://jp-textbook.github.io/about.html#TextbookShape)リソースのことです。
「教科書」がLODとして公開済みになると、教科書リソースのページが作られ、教科書のタイトルや著者、教科などの基本的な情報が閲覧できます。
注：「教科書」の情報は国立教育政策研究所教育図書館の蔵書情報のデータをもとに作成している都合により、教科書蔵書データが使用年度の8月頃にデータ登録が完了するため、教科書の書誌情報が公開される前に「教科書編修趣意書」や「単元」が公開されてしまう場合があります。

表中の「教科書編修趣意書」は[教科書編修趣意書](https://jp-textbook.github.io/about.html#CompilingProspectusShape)リソースのことです。
「教科書編修趣意書」がLODとして公開済みになると、教科書リソースのページに「学習指導要領との対照表と配当授業時数表（編修趣意書）」リンクが付与されて、教科書の目次に近い情報をすぐにみられるようになります。

表中の「単元」は[単元](https://jp-textbook.github.io/about.html#TeachingUnitShape)リソースのことです。「単元」がLODとして公開済みになると、教科書リソースのページに各単元の情報が表示されて教科書の目次に近い情報をすぐにみられるようになります。
また、それぞれの単元リソースのページでは、その単元に関連するNHK for School動画などを検索できるようになります。

表中の「配当時数」は、[配当時数](https://jp-textbook.github.io/about.html#DurationLUShape) リソースのことです。「配当時数」がLODで公開済みになると、単元リソースのページでその単元の配当時数を見られるようになります。配当時数は、代表的な値や幅がある場合は最大値や最小値なども数値で入力しています。

## ロードマップ：対応学習指導要領ごと

学習指導要領改訂時期 | [教科書](https://jp-textbook.github.io/about.html#TextbookShape) | [教科書編修趣意書](https://jp-textbook.github.io/about.html#CompilingProspectusShape) | [単元](https://jp-textbook.github.io/about.html#TeachingUnitShape) | [配当時数](https://jp-textbook.github.io/about.html#DurationLUShape) | 備考
--- | --- | --- | --- | --- | ---
現行学習指導要領（平成29・30・31年改訂） | :white_check_mark:公開済※1 | :white_check_mark:公開済 | :white_check_mark:公開済※2 | :white_check_mark:公開済※2 | 
旧学習指導要領（平成20・21年改訂） | :white_check_mark:公開済 | :white_check_mark:公開済 | 未定 | 未定 | （編集趣意書情報は一部ウェブ公開あり）
旧学習指導要領（平成10・11年改訂） | :white_check_mark:公開済 | - | - | - | （編集趣意書情報はウェブ公開なし）
旧学習指導要領（平成元年改訂） | :white_check_mark:公開済 | - | - | - | （編集趣意書情報はウェブ公開なし）
旧学習指導要領（昭和52・53・54年改訂以前） | 未定 | - | - | - | （編集趣意書情報はウェブ公開なし）

* ※1基本データの新規分は教科書使用年度の8月頃に順次公開予定
* ※2の新規分の詳細は下記別表を参照のこと

## ロードマップ：教科書編修趣意書と単元について

以下は、文部科学省[教科書編修趣意書](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1364484.htm)でPDF公開されているページごとにLOD化のロードマップをまとめたものです。ウェブ公開されている全ての教科書編修趣意書をリストアップしています。

### 現行の学習指導要領に対応した教科書

Link | PDF数 | 共通教科 | 専門教科 | [教科書](https://jp-textbook.github.io/about.html#TextbookShape) | [教科書編修趣意書](https://jp-textbook.github.io/about.html#CompilingProspectusShape) | [単元](https://jp-textbook.github.io/about.html#TeachingUnitShape)| [配当時数](https://jp-textbook.github.io/about.html#DurationLUShape)
-- | -- | -- | -- | -- | -- | -- | --
[小学校（令和4年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00075.html) | 197 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[小学校（平成30年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1384935.htm) | 228 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[中学校（令和5年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00088.html) | 133 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[中学校（令和2年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00013.html) | 1 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[中学校（令和元年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00001.html) | 132 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[高等学校（令和7年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00114.html) | 220 | 196 | 24 | 2027年8月ごろ予定 | 2026年10頃予定 | 未定 | 未定
[高等学校（令和6年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00100.html) | 253 | 236 | 17 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | 未定
[高等学校（令和5年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00098.html) | 1 | 1 | 0 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[高等学校（令和4年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00060.html) | 76 | 45 | 31 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[高等学校（令和3年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_00014.html) | 239 | 189 | 50 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済
[高等学校（令和2年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/mext_01374.html) | 301 | 253 | 48 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済 | :white_check_mark:公開済

### 旧学習指導要領（平成20・21年改訂）に対応した教科書

Link | PDF数 | 共通教科 | 専門教科 | [教科書](https://jp-textbook.github.io/about.html#TextbookShape) | [教科書編修趣意書](https://jp-textbook.github.io/about.html#CompilingProspectusShape) | [単元](https://jp-textbook.github.io/about.html#TeachingUnitShape) | [配当時数](https://jp-textbook.github.io/about.html#DurationLUShape)
-- | -- | -- | -- | -- | -- | -- | --
[中学校（平成29年度検定）　※特別の教科　道徳のみ](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1404425.htm) | 24 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | 未定 | 未定
[中学校（平成26年度検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1364525.htm) | 104 | - | - | :white_check_mark:公開済 | :white_check_mark:公開済 | 未定 | 未定
[高等学校（平成26年度以降検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1364528.htm) | 528 | 487 | 41 | :white_check_mark:公開済 | :white_check_mark:公開済 | 未定 | 未定
[高等学校（平成25年度以前検定）](https://www.mext.go.jp/a_menu/shotou/kyoukasho/tenji/1367018.htm) | 112 | 112 | 0 | :white_check_mark:公開済 | :white_check_mark:公開済 | 未定 | 未定
