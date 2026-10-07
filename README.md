# DFR0550 bezel

[日本語](#日本語) | [English](#english)

License: GPL-3.0

---

## 日本語

DFRobot DFR0550(5インチ DSI タッチスクリーン、800×480)を、厚さ 1mm のパネル(機器の前面パネルなど)に取り付けるためのベゼルと裏蓋です。DFR0550 の裏には Raspberry Pi 4 を載せます。OpenSCAD で作っていて、寸法はファイル先頭の値で変えられます。単位は mm です。

### しくみ

```
  前面                                              背面
  │ ベゼル │ パネル 1mm │ 裏蓋                         │
  │  窓    │  切り抜き   │  USB/LAN・HDMI・USB-C・GPIO・ファン │
  └──── 裏蓋の外から M3×10 で、ベゼルのインサートに締める ────┘
```

- ベゼルはパネルの前に、裏蓋はパネルの後ろに置き、パネルを挟みます。
- DFR0550 はベゼルの内側の L 字ガイドで位置を決め、裏蓋の柱で裏から押さえます。
- DFR0550 の取付穴(113 × 68)は表側が液晶で覆われているので、ベゼルには穴をあけていません。

### ファイル

| ファイル | 内容 |
|---|---|
| `5_in_lcd_case_front_bezel15.scad` | OpenSCAD のデータ。ベゼル・裏蓋・パネルの切り抜きを `mode` で切り替えて出力する |
| `5_in_lcd_case_front_bezel15.stl` | ベゼル(印刷用) |
| `5_in_lcd_case_back_cover.stl` | 裏蓋(印刷用。背面を下にした向き) |
| `5_in_lcd_panel_cutout_1mm.dxf` | 1mm パネルの切り抜き |
| `LCDケース前面_図面_M3インサート.pdf` | 取り付け図(日本語) |
| `LCD_case_front_drawing_M3_insert_EN.pdf` | 取り付け図(英語) |

### OpenSCAD の mode

| mode | 出力 |
|---|---|
| 1 | ベゼル(印刷用) |
| 2 | 裏蓋(印刷用、背面を下にした向き) |
| 3 | 組み立て確認(パネル・DFR0550・Pi4 は半透明) |
| 4 | 1mm パネルの切り抜き(2D。DXF で書き出す) |

コマンドラインでは `openscad -D mode=2 -o back_cover.stl 5_in_lcd_case_front_bezel15.scad` のように指定します。OpenSCAD 2021.01 で確認しています。

### ベゼル

| 項目 | 寸法 | 説明 |
|---|---|---|
| 外形 | 141.55 × 98.29 × 8 | 角 R1、前面の外周 C1 |
| 縁の幅 | 上下左右とも 15 | 窓の表面側の縁から外形まで(`bezel_x` / `bezel_y`) |
| 窓 | 表面側 111.55 × 68.29 / 奥側 109.55 × 66.29 | C1 の面取り。DFR0550 の表示領域 108 × 64.8 との余白は約 0.75 |
| 前面の板・壁 | 厚さ 1.5 | 内側は 138.55 × 95.29 |
| ボス | φ6.62 × 4、4隅 | 縦横の内壁に接し、隅側は壁と一体 |
| インサート穴 | **φ5.0 深さ 5** | **M3 インサートナット用**。穴ピッチ 131.93 × 88.67 |
| DFR0550 のガイド | L 字 × 4、腕 12 / 厚さ 1.2 / 高さ 4 | 内側 121.4 × 76.4(DFR0550 の外形 120.8 × 75.8 に片側 0.3 のすき間) |

DFR0550 は、表示領域の上の余白が狭い側(3.14)を −Y に、FPC・コネクタの側を +Y に向けて置きます。ガイドは FPC を避けるため 4 隅だけです。

### 裏蓋

| 項目 | 寸法 | 説明 |
|---|---|---|
| 外形 | 141.55 × 98.29 × 17.7 | ベゼルと同じ外形。パネルの裏から背面まで 17.7 |
| M3 ネジ穴 | φ3.4、座ぐり φ6.5 | 131.93 × 88.67。座ぐりの底の厚さ 5 |
| DFR0550 の押さえ | 柱 φ6 × 4 | DFR0550 の外側取付穴(113 × 68)の支柱の先を押さえる。M2.5 × 6 でネジ止めもできる |
| USB / LAN | 切り欠き 42.1 × 54 | 背面の板と壁ごと切り欠く。USB/LAN は背面から約 4.5 出る |
| USB-C・HDMI・音声 | 切り欠き 59.5 × 14.2 | −Y の壁。USB-C は外からまっすぐ差せる |
| GPIO | 窓 57 × 10、配線スリット 30 × 6.5 | 窓はヘッダーの真上で、裏蓋を付けたままコネクタを差せる |
| 30mm ファン | ネジ穴 φ3.2 × 4(ピッチ 24)、風穴 φ25 | 背面の外側に付ける。Pi4 の CPU の上 |

### パネル(厚さ 1mm)の加工

| 項目 | 寸法 |
|---|---|
| 切り抜き | 122.4 × 77.4(中心は DFR0550 の中心)、+Y 辺に FPC 逃げ 71 × 1.2 |
| M3 通し穴 | φ3.4 × 4、ピッチ 131.93 × 88.67 |

DFR0550 の基板の裏はパネルの面より 0.8 奥に出るので、この切り抜きを通ります。

### 組み立てに使う部品

| 部品 | 数 | 説明 |
|---|---|---|
| M3 インサートナット | 4 | ベゼルのボス(φ5 深さ 5)に入れる |
| M3 × 10 ネジ | 4 | 裏蓋 → パネル → ベゼルのインサート。最長 11 まで |
| M2.5 × 6 ネジ | 4 | 裏蓋の柱から DFR0550 の支柱へ(使わなくてもよい) |
| 30mm ファン + M3 ネジ | 1 | 背面に付ける(使わなくてもよい) |

### 注意

- 高さは DFRobot 公式の 2D CAD の値から計算しています(液晶部 5.7、基板 1.6、支柱 5)。
- Pi4 の向き(USB/LAN が +X、USB-C・HDMI が −Y、GPIO が +Y)と、DSI ケーブルの折り返しの高さは推定です。実物で確かめてから印刷してください。
- 縁の幅、穴径、ネジの長さ、ファンの位置などは、SCAD の先頭の値で変えられます。

### ライセンス

GNU General Public License v3.0(GPL-3.0)です。全文は [LICENSE](LICENSE) を見てください。

### 免責事項

- このデータは現状のまま提供します。正しく動くこと、目的に合うことは保証しません。
- このデータを使って作ったもの、使ったことで起きた損害(機器・部品の故障、けが、データの消失など)について、作者は責任を負いません。
- 寸法には推定の値が含まれます。印刷・加工の前に、実物の DFR0550・Raspberry Pi 4・ネジ・インサートナットの寸法を確かめてください。
- DFRobot・Raspberry Pi の製品名は各社の商標です。このデータは各社とは関係ありません。

---

## English

A bezel and back cover for mounting a DFRobot DFR0550 (5-inch DSI touchscreen, 800×480) on a 1 mm thick panel, such as the front panel of a device. A Raspberry Pi 4 sits on the back of the DFR0550. It is made in OpenSCAD, and the dimensions can be changed with the values at the top of the file. All dimensions are in mm.

### How it fits together

```
  front                                             back
  │ bezel │ panel 1 mm │ back cover                     │
  │ window│   cutout   │ USB/LAN, HDMI, USB-C, GPIO, fan │
  └──── M3×10 screws from the back cover into the bezel inserts ────┘
```

- The bezel sits in front of the panel and the back cover behind it, clamping the panel.
- The DFR0550 is located by L-shaped guides inside the bezel and held from behind by posts on the back cover.
- The DFR0550 mounting holes (113 × 68) are covered by the LCD on the front, so the bezel has no holes for them.

### Files

| File | Contents |
|---|---|
| `5_in_lcd_case_front_bezel15.scad` | OpenSCAD source. Outputs the bezel, back cover or panel cutout, selected with `mode` |
| `5_in_lcd_case_front_bezel15.stl` | Bezel (for printing) |
| `5_in_lcd_case_back_cover.stl` | Back cover (for printing, back face down) |
| `5_in_lcd_panel_cutout_1mm.dxf` | 1 mm panel cutout |
| `LCDケース前面_図面_M3インサート.pdf` | Assembly drawing (Japanese) |
| `LCD_case_front_drawing_M3_insert_EN.pdf` | Assembly drawing (English) |

### OpenSCAD mode

| mode | Output |
|---|---|
| 1 | Bezel (for printing) |
| 2 | Back cover (for printing, back face down) |
| 3 | Assembly check (panel, DFR0550 and Pi4 shown translucent) |
| 4 | 1 mm panel cutout (2D, export as DXF) |

From the command line: `openscad -D mode=2 -o back_cover.stl 5_in_lcd_case_front_bezel15.scad`. Checked with OpenSCAD 2021.01.

### Bezel

| Item | Dimension | Notes |
|---|---|---|
| Outline | 141.55 × 98.29 × 8 | R1 corners, C1 on the front outer edge |
| Border width | 15 on all four sides | From the front edge of the window to the outline (`bezel_x` / `bezel_y`) |
| Window | front 111.55 × 68.29 / back 109.55 × 66.29 | C1 chamfer. About 0.75 margin around the 108 × 64.8 DFR0550 display area |
| Front plate and walls | 1.5 thick | Inside 138.55 × 95.29 |
| Bosses | Ø6.62 × 4, at the corners | Touch both inner walls; the corner side is merged into the walls |
| Insert holes | **Ø5.0 × 5 deep** | **For M3 threaded inserts**. Hole pitch 131.93 × 88.67 |
| DFR0550 guides | 4× L, arm 12 / 1.2 thick / 4 high | Inside 121.4 × 76.4 (0.3 clearance per side around the 120.8 × 75.8 DFR0550 outline) |

Place the DFR0550 with the narrow display margin (3.14) toward −Y and the FPC/connector side toward +Y. The guides are only at the corners to clear the FPC.

### Back cover

| Item | Dimension | Notes |
|---|---|---|
| Outline | 141.55 × 98.29 × 17.7 | Same outline as the bezel. 17.7 from the back of the panel to the back face |
| M3 screw holes | Ø3.4, counterbore Ø6.5 | 131.93 × 88.67. 5 under the counterbore |
| DFR0550 hold-down | 4 posts, Ø6 | Press on the tips of the standoffs at the DFR0550 outer holes (113 × 68). Can be screwed in with M2.5 × 6 |
| USB / LAN | 42.1 × 54 notch | Back plate and wall cut away. USB/LAN stick out about 4.5 past the back |
| USB-C / HDMI / audio | 59.5 × 14.2 notch | −Y wall. USB-C plugs in straight from outside |
| GPIO | 57 × 10 window, 30 × 6.5 wire slot | The window is right above the header, so connectors can be plugged in with the cover on |
| 30 mm fan | Ø3.2 holes × 4 (24 pitch), Ø25 air hole | Mounted on the outside of the back, over the Pi4 CPU |

### Panel (1 mm thick)

| Item | Dimension |
|---|---|
| Cutout | 122.4 × 77.4 (centered on the DFR0550), 71 × 1.2 FPC relief on the +Y edge |
| M3 clearance holes | Ø3.4 × 4, 131.93 × 88.67 pitch |

The back of the DFR0550 board sits 0.8 behind the panel face, so it passes through this cutout.

### Parts

| Part | Qty | Notes |
|---|---|---|
| M3 threaded insert | 4 | Into the bezel bosses (Ø5 × 5 deep) |
| M3 × 10 screw | 4 | Back cover → panel → bezel insert. 11 max |
| M2.5 × 6 screw | 4 | From the back cover posts into the DFR0550 standoffs (optional) |
| 30 mm fan + M3 screws | 1 | On the back (optional) |

### Notes

- Heights are calculated from DFRobot's official 2D CAD (LCD 5.7, board 1.6, standoffs 5).
- The Pi4 orientation (USB/LAN toward +X, USB-C/HDMI toward −Y, GPIO toward +Y) and the height of the DSI cable fold are estimates. Check them on the real hardware before printing.
- Border width, hole sizes, screw length, fan position and more can be changed with the values at the top of the SCAD file.

### License

GNU General Public License v3.0 (GPL-3.0). See [LICENSE](LICENSE) for the full text.

### Disclaimer

- This data is provided as is, without any warranty that it works correctly or fits any purpose.
- The author is not responsible for anything made with this data or for any damage caused by using it, including broken equipment or parts, injury, or lost data.
- Some dimensions are estimates. Check the real DFR0550, Raspberry Pi 4, screws and threaded inserts before printing or machining.
- DFRobot and Raspberry Pi product names are trademarks of their respective owners. This project is not affiliated with them.
