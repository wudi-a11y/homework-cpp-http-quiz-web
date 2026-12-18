# 答题网站改造实战复盘

- **项目仓库地址**：https://github.com/wudi-a11y/homework-cpp-http-quiz-web
- **完成分支**：feat-answer-card
- **作者姓名 / 学号**：hejunwei / 20263997

### 1. 我做了什么？

- **改动目标**：给答题页加"答题卡"——题目卡片上方一排 1~5 的题号按钮，点哪个跳哪题；当前题高亮，已经作答过的题号变绿。
- **修改前后效果对比**：

改之前（只有上一题 / 下一题）：

![改之前](screenshots/before.png)

改之后（顶部多了答题卡）：

![改之后](screenshots/after.png)

答题后题号变绿（第 2 题已作答，当前题带蓝色光圈）：

![答题后](screenshots/after-answered.png)

### 2. AI 做了什么？我做了什么？

- **我给 AI 的关键提示词**（节选）：

  > "请先读本项目 README 以及 `public/quiz.html`、`public/js/quiz.js`。我想在答题页加一个'答题卡'：题目上方一排题号按钮（1~5），点哪个跳到哪题，答过的题号变绿。请先告诉我：1. 现在切题和记录答案的逻辑在哪个函数里？数据是怎么流动的？2. 这个改动你打算分几步做、要动哪几个文件？注意：只输出分析和计划，绝对不要修改任何文件，等我确认后再动手。"

  > "方案我看过了，可以，按它实施。要求：只改和答题卡直接相关的代码，不要碰其他不相干的逻辑，也不要做顺手重构。改完告诉我改了哪几行，以及我在浏览器里怎么测它。"

- **AI 改了哪些文件**：

  | 文件 | 改动 |
  | --- | --- |
  | `public/quiz.html` | 在进度条下方、题目卡片上方加答题卡容器 `<div class="answer-card" id="answerCard">` 和按钮容器 `<div class="answer-card-buttons" id="answerCardButtons">` |
  | `public/css/style.css` | 新增答题卡样式（题号按钮、当前题蓝色高亮、已作答绿色、聚焦轮廓、手机端缩小），共 82 行 |
  | `public/js/quiz.js` | 新增 `renderAnswerCard()`（按 `state.questions` 生成按钮，点击调用现成的 `goToQuestion(index)`）与 `updateAnswerCard()`（同步 `is-current` / `is-answered` 两个类），并在加载题目、切题、选项变化时调用 |

  后端 `server.cpp`、`src/`、`tests/` 一行没动，判分逻辑仍然全部在 C++ 里。

- **我踩的坑 / 驳回的建议**：
  - 没有让它新写一个 `switchQuestion()` 之类的切题函数，而是要求直接复用文件里已有的 `goToQuestion(index)`，避免重复造轮子。
  - 第一版样式里"当前题"的蓝色把"已作答"的绿色盖掉了，截图上根本看不出题号变绿。验收时发现后改成：已作答保持绿色，当前题只加蓝色外圈，两个状态能同时看出来。
  - 一开始机器上没有 `g++`，`build.bat` 直接失败。先装好 MinGW-w64 工具链并确认 `g++ --version` 正常、原版测试全过，才开始改代码。

### 3. 我怎么验证它是对的？

- **用到的命令**：

  ```bat
  build.bat    :: 编译服务端、编译测试、跑 C++ 单元测试
  run.bat      :: 启动 http://127.0.0.1:3000
  git status   :: 确认只改了预期文件
  git diff     :: 逐行检查改动
  ```

- **测试步骤**（除了手工点，还用无头 Edge 通过 DevTools 协议自动点了一遍）：
  1. 初始状态：答题卡 5 个按钮，第 1 题蓝，没有绿色；
  2. 点题号 2 → 跳到第 2 题，题号与计数器同步；
  3. 在第 2 题选一个选项 → 第 2 个题号立刻变绿；
  4. 跳到第 4 题 → 第 2 题仍绿、第 4 题不绿、当前题高亮在第 4 题；
  5. 点回第 2 题 → 之前选的选项仍然保留；
  6. 答完 5 题交卷 → 成绩页正常，5 道题回顾都在（正确答案、自己的选择、解析）；
  7. 点"再来一组" → 答题卡清空、回到第 1 题。
  8. `build.bat` 输出 `All C++ quiz tests passed.`

- **我能讲清的关键代码**（`public/js/quiz.js`）：

  ```js
  const button = document.createElement('button');
  button.addEventListener('click', () => goToQuestion(index));
  ```

  生成按钮时绑好点击事件，点第 N 个按钮就是调用已有的 `goToQuestion(N)`，不重复写切题逻辑。

  ```js
  const answered = typeof state.answers[index] === 'string';
  button.classList.toggle('is-answered', answered);
  button.classList.toggle('is-current', index === state.currentIndex);
  ```

  `state.answers` 里存的是用户选中选项的文本，没作答时是 `null`。每次 `renderQuestion()` 和选项 `change` 事件后都调用 `updateAnswerCard()`，所以"答过变绿、当前题高亮"始终和真实状态一致。

### 4. 收获

- **这次最难的一个点**：两个状态会叠加（已作答的题同时也是当前题），样式必须让绿色和当前高亮同时可见；另外"题号变绿"不是改一次 DOM 就行，要在选答案的事件里主动刷新，否则点了按钮看不出来。
- **重做一次我会怎么改**：先把验收脚本/手工步骤列成清单再动代码，改完一小步立刻跑一遍；样式先定好"当前题 / 已作答 / 两者叠加"三种状态，避免截图验收时才发现被覆盖。
