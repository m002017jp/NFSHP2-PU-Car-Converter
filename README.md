# NFSHP2 PU Car Converter

Drive the cars of **Need for Speed: Porsche Unleashed** (PU; PC, 2000; *Porsche 2000* in Europe) in **Need for Speed: Hot Pursuit 2** (PC, 2002). The program converts them **from your own copies of both games** and puts them into Car Select, one by one or all in one go.

*日本語の説明は下にあります ・ 繁體中文說明在下方*

**[Download the latest release](../../releases/latest)** — `NFSHP2-PU-Car-Converter-v0.9.5.0.zip`

> [!IMPORTANT]
> You need **both games installed**. No game files are included here, neither cars nor pictures.
> **Make your own backup of the game folder first** — see [Back up first](#back-up-first).

![Converted cars in Car Select](images/car-select.jpg)

![The dashboard of a converted car](images/dashboard.jpg)

## What you get

- **The cars of Porsche Unleashed**, from the 356 of 1950 to the 911 Turbo of 2000: 80 road and race cars, 6 police cars and 3 Factory Driver cars. The bonus cars 959, 928 GTS, 911 GT2 and 911 GT3 Cup are in the list as well, and can be converted if your copy of the game has their files.
- Every car comes with its own body, paint colors, driving data, dashboard, name, logotype, and 0-60 / top speed / power figures.
- **Convert as many as you like at once.** Tick the cars you want, or all of them. Several are converted at the same time, you can stop at any point, and a car that fails does not stop the others.
- **Two ways to put a car in:**
  - **Add as new cars**: the cars join the car list, and **no original car is lost**. This needs the [**NFSHP2 Added Cars Mod**](https://github.com/m002017jp/NFSHP2-AddedCars-Mod).
  - **Replace cars**: a car **takes the place of one of 24 original cars**, with no mod at all. You can put the original back at any time.

## Requirements

- 64-bit Windows 10 or Windows 11
- Need for Speed: Hot Pursuit 2 (PC) with its original Porsche 911 Turbo (`Cars\911t`) — every converted car is built on it
- Need for Speed: Porsche Unleashed / Porsche 2000 (PC). Only its files are read; the game does not have to run on your computer.
- About 10 MB of free disk space per car

## How to use

![Add as new cars](images/tool-add-en.png)

1. Close Hot Pursuit 2 and unpack the whole zip anywhere. Keep the folder `_internal` next to the program.
2. Start `NFSHP2-PU-Car-Converter.exe`. It looks for both games by itself; if it does not find one, choose the folder with **Browse...**.
3. Tick the cars you want on the left, then choose one of the two ways on the right.
   - **Add as new cars:** press **Convert and add**.
   - **Replace cars:** choose a car of the game, then what it becomes, or press **Fill in for me**. Then press **Convert and replace**.
4. Start the game. The cars are in Car Select, sorted by class like the original ones.

**To undo it:** *Add as new cars*: tick the cars and press **Take out**. *Replace cars*: press **Restore selected** or **Restore all**.

![Replace cars](images/tool-replace-en.png)

If Windows does not let the program write to the game folder (usual under `C:\Program Files (x86)`), it offers **Restart as administrator**. Nothing is changed before that.

## Back up first

The program keeps every original car it replaces, but a program can have bugs, and other mods may change the same files. Before the first use, copy these folders of Hot Pursuit 2 somewhere outside the game folder:

`Cars` ・ `Text` ・ `FrontEnd\gui` ・ `Audio\speech`

Your saved games are in `Documents\EA Games\Need For Speed Hot Pursuit 2`. The program does not touch them, but a copy does no harm.

## What it changes in Hot Pursuit 2

| File or folder | Change |
|---|---|
| `Cars\pu...\` (e.g. `Cars\pubox25`) | *Add as new cars:* a **new folder** for each car |
| `Cars\cars.ini` | *Add as new cars:* a new section `[car38]` and up. *Replace cars:* the maker's name of the chosen car |
| `Cars\<original car>\` | *Replace cars only:* holds the converted car; the original is moved to the backup folder |
| `Text\text.*`, `Text\unicodeText.*` | *Replace cars only:* the name and the figures of the chosen car, in every language |
| `FrontEnd\gui\GUIart.viv`, `GUI.viv` | *Replace cars only:* the logotype and the dashboard of the chosen car |
| `Audio\speech\...\speechdr.viv` | *Replace cars only:* turns off the spoken description of the original car |
| `PU car backup\` | **new folder** in the game folder: the original cars and the earlier state of what was changed |

Outside the game folder it writes one small file, `%LOCALAPPDATA%\PUCarConverter\settings.json` (the two folders and the language).

**Never changed:** `nfshp2.exe`, your saved games, the Windows registry, and everything in Porsche Unleashed. The program writes no log file and does not connect to the internet.

## Good to know

- **There may still be unknown bugs.** This is a pre-1.0 version, and 93 cars are a lot of cars. If you run into something, please [report it](../../issues).
- **Sound:** with the Added Cars mod every car has its own engine sound and horn, as the player's car and as a rival; without it, those of Hot Pursuit 2's 911 Turbo. The window plays both, with a volume slider below the picture of the car.
- **Description** in Car Select shows the car's name and figures. Converted cars have no spoken description.
- Porsche Unleashed has no 0-60 times. The program works them out from the engine, the gears and the weight.
- **Replace cars:** the car's class stays that of the original car. So does the maker's badge above the car, unless NFSHP2 Added Cars Mod is installed. *Fill in for me* picks cars of the same class. The replaced car is gone from every mode until you put it back.
- **Add as new cars** needs the Added Cars Mod for as long as the cars are in. Take the cars out *before* you remove the mod, or the game crashes at the start of a race.
- **Multiplayer** has not been looked at yet. Please put the original cars back before you play online.
- Mods and tools that change the same files can overwrite each other's changes.

**Found a problem?** Please open an [issue](../../issues) with the name of the car, whether it was added or replaced another, and a screenshot. Please do not upload game files or converted cars.

## Uninstall

1. Take out every car you added, and press **Restore all**.
2. Delete the program and `%LOCALAPPDATA%\PUCarConverter`. If a folder `PU car backup` is still in the game folder, it holds a car whose files were changed after the conversion.

## Antivirus

The program is not signed, so Windows SmartScreen may warn about an unknown publisher. Compare the SHA-256 of the zip with the one on the release page.

## License and disclaimer

Freeware for personal, non-commercial use — see [LICENSE.txt](LICENSE.txt). The source code is not published.

- **No warranty.** You use the program at your own risk; the author is not liable for lost or changed game files or saved games.
- **Unofficial fan project**, not made, endorsed or supported by Electronic Arts Inc. or Dr. Ing. h.c. F. Porsche AG. Need for Speed and Hot Pursuit are trademarks of Electronic Arts Inc.; Porsche is a trademark of Dr. Ing. h.c. F. Porsche AG.
- **No game files are included.** You need a legally obtained copy of both games.
- **Please do not share converted cars.** They contain data from the games. Share the link to this page instead.

Third-party software in the program: Python, NumPy, Pillow, Tcl/Tk and the PyInstaller bootloader. Full texts: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

---

## 日本語

**Need for Speed: Porsche Unleashed**（PU。PC、2000 年。ヨーロッパ版は *Porsche 2000*）の車を **Need for Speed: Hot Pursuit 2**（PC、2002 年）で運転できるようにするツールです。**お手持ちの 2 つのゲームのファイルから**変換し、Car Select に入れます。1 台ずつでも、まとめてでも変換できます。

**[最新版をダウンロード](../../releases/latest)**

> **2 つのゲームが両方必要です。** 車や画像などのゲームのファイルは一切含まれていません。
> **最初にゲームフォルダーをご自身でバックアップしてください**（下記）。

**特長**
- 1950 年の 356 から 2000 年の 911 Turbo まで、**Porsche Unleashed の車**を変換します：ロードカーとレースカー 80 台、パトカー 6 台、ファクトリードライバー仕様 3 台。ボーナスカーの 959・928 GTS・911 GT2・911 GT3 Cup もリストにあり、お手持ちのゲームにファイルがあれば変換できます。
- どの車にも、専用のボディ・ボディカラー・走行データ・メーター・車名・ロゴ・0-60 / 最高速度 / 馬力の数値が付きます。
- **何台でもまとめて変換できます。** 変換したい車にチェックを入れるか、すべて選ぶだけです。数台ずつ同時に変換し、途中で止めることもでき、1 台失敗しても残りは続きます。
- **入れ方は 2 通り：**
  - **新しい車として追加**：車種リストに加わり、**元の車はなくなりません**。[**NFSHP2 Added Cars Mod**](https://github.com/m002017jp/NFSHP2-AddedCars-Mod) が必要です。
  - **既存の車と入れ替え**：**元の 24 台のうち選んだ車と入れ替わります**。MOD は不要で、元の車にはいつでも戻せます。

**必要なもの**
- 64 ビット版 Windows 10 または Windows 11
- Hot Pursuit 2（PC 版）。元の Porsche 911 Turbo（`Cars\911t`）が必要です。どの車もこれを元に作ります。
- Porsche Unleashed / Porsche 2000（PC 版）。ファイルを読むだけなので、ゲームが起動しなくてもかまいません。
- 1 台あたり約 10 MB の空き容量

### 使い方

![新しい車として追加](images/tool-add-ja.png)

1. Hot Pursuit 2 を終了し、zip の中身をすべて好きな場所に展開します。`_internal` フォルダーはツールと同じ場所に置いたままにしてください。
2. `NFSHP2-PU-Car-Converter.exe` を起動します。2 つのゲームは自動で探します。見つからないときは「参照...」でフォルダーを選んでください。
3. 左で車にチェックを入れ、右で 2 つの方法のどちらかを選びます。
   - **新しい車として追加：**「変換して追加」を押します。
   - **既存の車と入れ替え：** ゲームの車と入れ替え後の車を選ぶか、「自動で割り当て」を押します。そのあと「変換して入れ替え」を押します。
4. ゲームを起動すると Car Select に出ます。元の車と同じように、クラス順に並びます。

**元に戻すには：** 追加した車は、チェックを入れて「取り除く」を押します。入れ替えた車は、「選んだ車を元に戻す」か「すべて元に戻す」を押します。

![既存の車と入れ替え](images/tool-replace-ja.png)

ゲームフォルダーに書き込めないとき（`C:\Program Files (x86)` の下ではよくあります）は「管理者として再起動」が出ます。それまでファイルは変更されません。

### 先にバックアップを

入れ替えた元の車はツールが保存しますが、不具合がないとは限らず、ほかの MOD が同じファイルを変えることもあります。初めて使う前に、Hot Pursuit 2 の次のフォルダーをゲームフォルダーの外にコピーしてください。

`Cars` ・ `Text` ・ `FrontEnd\gui` ・ `Audio\speech`

セーブデータは `ドキュメント\EA Games\Need For Speed Hot Pursuit 2` にあります。ツールは変更しません。

### Hot Pursuit 2 で変わるもの

| ファイル・フォルダー | 変更内容 |
|---|---|
| `Cars\pu...\`（例：`Cars\pubox25`） | 「追加」：車ごとの**新しいフォルダー** |
| `Cars\cars.ini` | 「追加」：新しいセクション `[car38]` 以降。「入れ替え」：選んだ車のメーカー名 |
| `Cars\<元の車>\` | 「入れ替え」のみ：変換した車が入ります。元の車はバックアップへ移します |
| `Text\text.*`、`Text\unicodeText.*` | 「入れ替え」のみ：選んだ車の名前と数値（全言語） |
| `FrontEnd\gui\GUIart.viv`、`GUI.viv` | 「入れ替え」のみ：選んだ車のロゴとメーター |
| `Audio\speech\...\speechdr.viv` | 「入れ替え」のみ：元の車の紹介音声をオフにします |
| `PU car backup\` | ゲームフォルダー内の**新しいフォルダー**：元の車と、変更前の内容 |

ゲームフォルダーの外には `%LOCALAPPDATA%\PUCarConverter\settings.json`（2 つのフォルダーと言語の設定）だけを書きます。`nfshp2.exe`、セーブデータ、レジストリ、Porsche Unleashed のファイルは**変更しません**。ログファイルは書かず、インターネットにも接続しません。

**知っておくこと**
- **まだ見つかっていない不具合があるかもしれません。** 1.0 より前の版で、車は 93 台あります。おかしな所があれば [Issues](../../issues) で教えてください。
- **音：** Added Cars MOD があれば、エンジン音とホーンは車ごとの音になります（自分の車でもライバルの車でも）。ない場合は Hot Pursuit 2 の 911 Turbo の音です。どちらもウィンドウで試聴でき、音量は車の画像の下のスライダーで調節します。
- Car Select の **Description** には車名と数値が流れます。変換した車に紹介音声はありません。
- Porsche Unleashed には 0-60 のデータがないため、エンジン・ギア・車重から計算しています。
- **入れ替え：** クラスは元の車のままです。車の上のエンブレムも、NFSHP2 Added Cars Mod がなければ元のままです。「自動で割り当て」は同じクラスの車を選びます。入れ替えた元の車は、戻すまでどのモードにも出ません。
- **追加：** 追加した車がある間は Added Cars Mod が必要です。MOD を外す**前に**車を取り除いてください。そうしないとレースの開始時にゲームが落ちます。
- **マルチプレイヤー**での動作はまだ確認していません。オンラインで遊ぶ前に元の車へ戻してください。
- 同じファイルを変更する MOD やツールとは、お互いの変更を上書きすることがあります。

**不具合の報告：** [Issues](../../issues) に、車名・追加か入れ替えか・スクリーンショットを書いてください。ゲームのファイルや変換した車はアップロードしないでください。

**アンインストール：** 追加した車をすべて取り除き、「すべて元に戻す」を押してから、ツール本体と `%LOCALAPPDATA%\PUCarConverter` を削除します。ゲームフォルダーに `PU car backup` が残っているときは、変換後にファイルが変更された車が入っています。

**ウイルス対策ソフト：** 署名のないプログラムなので、Windows SmartScreen の警告が出ることがあります。zip の SHA-256 をリリースページの値と照合してください。

### ライセンスと免責事項

個人の非営利の利用に限り無料です（[LICENSE.txt](LICENSE.txt)、英語）。ソースコードは公開していません。

- **無保証です。** ご自身の責任でお使いください。ゲームのファイルやセーブデータの破損・消失について、作者は責任を負いません。
- **非公式のファンプロジェクト**です。Electronic Arts Inc. および Dr. Ing. h.c. F. Porsche AG とは関係ありません。Need for Speed と Hot Pursuit は Electronic Arts Inc. の商標、Porsche は Dr. Ing. h.c. F. Porsche AG の商標です。
- **ゲームのファイルは含まれていません。** 正規に入手した 2 つのゲームが必要です。
- **変換した車は配布しないでください。** ゲームのデータが含まれています。代わりにこのページのリンクを共有してください。

使用しているサードパーティ製ソフトウェア：Python、NumPy、Pillow、Tcl/Tk、PyInstaller のブートローダー。全文は [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) にあります。

---

## 繁體中文

讓你在 **Need for Speed: Hot Pursuit 2**（PC，2002）裡開 **Need for Speed: Porsche Unleashed**（PU；PC，2000；歐洲版叫 *Porsche 2000*）的車。這個工具會**從你自己的兩款遊戲檔案**轉換車輛，並放進 Car Select，可以一台一台來，也可以一次全部轉換。

**[下載最新版](../../releases/latest)**

> **兩款遊戲都要有。** 這裡不包含任何遊戲檔案，沒有車輛，也沒有圖片。
> **使用前請先自行備份遊戲資料夾**（見下方）。

**特色**
- **Porsche Unleashed 的車**，從 1950 年的 356 到 2000 年的 911 Turbo：80 台一般車與賽車、6 台警車、3 台原廠試車手塗裝車。額外車款 959、928 GTS、911 GT2、911 GT3 Cup 也在清單裡，你的遊戲有它們的檔案就能轉換。
- 每台車都有自己的車身、車色、駕駛數據、儀表板、名稱、標準字，以及 0-60、極速和馬力數字。
- **一次要轉幾台都可以。** 勾選想要的車，或直接全選。工具會同時轉換好幾台，隨時可以停止，一台失敗也不影響其他台。
- **兩種放法：**
  - **新增為新車**：車輛加入清單，**原有的車一台都不會少**。需要 [**NFSHP2 Added Cars Mod**](https://github.com/m002017jp/NFSHP2-AddedCars-Mod)。
  - **取代原有車輛**：**取代原有 24 台中你選的那一台**，完全不需要 mod，隨時可以還原。

**需求**
- 64 位元 Windows 10 或 Windows 11
- Hot Pursuit 2（PC 版），而且要有原版的 Porsche 911 Turbo（`Cars\911t`），每台轉換的車都以它為基礎
- Porsche Unleashed / Porsche 2000（PC 版）。工具只讀取檔案，遊戲本身不必能執行。
- 每台車約需 10 MB 可用空間

### 使用方法

![新增為新車](images/tool-add-zh.png)

1. 關閉 Hot Pursuit 2，把整個 zip 解壓縮到任何地方。`_internal` 資料夾要和程式放在一起。
2. 執行 `NFSHP2-PU-Car-Converter.exe`。它會自動尋找兩款遊戲；找不到時，按「瀏覽...」選擇資料夾。
3. 在左邊勾選車輛，右邊選兩種方式之一。
   - **新增為新車：** 按「轉換並新增」。
   - **取代原有車輛：** 選一台遊戲原有的車，再選要換成哪一台，或按「自動分配」，然後按「轉換並取代」。
4. 啟動遊戲，新車就在 Car Select 裡，和原有的車一樣依等級排列。

**還原：** 新增的車：勾選後按「移除」。取代的車：按「還原選取的車」或「全部還原」。

![取代原有車輛](images/tool-replace-zh.png)

如果 Windows 不允許寫入遊戲資料夾（裝在 `C:\Program Files (x86)` 底下時很常見），工具會提供「以系統管理員身分重新啟動」；在那之前不會改動任何檔案。

### 請先備份

工具會保留被取代的原車，但程式難免有問題，其他 mod 也可能改到同樣的檔案。第一次使用前，請把 Hot Pursuit 2 的這些資料夾複製到遊戲資料夾以外的地方：

`Cars` ・ `Text` ・ `FrontEnd\gui` ・ `Audio\speech`

遊戲存檔在 `文件\EA Games\Need For Speed Hot Pursuit 2`，工具不會動它，想一起備份也可以。

### 會改變 Hot Pursuit 2 的哪些東西

| 檔案或資料夾 | 改變 |
|---|---|
| `Cars\pu...\`（例如 `Cars\pubox25`） | 「新增」：每台車的**新資料夾** |
| `Cars\cars.ini` | 「新增」：`[car38]` 以後的新段落。「取代」：所選車輛的廠牌名稱 |
| `Cars\<原有的車>\` | 只有「取代」：放入轉換後的車，原車移到備份資料夾 |
| `Text\text.*`、`Text\unicodeText.*` | 只有「取代」：所選車輛的名稱與數字，每種語言都改 |
| `FrontEnd\gui\GUIart.viv`、`GUI.viv` | 只有「取代」：所選車輛的標準字與儀表板 |
| `Audio\speech\...\speechdr.viv` | 只有「取代」：關閉原車的介紹語音 |
| `PU car backup\` | 遊戲資料夾裡的**新資料夾**：原車，以及被改動內容原本的狀態 |

遊戲資料夾以外只會寫入 `%LOCALAPPDATA%\PUCarConverter\settings.json`（兩個資料夾的位置與語言）。`nfshp2.exe`、遊戲存檔、Windows 登錄檔，以及 Porsche Unleashed 的所有檔案都**不會改動**。工具不寫 log 檔，也不會連上網路。

**其他說明**
- **可能還有沒發現的 bug。** 這是 1.0 之前的版本，車輛又有 93 台之多。遇到問題請到 [Issues](../../issues) 回報。
- **聲音：** 裝了 Added Cars 模組時，每台車有自己的引擎聲與喇叭聲，不論是玩家的車還是對手的車；沒裝則使用 Hot Pursuit 2 的 911 Turbo 的聲音。兩種聲音都可以在視窗裡試聽，音量用車輛圖片下方的滑桿調整。
- Car Select 的 **Description** 會顯示車名與數字，轉換的車沒有介紹語音。
- Porsche Unleashed 沒有 0-60 的資料，工具會用引擎、檔位和車重算出來。
- **取代：** 等級維持原車的。車輛上方的廠徽也是，除非裝了 NFSHP2 Added Cars Mod。「自動分配」會挑同等級的車。被取代的車在還原之前，任何模式都不會出現。
- **新增：** 只要新增的車還在，就需要 Added Cars Mod。請**先**移除車輛再移除 mod，否則比賽一開始遊戲就會當掉。
- **多人連線**還沒有確認過。連線遊玩前請先還原原有的車。
- 會修改同樣檔案的 mod 或工具，可能會互相覆蓋。

**回報問題：** 請到 [Issues](../../issues) 寫下車名、是新增還是取代，並附上截圖。請不要上傳遊戲檔案或轉換後的車。

**移除：** 先移除所有新增的車，再按「全部還原」，然後刪除工具本身和 `%LOCALAPPDATA%\PUCarConverter`。如果遊戲資料夾裡還留著 `PU car backup`，裡面是轉換後檔案又被改過的車。

**防毒軟體：** 本程式沒有數位簽章，Windows SmartScreen 可能會警告。請用發佈頁上的 SHA-256 核對 zip。

### 授權與免責聲明

個人非商業用途免費使用，條款見 [LICENSE.txt](LICENSE.txt)（英文）。不提供原始碼。

- **不提供任何保證。** 使用風險由你自行承擔，遊戲檔案或存檔若損毀或遺失，作者不負責任。
- **這是非官方的玩家作品**，與 Electronic Arts Inc. 及 Dr. Ing. h.c. F. Porsche AG 無關。Need for Speed 與 Hot Pursuit 是 Electronic Arts Inc. 的商標，Porsche 是 Dr. Ing. h.c. F. Porsche AG 的商標。
- **不包含任何遊戲檔案。** 你需要有合法取得的兩款遊戲。
- **請不要散布轉換後的車**，裡面含有遊戲的資料。想分享的話，請分享這個頁面的連結。

使用的第三方軟體：Python、NumPy、Pillow、Tcl/Tk、PyInstaller 啟動程式。完整條文見 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
