# BMW CIC Native CarPlay — Wired USB 5V Power-Injection Fix

**[English](#why-this-works-plain-english-summary) | [中文说明 ↓](#中文说明)**

A DIY **external 5V power-injection USB Y-cable** workaround for wired CarPlay disconnects, dropouts, and `io-usb` hangs on **[`wdijahah/bmw-cic-mmi`](https://github.com/wdijahah/bmw-cic-mmi)** caused by the old BMW CIC glovebox USB port's **500 mA** hardware current limit (related: [#25](https://github.com/wdijahah/bmw-cic-mmi/issues/25), [#38](https://github.com/wdijahah/bmw-cic-mmi/issues/38)).

Non-commercial community DIY share. Credit to **`wdijahah/bmw-cic-mmi`** and all contributors for making native CIC CarPlay possible!

## ⚠️⚠️⚠️ HIGH-RISK WARNING & LEGAL DISCLAIMER (READ BEFORE PROCEEDING)

> [!CAUTION]
> **⚠️⚠️⚠️ DO NOT CUT ANY WIRES OR PLUG ANYTHING INTO YOUR BMW UNTIL YOU FINISH ALL STEPS AND PASS THE MANDATORY `0V` MULTIMETER CHECK!**
>
> 1. **Non-Commercial Personal Experiment Only:** This repository strictly documents the author's personal, unpaid DIY experiment performed **solely on one specific test vehicle** (`2010 BMW E93 330i`, CIC `CICC01A`, `iPhone SE 3rd gen`). It is shared strictly for informational discussion only, is **not** professional automotive/electrical repair advice, and has **not** been tested across other vehicles, CIC hardware/firmware revisions, phone models, or cable brands.
> 2. **Severe Risk of Hardware & Electrical Damage:** Modifying USB power wiring carries a **high risk of short circuit, wiring error, and external `+5V` backfeed**—which can **permanently destroy your BMW CIC head unit motherboard**, damage connected phones/chargers, or cause vehicle electrical faults/fire if improperly insulated or handled.
> 3. **Prerequisite Skill & Mandatory Safety Check:** Intended **only** for readers with basic electrical/soldering competence. You **MUST** completely disconnect and insulate the glovebox-side `+5V` (red) wire and pass the **`0V` multimeter verification** before plugging anything into the car. **Skipping any safety check drastically multiplies the risk of permanent damage.**
> 4. **Provided "AS-IS" — 100% At Your Own Risk:** To the fullest extent permitted by applicable law, this guide is provided **"AS IS"** without any express or implied warranty. By reading or attempting any modification herein, you acknowledge these severe risks and agree that **you voluntarily assume 100% of all risks, liabilities, repair costs, and consequences**.

---

## Why This Works (Plain-English Summary)

The old BMW CIC glovebox USB port is strictly limited to **500 mA**. Modern iPhones running CarPlay very easily spike past that limit—causing the port to trip, drop connection, or hang the USB stack until a CIC reboot.

The fix is simple — **separate data from power**:
- **Data (White / Green):** Still goes to the glovebox USB to carry CarPlay data only.
- **Power (Red / +5V):** Cut off completely from the glovebox side and supplied independently by a cigarette lighter charger instead.
- **Ground (Black / GND):** Shared between all three wires so the data signal stays stable.

Now the glovebox port handles **zero power load** from the phone, eliminating disconnects and hangs caused by hitting the 500 mA limit.

---

## Annotated Wiring Overview

![Bilingual Annotated Wiring Diagram](wiring-diagram.png)

### Close-Up Splice Photos

| Full Splice Layout | Data & 3-Way Ground Solder Joints |
| :---: | :---: |
| ![Full Splice Close-Up](01.jpg) | ![Solder Joints Close-Up](02.jpg) |

*(Left black = Extension Female **B**, left white = Power Cable **C**, right black = Extension Male **A** / glovebox side. All 3 taped-off unused ends are visible: **A's red +5V wire** at top-right, and **C's green/white wires** at bottom-left. Photos show the splice exposed for demonstration only — wrap everything securely with heat-shrink/tape after testing!)*

---

## Materials & Recommended Tools

### Cables
1. **1× USB-A male-to-female extension cable** (pick any well-made data extension cable — modifying an extension preserves your actual phone cable so you can swap cables freely).
2. **1× spare USB-A charging cable** (keep the USB-A male plug for the cigarette lighter charger; cut off the phone end).
3. **1× known-good phone data cable:**
   - **Lightning (tested):** MFi-certified data cable recommended (tested with an `iPhone SE 3rd gen`).
   - **USB-C (NOT personally tested):** I only personally tested Lightning. Per Apple's MFi program rules, standard USB-C cables are not part of MFi — **as long as you buy a proper CarPlay-capable charge + data sync cable (avoid cheap charge-only cables), it should very likely work as well**, though I haven't personally verified a USB-C iPhone on this setup yet.

### Tools & Consumables
- **Small precision wire stripper** (supports thin USB wires, roughly **24–30 AWG**) — **strongly recommended!** USB internal wires are very thin and there are many ends to strip; doing it with scissors/teeth is frustrating and easily snaps the copper strands.
- **Low-temp solder seal heat-shrink tubes** (very beginner-friendly) or a soldering iron + heat-shrink tubing.
- **Automotive cloth / high-temp acetate tape** (regular PVC electrical tape peels in hot cars).
- **Multimeter** (required for the 0V safety check).

---

## Step-by-Step Wiring Guide (Follow by Wire Color)

### Step 1: Cut & Strip (You will end up with 3 cable ends)
1. Cut the **USB-A male-to-female extension cable** in two at whichever spot is most convenient for your car routing.
2. Cut the **phone-side plug** off the spare **USB-A charging cable**, keeping only the **USB-A male plug** (the end that goes into the cigarette lighter charger).
3. You now have **3 bare cable ends** to work with:
   - **End A — Extension Male** (plugs into the BMW glovebox USB)
   - **End B — Extension Female** (plugs into your phone's CarPlay data cable)
   - **End C — Power Cable** (plugs into your cigarette lighter USB charger)
4. Strip back the outer jacket on all 3 ends, fold back/trim the foil and braided shield out of the way, and use your **precision wire stripper** to expose the thin inner wires inside each cable. Inside a standard USB 2.0 cable you will typically see **4 colors**: **White (D-)**, **Green (D+)**, **Red (+5V)**, and **Black (GND)**.
   - *Note: A very small number of cheap/non-standard cables may use different or even mislabeled wire colors. You don't need any extra steps here — just wire by color normally, and **Step 5's mandatory 0V test will catch it automatically!***

### Step 2: Connect the Wires (By Color!)
Only make these **4 connections**:

1. **⚪ White Wire (Data -):**
   Connect **Extension Male (A) White** ↔ **Extension Female (B) White**.
2. **🟢 Green Wire (Data +):**
   Connect **Extension Male (A) Green** ↔ **Extension Female (B) Green**.
3. **🔴 Red Wire (+5V Power):**
   Connect **Extension Female (B) Red** ↔ **Power Cable (C) Red**.
   *(Leave Extension Male's red wire alone for Step 3!)*
4. **⚫ Black Wire (Ground):**
   Twist/join **all 3 black wires together**: **Extension Male (A) Black** + **Extension Female (B) Black** + **Power Cable (C) Black**.

### Step 3: Insulate the Leftover Wires (DO NOT Connect These!)
After Step 2, you will have **up to 3 leftover wires** sticking out — **none of them connect to anything**:

1. **⚠️ Extension Male (A) — RED wire (+5V):**
   Wrap and insulate it completely by itself (heat-shrink or tape).
2. **Power Cable (C) — WHITE wire** *(if your power cable has one)*:
   Trim short and wrap/insulate it dead. Do **NOT** connect it to anything.
3. **Power Cable (C) — GREEN wire** *(if your power cable has one)*:
   Trim short and wrap/insulate it dead. Do **NOT** connect it to anything.

### Step 4: Double-Check Every End
Count the wires on each end to make sure nothing got mixed up:
- **Extension Male (A) — Glovebox side:** White, Green, and Black are connected; **only Red is alone and sealed shut**.
- **Extension Female (B) — Phone side:** White & Green go to Male (A); Red goes to Power (C); Black joins the 3-way ground.
- **Power Cable (C) — Car charger side:** Red goes to Female (B); Black joins the 3-way ground; White & Green (if present) are cut off and sealed shut.

---

### ⚠️⚠️⚠️ CRITICAL SAFETY WARNING (CHECK THIS 3 TIMES BEFORE PLUGGING INTO YOUR CAR!)

> [!CAUTION]
> **⚠️⚠️⚠️ STOP AND VERIFY ALL 3 ITEMS BELOW BEFORE TOUCHING YOUR BMW!**
>
> 1. **THE RED (+5V) WIRE ON EXTENSION MALE (A)** (the plug going into the BMW glovebox USB) **MUST BE COMPLETELY DISCONNECTED** from everything else!
> 2. **INSULATE THAT CUT RED WIRE BY ITSELF** so it can 100% never touch any other wire, foil, or metal shield braid (especially under car vibration!).
> 3. **DO NOT SKIP THE 0V MULTIMETER CHECK BELOW** — sending external 5V backwards into the glovebox USB port risks permanently frying your CIC motherboard!

---

### ⚠️ Step 5: MANDATORY Multimeter Safety Test & Wrap Up (DO NOT SKIP!)

> **⚠️ Why this check is mandatory (even if your wire colors looked completely normal):**
> Rare cheap/non-standard USB cables can have **swapped or mislabeled internal wire colors**. As long as **Extension Female (B)** outputs ~5V and **all 4 contacts on Extension Male (A)** read **`0V`**, you eliminate the risk of external 5V backfeeding into and damaging your CIC port!

| Black Probe (GND): Socket Rim / Charger Metal *(red arrows)* | Red Probe: Sweep All 4 Contacts (`0V`) *(red arrows)* |
| :---: | :---: |
| ![Cigarette Lighter Ground Points](04.png) | ![USB-A Male 4 Contacts](03.png) |

1. **Set your multimeter to `DC Voltage` (`V⎓`, e.g., `20V` range).**
   - *❌ Do **NOT** use continuity / buzzer mode for a powered test!*
2. **Power up Power Cable (C) only** (leave A and B unplugged from the car and phone).
   - **Where to put the Black probe (GND):**
     - **Testing in the car (car charger plugged into 12V socket with IGN on):** Touch either metal surface shown by the arrows in `04.png` — the **exposed metal barrel of the charger** or the **outer silver metal rim of the cigarette lighter socket** *(do **NOT** poke the bottom center **+12V** pin!)*. If your charger is fully flush with no metal exposed, use a second empty 12V socket's inner metal wall, an unpainted chassis bolt, or the cable's own **GND (Pin 4 / black wire)**.
     - **Testing at home (5V wall USB charger):** A wall charger is isolated from car ground — use the cable's own **black wire / GND (Pin 4)** instead.
3. **Check 1 — Verify Extension Female (B) HAS power (`~4.7V–5.2V`):**
   - Touch the **Red probe** to the `+5V` contact inside **Extension Female (B)**.
   - Confirm you read **`~4.7V–5.2V`**! This proves **all 4 things at once**: the charger is plugged in and powered on, your black probe is on real ground, your multimeter/range is set correctly, and C → B `+5V` is connected.
   - *(If it reads `0V`, fix your ground contact, charger seating, or ignition/power first before moving on!)*
4. **Check 2 — Verify ALL 4 contacts on Extension Male (A) read `0V`:**
   - Keep the Black probe on GND and touch the **Red probe** to **each of the 4 gold contacts** shown in `03.png` inside **Extension Male (A)** one by one.
   - **✅ ALL 4 contacts read `0V` (or `< 0.1V`):** Safe! Zero external power can backfeed into your CIC glovebox USB port.
   - **❌ ANY contact reads `> 0.5V` (e.g., `1V–5V`):** **STOP — DO NOT plug into your car!** Something is miswired, shorted by a stray copper strand, or you have a bad cable with mislabeled/swapped wire colors. Recheck your splice or replace the cable.
5. Only after passing both checks, dress/trim any stray foil and copper shield strands so they cannot pierce the tape, ensure every solder joint and the cut red wire are safely insulated, wrap the entire splice tightly with automotive cloth/high-temp tape for strain relief, and plug into the car!

---

## Test Environment

- **Vehicle:** 2010 BMW E93 330i (N52N)
- **CIC Software:** `CICC01A`
- **Plugin Build:** `2026.12.19-pr3`
- **Phone:** iPhone SE (3rd gen, **Lightning**), `iOS 27.4` (beta)
- **External Power:** Cigarette lighter USB car charger *(exact output rating unknown; a 5V power bank should work in theory, though untested)*

## Road Test Results

- **Stability:** 20–30 min IGN on (engine off) → 10 min idle → ~1 hour road test. **Zero disconnects, zero audio stutters, zero static/noise** (even revving to 6,000 RPM).
- **Engine Cranking:** No disconnect and no audio glitch during cranking.
- **Latency & Audio:** Crisp lossless audio, practically zero input/track-skip latency (much snappier than ~1s wireless lag).
- **Connect Time:** ~3–5 seconds after plugging in the phone.
- **Hot-Plugging:**
  - Repeatedly unplugging/replugging the **phone end** reconnects cleanly every time — never kills the USB port, **no CIC reboot needed**.
  - Unplugging the **external power end** disconnects CarPlay cleanly (recovers when plugged back in).
  - Unplugging the **glovebox end** makes the iPhone show "not charging" (expected, since D+/D- is floating with no handshake).
- **PDC / Popups:** Reverse PDC pops up full-screen properly and returns to CarPlay cleanly afterward.
- **Charging Rate:** Gained **~2% over 1.5 hours** (essentially maintaining battery level), because `2026.12.19-pr3` still caps `iAP2` charging negotiation at **500 mA** (#38).

### Same-Car A/B Comparison vs. Stock Cable (Latest `12.19` Build, Dec 31, 2026)

Even on the latest `12.19` build (which already caps `iAP2` charging at 500 mA in software), a stock cable still trips the glovebox USB port in back-to-back testing on the same car:

- **Stock cable (IGN on, engine off):** Disconnected after **~4 minutes**. *(Note: Once the CIC trips and cuts off the USB port, plugging in the DIY cable right away will **not** revive it until the CIC is rebooted.)*
- **Stock cable (engine idling):** Disconnected after **~2 minutes** → rebooted CIC → reconnected with stock cable → dropped again after only **~5 seconds**.
- **DIY 5V power-injection cable (same idling conditions, after a clean CIC reboot):** Connected cleanly and stayed **100% stable with zero disconnects**.

> **Important Tip:** Always start with the DIY cable on a fresh CIC boot (or reboot the CIC once if a stock cable already tripped the USB port).

## ⚠️⚠️⚠️ Disclaimer & Limitation of Liability

> [!CAUTION]
> **⚠️⚠️⚠️ READ CAREFULLY BEFORE ATTEMPTING — 100% AT YOUR OWN RISK!**
>
> 1. **Personal Log Only:** All instructions, wiring diagrams, and test results reflect only the author's personal experience on a single specific vehicle (`2010 E93 330i`). Different BMW models, production years, CIC hardware/firmware revisions, and third-party USB cables (including non-standard wire colors) may behave differently. This guide specifically addresses disconnects caused by the 500 mA glovebox hardware limit and does not fix unrelated pure-software bugs.
> 2. **No Guarantee & No Endorsement:** The author sells nothing, receives no compensation, and does not endorse or guarantee the quality or wiring accuracy of any third-party cables, chargers, or tools.
> 3. **Limitation of Liability:** Provided strictly **"AS IS"** without warranty of any kind. To the maximum extent permitted by applicable law, **the author shall not be liable for any direct, indirect, incidental, or consequential damages, property loss (including fried CIC head units, damaged vehicles, phones, or chargers), or repair costs** arising from the use, misuse, misunderstanding, or inability to follow any information in this repository. If you do not accept full responsibility for your own actions, **do not attempt this DIY modification** and consult a qualified automotive technician.

---

---

# 中文说明

**[English ↑](#why-this-works-plain-english-summary) | [中文说明](#中文说明)**

针对开源项目 **[`wdijahah/bmw-cic-mmi`](https://github.com/wdijahah/bmw-cic-mmi)** 有线 CarPlay 容易断连、甚至把主机 USB 驱动搞挂死（需重启主机）的问题（关联：[#25](https://github.com/wdijahah/bmw-cic-mmi/issues/25)、[#38](https://github.com/wdijahah/bmw-cic-mmi/issues/38)），分享一个自己动手制作并已完成实测的 **DIY 外接 5V 独立供电 USB 转接线方案**。

纯非商业技术分享。感谢 `wdijahah/bmw-cic-mmi` 作者及社区贡献者带来的原生 CIC CarPlay！

## ⚠️⚠️⚠️ 重要风险警示与法律免责声明（继续阅读或动手前必看！！）

> [!CAUTION]
> **⚠️⚠️⚠️ 未完成全部分线绝缘与万用表 `0V` 检测前，严禁将改好的线插进宝马车内！！**
>
> 1. **纯个人非商业实验记录：** 本教程仅记录作者本人对其**名下特定一台测试车辆**（`2010 款宝马 E93 330i`，CIC 软件 `CICC01A`，`iPhone SE 3`）所做的无偿个人 DIY 实验过程与实测结果，**仅限技术交流与参考，不构成任何专业汽车维修指导、改装建议或官方方案**。本人**未在其他任何车型、年份、CIC 主机硬件批次、手机型号或第三方线材上做过普遍性测试**。
> 2. **极高风险警示（务必谨慎）：** 自行剪线、改线涉及车载供电回路，操作风险极大。一旦出现**线色错标、接错线、绝缘不良导致车内颠簸短路、或未彻底切断手套箱端红线（+5V）**，外部 5V 电压倒灌极易**瞬间永久烧毁你的宝马 CIC 主机主板**，并存在损坏手机、车充甚至引发车载电路故障的安全隐患。
> 3. **操作前提与不可省略的安全步骤：** 本方案仅适合具备基本动手能力与基础电工安全常识的车主参考。**上车前必须严格完成“公头红线单独剪断绝缘”及“万用表全触点 `0V` 实测”**；任何跳过检测步骤、凭猜测接线或使用非标劣质线材的行为，均属于极高危操作。
> 4. **风险自担（按现状提供）：** 本人不对任何第三方线材/工具的质量或适用性作任何担保。**你选择参考、模仿或实施本教程任何步骤，即代表你已完全知晓上述巨大风险，并自愿自行承担由此产生的一切车辆损坏、财产损失及人身安全责任。**

---

## 为什么要这样做？（核心原理一句话看懂）

宝马老款手套箱 USB 口有严格的 **500mA 限流保护**，而现在的 iPhone 跑 CarPlay 时，耗电很容易冲破 500mA，一超限手套箱 USB 口就会保护断开、甚至把主机 USB 驱动搞挂死（只能重启主机）。

**做法很简单——“数据走原车，供电找外援”：**
- **数据线（白、绿）：** 继续插在手套箱 USB 里，老老实实只传 CarPlay 信号；
- **电源线（红）：** 从手套箱端彻底切断，改由点烟器车充单独供电；
- **地线（黑）：** 三根连在一起（信号需要共地才能稳定通讯）。

这样一来，手套箱 USB 口**完全不用再给手机扛供电压力**，从根源上杜绝因为 500mA 限流超载导致的断连和卡死。

---

## 接线全景图

![双语标注接线全景图](wiring-diagram.png)

### 接线细节特写

| 完整分线特写 | 信号线与三根共地焊点特写 |
| :---: | :---: |
| ![完整分线特写](01.jpg) | ![焊点特写](02.jpg) |

*（左侧黑线 = 延长线母头 **B**，左侧白线 = 外接供电线 **C**，右侧黑线 = 延长线公头 **A** / 手套箱端。图中 3 处黑胶带封死的线头清晰可见：右上角为 **A 的红线 +5V**，左下角为 **C 的绿/白线**。裸露状态仅用于演示，装车前务必做好完整绝缘并缠好胶带！）*

---

## 材料清单与推荐工具

### 线材
1. **USB-A 公对母延长线 × 1**（选做工扎实的正规带数据延长线即可；改延长线而不是剪手机线，以后换手机线直接插拔）。
2. **闲置 USB-A 充电线 × 1**（保留插点烟器车充的 USB 大公头，剪掉手机端；不传信号，普通充电线即可）。
3. **靠谱的手机数据线 × 1：**
   - **老款 Lightning 口（本人已实测）：** 建议买 **MFi 认证**的数据线（本人用 iPhone SE 3 实测）。
   - **新款 USB-C 口（本人未实测）：** 本人只亲测了老款 Lightning 口，没亲自测过 USB-C 机型。按苹果官方规则，USB-C 线本身不属于 MFi 认证计划——**只要买对支持 CarPlay / 数据传输的正规线（别买到纯充电的劣质线），大概率同样可以用**，请自行确认。

### 工具与辅材
- **小型细线剥线钳**（支持细线，约 **24–30 AWG**）—— **强烈建议备一把！** USB 里面那 4 根线非常细，而且要剥的线头比较多，没有小剥线钳硬剥会特别难受、非常容易把铜丝扯断或失败。
- **低温焊锡热缩管**（新手友好，热风枪/打火机一吹就焊好）或电烙铁 + 热缩管。
- **汽车绒布胶带 / 高温醋酸胶带**（普通 PVC 电工胶带夏天车内高温容易脱胶）。
- **万用表**（上车前 0V 安全检测必备）。

---

## 保姆级接线步骤（按颜色一根根接，不会错！）

### 第一步：剪线并剥开（一共得到 3 根线头）
1. 把 **USB 公对母延长线**从你觉得方便走线的任意位置**剪成两半**（位置自己定，无所谓）。
2. 把另一根**闲置充电线**插手机的那一端**剪掉扔掉**，只保留插点烟器车充的 **USB 大公头**。
3. 现在你手里一共只有 **3 根线头**：
   - **A：延长线公头**（以后插宝马手套箱 USB）
   - **B：延长线母头**（以后接你自己的手机数据线）
   - **C：外接供电线**（以后插点烟器车充 USB）
4. 把这 3 根线头的外皮剥开，拨开或修剪好里面的铝箔/屏蔽网，再用**小剥线钳**把里面的细线皮剥掉露出铜丝。正常标准 USB 2.0 线里面一般有 **4 根不同颜色的线**：**白色（D-）、绿色（D+）、红色（+5V）、黑色（GND）**。
   - *说明：极少数廉价或杂牌非标线可能颜色不同、甚至乱标颜色。**这一步不用做任何额外操作**，正常按颜色接完就行，**第五步的 0V 检测会自动把这种线拦下来！***

### 第二步：先把要接的线接起来（按颜色看！）
一共只需要接下面 **4 组**：

1. **⚪ 白线（信号 -）：**
   **延长线公头（A）白线** ↔ **延长线母头（B）白线** 相接。
2. **🟢 绿线（信号 +）：**
   **延长线公头（A）绿线** ↔ **延长线母头（B）绿线** 相接。
3. **🔴 红线（+5V 供电）：**
   **延长线母头（B）红线** ↔ **供电线（C）红线** 相接。
   *（注意：延长线公头 A 的红线先别管，留到第三步单独包死！）*
4. **⚫ 黑线（地线）：**
   把 **3 根黑线全部拧在一起**：**延长线公头（A）黑线** + **延长线母头（B）黑线** + **供电线（C）黑线**。

### 第三步：把剩下的线全部绝缘包死（谁也不接！）
第二步接完后，你会发现还有**最多 3 根多余的线头**，把它们**全部单独做绝缘处理，绝对不接入电路**：

1. **⚠️ 延长线公头（A）的红线（+5V）：**
   务必单独用热缩管/绝缘胶带严严实实包死！
2. **供电线（C）的白线** *（如果这根供电线有的话）*：
   剪短，单独用胶带/热缩管包死，绝对不接。
3. **供电线（C）的绿线** *（如果这根供电线有的话）*：
   剪短，单独用胶带/热缩管包死，绝对不接。

### 第四步：接完核对一遍（防接反）
- **延长线公头（A，手套箱端）出来 4 根线：** 白、绿、黑都接出去了，**只有红线孤零零单独包死**。
- **延长线母头（B，手机端）出来 4 根线：** 白、绿接回公头（A）；红线接向供电线（C）；黑线和另外两根拧在一起。
- **供电线（C，车充端）出来 4 根线：** 红线接向母头（B）；黑线拧在一起；白、绿线（如有）已经剪短包死。

---

### ⚠️⚠️⚠️ 最重要安全警告（接完线、上车前务必看三遍！！）

> [!CAUTION]
> **⚠️⚠️⚠️ 插车前最后核对，三条缺一不可！！**
>
> 1. **延长线公头（A，直接插手套箱 USB 的那一端）里面的红线（+5V），必须彻底断开，绝对不要接任何东西！**
> 2. **这根剪断的公头红线必须单独严实包裹绝缘，确保百分百不会碰到其他任何线、铝箔或金属屏蔽网！**（车内震动大，碰了就是短路）
> 3. **下面第 5 步的万用表 0V 检测绝对不能省！** 一旦外接 5V 倒灌进手套箱 USB 口，极大概率烧坏 CIC 主板！

---

### ⚠️ 第五步：上车前必做万用表两步实测 & 整体包裹（绝对不能省！！）

> **⚠️ 为什么要死守这一步（哪怕线色看起来完全正常）？**
> 极少数劣质/杂牌非标线材存在**乱标线色**的情况。前面不需要多做什么复杂排查，只要严守下面**“先测母头 B 有 ~5V，再测公头 A 全部 4 个触点全为 0V”**，就能彻底杜绝外接 5V 倒灌损伤 CIC 主板的风险——接错线、毛刺搭线、乱标色假线全都能在这一步一网打尽！

| 黑表笔（负极）搭点：箭头所指两处金属任选其一 | 红表笔逐一扫测公头 A 全部 4 个触点（全为 `0V`） |
| :---: | :---: |
| ![点烟器负极搭点](04.png) | ![USB-A公头4个触点](03.png) |

1. **把万用表拧到 `直流电压档`（`V⎓`，例如 `20V` 档）。**
   - *❌ **严禁**拧到通断档/蜂鸣档测带电线路！*
2. **先只给供电线（C）通电**（A 和 B 先悬空，不要插车也不要插手机）。
   - **黑表笔（负极）搭哪里？**
     - **在车里测（车充插在点烟器并通电）：** 轻轻搭在 `04.png` 红箭头所指的任意一处金属上——**车充露出来的金属筒身**，或**点烟器插座外圈露出的银色金属环**（注意：千万别捅到洞底中间的 **+12V 正极**！）。如果你的车充是全隐形的、没有露出金属，可改搭旁边另一个空点烟器口侧壁、车内未喷漆金属螺丝，或线材本身的 **黑线 / GND（Pin 4）**。
     - **在家里测（用 220V 手机充电头）：** 充电头与车身地隔离，必须搭线材本身的 **黑线 / GND（Pin 4）**。
3. **第 1 测 —— 确认延长线母头（B）有电（约 `4.7V–5.2V`）：**
   - **红表笔**轻触 **延长线母头（B）** 内的 `+5V` 触点。
   - 确认读数为 **`~4.7V–5.2V`**！这一步同时证明了 **4 件事**：车充已插到底且通电、黑表笔搭在真负极上、万用表及挡位全对、C→B 的供电线接好了。
   - *（如果显示 `0V`，先检查点烟器是否通电/插紧、黑表笔是否搭牢，不要直接跳过这一步！）*
4. **第 2 测 —— 逐一扫测延长线公头（A）全部 4 个触点（必须全为 `0V`）：**
   - 黑表笔保持不动，用 **红表笔** 依次轻点 `03.png` 红箭头所指的 **延长线公头（A）里面的 4 根金属触点（金手指）**。
   - **✅ 4 个触点全部为 `0V`（或 `< 0.1V`）：** 安全过关！彻底杜绝外接 5V 倒灌进 CIC 手套箱 USB 口的风险，可以放心装车。
   - **❌ 任意 1 个触点大于 `0.5V`（如 `1V–5V`）：** **立刻停手，绝对不要插车！** 说明接错了线、有细铜丝搭线，或者你买到了乱标色的劣质假线——重新检查接线，或直接换一根正规线！
5. 两项全部通过后，理顺并修剪多余的铝箔与裸露铜丝防止刺破胶带，确保每个接头和剪断的公头红线完全绝缘，最后用汽车绒布胶带/高温胶带整体裹紧防拉扯，再上车测试！

---

## 实测环境

- **车型：** 2010 款宝马 E93 330i（N52N）
- **CIC 软件版本：** `CICC01A`
- **插件版本：** `2026.12.19-pr3`
- **手机：** iPhone SE 第三代（**Lightning 口**，`iOS 27.4` beta）
- **外接电源：** 点烟器 USB 车充*（具体输出功率未确认；理论上 5V 充电宝也可以，未实测）*

## 路测结果

- **稳定性：** 只通电不开机 20~30 分钟 + 怠速 10 分钟 + 实际路试近 1 小时，**全程零断连、零卡音、无任何杂音**（拉到 6000 转也没任何电流干扰声）。
- **点火测试：** 点火瞬间**不断连、不卡音**。
- **延迟与音质：** 基本零延迟（比无线方案切歌约 1 秒延迟爽太多），音质清晰无损。
- **连接速度 & 热插拔：** 插手机约 **3~5 秒**连上；多次反复拔插**手机端**都能正常重连，主机**永远不用重启**。
  - 拔掉**供电端**：会断开 CarPlay（插回恢复）。
  - 拔掉**手套箱端**：手机显示停止充电（因 D+/D- 悬空无握手信号，属正常现象）。
- **倒车与提示：** 倒车时正常全屏弹出 PDC/倒车雷达，倒完自动切回 CarPlay。
- **充电速度：** 1.5 小时大约充 **2%**（基本保电不掉电），原因是当前版本默认向 iPhone 申请 **500mA** 充电电流（[#38](https://github.com/wdijahah/bmw-cic-mmi/issues/38)）。

### 最新 `12.19` 版本同车 A/B 对比实测（2026/12/31）

实测即使在已加入 500mA 软件限流的**最新 `12.19` 版本**下，用原车普通数据线依然会触发断连保护：

- **普通线（仅通电不开机）：** **约 4 分钟**断连。*（注意：一旦原车 USB 口被主机保护切断，此时直接换插 DIY 线也无法恢复，必须重启主机后才会重新供电识别。）*
- **普通线（点火怠速）：** **约 2 分钟**断连 → 重启主机后重连 → **约 5 秒**就再次自动断连。
- **换上 DIY 独立供电线（不熄火、同样怠速条件，第二次重启主机后测试）：** **全程稳定不断连**，表现和原厂 CarPlay 一样稳。

> **避坑提醒：** 如果用普通线已经把主机 USB 口搞断保护了，直接拔插换 DIY 线没反应是正常的，**务必先重启一次主机（或熄火锁车休眠后再试）**，再接 DIY 线即可稳定运行。

## ⚠️⚠️⚠️ 免责声明与责任限制

> [!CAUTION]
> **⚠️⚠️⚠️ 动手前务必知悉 —— 一切操作风险 100% 自负！**
>
> 1. **适用范围与个体差异：** 本文所有图文均仅代表作者个人特定测试车辆下的历史记录，不保证本方法在你的车辆或设备上有效或安全。本方案仅针对手套箱 USB 500mA 硬件限流导致的断连与挂死，无法解决无关的纯软件 Bug 或特定 CIC 固件问题；不同年份车型电路、不同品牌 USB 线材内部线色（部分杂牌线可能存在乱标线色）均可能存在未知差异。
> 2. **非营利与无担保声明：** 本人为非营利个人技术分享，不销售任何硬件、不收取任何费用，亦与任何线材或工具商家无任何利益关联，不对第三方产品的质量、安全及参数准确性作任何明示或默示保证。
> 3. **责任豁免声明：** 本教程内容按**“现状（AS-IS）”**无偿提供。在适用法律（包括《中华人民共和国民法典》等相关法律法规）允许的最大范围内，**对于任何人员因阅读、理解、参考、误用或执行本教程内容而产生的任何直接或间接损失（包括但不限于 CIC 主机主板烧毁、车辆电路故障、设备损坏、数据丢失及维修费用），作者概不承担任何法律或经济赔偿责任。**
> 4. **不同意请勿操作：** 如果你不具备相应动手与排错能力、缺少万用表等必要安全检测工具，或不同意由本人 100% 自行承担所有潜在风险，**请立即停止操作**，切勿尝试本教程中的任何改线行为。
