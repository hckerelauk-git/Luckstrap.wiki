# Mods

Mods are replacement client files, placed in `%LOCALAPPDATA%\Luckstrap\Modifications`.

## Folder layout

Relative paths inside the mods folder must match the client folder. To replace the death sound, the file goes to:

```
Modifications\content\sounds\action_footsteps_plastic.mp3
```

On launch, Luckstrap copies everything in that folder into the current version folder. The target files are read-only, and the attribute is handled before and after the copy.

Deleting a file from the mods folder restores the original from the downloaded package on the next launch.

## Presets

These can be toggled directly in Settings → Mods:

| Preset | Effect |
|---|---|
| Old death sound | Uses the old Roblox death sound |
| Mouse cursor | Uses the old mouse cursor |
| Old character sounds | Simulates the old Roblox character sounds |
| Old avatar editor | Restores the old Avatar editor background |
| Emoji type | Picks which font renders emoji |

Presets just write files into the mods folder. Turning one off deletes the file and the client goes back to normal.

## Custom font

Put a ttf at:

```
Modifications\content\fonts\CustomFont.ttf
```

On launch, Luckstrap rewrites the client font family configuration to point at this file. Deleting the font restores the configuration.

## Notes

- Mods are reapplied after a client update, no manual step needed
- Only touch client files, do not modify anything in `Versions`, it gets overwritten on update
- A failed mod application does not block the game from starting, the log records it

---

# 模组

模组是替换客户端文件的文件，放在 `%LOCALAPPDATA%\Luckstrap\Modifications`。

## 目录结构

模组目录里的相对路径要和客户端目录一致。比如要换死亡音效，文件放在：

```
Modifications\content\sounds\action_footsteps_plastic.mp3
```

启动时 Luckstrap 会把这个目录里的文件复制到当前版本目录。原文件是只读的，复制前后都会处理只读属性。

从模组目录里删掉文件，下次启动会从下载好的安装包里还原原文件。

## 预设

设置 → 模组里可以直接勾的几项：

| 预设 | 作用 |
|---|---|
| 旧版死亡音效 | 使用旧的 Roblox 死亡音效 |
| 鼠标指针 | 使用旧版鼠标指针 |
| 旧版角色音效 | 模拟旧的 Roblox 人物音效 |
| 旧版虚拟形象编辑器 | 换回旧的 Avatar 编辑器背景 |
| 表情符号类型 | 选 emoji 用哪套字体渲染 |

预设本质上是往模组目录里写文件，勾掉之后文件被删除，客户端恢复原样。

## 自定义字体

把 ttf 放到：

```
Modifications\content\fonts\CustomFont.ttf
```

启动时 Luckstrap 会改客户端里的字体族配置，把默认字体指向这个文件。字体文件删掉后配置也会还原。

## 注意事项

- 客户端更新后模组会重新应用一次，不用手动再放
- 只改客户端自己的文件，不要动 `Versions` 目录里的东西，更新时会被覆盖
- 模组应用失败不会阻止游戏启动，日志里会有记录
