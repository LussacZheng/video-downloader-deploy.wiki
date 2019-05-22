## 常见问题解答

### 为什么运行脚本后，命令行窗口一闪而过？

这是由于从 GitHub 保存 `.bat` 文件时，可能出现**换行符丢失**。

验证换行符是否丢失的方法是：  
右击脚本文件，选择**编辑**，即可用记事本打开 `install*.bat` 。如果你发现所有文本都杂乱无章或内容只有几行，则说明是“换行符丢失”。

换行符丢失的 `install*.bat` 看起来像这样：
![wrong batch file](images/bat_wrong.png)
而正常的 `install*.bat` 看起来像这样：
![right batch file](images/bat_right.png)

解决办法为：  
从[这里](https://github.com/LussacZheng/you-get_install_win/releases/latest)重新下载 `install_zh-GB18030.bat`。（但是这个脚本可能**不是**最新版）  

如果你需要最新的脚本，还是使用“右键单击并另存为”。但请执行以下步骤：
1. 使用**写字板**打开 `install*.bat` ，此时换行符应为正常。
2. 直接**保存**。
3. 右击 `install*.bat` 脚本文件，选择**编辑**，此时换行符应为正常。
4. 关闭写字板和记事本，尝试重新执行脚本文件。此时脚本应能正常执行。

---


## FAQ

### Why the console window just flashes and disappears when I run the batch?

Download `install_en.bat` from [here](https://github.com/LussacZheng/you-get_install_win/releases/latest) instead. (But batch files in this Releases page may **NOT** be the latest version.)