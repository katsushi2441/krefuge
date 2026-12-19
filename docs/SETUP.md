# 設置手順書 — Kurage 避難所マップ (krefuge)

PostGIS も Docker も要りません。Python と GDAL だけで動きます。

## 1. 動作条件

- Linux (Ubuntu 22.04 で動作確認)
- Python 3.10 以上
- GDAL (`ogr2ogr` コマンド) — `sudo apt install gdal-bin`
- ディスク 400MB 程度 (取り込み後は 30MB)
- メモリ 1GB 以上

徒歩時間を道路網で計算する場合のみ Valhalla が必要です(後述。無くても動きます)。

## 2. 展開と依存

GitHub から取得する場合:

```bash
git clone https://github.com/katsushi2441/krefuge.git
cd krefuge
python3 -m venv .venv
.venv/bin/pip install fastapi "uvicorn[standard]" requests
```

ZIP で受け取った場合は `unzip krefuge.zip -d /opt/krefuge && cd /opt/krefuge` のあと、同じく venv を作ります。
以降のコマンドはすべてこのフォルダ（`app/` と `scripts/` がある場所）で実行します。

Python 3.10 未満では起動時に `TypeError: unsupported operand type(s) for |` で止まります（型の書き方が 3.10 以降のもののため。2026-12-19 に 3.8 で確認）。

## 3. データの取得

国土地理院の全国 Shapefile を取得します。**再配布物には含まれていません**(最新版を使っていただくためです)。

```bash
mkdir -p data
cd data
curl -L -o hinanbasho.zip \
  "https://www.geospatial.jp/ckan/dataset/db74071f-cd0a-406d-ba3d-57c7a25d9925/resource/4db1e885-f688-4a92-aec0-f9ebf960c402/download/00.zip"
unzip -q hinanbasho.zip -d zenkoku   # 展開後 約280MB（ZIP は約6MB）

# 市町村別の公開日・最終更新日(判定結果に「いつ時点か」を出すのに使う)
curl -o publicHistoryListData.csv \
  "https://hinanmap.gsi.go.jp/hinanjocp/defaultFtpData/publicHistoryCSV/publicHistoryListData.csv"
cd ..
```

`data/publicHistoryListData.csv` はリポジトリにも入っていますが、取得時点のものなので上のとおり取り直してください。
全国ファイル1本で 115,447件・取り込み約3秒です。都道府県だけに絞る必要はありません（DB は約22MB）。

配布元: https://www.geospatial.jp/ckan/dataset/hinanbasho

## 4. 取り込み

`--vintage` にデータ時点(ダウンロードした版の日付)を必ず渡します。
**省略するとエラーになります。** 時点が分からないデータで判定させないための仕様です。

```bash
.venv/bin/python scripts/load_shelters.py --vintage 2026-06-12
```

`--vintage` の日付は自分で調べます。上の例の日付をそのまま書き写さないでください。
Shapefile の `all.dbf` の更新日が目安です。

```bash
ogrinfo -so -al 'data/zenkoku/00_全国/all.shp' | grep DBF_DATE_LAST_UPDATE
```

成功すると件数と災害種別ごとの内訳が出ます。

```
  取り込み: 115,447件 / 都道府県 47 / 市町村時点 1747件
    洪水                      71,783
    崖崩れ・土石流・地すべり            67,289
    ...
```

## 5. 起動

```bash
.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
```

ポート番号は例です。空いている番号を使ってください。外部から直接見せる場合だけ `--host 0.0.0.0` にします。

常駐させる場合は `systemd/krefuge.service` の `WorkingDirectory` と `ExecStart` のパス・ポートを自分の環境に書き換えて設置します。

```bash
cp systemd/krefuge.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now krefuge
```

`Restart=always` を入れてあります。停止シグナルを受けても自動で復帰します。

## 6. 動作確認

```bash
curl 'http://127.0.0.1:8000/healthz'
# {"status":"ok","shelters":115447,"data_vintage":"2026-06-12"}

curl -G 'http://127.0.0.1:8000/api/check' \
  --data-urlencode 'q=名古屋市中川区富田町' --data 'hazard=flood'
```

返る JSON の主な項目: `shelters`（近い順の候補。`walk_minutes`・`distance_m`・`hazards`）、
`walk_basis`（徒歩時間の根拠）、`data_vintage` と `vintage_scope`（その市町村の時点）。
`hazard` を `flood` と `quake` で変えると候補が入れ替わります（2026-12-19 確認: 富田町では洪水2位が豊治コミュニティセンター、地震2位が一色中学校）。
不正な `hazard` は 400 を返します。

住所検索は国土地理院の地名検索APIを使うので、インターネット接続が要ります。

