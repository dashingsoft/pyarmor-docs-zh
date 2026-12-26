## v9.3.2

发布日期: 2026-12-17

### 解决的问题
* #2413: BCC 模式生成的加密脚本， `for` 和 `while` 中 `return` 语句没有返回
* #2414: `pyarmor gen --enable-rft` 处理包含 `from X import *` 的脚本时候抛出异常
* #2418: `pyarmor gen` 生成的脚本，有的运行时候报错 `UnboundLocalError: cannot access local variable `__assert_armored__`
* 使用选项 `pyarmor -d` 没有打印调试日志问题
* `pyarmor build` 生成脚本中 ListComp 包含 Lambda ，会导致生成加密脚本失败

### 改进的功能
* 可以在子命令之后使用选项 `-d` 打印调试日志，例如 `pyarmor build -d`
* `pyarmor build` 默认生成的脚本类型为 `vmc`，原来没有指定生成的脚本类型会出错
* 重命名 `pyamor init` 的选项 `-r/--recursive` 为 `-a/--auto-search` ，原来的名称不准确
* `pyarmor env` 修改工程设置不需要额外指定选项 `-p`，现在只需要 `pyarmor env set name value` 即可
* `pyarmor env` 不带参数进入 Pyarmor Shell，支持命令、选项、选项值和文件名称等自动补齐

### Pyarmor 9 功能重大增强

* 支持加密完成之后直接打包成为可执行文件，可以在 `pyarmor build` 命令中指定选项 `--pack` (试验)
* 重构脚本支持重命名模块名称，通过命令设置选项 `pyarmor env set rft:rename_module_mode 1` (试验)
* VMC/ECC 脚本脚本能够转换更多的语句类型，增强了混淆的复杂性
* VMC/ECC 加密脚本默认支持字符串混淆，使用 `pyarmor env set mix_str 0` 禁用该特征
* 针对初级用户新增命令 `pyarmor obf` 使用简单选项直接加密脚本
* 新增命令 `pyarmor pack` 可以组合加密和打包过程，直接生成可执行文件 (试验)
* 支持转换加密脚本为扩展模块，使用命令 `pyarmor env push plugins BuildextPlugin` 实现 (试验)
* 升级 pyarmor.mini 到 4.0

### 新增文档

* 比较 Pyarmor 7/8/9 所有的加密脚本类型的特点和详细的性能数据
  https://pyarmor.readthedocs.io/zh/latest/features.html

* 许可证使用指南，详细说明和许可证相关的使用流程
  https://pyarmor.readthedocs.io/zh/latest/licguide.html

* 完整更新 Pyarmor 9 使用文档
  https://pyarmor.eke.org.cn/docs/zh/stable/
