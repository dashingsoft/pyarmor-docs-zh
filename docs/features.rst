==========
 功能特征
==========

.. contents:: 内容
   :depth: 2
   :local:
   :backlinks: top

.. _本文档的发布地址: https://pyarmor.readthedocs.io/zh/stable/features.html

Pyarmor 的核心特征是混淆 Python 脚本

- 混淆脚本还是正常脚本，可以被任何 Python 解释器执行
- 提供多种不可逆的加密方式，使得混淆脚本不可能被恢复

.. note:: Pyarmor 不是反调试工具，不能阻止内存拷贝等调试操作

加密脚本类型
============

Pyarmor 能够生成多种不同类型的加密脚本

.. glossary::

    old
      Pyarmor 7 生成的最早的加密脚本，属于 Pyrmor 加密脚本中的古董

    spp
      Pyarmor 7 使用不可逆加密方式生成的脚本

    std
      Pyarmor 8 生成的标准脚本

    bcc
      Pyarmor 8 使用不可逆加密方式生成的脚本

    mini
      Pyarmor 9 生成的高性能加密脚本

    vmc
      Pyarmor 9 生成的增强型加密脚本

    ecc
      Pyarmor 9 使用不可逆加密方式生成的高安全性加密脚本

    rft
      Pyarmor 9 通过重命名模块中函数，类，属性和变量等之后生成的脚本

组合加密脚本
------------

Pyarmor 9 的加密脚本还可以被继续加密成为 Pyarmor 8 的加密脚本，从而形成安全性更强的组合脚本

加密脚本的特征和性能
====================

