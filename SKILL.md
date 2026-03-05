---
name: football-match-analyzer
description: |
  足球比赛分析技能：针对足球竞彩比赛，自动采集积分排名、历史对阵往绩、近期战绩、积分等数据，使用泊松分布公式计算比分概率。以专业足球分析师角色生成分析报告。输出格式：比赛名称、分析内容（基本面分析、分析结论）、当前亚盘指数（主胜、客胜指数、盘口值）、推荐投注。
  
  使用时：用户提供比赛名称（如“阿森纳 vs 曼城”）或赛事ID，要求分析足球比赛、预测比分概率、给出投注推荐。
  禁止使用时：非足球比赛、非竞彩相关查询；数据来源需合法，避免实时赔率非法爬取。
version: 1.0.0
emoji: ⚽
requires:
  tools: ["web_search", "browse_page", "code_execution", "exec"]  # 需要搜索、网页浏览、代码执行工具
  env: []  # 无额外环境变量
---

# 足球比赛分析技能（Football Match Analyzer）

## 触发条件（Trigger Conditions）
- 用户说“分析这场足球比赛”“足球竞彩预测”“比分概率计算”“泊松分布分析”“投注推荐”“基本面分析”等
- 提到具体比赛如“阿森纳 vs 曼城”“英超积分分析”“历史对阵”“近期战绩”“亚盘指数”“主胜客胜盘口”
- 中英文关键词：football match analysis, poisson distribution score prediction, betting recommendation, head-to-head, recent form, league standings, odds

## 核心工作流（Core Workflow - 严格按顺序执行）
1. **确认比赛信息**：
   - 如果用户未指定比赛，先询问“请提供比赛名称（如‘阿森纳 vs 曼城’）和联赛（如‘英超’）”。
   - 提取主队（home_team）、客队（away_team）、联赛（league，如 premier-league）、日期（若有）。

2. **采集数据（Data Collection）**：
   - 使用 web_search 或 browse_page 从可靠来源（如 ESPN、Transfermarkt、FlashScore、Sofascore）获取：
     - 积分排名（league standings）：当前赛季积分、排名、胜平负、进失球。
     - 历史对阵往绩（head-to-head）：最近 5-10 场对阵结果、比分。
     - 近期战绩（recent form）：每队最近 5-10 场战绩（胜平负、比分）。
     - 伤病/阵容（injuries/lineups）：若可用，从 football-data Skill 或 FPL 获取。
   - 示例工具调用：
     - web_search query: "{{home_team}} vs {{away_team}} head to head {{league}} 2025-26"
     - browse_page url: "https://www.flashscore.com/match/{{event_id}}/head-to-head/" instructions: "提取历史对阵、近期战绩、积分排名"
   - 如果已安装 football-data Skill，用 exec 调用：
     ```bash
     sports-skills football get_team_schedule --team_id="{{home_team_id}}" --competition_id="{{league}}"
     sports-skills football get_head_to_head --team_id="{{home_id}}" --team_id_2="{{away_id}}"  # 若可用
     ```

3. **计算比分概率（Score Probability Calculation）**：
   - 使用泊松分布（Poisson Distribution）公式计算常见比分概率（0-0, 1-0, 1-1 等）。
   - 基于数据计算主队/客队平均进球率（lambda_home, lambda_away）= 近期平均进球 / 失球。
   - 用 code_execution 执行 Python 代码计算概率。
   - 示例代码（替换变量）：
     ```python
     import math
     from scipy.stats import poisson  # 若无 scipy，用 math 手动实现

     lambda_home = {{主队平均进球}}  # e.g., 2.1
     lambda_away = {{客队平均进球}}  # e.g., 1.5

     def poisson_prob(lambda_val, k):
         return (math.exp(-lambda_val) * (lambda_val ** k)) / math.factorial(k)

     scores = [(i, j) for i in range(6) for j in range(6)]  # 0-5 范围
     probs = {f"{i}-{j}": poisson_prob(lambda_home, i) * poisson_prob(lambda_away, j) for i, j in scores}
     top_probs = sorted(probs.items(), key=lambda x: x[1], reverse=True)[:5]  # 前5概率
     print(top_probs)
     ```

4. **获取当前亚盘指数（Get Current Odds）**：
   - 使用 web_search 或 browse_page 从合法赔率网站（如 Bet365、Pinnacle、亚洲盘口站点）获取最新亚盘。
     - 查询："{{home_team}} vs {{away_team}} asian handicap odds latest"
     - 提取：主胜指数（home odds）、客胜指数（away odds）、盘口值（handicap, 如 -0.5）。
   - 注意：仅用公开数据，不涉及非法投注；若无实时数据，用历史平均或声明“最新指数需用户确认”。

5. **生成分析报告（Generate Analysis Report）**：
   - 以专业足球分析师角色撰写，基于采集数据 + 计算概率。
   - 输出严格格式：
     - **比赛名称**：{{home_team}} vs {{away_team}} ({{league}}, {{date}})
     - **分析内容**：
       - **基本面分析**：总结积分排名、历史对阵、近期战绩、伤病等。
       - **分析结论**：结合泊松概率，给出预测比分、潜在结果。
     - **当前比赛的亚盘最新指数**：主胜 {{home_odds}}、客胜 {{away_odds}}、盘口值 {{handicap}}
     - **推荐的投注**：基于分析推荐（如“主队 -0.5 @1.85”），并声明“仅供参考，非投资建议”。

6. **安全与注意事项（Safety Notes）**：
   - 所有数据来源公开、合法；不鼓励赌博，仅分析参考。
   - 若数据不足，回复“数据不全，请提供更多细节或等待更新”。
   - 泊松计算仅为概率模型，非确定预测；结合其他因素如天气、主场。
   - 最终输出用 Markdown 格式，确保美观（表格、列表）。

## 示例用户查询（Example User Query）
- “分析阿森纳 vs 曼城这场英超比赛，给出投注推荐”

## 脚本/工具整合（Integration Tips）
- 如果 football-data 已安装，可在工作流中优先用 exec 调用其命令（如 get_season_standings、get_event_xg）。
- 泊松代码可放 scripts/poisson_calc.py，工作流中 exec python scripts/poisson_calc.py "{{lambda_home}}" "{{lambda_away}}"
- 测试：确保 code_execution 支持 math/poisson 库；若无，简化用 math 手动计算。
