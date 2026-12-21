---
layout: post
title: "OneDrive 服务器下新建文件或重命名时资源管理器卡顿"
date: 2026-12-21 21:35:00 +0000
categories: [tech]
---

最近发现在 OneDrive 目录下新建文件、文件夹或是重命名时，资源管理器偶尔会卡住。一开始以为只是文件列表没有刷新，后来发现这几秒内文件管理器窗口也没有反应。同时暂停 OneDrive 同步后这个延迟就会消失。

我用 Python 读取了 `%LOCALAPPDATA%\Microsoft\OneDrive\logs\Personal` 下的 `SyncEngine*.odl` 文件，用 `bytes.count()` 统计函数名出现的次数，发现测试期间日志里反复出现 `DriveChangeGenerator::HandleMovedOrRenamedKnownFile`。按日志文件的修改时间分组，测试期间这个函数名出现的次数分别是 2930、2930、8790、5860、8790 和 5860，正好都是 2930 的整数倍。

由于日志里还频繁出现 `HandleHardLinksForMoves`，我用 Python 的 `os.scandir()` 遍历同步目录，再用 `os.stat()` 查看每个文件的硬链接数。

```python
groups = set()
for path in files:
    info = os.stat(path, follow_symlinks=False)
    if info.st_nlink > 1:
        groups.add((info.st_dev, info.st_ino))
print(len(groups))
```

同一个卷上指向同一文件的路径有相同的 `st_ino`，所以用集合去重后就能得到组数。

统计出来刚好有 2930 组。其中 2893 组都来自我之前的一个 Python 项目。`.venv` 里的部分文件是 `.cache` 中对应文件的硬链接。

我猜 OneDrive 在处理文件重命名时，把这些硬链接也一并检查了一遍，所以即使改名的是一个和这个项目毫无关系的 txt 文件，也会卡上几秒。

迁移完成后重新开启 OneDrive 同步，再试着新建文件和改名，之前的延迟就消失了。
