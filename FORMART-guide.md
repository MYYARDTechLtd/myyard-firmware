# FORMART 韌體更新教學｜Firmware update guide｜更新手順

- **教學影片**：https://youtu.be/c-6o2cEEHWY
- **Tutorial video**: https://youtu.be/wJKqCd_E2HM
- 下載韌體 / Download firmware / ダウンロード：[FORMART](https://github.com/MYYARDTechLtd/myyard-firmware#readme)

## 1. 確認電壓與機型 / Check your model and voltage / 機種と電圧の確認

確認下載的檔案符合您的機型與電壓。先開機，記下畫面上目前的韌體版本，並把常用設定拍照。

Make sure the file matches your model and voltage. Turn the machine on, note the firmware version shown on the screen, and photograph your settings.

ファイルが機種と電圧に合っているか確認します。電源を入れ、画面のバージョンを控え、設定を撮影してください。

## 2. 安裝 USB 驅動程式 / Install the USB driver / USB ドライバのインストール

打開 CH341SER 資料夾，執行 SETUP.EXE，按「INSTALL」。

Open the CH341SER folder, run SETUP.EXE and click INSTALL.

CH341SER フォルダの SETUP.EXE を実行し、INSTALL をクリックします。

<img src="img/v05a_ch341.jpg" alt="安裝 USB 驅動程式" width="640">

<img src="img/v05b_setup.jpg" alt="安裝 USB 驅動程式" width="640">

<img src="img/v05c_install.jpg" alt="安裝 USB 驅動程式" width="640">

<img src="img/v05d_ok.jpg" alt="安裝 USB 驅動程式" width="640">

## 3. 連接電腦並開機 / Connect to the computer / パソコンと接続

用 USB 線（方頭接機台、扁頭接電腦）連接，並保持機台開機。更新過程中請勿關機或拔線。

Connect with a USB cable (square end to the machine, flat end to the computer) and keep the machine turned on. Do not turn it off or unplug the cable during the update.

USB ケーブルで接続し（四角い端子を機体側へ）、機体の電源は入れたままにします。更新中は電源を切ったりケーブルを抜いたりしないでください。

<img src="img/v10_laptop.jpg" alt="連接電腦並開機" width="640">

## 4. 開啟 XLoader / Open XLoader / XLoader を起動

打開 XLOADER 資料夾，執行 XLoader.exe。

Open the XLOADER folder and run XLoader.exe.

XLOADER フォルダの XLoader.exe を実行します。

<img src="img/v06_xloader_dir.jpg" alt="開啟 XLoader" width="640">

<img src="img/v07_xloader_exe.jpg" alt="開啟 XLoader" width="640">

## 5. 選擇韌體檔 / Select the firmware file / ファームウェアの選択

按 Hex file 右邊的「…」，選擇 壓縮檔裡的 .hex 檔。

Click "..." next to Hex file and select the .hex file from the zip.

Hex file の右の「...」をクリックし、zip 内の .hex ファイル を選択します。

<img src="img/v08_hex.jpg" alt="選擇韌體檔" width="640">

## 6. 設定裝置與連接埠 / Set the device and port / デバイスとポートの設定

Device 選 Mega(ATMEGA2560)，Baud rate 為 115200，COM port 選機台的連接埠。如果有多個，拔插 USB 線時會消失又出現的就是機台。

Set Device to Mega(ATMEGA2560) and Baud rate to 115200, then select the COM port of the machine. If there are several, it is the one that disappears and returns when you unplug and replug the USB cable.

Device は Mega(ATMEGA2560)、Baud rate は 115200 にし、機体の COM port を選びます。複数ある場合は、USB を抜き差しすると消えて再表示されるものが機体です。

<img src="img/v09_device.jpg" alt="設定裝置與連接埠" width="640">

## 7. 開始更新 / Start the update / 更新の開始

按 Upload 並等待。下方出現「bytes uploaded」就完成了（數字依版本不同）。

Click Upload and wait. The update is complete when "bytes uploaded" appears at the bottom (the number varies by version).

Upload をクリックして待ちます。下部に「bytes uploaded」と表示されれば完了です（数値はバージョンにより異なります）。

<img src="img/v11a_upload.jpg" alt="開始更新" width="640">

<img src="img/v11b_done.jpg" alt="開始更新" width="640">

## 8. 確認版本 / Check the version / バージョンの確認

關機、拔除 USB 線，再重新開機，確認畫面上的韌體版本已更新。

Turn the machine off, unplug the USB cable, then turn it on again and check that the firmware version has changed.

電源を切って USB を抜き、再度電源を入れて、バージョンが更新されたことを確認します。

## 常見問題 / Troubleshooting / トラブルシューティング

- 一直停在 Uploading 或出現錯誤：確認 Device 與 COM port，拔插電腦端的 USB 線後再試。<br>Stuck on Uploading or an error: check Device and COM port, replug the USB cable and try again.<br>Uploading のまま進まない、またはエラー：Device と COM port を確認し、USB を挿し直して再試行してください。
- 中途失敗：保持機台開機，重新按 Upload。<br>Failed partway: keep the machine on and click Upload again.<br>途中で失敗：電源を入れたまま、もう一度 Upload をクリックしてください。
- 還是抓不到機台：換一條 USB 線，有些線只能充電。<br>Still not detected: try another USB cable. Some cables only charge.<br>認識されない場合：別の USB ケーブルをお試しください。充電専用のものがあります。