### 地域ページ用の統計（任意）

画面の市区町村ページ・政令市の区ページを出す場合は、取り込みのあとに次を実行してから起動します。
無くても判定APIは動きます（起動時に「muni_stats を読めません」などと出るだけです）。

```bash
.venv/bin/python scripts/build_muni_stats.py
.venv/bin/python scripts/build_ward_stats.py
```

## 7. 徒歩時間を道路網で計算する (任意)

無くても動きます。その場合は直線距離×徒歩80m/分で計算し、
**結果にその旨が明記されます**(`walk_basis`)。黙って精度を落とすことはしません。

Valhalla を使わない場合も `KREFUGE_VALHALLA` は設定しておくと確実です。
未設定のときはコード内の既定の接続先を試し、たまたま別のサービスがそこで動いていると
意図しない相手に問い合わせることになります。使わない場合は、何も動いていない番号を指定します。

```bash
KREFUGE_VALHALLA=http://127.0.0.1:9 .venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
# 結果の walk_basis が「直線距離×徒歩80m/分（道路網エンジン未応答のため代替）」になる
```

道路網で計算するには Valhalla を立て、環境変数で指すだけです。

```bash
KREFUGE_VALHALLA=http://127.0.0.1:8002 .venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000
```

krefuge が Valhalla に求めるのは、`/sources_to_targets` が `costing: pedestrian` で応答することだけです。
Valhalla の構築は Valhalla 公式の Docker イメージ（`ghcr.io/valhalla/valhalla-scripted`）の説明に従います。
参考として、当社が使っている設定の要点を書きます。

```bash
mkdir -p valhalla_data
docker run -d --name valhalla -p 127.0.0.1:8002:8002 \
  -v "$PWD/valhalla_data:/custom_files" \
  -e tile_urls=https://download.geofabrik.de/asia/japan-latest.osm.pbf \
  -e serve_tiles=True -e build_admins=False -e build_time_zones=False \
  -e build_elevation=False -e build_transit=False \
  ghcr.io/valhalla/valhalla-scripted:latest
docker logs -f valhalla    # タイルの作成が終わるまで待つ
```

- 全国版の目安（当社の実績）: OSM データ約2.5GB、作成後のタイル約3.4GB＋同じ大きさの tar 約3.4GB。
  ダウンロード後のタイル作成は約10分でした。ディスクは10GB程度を見込んでください。
- 一部の地域だけで足りる場合は、Geofabrik の地方別ファイル（例: 中部 `asia/japan/chubu-latest.osm.pbf`）を
  `tile_urls` に指定すると小さく早く作れます。地方別ファイルでの所要時間は当社では測っていません。
- 2回目以降の起動では既存のタイルを使います（`use_tiles_ignore_pbf=True` が既定）。
  OSM を新しくしたいときはタイルを消して作り直します。

## 8. レンタルサーバーから公開する (任意)

社内利用だけなら不要です。外部公開する場合、`php/krefuge.php` をレンタルサーバーに置き、
同じディレクトリに `krefuge_config.php` を作ります。

```php
<?php define('KREFUGE_BACKEND', 'http://あなたのサーバー:8000');
```

`https://example.com/krefuge.php/` (**末尾スラッシュ必須**) で開きます。

## 9. データの更新

指定緊急避難場所は随時更新されます。**年1回程度の再取得を推奨**します。
手順3〜4をもう一度実行するだけです(`--vintage` を新しい日付にしてください)。

## ご利用上の注意 (国土地理院の規約により必須)

第三者に情報提供する場合、以下が正確に伝わるようにしてください。**画面から外さないでください。**

- 本データは市町村長が指定した情報を各市町村に登録いただいたものです
- **最新でない場合や未掲載の場合があります。**最新かつ詳細の状況は必ず当該市町村にご確認ください
- 「指定緊急避難場所」と「指定避難所」は異なります
- 指定緊急避難場所は**災害種別ごとに指定**されています

出典表示「国土地理院『指定緊急避難場所データ』を加工して作成」は CC BY 4.0 の要件です。

## トラブル

| 症状 | 原因と対処 |
| --- | --- |
| 取り込みで `UnicodeDecodeError` | `ogr2ogr` に `-lco ENCODING=UTF-8` を付けていませんか。`.cpg` が UTF-8 なので二重変換で壊れます |
| `ogr2ogr: not found` | `sudo apt install gdal-bin` |
| 徒歩時間が実際より短い | Valhalla 未接続で直線計算に退避しています。結果の `walk_basis` を確認してください |
| 住所が見つからない | 国土地理院の地名検索APIの結果に依存します。町丁目まで入れると当たりやすくなります |
