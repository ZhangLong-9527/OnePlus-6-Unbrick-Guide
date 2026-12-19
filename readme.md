# 一加 6 刷机救砖教程 / OnePlus 6 Unbrick Guide

本教程用于通过 9008（EDL）模式刷写官方 MSM 包，恢复无法正常开机的一加 6。

This guide restores a bricked OnePlus 6 by flashing the official MSM package in 9008 (EDL) mode.

## 准备 / Preparation

- Windows 电脑 / Windows PC
- USB 数据线 / USB cable
- 驱动 / Driver：`USB Drivers/Qualcomm HS-USB QDLoader 9008 Driver.exe`
- ROM：见 [Rom/readme.md](./Rom/readme.md) / See [Rom/readme.md](./Rom/readme.md)
- 解压工具 / Extractor： [7-Zip](https://www.7-zip.org/)

## 中文步骤

1. 按 [Rom/readme.md](./Rom/readme.md) 下载全部分卷，并用 7-Zip 解压出 `enchilada_22_J.50_210121` 文件夹。
2. 安装驱动：运行 `USB Drivers/Qualcomm HS-USB QDLoader 9008 Driver.exe`。
3. 使用 USB 连接线将手机和电脑相连。
4. 同时按住电源键和音量上键，直到 Windows 设备管理器中出现 **Qualcomm HS-USB QDLoader 9008**。

   ![设备管理器中显示 Qualcomm HS-USB QDLoader 9008](./IMG/9008驱动.png)

5. 打开刷机软件：进入解压后的 ROM 目录，运行 `MsmDownloadTool V4.0.exe`。

   ![ROM 目录中的 MsmDownloadTool V4.0.exe](./IMG/刷机软件.png)

6. 确认软件已识别到设备（连接状态为“已连接”），然后点击 **Start**，等待镜像刷写完成。

   ![刷机软件已连接设备，等待开始刷写](./IMG/刷机软件状态.png)

7. 刷写完成后，软件会显示“文件下载完毕”。手机会自动重启，进入开机界面即表示救砖成功。

   ![刷机软件显示文件下载完毕](./IMG/刷机软件完成.png)

   <img src="./IMG/开机.jpg" alt="一加 6 开机进入欢迎界面" width="280">

## English Steps

1. Download every split archive listed in [Rom/readme.md](./Rom/readme.md), then extract the `enchilada_22_J.50_210121` folder with 7-Zip.
2. Install the driver by running `USB Drivers/Qualcomm HS-USB QDLoader 9008 Driver.exe`.
3. Connect the phone to the PC with a USB cable.
4. Hold the **Power** button and **Volume Up** together until Device Manager shows **Qualcomm HS-USB QDLoader 9008**.

   ![Device Manager showing Qualcomm HS-USB QDLoader 9008](./IMG/9008驱动.png)

5. Open the flashing tool: go to the extracted ROM folder and run `MsmDownloadTool V4.0.exe`.

   ![MsmDownloadTool V4.0.exe in the ROM folder](./IMG/刷机软件.png)

6. Confirm that the tool has detected the device (connection status shows connected), then click **Start** and wait for the flash to finish.

   ![Flashing tool connected and ready to start](./IMG/刷机软件状态.png)

7. When flashing is complete, the tool shows that the file download has finished. The phone will reboot automatically. Reaching the welcome screen means the unbrick succeeded.

   ![Flashing tool showing download complete](./IMG/刷机软件完成.png)

   <img src="./IMG/开机.jpg" alt="OnePlus 6 booted to the welcome screen" width="280">
