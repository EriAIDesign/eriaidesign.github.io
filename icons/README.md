# アプリアイコン

アプリのアイコン画像を `<slug>.png` の名前で配置する。

配置済み（192px、背景は不透明）：

- `copin.png`
- `calppy.png`
- `tametoko.png`
- `graphooo.png`
- `denki-no-kobako.png`
- `ebikani.png`
- `sakusen.png`
- `nowwall.png`

フォールバックの文字は画像の下に残るため、透過PNGは置かない（角から文字が透ける）。

画像が無い、または読み込めない場合は、`index.html` の `.icon-fallback` に指定した文字が表示される。
