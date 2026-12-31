
[torabo-tsuki LP](https://github.com/sekigon-gonnoc/torabo-tsuki-lp)用のZMKファームウェア

右側（トラックボール側）には、PCに表示したい名前に合わせて次のうち1つを書き込みます。3種類とも同じキーマップを使用します。

| USB・Bluetoothのデバイス名 | 右側のファームウェア |
| --- | --- |
| `torabo-tsuki`（従来版） | `torabo_tsuki_lp_right_central.uf2` |
| `torabo-tsuki-S` | `torabo_tsuki_lp_right_central_S.uf2` |
| `torabo-tsuki-XS` | `torabo_tsuki_lp_right_central_XS.uf2` |

左側は全種類共通の `torabo_tsuki_lp_left_peripheral.uf2` です。すでに同じ44キー版を使用している場合、名前の変更だけなら左側のファームウェアは共通のままです。

S・XS版ではBluetooth名を固定し、保存済みの旧名を読み込まないようにしています。接続先からの名前変更も無効です。同じ44キー版で名前だけを変更するときは、ペアリングを残したまま右側だけを更新してください。

旧名が残る、「接続できません」と表示される、左側の入力が遅れる場合は、[S・XSのBluetooth接続トラブルと復旧手順](docs/bluetooth-troubleshooting.md)を参照してください。

* キーマップはkeymap-editorおよびzmk-studioで編集できます

## S・XS共通の44キー配列

S・XSともにSサイズの44キー配列を使用します。Lサイズの配列と、Sサイズに存在しない22キーの定義を除外しています。

**旧ファームウェアからの移行前に、[移行手順と注意事項](docs/s-size-only.md#移行時の注意)を確認してください。** Studioの保存済みキーマップは新しいキー番号と互換性がありません。確実に消去するためのsettings_resetはBluetoothのペアリング情報なども消去します。

キー番号の対応表、変更範囲、静的検証方法は[Sサイズ専用化の説明](docs/s-size-only.md)を参照してください。ルートのkey-positions.jpgは旧66キー番号の参考画像で、新しい44キー番号には対応していません。
