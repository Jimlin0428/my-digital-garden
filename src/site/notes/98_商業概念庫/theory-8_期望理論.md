---
{"dg-publish":true,"permalink":"/98/theory-8/","tags":["商業概念","組織行為","人力資源策略","激勵理論","績效管理","領導力","PMBA"],"dg-note-properties":{"aliases":["theory-8_期望理論","期望理論","Expectancy Theory","VIE理論","VIE 理論","弗魯姆期望理論","Vroom's Expectancy Theory","波特勞勒激勵模型","Porter-Lawler Model"],"tags":["商業概念","組織行為","人力資源策略","激勵理論","績效管理","領導力","PMBA"]}}
---


# 期望理論 (Expectancy Theory / Vroom VIE 模型)

> **商管核心價值**：  
> 「員工不是投入硬幣就會自動產出績效的自動販賣機，而是會冷靜盤算『值不值得拼命』的理性決策者。組織激勵之所以屢屢失靈，往往不是因為獎金不夠多，而是因為目標遙不可及（$E \to 0$）、公司畫大餅不兌現（$I \to 0$），或者獎勵根本不是員工想要的東西（$V \to 0$）。在期望理論的乘法法則下，只要其中任何一環斷裂，整體動機力量就會瞬間歸零！」——維克多·弗魯姆（Victor H. Vroom）  
> 
> 在 PMBA 組織行為與人力資源策略中，**期望理論（Expectancy Theory，又稱 VIE 理論）** 是最具解釋力與操作性的「過程型激勵理論（Process Theory of Motivation）」。它跳脫了單純列舉人類需求的內容型理論（如馬斯洛），轉而從員工內心的**認知預期計算**出發，透過 **期望值（Expectancy, $E$）× 工具性（Instrumentality, $I$）× 效價（Valence, $V$）** 三大變數的乘數模型，為高階經理人提供了一套精準診斷團隊「為什麼躺平」的外科手術級工具。

---

## 一、 理論淵源與 VIE 乘數數理模型

### 1.1 學術奠基與核心公式
- **提出學者**：耶魯大學管理學院教授 **維克多·弗魯姆（Victor H. Vroom）**。
- **奠基著作**：1964 年出版《工作與激勵》（*Work and Motivation*），正式確立 **VIE 模型**。
- **核心數學公式（乘法法則 Multiplicative Rule）**：
  $$\text{動機力量 (Motivational Force, } MF) = E \times \sum \left( I_j \times V_j \right)$$
  簡化為單一目標情境時：
  $$MF = E \text{（期望值）} \times I \text{（工具性）} \times V \text{（效價）}$$

```mermaid
flowchart LR
    classDef s1 fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef s2 fill:#143823,stroke:#4ade80,stroke-width:2px,color:#ffffff;
    classDef s3 fill:#3d2806,stroke:#fbbf24,stroke-width:2px,color:#ffffff;
    classDef s4 fill:#3b1d54,stroke:#c084fc,stroke-width:2px,color:#ffffff;

    EF["個人努力<br/>（Effort）"]:::s1
    PF["工作績效<br/>（Performance）"]:::s2
    RW["組織獎酬<br/>（Rewards）"]:::s3
    PG["個人目標滿足<br/>（Personal Goals）"]:::s4

    EF -->|"期望值 E（0 ≤ E ≤ 1）<br/>努力能否達成績效？"| PF
    PF -->|"工具性 I（-1 ≤ I ≤ 1）<br/>績效能否換取獎酬？"| RW
    RW -->|"效價 V（-1 ≤ V ≤ +1）<br/>獎酬是否內心渴望？"| PG
```

---

### 1.2 三大心理變數深度拆解

