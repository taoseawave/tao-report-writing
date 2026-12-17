# TaoReportWriting

面向中文工程技术报告的写作 Skill。先理清一段话要说明什么，再处理工况、机理和结论之间的关系，保留原文的技术含义和证据强度。

[下载 ZIP](https://github.com/taoseawave/tao-report-writing/archive/refs/heads/main.zip) · [查看完整示例](tao-report-writing/references/approved-samples.md) · [查看写作规则](tao-report-writing/references/style-profile.md)

## 改写效果

**原稿**

> 管道升温时，测点的温度示值比参考温度上升得慢。保护套管有热惯性，可能造成示值滞后。参考测点和被测测点也可能不同步，所以还不能判断传感器故障。

**改写**

> 管道升温时，被测点的温度示值上升慢于参考测点。保护套管的热惯性可能使传感器对介质温度变化的响应滞后。两个测点的采样时刻若不一致，也可能使两条温度曲线出现时间差。因此，仅凭升温阶段的示值差异，尚不能判定传感器发生故障。

这个示例把两种可能的原因分开说明，保留了“尚不能判定”的结论。示例场景为虚构，工程结论仍需依据现场数据和适用标准核实。

## 安装到 Codex

1. 下载并解压 ZIP，找到直接包含 `SKILL.md` 的 `tao-report-writing` 文件夹。
2. 把这个文件夹整体复制到下表中的目录。目录不存在时先创建。已有同名版本时，先保留自己的修改和私有样本。
3. 在新对话中输入 `$tao-report-writing` 并附上报告段落。

| 范围 | 目标目录 |
| --- | --- |
| Windows 当前用户 | `%USERPROFILE%\.agents\skills` |
| macOS 或 Linux 当前用户 | `~/.agents/skills/` |
| 仅当前项目 | `<项目根目录>/.agents/skills/` |

该 Skill 只包含 Markdown 指令和界面配置，无需安装 Python 依赖。

## 使用方法

```text
$tao-report-writing
请修改下面这段工程技术报告。先列出主要逻辑问题，再给出完整修改稿。
保留技术术语、数值和适用条件。证据不足的地方请单独指出。

[粘贴报告段落]
```

如果已有自己的定稿，可以把修改前后的版本一起提供。

```text
$tao-report-writing
对照原稿与我的定稿，总结可以核实的差异，应用到下一段。
只出现过一次的措辞暂不当作固定偏好。只在当前对话中使用这些材料。
```

## 样本与隐私

公开示例用于演示，不作为新用户的定稿记录。请先对报告脱敏，私有记录建议存放在公开仓库之外。跨对话复用时，提供已确认的规则或指明有权读取的私有记录位置。

## 许可

Copyright © 2026 taoseawave.

本项目采用 [GNU General Public License v3.0](LICENSE)（SPDX 标识为 `GPL-3.0-only`）。重新分发本项目或其衍生版本时，请遵守该许可并保留相应声明。
