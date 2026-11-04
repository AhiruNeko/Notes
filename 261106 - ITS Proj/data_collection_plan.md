# Data Collection Plan

**Goal:** User needs → UI feedback → better guidance, usability & privacy.

## 1. Participants & Recruitment

- **Office / sedentary adults:** Daily routines, short sessions → parents, family friends, workplace contacts.
- **Fitness enthusiasts:** Posture guidance, motivation → friends, gym / exercise groups.
- **Professional athletes:** Detailed feedback, supervision → sports-school contacts, referrals to adult athletes.
- **Physiotherapists / doctors:** Safety, plans, patient management → supervisor, community adviser, professional referrals.
- **Scope:** Small-scale; adults 18+; voluntary; all groups where possible. Familiar contacts → exploratory feedback, not a representative sample. Required ethics approval before formal collection.

## 2. Individual Users

*Office / sedentary adults + fitness enthusiasts.*

| Topic | Questions | Design focus |
|---|---|---|
| Habits | 运动频率？地点？每次有多少时间？ | Context; session length |
| Current support | 动作有疑问时问谁、看什么？哪里不方便？ | Pain points; support |
| Difficulties | 动作不确定、缺时间、缺动力、指导难懂：哪些最困扰？为什么？ | Main needs |
| Feedback | 文字、语音、动画、数值：更喜欢哪种？什么提示最易懂？ | Format; detail level |
| Features | 实时提示、示范、计划、记录、提醒、专业人员查看：前三项？ | Feature priorities |
| Motivation | 什么让你坚持使用？什么提醒或奖励会造成压力？ | Reminders; motivation |

## 3. Professional Athletes

| Topic | Questions | Design focus |
|---|---|---|
| Workflow | 平时如何接受教练或康复指导？独立训练有什么困难？ | Training integration |
| Detail | 动作要点、次数、角度、趋势：需要哪些？多详细？ | Feedback depth |
| Supervision | 何时需要专业人员查看？愿意分享哪些记录？ | Human review; sharing |
| Practical use | 何时提示才不打断训练？最不想做哪些操作？ | Timing; effort |

## 4. Physiotherapists / Doctors

| Topic | Questions | Design focus |
|---|---|---|
| Current practice | 如何布置、跟进居家训练？哪个环节最耗时？ | Workflow; workload |
| Plans | 计划需要哪些字段？次数、频率、注意事项如何调整？ | Plan editor |
| Records | 完成率、次数、趋势、用户困难、异常标记：最需要哪些？ | Dashboard; summaries |
| Safety | 何时停止自动提示、转向专业人员？如何显示不确定性？ | Safety limits; review |
| Clarity | 示例反馈清楚吗？哪里可能误导？怎样改？ | Wording; content review |

## 5. Prototype & Privacy

*Existing UI; fictional profiles; simulated feedback; no physical exercise.*

| Task / topic | Questions / prompts | Record |
|---|---|---|
| Patient: start / stop | 找到今天的训练、开始页面和暂停／退出操作。哪里难找？ | Independent completion; blockers |
| Patient: feedback / history | 提示是什么意思？下一步做什么？找到上次训练记录。 | Understanding; navigation |
| Doctor: plan / review | 为虚构患者设置计划，再查看记录。缺少什么？ | Difficulties; missing fields |
| Local processing | 画面只在本机处理，愿意使用吗？还有什么顾虑？ | Acceptance; concerns |
| API / sharing | 文字或数值摘要传至外部AI，接受吗？哪些记录能给谁看？ | Transfer preferences; permissions |
| Overall | 易用性、清晰度各打1–5分；最想先改什么？为什么？ | Ratings; top improvement |

## 6. Collection & Processing

- **Methods:** Survey ~5–10 min; selected volunteers → prototype test + interview, ~10–20 min each; separate sessions if preferred.
- **Records:** Answers + brief notes; group, context, needs, ratings, task blockers. No names, workplaces, medical histories or training images requested. Recording arrangements → match approved protocol.
- **Privacy:** Simulated camera; no participant data sent to external AI. Text / numbers may still be sensitive. Booking contacts kept separately; linked records ≠ anonymous.
- **Analysis:** Feature counts + rating distributions; actual sample sizes shown. Comments → usability / clarity / motivation / safety / privacy; common needs + group differences.
- **Output:** Feedback → issues → priorities → UI changes. **P1:** safety / privacy / core blockers; **P2:** repeated usability issues; **P3:** cosmetic / optional features. No clinical-effectiveness claims.
- **Storage:** Researcher + authorised supervisor only; retention, withdrawal & deletion details confirmed before collection.