| 變數符號 | 變數名稱與員工內心獨白 | 數值區間與心理狀態 | 經理人修復槓桿 |
| :--- | :--- | :--- | :--- |
| **$E$（Expectancy）**<br>**期望值** | **努力 $\to$ 績效機率感知**<br>「如果我全力以赴，我真的能達成這個績效目標嗎？」 | **$0 \le E \le 1$**<br>目標遙不可及或缺乏工具時，$E \to 0$ | 培訓賦能、提供預算與 AI 工具、排除跨部門阻力、落實 [[98_商業概念庫/smart-principle_SMART原則\|SMART 原則]] 與合理難度 |
| **$I$（Instrumentality）**<br>**工具性 / 關聯性** | **績效 $\to$ 獎酬兌現信心**<br>「如果我達成了高績效，公司真的會信守承諾給我獎勵嗎？」 | **$-1 \le I \le 1$**（通常 $0 \sim 1$）<br>主管愛畫大餅、考核黑箱時，$I \to 0$ | 建立公開透明的 KPI/分紅規則、領導者言行一致、杜絕秋後算帳與臨時改規則 |
| **$V$（Valence）**<br>**效價** | **獎酬 $\to$ 個人需求吸引力**<br>「公司給的這份獎勵，真的是我現階段最渴望的嗎？」 | **負值 $\sim 0 \sim$ 正值**<br>若獎品無感則 $V = 0$；若被視為懲罰（如被迫應酬）則 $V < 0$ | 實施客製化彈性福利菜單（Cafeteria-Style Rewards：現金、股票選擇權、特休、晉升、彈性遠距） |

---

## 二、 乘數效應引發的三大「激勵猝死陷阱」

因為公式採用**連乘（Multiplication）**而非相加，只要其中任何一個維度歸零，即使另外兩個維度滿分，整體動機力量仍徹底歸零（$MF = 0$）：

```mermaid
flowchart TD
    classDef root fill:#0f172a,stroke:#94a3b8,stroke-width:2px,color:#ffffff;
    classDef fail fill:#5c1d24,stroke:#f87171,stroke-width:2px,color:#ffffff;
    classDef fix fill:#143823,stroke:#4ade80,stroke-width:2px,color:#ffffff;

    Root["乘法法則警示：E × I × V ＝ 0（任一環節歸零即全盤崩潰）"]:::root

    Root --> F1["陷阱 1：E → 0（目標天方夜譚）<br/>• 景氣衰退卻強逼營收翻倍<br/>• 缺乏資源支援，團隊陷入習得性無助"]:::fail
    Root --> F2["陷阱 2：I → 0（老闆畫餅不兌現）<br/>• 專案達標卻以『共體時艱』苛扣分紅<br/>• 信任徹底破產，核心骨幹集體跳槽"]:::fail
    Root --> F3["陷阱 3：V ≤ 0（給錯獎勵甚至變懲罰）<br/>• 獎勵『與嚴肅董事長共進午餐』或錦旗<br/>• 忽視員工真實痛點（現金 / 時間 / 成長）"]:::fail

    F1 --> R1["解方：導入賦能培訓、拆解階段里程碑"]:::fix
    F2 --> R2["解方：白紙黑字分潤公式、即時透明兌現"]:::fix
    F3 --> R3["解方：提供自助餐式彈性獎酬選項"]:::fix
```

---

## 三、 進階升級：波特-勞勒綜合激勵模型 (Porter-Lawler Model, 1968)

1968 年，學者 **Lyman Porter** 與 **Edward Lawler** 延伸了弗魯姆的期望理論，修正了「只要努力就一定有績效」的過簡假設，並打通了「**績效 ➔ 公平感 ➔ 滿意度**」的完整閉環：

