<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>蛋岛回忆 · 单依纯2026巡演模拟器</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; -webkit-tap-highlight-color:transparent; }
  body {
    font-family: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
    background:#1a1a2e; color:#f0f0f0;
    min-height:100vh; padding: env(safe-area-inset-top) 16px 40px;
  }
  #app { max-width:480px; margin:0 auto; }
  .stage-tag { font-size:12px; color:#8ab4f8; letter-spacing:2px; margin:20px 0 6px; }
  .title { font-size:22px; font-weight:700; margin-bottom:12px; }
  .text { font-size:16px; line-height:1.9; margin-bottom:24px; white-space:pre-wrap; }
  .choice {
    display:block; width:100%; padding:14px; margin-bottom:10px;
    background:#2a2a4a; color:#fff; border:1px solid #444; border-radius:12px;
    font-size:15px; text-align:left;
  }
  .choice:active { background:#4a4a8a; }
  .bar { display:flex; gap:12px; font-size:12px; color:#aaa; margin:10px 0; }
 .fill-section {
    background: #22223b;
    border-radius: 20px;
    padding: 20px 16px;
    margin: 20px 0 10px;
    border: 1px solid #3a3a5a;
  }
  .fill-label {
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 12px;
    color: #f0f0f0;
  }
  .fill-input-wrap {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 16px;
  }
  .fill-input {
    flex: 1;
    padding: 14px 16px;
    background: #1a1a2e;
    border: 1px solid #555;
    border-radius: 12px;
    color: #fff;
    font-size: 18px;
    font-weight: 600;
    text-align: center;
    outline: none;
    transition: border-color 0.2s;
  }
  .fill-input:focus {
    border-color: #8ab4f8;
  }
  .fill-input::placeholder {
    color: #666;
    font-weight: 400;
    font-size: 15px;
  }
  .fill-unit {
    font-size: 15px;
    color: #aaa;
    white-space: nowrap;
  }
  .fill-note {
    font-size: 12px;
    color: #888;
    margin-bottom: 16px;
    line-height: 1.5;
  }
  .fill-confirm {
    width: 100%;
    padding: 14px;
    background: #3a6ea5;
    color: #fff;
    border: none;
    border-radius: 12px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s;
  }
  .fill-confirm:active {
    background: #2a5a8a;
  }
  .fill-confirm:disabled {
    background: #2a2a4a;
    color: #666;
    cursor: not-allowed;
  }

  /* 纪念票根中显示的场次 */
  .concert-count-display {
    display: flex;
    align-items: center;
    gap: 8px;
    background: #2a2a4a;
    border-radius: 12px;
    padding: 12px 16px;
    margin: 12px 0;
    border-left: 3px solid #8ab4f8;
  }
  .concert-count-display .icon {
    font-size: 20px;
  }
  .concert-count-display .text {
    font-size: 15px;
    color: #8ab4f8;
    font-weight: 600;
    margin: 0;
  }
  .concert-count-display .number {
    font-size: 22px;
    font-weight: 700;
    color: #fff;
    margin: 0 4px;
  }

</style>
</head>
<body>
<div id="app">
  <div class="bar" id="stats"></div>
  <div class="stage-tag" id="stage"></div>
  <div class="title" id="title"></div>
  <div class="text" id="text"></div>
  <div id="choices"></div>
</div>

<script>
/* ===== 状态 ===== */
let state = { luck: 0, mood: 0, stability: 0, beauty: 0, memories: [], node: "t1", log: [], concertCount: null};

/* ===== 剧情数据（你只扩充这里）===== */
const NODES = {
t1: {
    stage: "pre-登岛！", title: "今天是你第几次登陆蛋岛？",
    text: "音乐和岛主都在这里等你",
    choices: [
      { text: "创建第一次回忆", next: "t2", effects: { mood: 2 } },
      { text: "戒断失败，重新回岛", next: "t2", effects: { mood : 3 } },
      { text: "音乐太美好，蛋岛要n刷", next: "t2", effects: { mood: 4 } },
      { text: "我选择全勤", next: "t2", effects: { mood: 5 } },
    ]
  },
  t2: {
    stage: "抢票", title: "现在是12：22分，开票前一分钟",
    text: "手机充到 100%，坐在路由器旁边，手心微微出汗。倒计时 00:00:59。",
    choices: [
      { text: "1880内场前排，我准备好了", next: "e1", effects: { luck: 2 } },
      { text: "比起内场后排，还是1580前排舒适~", next: "e1", effects: { stability: 1 } },
      { text: "舞美和岛主我都要，1280明智之选", next: "e1", effects: { stability: 1 } },
      { text: "当然980，享受音乐和纯粹的舞美", next: "e1", effects: { stability: 1 } },
      { text: "大屏最佳视角，680拿下", next: "e1", effects: { stability: 1 } },
      { text: "只想听音乐，380我来了", next: "e1", effects: { mood: 1 } },
      { text: "手搓党有哪个抢哪个", next: "e1", effects: { mood: 1 } },
    ]
  },
  e1: {
    stage: "入场", title: "登岛当天",
    text: "隔着回忆慢慢试探接近，你选择",
    choices: [
      { text: "准备了丰厚的物料，应援点互换", next: "e2", effects: { mood: 2, memories: ["成就：赠人物料，手留茉莉"] } },
      { text: "当然要cos🥚的造型！", next: "s1", effects: { beauty: 2, mood: 2, memories: ["成就：随机掉落集邮合照"] } },
      { text: "睡到自然醒，直奔场馆", next: "s1", effects: { mood: 1, memories: ["成就：演唱会，当然是松弛最重要"] } },
      { text: "发帖求助，场馆镜头支架查的严不严啊", next: "e3", effects: { luck: 3, memories: ["成就：神图有了"] } },
    ]
  },
e2: {
    stage: "应援点物料互换", title: "你是蛋岛最好的厨子",
    text: "老师，我有物料！",
    choices: [
      { text: "有条不紊地约了互换", next: "s1", effects: { stability: 2 } },
      { text: "菩萨在世，全部伸手", next: "s1", effects: { beauty: 2, mood: 2 } },
      { text: "我是i人，随缘了", next: "s1", effects: { luck: 1 } },
    ]
  },
e3: {
    stage: "安检口斗智斗勇", title: "为了神图拼了",
    text: "哪个安检口松一点啊",
    choices: [
      { text: "暗格包在手，没在怕的", next: "s1", effects: { stability: 2 } },
      { text: "好结局：安检超松，轻松通过", next: "s1", effects: { beauty: 2, luck: 2 } },
      { text: "虽然换了三次安检口，但是总算过来了", next: "s1", effects: { luck: 1 } },
    ]
  },
s1: {
    stage: "初入蛋岛", title: "我们破壳啦",
    text: "“初见你的小山坡”",
    choices: [
      { text: "必拍打卡照", next: "s2", effects: { beauty: 2, mood: 2 } },
      { text: "开始和邻座聊天", next: "s2", effects: { mood: 2 } },
      { text: "组装机器准备出图", next: "s2", effects: { mood: 2  } },
    ]
  },
  s2: {
    stage: "她是她", title: "“单依纯，上班！”",
    text: "“全场尖叫，前奏响起的那一刻，你突然有点想落泪”",
    choices: [
      { text: "有一种世界，景色俨然那么美", next: "l1", effects: { mood: 2, memories: ["Part1：看不见的七彩光"] } },
      { text: "赛博珠玉深得我心", next: "l1", effects: { mood: 2, memories: ["Part1：她是她——"] } },
      { text: "为她爱上这淬火的声音", next: "l1", effects: { mood: 2, memories: ["Part1：有恨生长，就有爱流亡"] } },
      { text: "牵起最初的自己", next: "l1", effects: { mood: 2, memories: ["Part1：多少的光阴"] } },
      { text: "我情愿，才敢于", next: "l1", effects: { mood: 2, memories: ["Part1：引爆了安静"] } },
      { text: "为她不争气地流眼泪", next: "l1", effects: { mood: 2, memories: ["Part1：好想谈恋爱——"] } },
      { text: "妈妈说拥有爱当然就很好", next: "l1", effects: { mood: 2, memories: ["Part1：在吗李姐"] } },
      { text: "区区三万天，试试又能怎", next: "l1", effects: { mood: 2, memories: ["Part1：这是艺术"] } },
    ]
  },
  l1: {
    stage: "Talking", title: "奇迹小🥚",
    text: "PART2的服装你选择...?",
    choices: [
      { text: "🪅", next: "s3", effects: { beauty: 2 } },
      { text: "🎀", next: "s3", effects: { beauty: 2 } },
      { text: "🍰", next: "s3", effects: { beauty: 2 } },
    ]
  },
  s3: {
    stage: "明媚", title: "我管不住自己不期待",
    text: "泡泡漫天飞舞的时候",
    choices: [
      { text: "然后花就开到一样多", next: "s4", effects: { mood: 2, memories: ["Part2：向日葵朝着🥚"] } },
      { text: "这音乐太动听~", next: "s4", effects: { mood: 2, memories: ["Part2：没有什么更好的"] } },
      { text: "惊天又动地地想到爱", next: "s4", effects: { mood: 2, memories: ["Part2：🥚去哪边~~~"] } },
      { text: "遇见你满是新意", next: "s4", effects: { mood: 2, memories: ["Part2：Embraced by love"] } },
      { text: "每一笔都是她的名字", next: "s4", effects: { mood: 2, memories: ["Part2：续写余生的诗"] } },
      { text: "争吵时我都不会走", next: "s4", effects: { mood: 2, memories: ["Part2：我不会放开你的手"] } },
      { text: "答应你会复习幸福程序", next: "s4", effects: { mood: 2, memories: ["Part2：飘零在风里的纤维"] } },
      { text: "等待在世界的另一边", next: "s4", effects: { mood: 2, memories: ["Part2：天空不再涂上灰的脸"] } },
    ]
  },
 s4: {
    stage: "🥵", title: "这真是我妈妈",
    text: "红衣diva来袭",
    choices: [
      { text: "没寐美玫眉", next: "l2", effects: { mood: 2, memories: ["Part3：百转千回怪陶醉"] } },
      { text: "So show me yourself baby", next: "l2", effects: { mood: 2, memories: ["Part3：Just love 🥚 tender"] } },
      { text: "我~一个人跳舞", next: "l2", effects: { mood: 2, beauty: 2, memories: ["Part3：Dancebreak"] } },
      { text: "不要问我从哪里来", next: "l2", effects: { mood: 2, beauty: 2, memories: ["Part3：空灵吟唱（无尖叫纯享版）"] } },
      { text: "也许你是我哄我的谎", next: "l2", effects: { mood: 2, memories: ["Part3：比等待更勇敢——"] } },
      { text: "手有花香，就有邂逅", next: "l2", effects: { mood: 2, memories: ["Part3：还你一把茉莉"] } },
    ]
  },
 l2: {
    stage: "Talking", title: "🥚岛上新",
    text: "PART4的服装你选择...?",
    choices: [
      { text: "🍂", next: "s5", effects: { beauty: 2 } },
      { text: "🪼", next: "s5", effects: { beauty: 2 } },
      { text: "🪶", next: "s5", effects: { beauty: 2 } },
      { text: "♠️", next: "s5", effects: { beauty: 2 } },
      { text: "🤍", next: "s5", effects: { beauty: 2 } },
    ]
  },
 s5: {
    stage: "情感浓度升高", title: "感受芭乐",
    text: "那些前奏响起的时候",
    choices: [
      { text: "有位佳人，听像一首歌", next: "s6", effects: { mood: 2, memories: ["Part4：真情怎能忘记"] } },
      { text: "你会赶在日暮之前回到我身边", next: "s6", effects: { mood: 2, memories: ["Part4：有一生相处，我们还有时间"] } },
      { text: "我在夜里跳舞", next: "s6", effects: { mood: 2, memories: ["Part4：只要你与我共舞"] } },
      { text: "用心交换阵痛一场", next: "s6", effects: { mood: 2, memories: ["Part4：别遮住善意的光"] } },
      { text: "我们拍过的一张张照片", next: "s6", effects: { mood: 2, memories: ["Part4：我也不舍删那些照片"] } },
    ]
  },
 s6: {
    stage: "致谢环节", title: "让我们....",
    text: "你会喊什么",
    choices: [
      { text: "谢谢~", next: "s7", effects: { stability: 2 } },
      { text: "谢（倒）谢（闭）", next: "s7", effects: { mood: 2 } },
    ]
  },
 s7: {
    stage: "安可", title: "单依纯，加班！",
    text: "让我们一起唱——",
    choices: [
      { text: "如果离别是为了再见一面", next: "s8", effects: { mood: 2, memories: ["Encore：路过你的风"] } },
      { text: "追逐着幻觉，追逐着希望", next: "s8", effects: { mood: 2, memories: ["Encore：眼睛是万花筒"] } },
      { text: "只要你回头，我们一直在", next: "s8", effects: { mood: 2, memories: ["Encore：尾奏，回到初遇那天"] } },
      { text: "初见你的小山坡", next: "s8", effects: { mood: 2, memories: ["Encore：最美丽的诗歌"] } },
    ]
  },
s8: {
    stage: "蛋岛记忆 · 终章",
    title: "今年，你都在哪里登陆了蛋岛？",
    text: "留存你的存档点。\n\n还好有音乐，还好有蛋岛。\n谢谢所有创造蛋岛的人，谢谢你成为单依纯💜",
    choices: [],
    isFillNode: true
  }
};

/* ===== 渲染引擎（通用，不用改）===== */
function applyEffects(e) {
  if (!e) return;
  if (e.luck) state.luck += e.luck;
  if (e.mood) state.mood += e.mood;
  if (e.stability) state.stability += e.stability;   
  if (e.beauty) state.beauty += e.beauty;    
  if (e.memories) state.memories.push(...e.memories);
}

function render(id) {
  const n = NODES[id];
  if (!n) return renderEnd();
  state.node = id;
  state.log.push({ stage: n.stage, title: n.title, pick: "" });
  save();
  stageEl.textContent = n.stage;
  titleEl.textContent = n.title;
  textEl.textContent = n.text;
  choicesEl.innerHTML = "";

  if (n.isFillNode) {
    renderFillSection();
    renderStats();
    return;
  }

  n.choices.forEach(c => {
    const btn = document.createElement("button");
    btn.className = "choice";
    btn.textContent = c.text;
    btn.onclick = () => { applyEffects(c.effects); state.log[state.log.length-1].pick = c.text; render(c.next); };
    choicesEl.appendChild(btn);
  });
  renderStats();
}

function renderFillSection() {
  const fillDiv = document.createElement("div");
  fillDiv.className = "fill-section";
  fillDiv.innerHTML = `
    <div class="fill-label">🎫 你参与了 ____ 场蛋岛</div>
    <div class="fill-input-wrap">
      <input type="number" class="fill-input" id="concertCountInput" placeholder="输入场次数" min="0" max="999" value="${state.concertCount !== null ? state.concertCount : ''}">
      <span class="fill-unit">场</span>
    </div>
    <div class="fill-note">填写后点击下方按钮，生成你的专属纪念票根。</div>
    <button class="fill-confirm" id="fillConfirmBtn">生成我的蛋岛回忆</button>
  `;
  choicesEl.appendChild(fillDiv);

  const input = document.getElementById("concertCountInput");
  const btn = document.getElementById("fillConfirmBtn");

 if (state.concertCount !== null && state.concertCount !== undefined) {
    input.value = state.concertCount;
  }

  btn.onclick = () => {
    const val = input.value.trim();
    if (val === "" || isNaN(parseInt(val)) || parseInt(val) < 0) {
      alert("请输入一个有效的场次数（0 或正整数）");
      return;
    }
    const count = parseInt(val);
    state.concertCount = count;
    // 记录到 log 中
    state.log.push({
      stage: "蛋岛记忆 · 终章",
      title: `你参与了 ${count} 场蛋岛`,
      pick: ""
    });
    save();
    renderEnd();
  };

  // 支持回车键
  input.addEventListener("keydown", (e) => {
    if (e.key === "Enter") {
      btn.click();
    }
  });
}

function renderStats() {
  statsEl.textContent = `运气 ${state.luck} · 稳定 ${state.stability} · 美貌 ${state.beauty} · 感动 ${state.mood} · 碎片 ${state.memories.length}`;
}

/* ===== 结局 + 纪念册 ===== */
function renderEnd() {
  // ---- 三项独立计分 ----
  // 运气分：luck 属性
  const luckScore = state.luck;
  // 美貌分：beauty 属性
  const beautyScore = state.beauty;
  // 稳定分：stability 属性
  const stabilityScore = state.stability;

  // ---- 各项独立评语 ----
  let luckComment, beautyComment, stabilityComment;

  // 运气评价
  if (luckScore >= 6) luckComment = "蛋岛正缘";
  else if (luckScore >= 3) luckComment = "好运加成";
  else if (luckScore >= 1) luckComment = "努力登岛";
  else luckComment = "登岛全靠实力";

  // 美貌评价
  if (beautyScore >= 8) beautyComment = "最靓岛民";
  else if (beautyScore >= 4) beautyComment = "最佳造型";
  else if (beautyScore >= 1) beautyComment = "低调登岛";
  else beautyComment = "舒适至上";

  // 稳定评价
  if (stabilityScore >= 6) stabilityComment = "最稳岛民";
  else if (stabilityScore >= 3) stabilityComment = "从容登岛";
  else if (stabilityScore >= 1) stabilityComment = "顺利登岛";
  else stabilityComment = "音乐就是追寻刺激的";

  // ---- 综合总评 ----
  const totalScore = luckScore + beautyScore + stabilityScore + state.mood;

  let epilogue;
  let rankTag;
  if (totalScore >= 18) {
    epilogue = "你已经成为了蛋岛音乐的一部分";
    rankTag = "🏆 蛋岛原住民";
  } else if (totalScore >= 13) {
    epilogue = "蛋岛的旋律已经住进了你的生命";
    rankTag = "🌟 资深岛民";
  } else if (totalScore >= 8) {
    epilogue = "你来到了蛋岛，这本身就是答案。";
    rankTag = "🌱恭喜你登岛 ";
  } else {
    epilogue = "蛋岛就在这里，等待你下次登陆";
    rankTag = "🐣 破壳而出";
  }

  // ---- 场次显示 ----
  let concertCountHtml = "";
  if (state.concertCount !== null && state.concertCount !== undefined) {
    concertCountHtml = `
      <div class="concert-count-display">
        <span class="icon">🎫</span>
        <span class="text">你参与了 <span class="number">${state.concertCount}</span> 场蛋岛</span>
      </div>
    `;
  }

  // ---- 三项独立评分展示 ----
  const scoreCardsHtml = `
    <div style="display:flex;gap:8px;margin:12px 0;">
      <div style="flex:1;background:#2a2a4a;border-radius:12px;padding:12px 8px;text-align:center;border-top:3px solid #f0c040;">
        <div style="font-size:12px;color:#aaa;margin-bottom:4px;">🍀 运气</div>
        <div style="font-size:24px;font-weight:700;color:#fff;">${luckScore}</div>
        <div style="font-size:11px;color:#888;margin-top:4px;line-height:1.4;">${luckComment}</div>
      </div>
      <div style="flex:1;background:#2a2a4a;border-radius:12px;padding:12px 8px;text-align:center;border-top:3px solid #f080a0;">
        <div style="font-size:12px;color:#aaa;margin-bottom:4px;">✨ 美貌</div>
        <div style="font-size:24px;font-weight:700;color:#fff;">${beautyScore}</div>
        <div style="font-size:11px;color:#888;margin-top:4px;line-height:1.4;">${beautyComment}</div>
      </div>
      <div style="flex:1;background:#2a2a4a;border-radius:12px;padding:12px 8px;text-align:center;border-top:3px solid #60c0e0;">
        <div style="font-size:12px;color:#aaa;margin-bottom:4px;">🧘 稳定</div>
        <div style="font-size:24px;font-weight:700;color:#fff;">${stabilityScore}</div>
        <div style="font-size:11px;color:#888;margin-top:4px;line-height:1.4;">${stabilityComment}</div>
      </div>
    </div>
  `;

  document.body.innerHTML = `
    <div id="app">
      <div class="stage-tag">蛋岛纪念册 · 2026</div>
      <div class="title">观演纪念票根</div>
      <div style="font-size:14px;color:#8ab4f8;margin-bottom:8px;">${rankTag}</div>
      ${scoreCardsHtml}
      <div class="text">${epilogue}\n\n${state.memories.map(m => "✦ " + m).join("\n")}\n\n${state.log.map(l => "▸ " + l.stage + "｜" + l.title).join("\n")}</div>
      ${concertCountHtml}
      <button class="choice" onclick="restart()">重新体验一次</button>
    </div>`;
}

function restart() {
  localStorage.removeItem("dandao2026");
  location.reload();
}

/* ===== 存档 ===== */
function save() { localStorage.setItem("dandao2026", JSON.stringify(state)); }
function load() {
  const s = localStorage.getItem("dandao2026");
  return s ? JSON.parse(s) : null;
}

const stageEl = document.getElementById("stage"),
      titleEl = document.getElementById("title"),
      textEl = document.getElementById("text"),
      choicesEl = document.getElementById("choices"),
      statsEl = document.getElementById("stats");

const saved = load();
if (saved && saved.node !== "end") {
  state = saved;
  if (confirm("检测到上次的回忆，继续吗？")) render(state.node);
  else { localStorage.removeItem("dandao2026"); render("t1"); }
} else {
  render("t1");
}
</script>
</body>
</html>
