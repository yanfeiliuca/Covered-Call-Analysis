# 产品需求文档 (PRD) - 2026 Covered Call 分析套件

**项目名称:** Covered Call Analysis Suite  
**版本:** v1.2 (Final Design)  
**日期:** 2026-01-25  
**状态:** 已交付

## 1. 项目概述 (Overview)

### 1.1 背景
客户需要一套针对北美市场 Covered Call 基金的深度分析工具，旨在向有投资经验的高净值客户（特别是中文客户）解释如何选择适合其需求的基金。

### 1.2 目标用户
*   高净值个人投资者 (HNWIs)
*   投资顾问 (用于演示)
*   具备一定期权基础知识，关注现金流与资产增值的平衡。

### 1.3 核心交付物
1.  **交互式筛选网页 (HTML)**: 用于快速对比数据、排序和筛选。
2.  **高端演示文稿 (PPT)**: 用于正式的路演和客户汇报 (中英双语)。

---

## 2. 详细功能需求 (Functional Requirements)

### 2.1 交互式网页 (`Best_Covered_Call_Funds_2026.html`)

#### 2.1.1 数据范围
*   **覆盖标的**: 北美市场主流 Covered Call ETF 及 Mutual Fund。
*   **数据维度**: 
    *   基本信息: 代码 (Ticker)、全称、类型 (ETF/MF)。
    *   交易数据: 管理规模 (AUM)、日均交易量 (Volume)。
    *   策略数据: 策略类型 (ATM/OTM/Synthetic)、目标 Delta 值。
    *   绩效数据: 净值增长率 (5-Yr Growth)、分红率 (Yield)、管理费率 (Expense Ratio)。

#### 2.1.2 筛选逻辑 (Top 5 Buttons)
*   提供 4 个快速筛选按钮，点击后从 ETF 和 Mutual Fund 池中**分别**选出前 5 名（共 10 个展示项）：
    1.  **最大管理规模 (Top 5 AUM)**: 按资产规模降序。
    2.  **最大交易量 (Top 5 Volume)**: 按 3个月日均量降序。
    3.  **最高增长率 (Top 5 Growth)**: 按 5年 NAV 增长率降序。
    4.  **最高分红率 (Top 5 Yield)**: 按 Dividend Yield 降序。

#### 2.1.3 排序逻辑 (Table Headers)
*   支持点击表格表头对**当前展示的列表**进行二次排序。
*   支持升序/降序切换 (Toggle Sort)。
*   支持排序的字段: AUM, Volume, Growth, Yield, Expense Ratio。

#### 2.1.4 视觉与设计规范 (Design Specs)
*   **配色方案**: 摩根斯坦利蓝 (`#002d72`) 为主色调，搭配浅灰背景。
*   **排版约束**:
    *   **表头 (Header)**: 必须单行显示 (`white-space: nowrap`)，禁止折行。
    *   **字体大小**:
        *   页面大标题 (H1): `32px`, 字重 `700`。
        *   表格内容 (th, td): `16px`。
        *   基金代码 (.fund-ticker): `18px`, 加粗。
        *   策略标签 (.strategy-badge): `16px`, 加粗。
        *   基金名称 (.fund-name): `14px` (小一号以区分层级)。
    *   **对齐**: 表格内容垂直居中 (`vertical-align: middle`)。

---

### 2.2 演示文稿 (PPT)

#### 2.2.1 风格定义
*   **视觉风格**: 华尔街投行专业风格 (Wall Street Style)。
*   **配色**: 深海军蓝 (Navy Blue) + 哑光金 (Muted Gold) + 极简灰白背景。
*   **尺寸**: 16:9 宽屏。

#### 2.2.2 内容架构 (Content Outline)
1.  **封面**: 标题、副标题、日期。
2.  **执行摘要**: 市场宏观背景与策略必要性。
3.  **核心概念**: 图解 ATM vs OTM，Delta 对收益/风险的影响。
4.  **分类深度解析 (每类一页)**:
    *   **Income Max**: QYLD (强调高息与本金磨损风险)。
    *   **Balanced**: JEPI (强调 ELN 结构与低波底仓)。
    *   **Growth**: DIVO (强调战术主动管理与个股选择)。
    *   **Speculative**: TSLY (强调单股风险与超高收益)。
    *   **Defensive**: GATEX (强调 Mutual Fund 结构与 Put 保护)。
    *   **Tax Efficient**: SPYI (强调 1256 合约税务优势)。
5.  **横向对比矩阵**: 包含 Yield, Strategy, Delta, Use Case 的汇总表。
6.  **配置建议**: 针对退休、增值、税务敏感三类客户的具体仓位建议。
7.  **风险提示**: 封顶风险、税务风险、利率风险。

---

## 3. 技术实现栈 (Tech Stack)

*   **HTML/CSS/JS**: 原生开发，无外部依赖，确保文件便携性。
*   **Python**: 使用 `python-pptx` 库生成 PowerPoint 文件，确保格式精确控制。
*   **Markdown**: 文档记录。

## 4. 交付文件
*   `README.md`
*   `PRD.md`
*   `Best_Covered_Call_Funds_2026.html`
*   `Premium_Covered_Call_Report_CN.pptx`
*   `The Best Covered Calls.md`