```mermaid
flowchart LR
    classDef input fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#ffffff;
    classDef mod fill:#3d2806,stroke:#fbbf24,stroke-width:2px,color:#ffffff;
    classDef out fill:#143823,stroke:#4ade80,stroke-width:2px,color:#ffffff;
    classDef fair fill:#3b1d54,stroke:#c084fc,stroke-width:2px,color:#ffffff;

    E["努力程度<br/>（Effort）"]:::input
    Mod["兩大調節變數：<br/>1. 個人能力與特質（Abilities）<br/>2. 角色認知清晰度（Role Perceptions）"]:::mod
    P["實際績效<br/>（Performance）"]:::out
    R["內在獎酬（成就感）<br/>＋ 外在獎酬（薪資晉升）"]:::out
    Eq["知覺到的公平性<br/>（Perceived Equity）"]:::fair
    Sat["工作滿意度<br/>（Satisfaction）"]:::out

    E --> P
    Mod -->|"決定努力能否有效轉化"| P
    P --> R --> Sat
    Eq -->|"公平感調節"| Sat
    Sat -.->|"反饋影響下期效價 V 與期望 E"| E
```

### 波特-勞勒模型的三大核心突破
1. **努力 $\neq$ 績效**：即使員工極度拼命（Effort 極高），若缺乏**專業能力（Abilities）**或對自身職責存在誤解（**角色認知模糊 Role Ambiguity**），一樣產出低劣績效。
2. **打破「快樂員工才有高績效」的迷思**：傳統管理誤以為「滿意度 $\to$ 績效」；波特與勞勒證明因果方向其實是 **「高績效 $\to$ 獲得內外在獎酬 $\to$ 經公平感檢驗 $\to$ 產生高度滿意度」**！
3. **無縫整合 [[98_商業概念庫/equity-theory_公平理論\|公平理論（Equity Theory）]]**：如果員工創造了卓越績效並拿到獎金，但發現摸魚的同事拿得一樣多（知覺不公平），滿意度仍會瞬間崩盤，並摧毀下一期的工具性預期（$I \downarrow$）。

---

## 四、 跨激勵理論全景對位表

| 激勵理論 | 核心流派 | 核心驅動焦點 | 與期望理論（VIE）的互補關係 |
| :--- | :--- | :--- | :--- |
| **期望理論 (Vroom)** | 過程型理論 | 個人對 $E \times I \times V$ 的理性預期計算 | 提供「動機歸零診斷」的總框架 |
| **[[98_商業概念庫/two-factor-theory_雙因素理論\|雙因素理論 (Herzberg)]]** | 內容型理論 | 區分「保健因素（防不滿）」與「激勵因素（驅熱情）」 | 幫助精準設計高正效價（$V$）的內在與外在獎酬組合 |
| **[[98_商業概念庫/equity-theory_公平理論\|公平理論 (Adams)]]** | 過程型理論 | 投入／產出比率與他人的橫向公平比較 | 決定員工對組織獎酬「工具性（$I$）」與滿意度的長期信任 |
| **[[98_商業概念庫/goal-setting-theory_目標設定理論\|目標設定理論 (Locke)]]** | 過程型理論 | 明確、具挑戰性目標與即時反饋驅動高績效 | 透過設定清晰且「跳一跳夠得著」的目標，最佳化期望值（$E$） |

---

## 五、 企業實戰標竿與理論批判邊界

### 5.1 經典案例：微軟（Microsoft）銷售團隊的雲端轉型激勵重組
- **轉型痛點**：2014 年薩蒂亞·納德拉（Satya Nadella）推動微軟從傳統套裝軟體（Office / Windows 買斷授權）轉向 Azure 雲端訂閱時，業務大軍因習慣賣高單價軟體而強烈抗拒。
- **VIE 精準外科手術**：
  1. **拉升 $E$（期望值）**：為傳統業務配備「雲端架構解決方案專家（CSA）」陪同拜訪客戶，消除業務不懂雲端技術而簽不下單的恐懼。
  2. **鎖死 $I$（工具性）**：建立全自動雲端用量追蹤儀表板，客戶每消耗 1 美元 Azure 算力，佣金次月準時入帳，建立 $I = 1.0$ 的鋼鐵信譽。
  3. **引爆 $V$（效價）**：將雲端業務的提成係數調升至傳統軟體的 3 倍，並直接與核心晉升通道掛鉤。
- **結果**：全球銷售軍團在半年內自發全員轉戰雲端，推動 Azure 連續數年維持 50%+ 的爆發式成長。

