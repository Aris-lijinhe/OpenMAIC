# Requirement Brief (写好课程需求)

## Why This Step Exists

`requirement` is the **only** lever the generation API exposes. There is no field for audience, length, language, style or scene types: the server's outline model reads the requirement text and infers all of them. When a requirement is one short line ("讲讲光合作用"), the server falls back to its defaults — general learners, about 15–30 minutes, its own choice of style and scene mix — and the classroom feels generic. Most "效果不明显 / the result is bland" reports come from this.

So before submitting, turn the user's ask into a **brief**: a short, structured requirement that states what the outline model would otherwise guess.

## What The Outline Model Reads From The Requirement

These are the things the server infers from the requirement text (verified against the outline prompt in `packages/@openmaic/generation/templates/requirements-to-outlines/`). Stating them explicitly is what changes the result:

| Field | What to write | Server default when missing |
|---|---|---|
| Topic & scope | The topic plus what is in and out of scope | Inferred from the topic |
| Audience & level | Grade / age / background, what they already know | General learners |
| Learning goals | 2–4 things the learner should be able to do afterwards | Inferred |
| Duration | Total minutes (each scene is about 1–3 minutes) | 15–30 minutes |
| Teaching language | e.g. 中文授课，术语保留英文 / bilingual | The language the requirement is written in |
| Teaching style | formal / casual / interactive / academic, a teaching method (Socratic, case-based, 5E, Feynman…) | Interactive |
| Visual style | minimal / colorful / professional / playful | Inferred |
| Assessment | How many quiz checks, where, which question types (single, multiple, short answer) | The model decides |
| Interactive pages | A simulation or visualization worth touching (the server allows 1–2 per course) | Only if the model thinks of one |
| Project / role-play | A PBL project or a role-play practice (at most 1 per course) | Usually none |
| Must include / avoid | Key examples, formulas, a case, a misconception to address; things to leave out | — |

Uploaded materials (`materialIds`) are summarized and used as sources; the requirement still decides audience, length and style. When materials are attached, say how to use them ("以上传的讲义为主线，补充生活例子" / "follow the uploaded chapter, skip section 3").

Language note: write the brief in the **teaching language**. The server takes the requirement's language as the course language unless the brief says otherwise. For a foreign-language course it teaches in the learner's native language unless the brief asks for immersion.

## How To Gather It (one round, not an interview)

1. Read what the user already said and fill every field you can from it.
2. If **topic + audience + duration** are all known, do not ask anything: compose the brief, show it in a few lines, and submit (the user already asked to generate).
3. Otherwise ask **one** message with at most 3 short questions, each with a suggested default, for example:

   > 生成前确认 3 点（直接回复"按默认"也行）：
   > 1. 给谁上？（默认：高一学生，学过初中生物）
   > 2. 多长？（默认：20 分钟，约 8–10 页）
   > 3. 要不要互动模拟或小测？（默认：1 个互动模拟 + 结尾 3 道选择题）

4. If the user says "直接生成 / just do it / 按默认", use the defaults and go.
5. Never block on optional fields (visual style, must-avoid). Leave them out rather than ask.

## Template

Chinese (中文授课时使用):

```text
主题：{主题}，聚焦 {范围}，不涉及 {排除内容}。
对象：{年级/身份}，已掌握 {先备知识}。
学习目标：学完能 ① {目标1} ② {目标2} ③ {目标3}。
时长：约 {N} 分钟。
风格：{教学风格/方法}，语言{口语化/严谨}，视觉风格{简洁/活泼/专业}。
结构：开头用 {情境/问题} 引入；中间安排 {1 个互动模拟：具体做什么}；结尾 {N} 道 {单选/多选/简答} 检测 {哪些目标}。
必须包含：{关键例子/公式/案例/易错点}。
（如有上传材料）以上传材料为主线，{怎么用}。
```

English:

```text
Topic: {topic}, focused on {scope}; leave out {exclusions}.
Audience: {grade/role}, who already know {prerequisites}.
Learning goals: by the end, learners can (1) … (2) … (3) …
Length: about {N} minutes.
Style: {teaching style/method}, {conversational/rigorous} tone, {minimal/playful/professional} visuals.
Structure: open with {a scenario/question}; include {one interactive simulation: what the learner manipulates}; end with {N} {single-choice/multiple-choice/short-answer} questions checking {which goals}.
Must include: {key example / formula / case / misconception}.
(With materials) Follow the uploaded material as the backbone; {how to use it}.
```

Drop lines that have nothing to say. Keep the whole brief under about 1,500 characters: it is a requirement, not a script.

## Example

User: "帮我做个光合作用的课"

Weak requirement (what the old flow sent):

```text
帮我做个光合作用的课
```

Brief (after one round: 初二、15 分钟、要互动):

```text
主题：光合作用，聚焦光反应与暗反应的分工和条件，不涉及 C4/CAM 植物。
对象：初二学生，知道植物需要阳光和水，没学过化学方程式。
学习目标：学完能 ① 说出光合作用的原料、产物和场所 ② 解释光照强度怎样影响光合速率 ③ 用生活现象（如大棚补光）举例。
时长：约 15 分钟。
风格：启发式、口语化，多用生活类比；视觉风格活泼。
结构：开头用"为什么温室要在冬天开灯"引入；安排 1 个互动模拟：拖动光照强度和 CO₂ 浓度滑块，观察氧气气泡产生速度；结尾 3 道单选题检测目标 ①②。
必须包含：叶绿体结构示意、"光合作用≠呼吸作用"的易错点。
```

## After A Weak Result

If the user says the classroom is too shallow, too long, off-level or boring, do not tweak request parameters (there are none). Revise the brief — usually audience, duration, goals or structure — show the diff in one or two lines, and submit a new job. Tell the user this creates a second classroom; the first one stays in their library.
