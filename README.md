# 生成式 AI 理論與應用(Applied GenAI with LLMs)

這是為大學部資工系二年級學生準備的「生成式 AI 理論與應用」課程資料，以便開課時學生可以從這邊拿到每一堂課的講授內容、講義與參考資料。

## 關於本課程

本課程旨在帶領學生認識生成式 AI 的核心理論,並將其應用於大型語言模型(LLM)的實作,涵蓋基礎概念、模型原理到實際應用。

## 課程資訊

- **開課單位**：資訊工程學系
- **學分數**：3
- **開課年級**：大二
- **先修科目或先備能力**：Python程式設計基礎、資料結構與演算法

## 課程概述與目標

- **知識掌握**：讓學生理解生成式AI的核心理論概念、發展歷程、主流LLM模型及其應用。
- **技術實踐**：透過課堂作業、專題，讓學生熟悉開源工具與LLM API實現生成式AI應用的實作技術。
- **批判思維**：培養學生對生成式AI技術的倫理、社會與潛在風險進行深入思考與評估的能力。

## 教科書

無，使用 [https://arxiv.org/](https://arxiv.org/) 之論文及各大科技巨頭網站文件進行授課。

## 課程大綱（12週）

| 週次  | 主題                           | 內容綱要                                                                                                                                         | 專題探討                                                                                                                              |
| --- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | 課程導論與AI發展史                   | 課程大綱、評量方式解說；GenAI基本觀念；回顧AI發展史中的重要里程碑，辨析人工智慧、機器學習與生成式AI的關聯，並探討全球GenAI的發展現況。                                                                   | —                                               |
| 2   | Prompt & Context Engineering | Tokens、Parameters與Quantization基礎觀念；系統性學習如何設計有效的提示（Prompt），並探討如何建構與管理上下文（Context）以引導LLM產出精準、期望的結果。                                            | —                                               |
| 3   | 檢索增強生成（RAG）                  | 檢索增強生成（RAG）的核心原理與架構（indexing/chunking、檢索、reranking、agentic RAG）；以RAG概念創造LLM知識庫的AI系統，以緩解模型知識過時與幻覺問題。 | - 雲端LLM介紹（含訂閱及API使用量）<br>- 地端inference server介紹<br>- OpenRouter 等 LLM 中介服務<br>- Bifrost 等 API Gateway |
| 4   | LLM Benchmark                | 大模型評測基準（LLM Benchmark）：從「感覺這家模型比較強」的直覺，轉向「數據如何定義強弱」的科學觀察。                                                                                    | 每週探討結合評估工具與基準實作                                                                            |
| 5   | AI Agent & MCP               | 探討AI Agent的運作原理（LLM core、reasoning、memory、tools、environment）；使用API連結外部工具創造Agentic AI；MCP協議與工具呼叫。                                             | 每週探討結合Agent工具呼叫與MCP協議實務                                                                    |
| 6   | Agent設計模式與框架                 | Workflow vs. Agent的設計模式；五種可組合的workflow模式；ReAct、Reflexion、CodeAct、ReWOO等推理與行動模式；框架實作（DSPy、LangGraph）。                                         | 每週探討結合不同推理模式（ReAct、Reflexion等）的實作演翔                                                  |
| 7   | Agent Memory與多代理系統           | 記憶四類型（working、episodic、semantic、procedural）與MemGPT等架構；單代理vs.多代理系統（orchestrator、swarm、handoffs、A2A協定）；多代理系統為何失敗。                              | 每週探討結合記憶體模型與多代理協調實務                                                                        |
| 8   | Agent資料與評估                   | Traces、demonstrations與合成資料、data flywheels；評估四元素框架（request、environment、stopping criteria、scorer）；LLM-as-Judge與評估基建。                          | 每週探討結合合成資料生成與評估基準實務                                                                        |
| 9   | Agent優化與安全                   | 上下文優化（MIPROv2、OPRO、TextGrad、GEPA）；權重優化（SFT on agent rollouts、PPO/GRPO、on-policy distillation）；prompt injection、sandboxing、human-in-the-loop。 | 每週探討結合安全最佳實踐與優化技巧實務                                                                        |
| 10  | Coding Agents與實作             | SWE-agent、Claude Code、OpenHands架構；scaffold作為設計決策；開發mini claude-code應用。                                                                       | 每週探討結合實作工具與工作流程演練                                                                        |
| 11  | LLM Fine-Tuning              | 深入探討作為LLM基礎的Transformer架構、注意力機制、預訓練目標；指令微調與人類回饋增強學習（RLHF）的原理；Fine-tuning a small language model on Colab。                                    | 每週探討結合微調超參數與收斂圖分析實務                                                                    |
| 12  | LLM Security & Risk          | OWASP Top 10 for LLM Applications、LLM Guardrails；AI倫理、數據隱私與社會影響；prompt injection防護與安全部署實踐。                                                     | 每週探討結合安全風險評估與防護策略實務                                                                    |

## 教學要點概述

### 學期作業、考試、評量

- 課堂問答、作業、期末專題實作
- **評量方式**：
  - 平時成績（30%）：課堂參與與互動，鼓勵學生積極提問與參與討論。及個人作業成績。
  - 專題探討（35%）：各小組2-3個專題題目探討，可能包含LLM工具研究、論文探討、Agent應用程式開發等。
  - 期末專題（35%）：學生分組進行專題實作，專題必須包含程式碼實作。

### 教學方法及教學相關配合事項

- GPU運算資源：學生需自備LLM資源 (雲端/地端皆可)。
- 教室上課時，請攜帶筆電，隨時操作練習。

## 適用對象

大學部資訊工程學系二年級學生。

## 備註

1. 請遵守智慧財產權觀念及勿使用不法影印教科書。
2. 其他欄包含參訪、專題演講等活動。