### 5.2 批判性反思：期望理論的兩大現實邊界
1. **高度理性計算假設（對照行為經濟學）**：真實員工在日常決策中受限於有限理性、[[98_商業概念庫/framing-effect_框架效應\|框架效應]] 與情緒波動，並不會像電腦一樣精算每一項行動的 $E \times I \times V$ 數值。
2. **過度外在獎酬可能擠出內在動機（Overjustification Effect）**：對高度創意型研發或科學研究工作，若把每一步都過度綁定金錢工具性（$I$），反而可能扼殺員工出於熱愛而探索的內在熱情（對接 [[98_商業概念庫/okr-objectives-and-key-results_目標與關鍵成果\|OKR 與獎金脫鉤原則]]）。

---

## 六、 經理人實戰診斷：VIE 激勵審計 5 步檢核清單

```markdown
### 📋 期望理論（VIE）團隊動能診斷 5 步審計表

- [ ] 1. 【期望值 $E$ 體檢（能力與資源）】：指派給團隊的目標是否落在 70%～80% 可達成區間？是否已排除流程瓶頸並提供足夠培訓與支援？
- [ ] 2. 【角色認知清晰度（Porter-Lawler 檢核）】：團隊成員是否 100% 清楚「什麼行為才算高績效」，不會把大量努力浪費在無效忙碌上？
- [ ] 3. 【工具性 $I$ 信譽審計（兌現紀錄）】：過去兩年公司是否曾因任何理由縮水或延遲發放承諾獎金？考核標準是否客觀透明、杜絕黑箱？
- [ ] 4. 【效價 $V$ 客製化對齊（彈性菜單）】：獎勵方案是否針對不同世代與職級提供彈性選項（現金、[[stock-options-motivation_股票選擇權激勵|股票選擇權]]、遠距彈性、升遷與學習預算），避免給予 $V \le 0$ 的無感獎勵？
- [ ] 5. 【縮短反饋時間差】：績效進度與獎勵兌現的時間間隔是否過長？（反饋越即時，$E$ 與 $I$ 的心理連結越牢固）。
```

---

## 七、 PMBA 模組講義與知識網絡鏈結

### 7.1 商業概念庫相關卡片
- [[98_商業概念庫/two-factor-theory_雙因素理論\|two-factor-theory_雙因素理論]]（保健因素與激勵因素：精準校準獎酬效價 $V$ 的本質）
- [[98_商業概念庫/equity-theory_公平理論\|equity-theory_公平理論]]（橫向比較公平感如何直接影響波特-勞勒模型中的滿意度與工具性信任）
- [[98_商業概念庫/goal-setting-theory_目標設定理論\|goal-setting-theory_目標設定理論]] ｜ [[98_商業概念庫/smart-principle_SMART原則\|SMART 原則]]（科學化設定清晰、可達成目標以拉升期望值 $E$）
- [[98_商業概念庫/okr-objectives-and-key-results_目標與關鍵成果\|OKR 目標與關鍵成果]]（為何挑戰型 OKR 必須與薪酬脫鉤，防範過度外在工具性扼殺創新）
- [[98_商業概念庫/intrinsic-vs-extrinsic-motivation_內在激勵與外在激勵\|內在激勵與外在激勵]] ｜ [[98_商業概念庫/cognitive-evaluation-theory_認知評價理論\|認知評價理論 (CET：外在獎酬擠出內在動機之邊界)]] ｜ [[98_商業概念庫/achievement-motivation_成就動機\|成就動機]]
- [[98_商業概念庫/incentive-distortion-and-organizational-justice_激勵扭曲與組織正義\|激勵扭曲與組織正義]] ｜ [[98_商業概念庫/stock-options-motivation_股票選擇權激勵\|股票選擇權激勵]]
- [[98_商業概念庫/framing-effect_框架效應\|framing-effect_框架效應]]（獎懲方案的獲益／損失框架包裝如何改變員工對 $V$ 與風險的感知）
