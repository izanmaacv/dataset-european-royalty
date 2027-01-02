# dataset-european-royalty

[相関図ビューアー](https://github.com/izanmaacv/relationship-visualizer) 用のデータです。1485〜1558年の8つの国・公国と王家に関わる32人を、1年刻みで収録しています。

## 見る・使う

- **すぐに見る:** [このデータを開いた画面](https://relationship-visualizer.izanma-acv.workers.dev/?data=izanmaacv/dataset-european-royalty)
- **自分でホストした画面で見る:** 画面のURLの後ろに `?data=izanmaacv/dataset-european-royalty` を付けます。作品の選択欄に常に出すときは、アプリの `src/datasets.ts` に次のURLを加えます。

```
https://raw.githubusercontent.com/izanmaacv/dataset-european-royalty/HEAD/dist/dataset.json
```

自分のデータを作るときのひな形にもできます。

## バージョン

| 項目 | 値 |
|---|---|
| データ形式 | `1.0` |
| 対応するツール | `1.0.0` 以降 |
| 確認 | `node tools/dataset.mjs version` |
| 固定リンク | `?data=izanmaacv/dataset-european-royalty@<tag>` |

## ライセンス

データは [CC0 1.0](LICENSE) で公開します。許可も出典の表示もなしで、商用も含めて自由に使い、直し、配れます。

`tools/` は対象外です。アプリのコードなので、アプリと同じ [MIT License](tools/THIRD_PARTY_LICENSES.txt) です。含まれるZodも MIT License です。

## ファイル

| 場所 | 内容 |
|---|---|
| `meta.json` | 作品名、時間軸、身分、配置の調整 |
| `characters/` | 人物。1人1ファイル |
| `groups/` | 国と王家。1つ1ファイル |
| `dist/dataset.json` | アプリが読み込むファイル。自動で作るので、手で編集しない |
| `tools/dataset.mjs` | 検査と統合の道具。アプリ側の `scripts/dataset.ts` から作ったもの |

書き方は、アプリ側の [DATA_SCHEMA.md](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.md) にあります。

## 直し方

Node.js 24 を使います。インストールするものはありません。

```sh
node tools/dataset.mjs validate .   # 検査だけ
node tools/dataset.mjs build .      # 検査して dist/dataset.json を作る
```

データを直したら `build` を実行し、`dist/dataset.json` も一緒にコミットします。忘れると自動検査が失敗します。

## このデータの決まり

- **表示の時点:** アプリは各年の12月31日の状態を表示します。同じ年のうちに始まって終わった事実は表示されません。例外として、1540年1月〜7月のアン・オブ・クレーヴズの結婚と、キャサリン・ハワードが彼女に仕えたことは、終わりを `1540` と書いて1540年に表示します。
- **登場:** 1485年以前に生まれた人は最初から、ほかの人は生まれた年から登場します。
- **結婚:** 無効とされた結婚だけを終わらせます。死別した夫婦は、家系図でつながりが分かるように残します。
- **国:** その時期に治めた国や、暮らした宮廷で分けます。亡くなった人は、どの国にも属しません。2つの国に属する人は、主な国に `primary` を付けます。
- **家:** 生まれた家です。結婚では変わりません。
- **国どうしの戦争と同盟:** イングランド、フランス、スペイン、ハプスブルク帝国、スコットランド、ブルターニュ、ポルトガル、クレーフェの主な戦争・同盟を収録しています。全ての戦争や外交関係を網羅するものではありません。
- **継子:** 子どもたちとの関わりが深かったキャサリン・パーだけに付けています。

## 出典

生没年、親子、結婚は [Wikidata](https://www.wikidata.org/)（CC0）、国・家・戦争・条約は英語版 Wikipedia で確かめました。人物・国・家および関係の根拠となるページは各グループの `external_links` にあります。研究書や一次史料とは照合していません。

資料で日付が分かれるものは、次のようにしました。

| 内容 | 資料の違い | このデータ |
|---|---|---|
| アン・ブーリンの生年 | 1501年頃、1507年頃 | 1501年頃 |
| アン・オブ・クレーヴズの誕生日 | 1515年6月28日、9月22日 | 1515年 |
| アン・オブ・クレーヴズの結婚の無効 | 1540年7月9日、12日 | 7月9日 |
| クロード・ド・フランスの命日 | 1524年7月20日、26日 | 1524年7月 |
| エレオノーレの命日 | 1558年2月18日、25日 | 1558年2月 |
| フィリップ（端麗公）の誕生日 | 1478年6月22日、7月22日 | 1478年 |

ラフ・ウーイングは、開始候補として示された1542年8月24日ではなく、英語版 Wikipedia が示す1543年12月から収録しています。
