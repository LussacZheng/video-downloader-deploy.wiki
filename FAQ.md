**FAQ of [master](https://github.com/LussacZheng/video-downloader-deploy) branch**

---

## 常见问题解答

### 下载过慢

配置 youtube-dl , annie 等时需要从 GitHub Releases 下载文件，对于国内网络，下载速度可能极其缓慢甚至无法下载。若某一文件无法下载或下载速度太慢，请：
1. 关闭脚本运行窗口；
2. 打开 `res\download\to-be-downloaded.txt` 并从中找到该文件对应的下载链接；
3. 通过浏览器直接下载，或通过 [网盘](https://www.lanzous.com/b926232/) (密码 **lussac** ) 下载，或使用迅雷（等下载工具）下载，或科学上网后下载，或通过其他方法手动下载该文件；
4. 将新下载完成的文件移动到 `res\download\` 目录下，覆盖之前未下载完成的文件；
5. 重新运行脚本，继续配置流程。若有新的文件无法下载，重复步骤 1~5 。

### 更新此脚本

本脚本会经常更新，增加新功能或修复 Bug ，并不定期地迭代版本号。

1. 若通过运行 `Deploy.bat -> [5] 更新此脚本` 获得提示“此脚本可更新”，则可以访问 GitHub 项目主页，下载[最新的压缩包](https://github.com/LussacZheng/video-downloader-deploy/archive/master.zip)，解压并对应覆盖原脚本。
2. 通常直接覆盖更新不会产生问题。但当 `Deploy.bat -> 高级设置` 中新增了可配置项时，会产生无法切换该项设置的问题。
3. 因此建议：每次覆盖更新后，请通过 `高级设置` 或手动删除 `res\deploy.settings`。但这会导致所有的设置（ `wget参数设置` 除外）恢复至默认，还请重新逐一修改，由此造成的不便深感抱歉。

### 离线配置

1. 下载 [一键配置脚本](https://github.com/LussacZheng/video-downloader-deploy/archive/master.zip) 。解压并运行 `Deploy.bat`。
2. 完成 `初始配置` 和 `配置 FFmpeg` 。
3. 仅保留 `Deploy.bat` 、 `res` 文件夹及 `res` 文件夹内容，删除其余文件和文件夹。  
   (可选) 其他可以删除的有: `res\.wget-hsts` , `res\deploy.log` , `res\deploy.settings` , `res\wget.opt` , `res\command` , `res\dev` , `res\download\.wget-hsts` , `res\download\7za.exe` , `res\download\get-pip.py` , `res\download\*.txt` , `res\scripts\RemoteVersion` .
4. 在其他PC上，通过 `Deploy.bat` 和 `res` 文件夹可以进行离线配置。

---

## FAQ

### Download speed too slow

It is needed to download from GitHub Releases when deploying youtube-dl, annie, etc. When a file can not be downloaded or the download speed is too slow from GitHub Releases, please:
1. Close the batch runtime window;
2. Open `res\download\to-be-downloaded.txt` and find the corresponding download URL of that file;
3. Download that file with browser directly, or through other ways manually;
4. Move the file downloaded into the folder `res\download\`, overwrite the file that downloaded not completed;
5. Re-run the batch, continue the deployment process. If there is a new file unable to be downloaded, repeat Step 1~5.

### Deploy offline

1. Download [One-Click Deployment Batch](https://github.com/LussacZheng/video-downloader-deploy/archive/master.zip) . Unzip and run `Deploy.bat` .
2. Finish the `Initial Deployment` and `Deploy FFmpeg`.
3. Only keep `Deploy.bat` , `res` folder and the contents in `res` . Delete other files and folders.  
   (Optional) Other files can be deleted: `res\.wget-hsts` , `res\deploy.log` , `res\deploy.settings` , `res\wget.opt` , `res\command` , `res\dev` , `res\download\.wget-hsts` , `res\download\7za.exe` , `res\download\get-pip.py` , `res\download\*.txt` , `res\scripts\RemoteVersion` .
4. On other PC, you can deploy offline with `Deploy.bat` and `res` folder.