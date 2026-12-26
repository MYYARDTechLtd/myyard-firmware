# FORMOVA 韌體更新教學｜Firmware update guide｜更新手順

- **參考影片（以 FORMART 示範，電腦操作相同，機台拆裝請看下方圖文）**：https://youtu.be/c-6o2cEEHWY
- **Reference video (shown on a FORMART; the computer steps are the same, see below for the FORMOVA cover)**: https://youtu.be/wJKqCd_E2HM
- 下載韌體 / Download firmware / ダウンロード：[FORMOVA](https://github.com/MYYARDTechLtd/myyard-firmware#formova)

## 1. 準備工具 / What you need / 準備するもの

Windows 電腦、USB 線（A 公對 B 公，也就是印表機線）、六角起子。先把 zip 解壓縮到桌面。

A Windows computer, a USB A-to-B cable (printer cable) and a hex key. Extract the zip to your desktop first.

Windows パソコン、USB ケーブル（A-B タイプ、プリンター用）、六角レンチ。先に zip をデスクトップに解凍してください。

## 2. 確認螢幕版本 / Check the screen version / 画面バージョンの確認

到「設定 ＞ 工程模式」看 Firmware Version。版本號的前兩個數字必須跟要安裝的韌體相同（1.0.x 或更舊的機台請裝 1.1.x）。並把系統參數與塑板設定拍照。

Go to Settings > Engineering mode and check Firmware Version. The first two numbers must match the firmware you are installing (machines on 1.0.x or older use 1.1.x). Photograph your system parameters and sheet settings.

「設定 > エンジニアリングモード」で Firmware Version を確認します。最初の 2 つの数字が、書き込むファームウェアと同じである必要があります（1.0.x 以前の機体は 1.1.x を使用）。設定画面を撮影してください。

<img src="img/m4_version.jpg" alt="確認螢幕版本" width="640">

## 3. 拆下前蓋板 / Remove the front cover / 前面カバーを外す

⚠ 先關機、拔除電源插頭，等一小時冷卻。用六角起子取下前蓋板下方兩顆螺絲並收好。蓋板兩側各有一個卡榫，稍微扳動蓋板外側，先抬起下方一側，再取下整片蓋板。

⚠ Turn the machine off, unplug it and let it cool for one hour. Remove the two screws at the bottom of the front cover with a hex key and keep them safe. The cover is held by a latch on each side: gently flex the outer edge, lift one side at the bottom first, then take the whole cover off.

⚠ 電源を切り、プラグを抜いて 1 時間冷ましてください。六角レンチでカバー下部のネジ 2 本を外して保管します。カバーは両側のツメで固定されています。外側を軽く広げ、下側の片方から先に持ち上げて、カバー全体を外します。

<img src="img/m1_screws.jpg" alt="拆下前蓋板" width="640">

<img src="img/m2_latch.jpg" alt="拆下前蓋板" width="640">

## 4. 找到 USB 孔 / Find the USB port / USB ポートの位置

USB 孔在真空泵左下方、白色電容旁的金屬板上（紅圈處，方形孔）。

The square USB port is on the metal plate to the lower left of the vacuum pump, next to the white capacitor (circled in red).

USB ポートは真空ポンプの左下、白いコンデンサの横の金属板にあります（赤丸、四角い端子）。

<img src="img/m3_usb.jpg" alt="找到 USB 孔" width="640">

## 5. 通電中請勿觸碰內部 / Do not touch the inside / 内部に触れないでください

⚠ 蓋板打開且通電時，請勿觸碰內部任何零件或配線，手只碰 USB 線與電腦。

⚠ While the cover is off and the power is on, do not touch any internal parts or wiring. Handle only the USB cable and the computer.

⚠ カバーを外した状態で通電している間は、内部の部品や配線に触れないでください。触れるのは USB ケーブルとパソコンだけにしてください。

## 6. 連接電腦並開機 / Connect to the computer / パソコンと接続

在還沒插電時，把 USB 線方頭插進機台、扁頭插進電腦，再插回電源並開機。更新過程中請保持開機，不要拔線。只靠 USB 供電可能會失敗。

With the power still unplugged, connect the square end of the USB cable to the machine and the flat end to the computer. Then plug the power back in and turn the machine on. Keep it on and do not unplug the cable during the update. USB power alone may not be enough.

電源プラグを抜いたまま、USB の四角い端子を機体に、平たい端子をパソコンに接続します。その後プラグを差して電源を入れます。更新中は電源を切ったりケーブルを抜いたりしないでください。USB の給電だけでは失敗することがあります。

<img src="img/v10_laptop.jpg" alt="連接電腦並開機" width="640">

## 7. 開啟 XLoader / Open XLoader / XLoader を起動

打開 XLOADER 資料夾，執行 XLoader.exe。

Open the XLOADER folder and run XLoader.exe.

XLOADER フォルダの XLoader.exe を実行します。

<img src="img/v06_xloader_dir.jpg" alt="開啟 XLoader" width="640">

<img src="img/v07_xloader_exe.jpg" alt="開啟 XLoader" width="640">

## 8. 選擇韌體檔 / Select the firmware file / ファームウェアの選択

按 Hex file 右邊的「…」，回到上一層資料夾，選擇 壓縮檔裡的 .hex 檔。

Click "..." next to Hex file go up one folder and select the .hex file from the zip.

Hex file の右の「...」をクリックし、1 つ上のフォルダの zip 内の .hex ファイル を選択します。

<img src="img/v08_hex.jpg" alt="選擇韌體檔" width="640">

## 9. 設定裝置與連接埠 / Set the device and port / デバイスとポートの設定

Device 選 Mega(ATMEGA2560)，Baud rate 為 115200，COM port 選機台的連接埠。如果有多個，拔插「電腦端」的 USB 線時會消失又出現的就是機台。

Set Device to Mega(ATMEGA2560) and Baud rate to 115200, then select the COM port of the machine. If there are several, it is the one that disappears and returns when you unplug and replug the USB cable at the computer end.

Device は Mega(ATMEGA2560)、Baud rate は 115200 にし、機体の COM port を選びます。複数ある場合は、パソコン側の USB を抜き差しすると消えて再表示されるものが機体です。

<img src="img/v09_device.jpg" alt="設定裝置與連接埠" width="640">

## 10. 開始更新 / Start the update / 更新の開始

按 Upload 並等待。下方出現「bytes uploaded」就完成了（數字依版本不同）。

Click Upload and wait. The update is complete when "bytes uploaded" appears at the bottom (the number varies by version).

Upload をクリックして待ちます。下部に「bytes uploaded」と表示されれば完了です（数値はバージョンにより異なります）。

<img src="img/v11a_upload.jpg" alt="開始更新" width="640">

<img src="img/v11b_done.jpg" alt="開始更新" width="640">

## 11. 確認版本並裝回蓋板 / Check the version and refit the cover / 確認とカバーの取り付け

重新開機，到工程模式確認版本已更新。關機、拔電源、拔 USB 線，再裝回前蓋板與螺絲。

Restart and check the version in Engineering mode. Turn off, unplug the power and the USB cable, then refit the cover and screws.

再起動してバージョンを確認します。電源を切り、プラグと USB を抜いてから、カバーとネジを元に戻します。

## 12. 找不到 COM port 時：安裝驅動 / If no COM port appears: install the driver / COM port が表示されない場合

打開 CH341SER 資料夾，執行 SETUP.EXE，按「INSTALL」。

Open the CH341SER folder, run SETUP.EXE and click INSTALL.

CH341SER フォルダの SETUP.EXE を実行し、INSTALL をクリックします。

<img src="img/v05a_ch341.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

<img src="img/v05b_setup.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

<img src="img/v05c_install.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

<img src="img/v05d_ok.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

## 常見問題 / Troubleshooting / トラブルシューティング

- 一直停在 Uploading 或出現錯誤：確認 Device 與 COM port，拔插電腦端的 USB 線後再試。<br>Stuck on Uploading or an error: check Device and COM port, replug the USB cable and try again.<br>Uploading のまま進まない、またはエラー：Device と COM port を確認し、USB を挿し直して再試行してください。
- 中途失敗：保持機台開機，重新按 Upload。<br>Failed partway: keep the machine on and click Upload again.<br>途中で失敗：電源を入れたまま、もう一度 Upload をクリックしてください。
- 還是抓不到機台：換一條 USB 線，有些線只能充電。<br>Still not detected: try another USB cable. Some cables only charge.<br>認識されない場合：別の USB ケーブルをお試しください。充電専用のものがあります。
