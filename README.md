<div align="center">

<img src="assets/banner.svg" alt="FUCK SLOP — 去你妈的 AI 文案" width="100%">

<br>

[![License](https://img.shields.io/github/license/Ylsssq926/fuck-slop?style=for-the-badge&label=LICENSE&labelColor=0b0b0e&color=ff3b5c)](LICENSE)
[![Version](https://img.shields.io/badge/VERSION-1.1.0-ff3b5c?style=for-the-badge&labelColor=0b0b0e)](SKILL.md)
[![Agent Skill](https://img.shields.io/badge/AGENT_SKILL-SKILL.md-ff8a3d?style=for-the-badge&labelColor=0b0b0e)](SKILL.md)
[![Stars](https://img.shields.io/github/stars/Ylsssq926/fuck-slop?style=for-the-badge&labelColor=0b0b0e&color=ffb020)](https://github.com/Ylsssq926/fuck-slop/stargazers)
[![简体中文](https://img.shields.io/badge/LANG-简体中文-4c6ef5?style=for-the-badge&labelColor=0b0b0e)](#)

**一个专杀 AI 写作废话的 Agent Skill。**  
不润色，不客气，不替你编——把套话、免责、排比和总结癖全删干净，只留能站住的人话。

</div>

---

## 这玩意治什么

让 AI 写点东西，先得看它吐八百字废话：背景铺垫一遍，问题复述一遍，「值得注意的是」再来一遍，最后赏你一个不痛不痒的结论。三句话的事，它能拆出四个小标题，每个标题下面再总结一次。

| 它写的 | 人话 |
| --- | --- |
| 「点击此按钮即可提交表单」 | 用户有眼睛。 |
| 「操作失败，请重试」 | 重试个屁，哪儿错了你倒是说。 |
| `// 获取用户信息` 贴在 `getUserInfo()` 上 | 你是不认识英文，还是不认识驼峰？ |
| PR 说明五小节齐全，快了多少一个字没提 | 背景、方案、影响、风险、测试计划——裱起来挺好看。 |
| 「持续推进，稳步落地，赋能业务增长」 | 那你这个月到底干了啥？ |

这些玩意同一个毛病：**读完一遍，屁都没得到，还搭进去三十秒。**

这个 skill 就干一件事：把这些字全删干净。删完剩下的，才是能站得住的话。空白留着，AI 不替你编，也不替你决定。

## 改前 vs 改后

**文档开头**

> ❌ 注册流程目前共五步，平均耗时九十秒，其中第三步的流失率最高。为了改善这一情况，我们需要对现有注册流程进行全面梳理与优化，从而有效提升用户转化效率，为公司业务持续增长提供有力支撑。（89 字）

> ✅ 注册五步、九十秒，第三步流失最高。（17 字）

**界面文案**

> ❌ 输入框下方：「请输入您的手机号码，该手机号码将用于接收验证码以完成身份验证，请确保您填写的手机号码真实有效。」

> ✅ placeholder：「手机号」；下方小字：「用于接收验证码」。

**英文邮件**

> ❌ Hope this email finds you well. I wanted to circle back on the issue we discussed...

> ✅ Following up on the login bug: root cause is X, fix ships Thursday.

事实一个没加，一个没丢——短掉的必须是废话，不能是信息。

## 六个症状

| # | 症状 | 长什么样 | 一刀怎么砍 |
| :-: | --- | --- | --- |
| 1 | **结论迟到** | 铺垫三百字，「值得注意的是」，结论埋到最后或干脆没有 | 第一句给结论；原文没结论，别替它编 |
| 2 | **凑数** | 两项硬凑三项，换词重复，每段结尾必总结 | 有两项说两项，有一句说一句 |
| 3 | **甩判断** | 「仅供参考」「最终决定权在你」「建议咨询专业人士」 | 有把握直说，没把握说清哪一点不确定 |
| 4 | **大词空话** | 赋能、抓手、闭环、底层逻辑、seamless、robust、game-changer | 换成动作、数字、指标；换不出来就删 |
| 5 | **节奏均匀** | 句句一样长，段段一个结构，机械的「首先其次最后」 | 长短交错，逻辑需要才分点 |
| 6 | **受众错配** | 用户界面塞工程黑话，跨部门满嘴行话，给用户念操作日志 | 先问：这话说给谁听，他需要懂这个词吗？ |

症状 **1** 和 **2** 命中率最高，时间紧就先砍这两个。每个症状的场景例子、跨语言处理和短语速查见 [`references/slop-patterns.md`](references/slop-patterns.md)。

## 不该动的四种东西

六特征只判症状，命中后先查这四条——尤其症状 2 容易误伤：

- **法律、合同、合规文本的定义和条款**：三项式和重复是效力要求，动一个字可能出事。
- **有意的修辞**：「备份、备份、备份」。作者故意重复，删了就没了力度。
- **真诚的不确定**：「这个数据来源我没查到，不敢确定」。已经说清不确定在哪，别按「甩判断」误杀。
- **记录类文本**：会议纪要、日志、庭审记录。流水账是体裁本身，只删空话，不改结构。

## 铁律

- 原文的事实、数字、代码、命令、路径、版本号、配置、URL、引用——**一条不少，一个字符不差**。
- 不新增原文没有的事实、来源、数字、结论。
- 靠空话撑着又没数据的句子，整句删掉。不留占位符，不写「此处待补」，不编数字顶上。

## 装上就能用

把仓库放进你的 Agent 技能目录（任何读取 `SKILL.md` 的运行时都行）：

```bash
# 例：Claude Code
git clone https://github.com/Ylsssq926/fuck-slop.git ~/.claude/skills/fuck-slop
```

```powershell
# Windows 同款
git clone https://github.com/Ylsssq926/fuck-slop.git "$env:USERPROFILE\.claude\skills\fuck-slop"
```

不挑运行时：把 `SKILL.md` 和 `references/slop-patterns.md` 一起丢进系统提示词或自定义指令也能用。装好后直接说「去 AI 味」「说人话」「Fuck Slop」「这段太官方」，或者甩一段文本过去，它回你「改后文本 + 极简改动说明」。

## 仓库结构

```
fuck-slop/
├── SKILL.md                  # 技能主体：六个症状、四条例外、铁律、自检、语气档位
├── references/
│   └── slop-patterns.md      # 症状 → 场景速查、跨语言处理、短语黑名单
├── assets/
│   └── banner.svg            # 仓库横幅
├── LICENSE                   # MIT
└── README.md
```

## 协议

[MIT](LICENSE) © 2026 掠蓝 (Ylsssq926)。随便拿去用、改、商用、再发——保留版权声明就行。

<div align="center">

**别让 AI 替你思考，更别让它替你说话。**

</div>