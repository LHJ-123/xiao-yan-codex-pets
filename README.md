# 萧炎 · Codex 桌宠

可以固定一个造型，也可以选择 **萧炎 · 五相轮转**，让他随 Codex 的工作状态换形。

![玄甲红巾、赤焰尊环、金莲圣环、白发粉晶和金瞳炎甲](./actions.gif)

**[下载桌宠 ZIP](https://raw.githubusercontent.com/LHJ-123/xiao-yan-codex-pets/main/xiao-yan-pets.zip)** · [离线动作预览](./preview.html)（点击 Download raw file 下载后用浏览器打开）

## 安装到 Codex 桌面端

1. 解压 `xiao-yan-pets.zip`。只想自动换形就复制 `xiao-yan-cycle`，想要全部造型就复制六个 xiao-yan 开头的文件夹。
2. macOS 在访达按 ⇧⌘G，输入 `~/.codex/pets`。Windows 在资源管理器地址栏输入 `%USERPROFILE%\.codex\pets`。如果设过 CODEX_HOME，请使用它下面的 pets 子目录。目录不存在就新建。
3. 粘贴文件夹，确认目录为 `pets/xiao-yan-cycle/pet.json`，同级还有 spritesheet.webp。避免多套一层解压目录。
4. 在 Codex 设置里的「宠物 / Pets」选择「萧炎 · 五相轮转」或固定形态并启用。列表未更新时，退出并重新打开客户端。

## 五相轮转

| 工作状态 | 对应形态 | 固定版目录 |
| --- | --- | --- |
| 待机、招手、受挫 | 玄甲红巾 | xiao-yan-armor |
| 左右移动、等待确认 | 赤焰尊环 | xiao-yan-ember |
| 执行任务、凝火 | 金莲圣环 | xiao-yan-lotus |
| 跳跃、展翼 | 白发粉晶 | xiao-yan-crystal |
| 已完成的回复待查看 | 金瞳炎甲 | xiao-yan-imperial |

想看到金瞳炎甲，可以在任务结束前切换到另一个对话，让结果保持未读。具体触发取决于客户端版本。定时演示只在预览页提供。

每套包含 9 种动作状态、57 个播放帧。安装包仅含配置和透明动画图集，无需运行脚本。已检查 macOS 本地文件和离线播放，未实测 Windows 客户端。移除时先切换到其他宠物，再删除对应的桌宠文件夹。

《斗破苍穹》萧炎同人作品，非官方出品。角色及原作相关权利归相应权利人所有。
