# FORMOVA 韌體更新教學｜Firmware update guide｜更新手順

- **參考影片（以 FORMART 示範，電腦操作相同，機台拆裝請看下方圖文）**：https://youtu.be/c-6o2cEEHWY
- **Reference video (shown on a FORMART; the computer steps are the same, see below for the FORMOVA cover)**: https://youtu.be/wJKqCd_E2HM
- 下載韌體 / Download firmware / ダウンロード：[FORMOVA](https://github.com/MYYARDTechLtd/myyard-firmware#formova)

## 1. 確認螢幕版本 / Check the screen version / 画面バージョンの確認

到「設定 ＞ 工程模式」看 Firmware Version。版本號的前兩個數字必須跟要安裝的韌體相同（1.0.x 或更舊的機台請裝 1.1.x）。並把系統參數與塑板設定拍照。

Go to Settings > Engineering mode and check Firmware Version. The first two numbers must match the firmware you are installing (machines on 1.0.x or older use 1.1.x). Photograph your system parameters and sheet settings.

「設定 > エンジニアリングモード」で Firmware Version を確認します。最初の 2 つの数字が、書き込むファームウェアと同じである必要があります（1.0.x 以前の機体は 1.1.x を使用）。設定画面を撮影してください。

<img src="img/m4_version.jpg" alt="確認螢幕版本" width="640">

## 2. 拆下前蓋板 / Remove the front cover / 前面カバーを外す

⚠ 先關機、拔除電源插頭，等一小時冷卻。用六角起子取下前蓋板下方兩顆螺絲，鬆開兩側卡榫後取下蓋板。

⚠ Turn the machine off, unplug it and let it cool for one hour. Remove the two screws under the front cover with a hex key, release the latches on both sides and take the cover off.

⚠ 電源を切り、プラグを抜いて 1 時間冷ましてください。六角レンチでカバー下部のネジ 2 本を外し、両側のツメを外してカバーを取ります。

<img src="img/m1_screws.jpg" alt="拆下前蓋板" width="640">

<img src="img/m2_latch.jpg" alt="拆下前蓋板" width="640">

## 3. 找到 USB 孔 / Find the USB port / USB ポートの位置

USB 孔在真空泵左下方、白色電容旁的金屬板上。

The USB port is on the metal plate to the lower left of the vacuum pump, next to the white capacitor.

USB ポートは真空ポンプの左下、白いコンデンサの横の金属板にあります。

<img src="img/m3_usb.jpg" alt="找到 USB 孔" width="640">

## 4. 通電中請勿觸碰內部 / Do not touch the inside / 内部に触れないでください

⚠ 蓋板打開且通電時，請勿觸碰內部任何零件或配線。

⚠ While the cover is off and the power is on, do not touch any internal parts or wiring.

⚠ カバーを外した状態で通電している間は、内部の部品や配線に触れないでください。

## 5. 連接電腦並開機 / Connect to the computer / パソコンと接続

先接 USB 線，再插回電源並開機。用 USB 線（方頭接機台、扁頭接電腦）連接，並保持機台開機。更新過程中請勿關機或拔線。

Connect the USB cable first, then plug the power back in and turn the machine on. Connect with a USB cable (square end to the machine, flat end to the computer) and keep the machine turned on. Do not turn it off or unplug the cable during the update.

先に USB を接続し、その後プラグを差して電源を入れます。USB ケーブルで接続し（四角い端子を機体側へ）、機体の電源は入れたままにします。更新中は電源を切ったりケーブルを抜いたりしないでください。

<img src="img/v10_laptop.jpg" alt="連接電腦並開機" width="640">

## 6. 開啟 XLoader / Open XLoader / XLoader を起動

打開 XLOADER 資料夾，執行 XLoader.exe。

Open the XLOADER folder and run XLoader.exe.

XLOADER フォルダの XLoader.exe を実行します。

<img src="img/v06_xloader_dir.jpg" alt="開啟 XLoader" width="640">

<img src="img/v07_xloader_exe.jpg" alt="開啟 XLoader" width="640">

## 7. 選擇韌體檔 / Select the firmware file / ファームウェアの選択

按 Hex file 右邊的「…」，選擇 壓縮檔裡的 .hex 檔。

Click "..." next to Hex file and select the .hex file from the zip.

Hex file の右の「...」をクリックし、zip 内の .hex ファイル を選択します。

<img src="img/v08_hex.jpg" alt="選擇韌體檔" width="640">

## 8. 設定裝置與連接埠 / Set the device and port / デバイスとポートの設定

Device 選 Mega(ATMEGA2560)，Baud rate 為 115200，COM port 選機台的連接埠。如果有多個，拔插 USB 線時會消失又出現的就是機台。

Set Device to Mega(ATMEGA2560) and Baud rate to 115200, then select the COM port of the machine. If there are several, it is the one that disappears and returns when you unplug and replug the USB cable.

Device は Mega(ATMEGA2560)、Baud rate は 115200 にし、機体の COM port を選びます。複数ある場合は、USB を抜き差しすると消えて再表示されるものが機体です。

<img src="img/v09_device.jpg" alt="設定裝置與連接埠" width="640">

## 9. 開始更新 / Start the update / 更新の開始

按 Upload 並等待。下方出現「bytes uploaded」就完成了（數字依版本不同）。

Click Upload and wait. The update is complete when "bytes uploaded" appears at the bottom (the number varies by version).

Upload をクリックして待ちます。下部に「bytes uploaded」と表示されれば完了です（数値はバージョンにより異なります）。

<img src="img/v11a_upload.jpg" alt="開始更新" width="640">

<img src="img/v11b_done.jpg" alt="開始更新" width="640">

## 10. 確認版本並裝回蓋板 / Check the version and refit the cover / 確認とカバーの取り付け

重新開機，到工程模式確認版本已更新。關機、拔電源、拔 USB 線，再裝回前蓋板與螺絲。

Restart and check the version in Engineering mode. Turn off, unplug the power and the USB cable, then refit the cover and screws.

再起動してバージョンを確認します。電源を切り、プラグと USB を抜いてから、カバーとネジを元に戻します。

## 11. 找不到 COM port 時：安裝驅動 / If no COM port appears: install the driver / COM port が表示されない場合

打開 CH341SER 資料夾，執行 SETUP.EXE，按「INSTALL」。

Open the CH341SER folder, run SETUP.EXE and click INSTALL.

CH341SER フォルダの SETUP.EXE を実行し、INSTALL をクリックします。

<img src="img/v05a_ch341.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

<img src="img/v05b_setup.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

<img src="img/v05c_install.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

<img src="img/v05d_ok.jpg" alt="找不到 COM port 時：安裝驅動" width="640">

## 常見問題 / Troubleshooting / トラブルシューティング

- 一直停在 Uploading 或出現錯誤：確認 Device 與 COM port，拔插 USB 線後再試。<br>Stuck on Uploading or an error: check Device and COM port, replug the USB cable and try again.<br>Uploading のまま進まない、またはエラー：Device と COM port を確認し、USB を挿し直して再試行してください。
- 中途失敗：保持機台開機，重新按 Upload。<br>Failed partway: keep the machine on and click Upload again.<br>途中で失敗：電源を入れたまま、もう一度 Upload をクリックしてください。
- 還是抓不到機台：換一條 USB 線，有些線只能充電。<br>Still not detected: try another USB cable. Some cables only charge.<br>認識されない場合：別の USB ケーブルをお試しください。充電専用のものがあります。
