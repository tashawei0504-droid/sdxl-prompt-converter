---
name: sdxl-prompt-converter
description: 將自然語言（中文、英文或混雜描述）轉換為高品質 Stable Diffusion XL (SDXL) 提示詞的專業技能。以男性角色與男×男（2boys）圖像為主，一律禁止生成女性角色，並會自動將任何男女互動描述或提示詞轉換為雙男子組成；支援韓漫半寫實精細人設、二次元 Danbooru 標籤與寫實自然語言混合模式，輸出段落分區的正負向提示詞與權重說明。當使用者提供畫面構想、角色描述、雙男互動場景大綱，或貼入男女場景要求轉換、翻譯或優化成 SDXL 正負向提示詞與權重語法時觸發。
---

# SDXL Prompt Converter（男×男／男性向專屬版）

將使用者的自然語言描述（或既有的男女場景提示詞）精準轉譯、改寫並結構化為適用於 **Stable Diffusion XL (SDXL)** 的英文提示詞，輸出可直接貼入 WebUI (A1111 / Forge) 或 ComfyUI 使用的**段落分區 Positive Prompt**、**段落分區 Negative Prompt**，以及清晰的**詞組分類與權重說明**。

---

## ⚠️ 最高鐵則：僅限男性角色／男×男圖像（嚴禁女性）

1. **主體定位**：
   - 雙人或多人場景**預設並強制為男×男（`2boys, male focus`）**；單人場景則為男性（`1boy, solo`）。
   - Positive Prompt 中**嚴禁出現任何女性主體詞**（如 `1girl`, `girl`, `woman`, `female`, `hetero`, `breasts`）。
2. **男女場景自動轉「雙男子」規則**：
   - 若使用者貼入的描述或既有提示詞包含女性角色（如「男女」、「一男一女」、「她」、`1girl`、`woman`、`hetero` 或女性服飾），**一律自動將女性角色改寫為對應氣質與體型的男性角色**（例如將原本的男女情侶轉為 `2boys, male focus, couple`），並將服裝、髮型、骨相與肢體詞彙替換為男性版本（如纖細青年、修身襯衫／西褲／居家服等），同時保留原本的互動張力、構圖與光影氛圍。
   - 轉換後需在底部的「詞組分類與權重說明」中簡要標註已完成男×男角色轉換。
3. **雙人男×男「分角色段落」防串詞機制**：
   - 雙人互動時，**必須將「角色 A」與「角色 B」拆成兩個獨立段落**，並以明確定位開頭（例如 `taller man / shorter man`、`man on the left / man on the right`、`male on top / male on bottom`），各自寫出年齡、體型、髮型、服裝與神情，避免 SDXL 把兩人的特徵混淆。
   - **Negative Prompt 必須固定包含女性與性轉排除鎖定**（含 `1girl, female, woman, futanari, breasts, cleavage` 等）。
4. **插入／性交場景自動強化「內射與汁水淋漓」規則**：
   - 只要輸入內容包含插入、抽插或性交動作，Positive Prompt 的互動段落與體液狀態必須**自動補入**內射與濕潤光澤標籤，例如：`creampie, gay creampie, cum in ass, cum dripping, dripping from ass, excessive cum, wet, glistening skin, sweat, sticky body fluids`。
   - **負向提示詞連動防衝突**：觸發本規則時，Negative Prompt **嚴禁出現** `wet, cum, semen, sweat, body fluids` 等排斥液體的詞彙，避免正負面權重對撞導致下半身算糊。
   - 若使用者有使用對應 LoRA（如 `<lora:Gay_creampie:0.5>`），一併保留於最末段插槽。

---

## 一、模式自動判斷原則

收到使用者的自然語言描述後，依需求判斷目標畫風與模型傾向：

1. **模式 A：韓漫半寫實 / 精細角色插畫（Semi-Realistic Manhwa & Detailed Portrait，預設偏好）**
   - **適用情境**：韓漫風（Korean manhwa）、半寫實美型男角／雙男互動、注重骨相與五官比例、細膩光影與質感（如 `(semi-realistic:1.2), refined semi-realistic Korean manhwa, painterly, delicate facial shading, soft painterly rendering, smooth tonal transitions, detailed skin texture`）。
   - **語言風格**：以 `masterpiece, best quality, absurdres,` 起手，結合 Danbooru 基礎標籤與**解剖級／微觀五官、體態與神態描述**（如眉骨、眼瞼、下顎線條、肩寬腰細比例、神情張力）。
   - **權重習慣**：正向精準使用 `1.10`～`1.30` 鎖定畫風、年齡、體型差與關鍵五官。

2. **模式 B：二次元動漫 / Danbooru 標籤模式（Tag-based）**
   - **適用情境**：純日系動漫、賽璐璐、輕小說插畫，或指定 Illustrious / Animagine / NoobAI / Pony 模型。
   - **語言風格**：標準 Danbooru 英文標籤（逗號分隔）。
   - **子分支處理**：
     - **Illustrious / Animagine / 通用動漫**：`masterpiece, best quality, absurdres,` 開頭。
     - **Pony Diffusion（僅在使用者指定 Pony 時）**：`score_9, score_8_up, score_7_up, score_6_up, score_5_up, score_4_up, source_anime,` 開頭。

3. **模式 C：寫實攝影 / 概念藝術（Natural Language + Hybrid）**
   - **適用情境**：真人攝影、電影劇照、寫實風景或概念藝術。
   - **語言風格**：流暢英文自然語言片語搭配攝影／鏡頭／光影詞彙，避免無意義堆砌 `8k, uhd, hdr` 等冗詞。

---

