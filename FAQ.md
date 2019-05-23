> 下文中：  
> * 对于`install_zh-GB18030.bat` 或 `install_en.bat` ，统一使用 `install.bat` 简称。  
> * “下载 `install.bat`”指直接点击并下载；“另存 `install.bat`”指右键点击并另存为。
> 
> In the following article:  
> * For `install_zh-GB18030.bat` or `install_en.bat`, use `install.bat` for short.
> * "Download `install.bat`" refers to directly clicking and downloading； "Save as `install.bat`" refers to right-clicking and choosing "save as".

---

## 常见问题解答

### 为什么运行脚本后，命令行窗口一闪而过？

这是由于从 GitHub 另存 `.bat` 文件时，可能出现**换行符丢失**的情况。

验证换行符是否丢失的方法：  
右击脚本文件，选择**编辑**，即可用记事本打开 `install.bat` 。如果你发现所有文本都杂乱无章或内容只有几行，则说明是“换行符丢失”。

换行符丢失的 `install.bat` 看起来像这样：
![wrong batch file](images/bat_wrong.png)
而正常的 `install.bat` 看起来像这样：
![right batch file](images/bat_right.png)

解决方法：  
从[这里](https://github.com/LussacZheng/you-get_install_win/releases/latest)重新下载 `install_zh-GB18030.bat`。  
但Releases页面的脚本可能**不是**最新版。如果你需要最新的脚本，请执行以下步骤：
1. 另存“[install_zh-GB18030.bat](https://github.com/LussacZheng/you-get_install_win/raw/master/install_zh-GB18030.bat)”。
2. 使用**写字板**打开 `install.bat` ，此时换行符应为正常。
3. 直接**保存**文件。
4. 右击 `install.bat` ，选择**编辑**，此时换行符应为正常。
5. 关闭写字板和记事本，尝试重新执行 `install.bat` 。此时脚本应能正常执行。

---

## FAQ

### Why the console window just flashes and disappears when I run the batch?

Download `install_en.bat` from [here](https://github.com/LussacZheng/you-get_install_win/releases/latest) instead.  
But batch files in Releases page may **NOT** be the latest version.

If you need the latest batch, please do the following steps:
1. Save as "[install_en.bat](https://github.com/LussacZheng/you-get_install_win/raw/master/install_en.bat)".
2. Use **Wordpad** to open `install.bat`. The line breaks should be normal now.
3. Directly **Save** the file.
4. Right-click `install.bat` and choose **Edit**. The line breaks should be normal now.
5. Close Wordpad and Notepad, try to run `install.bat` again. At present, the batch should run normally.