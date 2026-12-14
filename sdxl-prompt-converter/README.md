# sdxl-prompt-converter

專為 **Stable Diffusion XL (SDXL)** 打造的自然語言轉提示詞技能（Agent Skill），以男性角色與男×男（`2boys`）圖像為主，支援韓漫半寫實精細人設、段落分區正負向提示詞，以及男女場景自動轉換為雙男子組成的規範。

## 功能特色

- **純男性／男×男（2boys）規範**：自動排除女性角色並支援將男女場景提示詞轉換為雙男子互動。
- **段落分區格式**：Positive 與 Negative Prompt 皆採空行分段，方便在 WebUI / ComfyUI 中局部修改與替換。
- **多模式支援**：涵蓋韓漫半寫實精細骨相（預設）、二次元 Danbooru 標籤（Illustrious / Animagine / Pony）與寫實自然語言混合模式。
- **防串詞與防跑偏**：雙人拆分為獨立角色段落，並自動生成對應的 Negative Prompt 權重鎖定。

## 安裝路徑（Antigravity / Gemini CLI / Agent Skills 通用）

下載後將 `sdxl-prompt-converter` 資料夾放入對應的技能目錄：

- **專案層級（推薦）**：`.agents/skills/sdxl-prompt-converter/SKILL.md`
- **全域層級**：`~/.gemini/config/skills/sdxl-prompt-converter/SKILL.md`

也可以直接把 `sdxl-prompt-converter/SKILL.md` 內容貼入其他 AI 工具或本機 LLM（如 Ollama / LM Studio）的 System Prompt 使用。