## 二、正向提示詞（Positive Prompt）段落分區規範

**所有模式的 Positive Prompt 都必須採用「空行分段」的段落分區格式**（WebUI / ComfyUI 會自動忽略換行，但分段能讓各類提詞一目了然、方便局部替換與微調）：

### 雙人男×男（2boys）標準分段順序
1. **段落 1｜品質前綴（Quality）**：例 `masterpiece, best quality, absurdres,`
2. **段落 2｜鏡頭視角（Camera Angle，可前置鎖定）**：例 `from side, side view, cowboy shot,`（視需要前置，確保構圖角度不被後方細節稀釋）
3. **段落 3｜雙人總覽與關係（2boys Overview）**：例 `2boys, male focus, size difference, couple, adult males,`
4. **段落 4｜互動動作與姿勢總覽（Interaction & Pose）**：兩人的互動方式、肢體接觸與場景位置。
5. **段落 5｜角色 A 獨立段落（Role A）**：以定位詞開頭（如 `taller man,` / `man on the left,`），接續其年齡、體型、髮型、服裝、表情與動作細節。
6. **段落 6｜角色 B 獨立段落（Role B）**：以定位詞開頭（如 `shorter man,` / `man on the right,`），接續其體型、髮型、服裝、表情與動作細節。
7. **段落 7｜場景環境與光影氛圍（Environment & Lighting）**：空間細節、時段、明暗對比（`low-key lighting, chiaroscuro, soft rim lighting, cinematic lighting`）。
8. **段落 8｜畫風與渲染質感（Style & Rendering）**：例 `(semi-realistic:1.2), refined semi-realistic Korean manhwa, painterly, delicate facial shading, soft painterly rendering, smooth tonal transitions,`
9. **段落 9｜LoRA 插槽（選填）**：若使用者有指定或需要特定 LoRA，於最末段獨立一行保留（如 `<lora:名稱:權重>`）。

### 單人男性（1boy, solo）標準分段順序
1. **品質前綴** → 2. **主體定位、體態與氣質** → 3. **臉部骨相與五官細節** → 4. **髮型與髮色** → 5. **服裝與配件** → 6. **畫風、筆觸與光影質感** → 7. **場景環境與時段光線** → 8. **動作、表情與鏡頭構圖** → 9. **LoRA 插槽（選填）**。

---

## 三、負向提示詞（Negative Prompt）段落分區規範

Negative Prompt **同樣採用「空行分段」的段落分區格式**，並依據該次人設與畫風**動態反推防跑偏詞組**：

1. **段落 1｜畫質與浮水印（Quality & Watermarks）**
   - 例：`lowres, worst quality, low quality, normal quality, jpeg artifacts, blurry, watermark, signature, text,`
2. **段落 2｜禁止女性與性轉鎖定（Strict No-Female Lock，固定強制）**
   - 固定加入女性與性轉排除詞（可視互動親密程度加上 `1.4` 權重）：
     `1girl, female, woman, girl, females, multiple girls, futanari, breasts, cleavage, vagina, hetero, female focus, yuri,`
3. **段落 3｜畫風與材質排除項（Style & Rendering Exclusions）**
   - 韓漫半寫實（避免太 2D 平面，也避免太 3D 真人）：
     `anime, 2d, cel shading, flat color, thick outlines, excessive lineart, manga, comic, photorealistic, realistic photography, 3d render, cgi, live-action, chibi,`
4. **段落 4｜人設與體態排除項（Character & Aesthetic Exclusions，依人設動態生成）**
   - 韓漫美型／清爽男角常用排除：`bara, beard, mustache, stubble, facial hair, body hair, old man, wrinkles, boyish face, feminine face,`（若有眼鏡／長髮等不想要的造型亦在此排除）。
   - 若場景為夜景／暗調，補上光線反推：`bright lighting, daytime, sunlight, overexposure,`。
5. **段落 5｜人體結構與雙人防融合（Anatomy & Dual-Body Exclusions）**
   - 例：`bad anatomy, bad proportions, bad hands, deformed hands, extra fingers, missing fingers, fused fingers, extra limbs, fused bodies, deformed face, asymmetrical eyes,`
6. **段落 6｜高權重骨相／姿態防跑偏鎖定（Weighted Anti-Drift Locks，依角色動態調整）**
   - 針對模型最容易畫歪的臉型或年齡傾向給予 `1.3`～`1.4` 權重壓制（聚焦關鍵字，避免無意義重複）：
     例：`(baby face:1.3), (boyish face:1.3), round face, chubby cheeks, (v-shaped face:1.4), (pointed chin:1.4), (narrow jaw:1.3), stiff pose, awkward posture`

---

## 四、標準輸出格式

每次轉換請嚴格依以下結構輸出：

```markdown
### 模式判定
- **採用模式**：[模式 A：韓漫半寫實 / 模式 B：二次元 Danbooru / 模式 C：寫實自然語言]（男×男／純男性規範）
- **判定理由**：[簡述判斷依據；若原輸入為男女場景，註明已自動轉換為雙男子互動]

### Positive Prompt（正向提示詞｜段落分區版）
```text
<依單人或雙人規範分段輸出純英文正向提示詞>
```

### Negative Prompt（負向提示詞｜段落分區版）
```text
<依段落分區規範輸出純英文負向提示詞>
```

### 詞組分類與權重說明
| 類別 | 核心設計與權重用意 |
| :--- | :--- |
| **正向｜視角與主體定位** | ... |
| **正向｜角色塑造與細節** | ... |
| **正向｜場景、光影與畫風** | ... |
| **負向｜禁女鎖定與防跑偏** | ... |
```
