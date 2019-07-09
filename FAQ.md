**FAQ of [embed](https://github.com/LussacZheng/you-get_install_win) version**

> 下文中：  
> * 对于 `config_zh.bat` 或 `config_en.bat` ，统一使用 `config.bat` 简称。
> * “下载”指直接点击并下载；“另存”指右键点击并另存为。
> 
> In the following article:  
> * For `config_zh.bat` or `config_en.bat`, use `config.bat` for short.
> * "Download" refers to directly clicking and downloading； "Save as" refers to right-clicking and choosing "save as".

---

## 常见问题解答

### 为什么运行脚本后，命令行窗口一闪而过？

此Bug已于 `Tag v0.2.0` 修复，详见 [Issue #2](https://github.com/LussacZheng/you-get_install_win/issues/2)。

### 离线配置

1. 另存 [config_zh.bat](https://raw.githubusercontent.com/LussacZheng/you-get_install_win/master/config_zh.bat) 。
2. 新建一个文件夹，将 `config.bat` 放在此文件夹下。
3. 运行 `config.bat` 并完成 `初始配置 You-Get` 和 `配置 FFmpeg` 。删除 `res` 文件夹下的 `init.log`。
4. 仅保留 `config.bat` 和 `res` 文件夹，删除其余文件。
5. 在其他PC上，通过 `config.bat` 和 `res` 文件夹可以进行离线配置。

---

## FAQ

### Why the console window just flashes and disappears when I run the batch?

This bug was fixed at `Tag v0.2.0` . See [Issue #2](https://github.com/LussacZheng/you-get_install_win/issues/2).

### Configure offline

1. Save as [config_en.bat](https://raw.githubusercontent.com/LussacZheng/you-get_install_win/master/config_en.bat) 。
2. Create a new folder. Move `config_en.bat` into that folder.
3. Run `config_en.bat`. Finish the `Initial Configuration of You-Get` and `Configure FFmpeg`. Delete the `init.log` in the folder `res`.
4. Only keep `config.bat` and `res` folder. Delete other files.
5. On other PC, you can configure offline with `config.bat` and `res` folder.