.. flat-table:: 表-1. 加密脚本的特征比较表
   :header-rows: 2
   :stub-columns: 1

   * - :rspan:`1` 功能特征
     - :cspan:`1` Pyarmor 7
     - :cspan:`1` Pyarmor 8
     - :cspan:`3` Pyarmor 9
   * - :term:`old`
     - :term:`spp`
     - :term:`std`
     - :term:`bcc`
     - :term:`mini`
     - :term:`vmc`
     - :term:`ecc`
     - :term:`rft`
   * - 安全指数 [#]_
     - ✫✫
     - ✫✫✫✫
     - ✫✫✫
     - ✫✫✫✫
     - ✫
     - ✫✫✫
     - ✫✫✫✫✫
     -
   * - 运行速度 [#]_
     - ✫✫✫
     - ✫✫✫✫
     - ✫
     - ✫✫
     - ✫✫✫✫
     - ✫✫
     - ✫✫✫
     - ✫✫✫✫✫
   * - 不可逆加密 [#]_
     -
     - ✓
     -
     - ✓
     -
     -
     - ✓
     - ✓
   * - 扩展模块 [#]_
     - :cspan:`1` _pytransform.so
     - :cspan:`1` pyarmor.cli.core
     - :cspan:`1` pyarmor.mini
     - 不需要 [#]_
   * - Python 版本
     - :cspan:`1` 2.7, 3.0~3.10
     - :cspan:`1` 3.7~3.15
     - :cspan:`3` 3.9~3.15+
   * - no-gil [#]_
     - :cspan:`3`
     - :cspan:`3` ✓

.. [#] 安全指数主要是指破解加密脚本的难度，五星最高
.. [#] 运行速度是相互之间的比较，五星最快，:term:`rft` 接近没有加密的脚本
.. [#] 不可逆加密是指技术上不可能只根据加密脚本恢复成为原来的脚本
.. [#] 参考下面支持的平台了解有那些预编译的扩展模块可用，没有扩展模块无法运行加密脚本
.. [#] 不需要扩展模块意味着可以运行于任何 Python 支持的环境，例如 WASM，Jython 等
.. [#] 加密脚本是否可以使用 free-threading Python 执行

运行性能数据
------------

首先加密测试脚本 :file:`queens.py` 为不同的类型，然后记录运行 1000 次加密脚本消耗的时间（毫秒）

从 Python 3.11 开始，明显看到 Pyarmor 8 :term:`std` 类型的脚本的运行性能远低于未加密的脚本

.. flat-table:: 表-2. 加密脚本的运行数据表
   :header-rows: 2
   :stub-columns: 1

   * - :rspan:`1` Python
     -
     - Pyarmor 7
     - :cspan:`1` Pyarmor 8
     - :cspan:`3` Pyarmor 9
   * - plain
     - :term:`old`
     - :term:`std`
     - :term:`bcc`
     - :term:`mini`
     - :term:`rft`
     - :term:`vmc`
     - :term:`ecc`
   * - 3.9
     - 7752
     - 13340
     - 27761
     - 15018
     - 9050
     - 9005
     - 19472
     - 13930
   * - 3.10
     - 9110
     - 14887
     - 28812
     - 15588
     - 8340
     - 8321
     - 19631
     - 14271
   * - 3.11
     - 4242
     -
     - 39158
     - 15053
     - 4147
     - 4276
     - 17719
     - 12042
   * - 3.12
     - 3316
     -
     - 43559
     - 16106
     - 3899
     - 3858
     - 18757
     - 13245
   * - 3.13
     - 3411
     -
     - 53675
     - 16702
     - 4107
     - 3734
     - 18130
     - 13299
   * - 3.14
     - 3897
     -
     - 69700
     - 15868
     - 3811
     - 3745
     - 19286
     - 12704
   * - 3.15
     - 3531
     -
     - 67339
     - 15882
     - 3491
     - 3471
     - 18293
     - 12355

支持的平台
==========

.. flat-table:: 表-3. 加密脚本支持的平台表
   :header-rows: 1
   :stub-columns: 1

   * - 系统架构
     - Pyarmor 7 [#]_
     - Pyarmor 8 [#]_
     - Pyarmor 9 [#]_
   * - linux
     - * x86_64
       * x86
       * arm
       * armv6
       * armv7
       * aarch32
       * aarch64
       * ppc64
     - * x86_64
       * x86
       * armv7
       * aarch64
       * mips32el
       * mips64el
       * ppc64le
       * riscv64
       * loongarch64
     - * x86_64
       * aarch64
   * - windows
     - :cspan:`1` x86_64, x86
     - x86_64
   * - darwin
     - :cspan:`2` x86_64, arm64
   * - alpine
     - * x86_64
       * arm
       * mips32
     - * x86_64
       * aarch64
       * mips32el
       * mips64el
       * ppc64le
       * riscv64
     -
   * - android
     - * armv7
       * aarch64
       * x86_64
       * x86
     - * armv7
       * aarch64
       * x86_64
       * x86
     -
   * - freebsd
     - :cspan:`1` x86_64
     -
   * - centos
     - x86_64
     - :cspan:`1`
   * - cygwin
     -
     - x86_64
     -

.. [#] 更多内容请参考 `Pyarmor 7 支持的平台列表`__
.. [#] 支持的 Python 版本请查看包 `pyarmor.cli.core`__ 中的文件
.. [#] 支持的 Python 版本请查看包 `pyarmor.mini`__ 中的文件

__ https://pyarmor.readthedocs.io/zh/v7.x/platforms.html
__ https://pypi.org/project/pyarmor.cli.core/#files
__ https://pypi.org/project/pyarmor.mini/#files

发布和维护状态
==============

.. flat-table:: 表-4. 加密脚本的开发状态表
   :header-rows: 1
   :stub-columns: 2

   * - :cspan:`1` 脚本类型
     - 状态 （2027 年）
     - 备注
   * - :rspan:`1` Pyarmor 7
     - :term:`old`
     - :rspan:`1` 停止维护
     - :rspan:`1`
   * - :term:`spp`
   * - :rspan:`1` Pyarmor 8
     - :term:`std`
     - :rspan:`1` 修改存在的问题，不再增加新功能，不支持 Python 3.16+
     - :rspan:`1`
   * - :term:`bcc`
   * - :rspan:`3` Pyarmor 9
     - :term:`mini`
     - :rspan:`3` 继续更新，支持 Python 3.16+
     - :rspan:`3`
   * - :term:`vmc`
   * - :term:`ecc`
   * - :term:`rft`

.. _Status of Python versions: https://devguide.python.org/versions/
.. _Python 3.16 发布计划: https://peps.python.org/pep-0826/

加密脚本示例
============

原始脚本 :file:`foo.py`

.. literalinclude:: assets/plain/foo.py

old
---

.. code-block:: python

   from pytransform import pyarmor_runtime
   pyarmor_runtime()
   __pyarmor__(__name__, __file__, b'\x50\x59\x41\x52\x4d...', 2)

std
---

.. code-block:: python

   # Pyarmor 9.3.2 (group), 006000, btarmor, 2026-11-28T21:45:27.057263
   from pyarmor_runtime_006000 import __pyarmor__
   __pyarmor__(__name__, __file__, b'PY006000\x00\x03\r\x00\xf3\r\r\n\x80\...')

bcc
---

.. code-block:: python

   # Pyarmor 9.3.2 (group), 006000, btarmor, 2026-11-28T21:45:27.643343
   from pyarmor_runtime_006000 import __pyarmor__
   __pyarmor__(__name__, __file__, b'PY006000\x00\x03\r\x01\x00\x00\x00\x00\x80...')

mini
----

.. code-block:: python

   # Pyarmor MINI r2, requires: pyarmor.mini >= 4.0
   from pyarmor.mini.pyarmor_mini import __pyarmor__
   __pyarmor__(__name__, b'PYARMIN\x02\x03\rP`o\x10\x0f\x0f~\x00\x00\x00\x85\x03...')

vmc
---

.. code-block:: python

   # Pyarmor VMC 2, requires: pyarmor.mini >= 4.0
   from pyarmor.mini.pyarmor_mini import __pyarmor__
   __pyarmor__(__name__, b'PYARVMC\x01\x03\r\x00\x00\x00\x00\x00\x00 \x00\x00\x00$\x04...')

ecc
---

.. code-block:: python

   # Pyarmor ECC 2, requires: pyarmor.mini >= 4.0
   from pyarmor.mini.pyarmor_mini import __pyarmor__
   __pyarmor__(__name__, b'PYARECC\x02\x03\r\x00\x00 \x00\x00\x00q\x03\x00\x00\xc0\x14...')

rft
---

.. literalinclude:: assets/rft/foo.py
