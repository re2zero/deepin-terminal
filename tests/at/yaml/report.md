# AT-SPI Test Suite Coverage Report

**生成时间**: 2026-11-30 23:03:26
**测试目录**: deepin-terminal/tests/at/yaml/

---

## 1. 用例统计

| 指标 | 值 |
|------|-----|
| 总用例数 | 5 |
| 含断言用例 | 5 |
| 无断言用例 | 0 |
| 断言覆盖率 | 100.0% |

### 各模块用例分布

| 模块 | 用例数 |
|------|--------|
| 雷神终端layer-shell(#9757) | 5 |

## 2. AT-SPI 元素覆盖率

### 口径 A — 基于运行时元素表（elements.yaml）

| 指标 | 值 |
|------|-----|
| 已覆盖元素数 | 2 |
| 可用元素数 | 19 |
| 覆盖率 A | 10.5% |

*仅基于运行时元素表（口径 A），无源码全集对照（口径 B）。*

### 未覆盖元素

| 名称 | 角色 | 引用键 |
|------|------|--------|
| CommonPanel | panel | n9 |
| FindNext | push button | n6 |
| FindPrevious | push button | n7 |
| FontSizeSpinBox | spin button | n12 |
| IconButton | push button | n10 |
| PageSearchBar | floating panel | n4 |
| RightPanel | panel | RightPanel |
| RightPanel | panel | n8 |
| Search | text | Search |
| Search | text | n5 |
| TabBar | page tab list | TabBar |
| TabBar | page tab list | n2 |
| TermCommandLinkButton | push button | n11 |
| Terminal | terminal | n3 |
| TitleBar | panel | n1 |
| deepin-terminal | frame | deepin-terminal |
| deepin-terminal | frame | n0 |

## 3. 重复用例检测

发现 **1** 组重复用例（相同操作序列）：

- **2 个重复**: case_9757001_s1_s1, case_9757005_s1_s1
  - 名称: 雷神窗口显示, 雷神窗口标题栏可访问
  - 操作序列: `keyboard_hot_key`

## 4. 不可自动化用例

| # | 用例 ID | 标题 | 原因 |
|---|---------|------|------|
| 1 | case_9757006_s1 | 雷神窗口layer-shell滑入滑出动画 | 合成器（Treeland）驱动的动画行为，非客户端 AT-SPI 可测；layer-shell map/unmap 的滑入滑出由合成器在 Wayland 层面执行，AT-SPI 无法感知动画过程。 |
| 2 | case_9757007_s1 | 雷神窗口多屏适配 | 多屏环境适配（adaptToCursorScreen）需要物理多显示器环境，AT-SPI 测试环境通常单屏；且 layer-shell 下 output 切换由合成器管理，客户端仅请求。 |

## 5. 缺口分析

共有 **17** 个 AT-SPI 元素未被任何用例引用。
可能原因：
- 元素在当前测试场景中不可达（条件渲染、窗口未打开）
- 元素缺少 `setAccessibleName()`，无法通过名称定位
- 用例未覆盖该功能路径

---

*报告由 coverage.py 自动生成*