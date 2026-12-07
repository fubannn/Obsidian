---
cssclasses:
  - daily-desk
---

> [!dream] 梦
> 

> [!essay] 随笔
>

> [!spark] 每日积累
>

> [!music] 今日歌曲
>

```dataviewjs
// ============================================================
// Delphi Daily Desk — 日记桌面（不滚动、铺满窗格、栏目内点击编辑）
// 版式：左列 Hero / 随笔(大) / 梦(底部小条)；中列 今日歌曲播放器(顶，与 Hero 同高) / 每日积累(吃满)；右列 今日日程（联动 FCR）
// 梦/随笔/积累/歌曲的内容存放在上方 [!dream]/[!essay]/[!spark]/[!music] callout 里：
//   - 梦：点击卡片 → 变输入框，失焦自动保存回本文件
//   - 随笔：按"次"记录，每段自动记时间（非当天补写会带日期）；
//     点"＋接着写"或卡片空白处新增，点某段文字可修改，清空该段即删除
//   - 每日积累：顶部输入框回车添加；图片直接 Ctrl+V 粘贴
//     （存到附件目录并在 callout 里留 ![[链接]]）；条目倒序，hover 删除
//   - 今日歌曲：[!music] 每行 "- 曲名 - 歌手"（歌手可省）；卡片是播放器——唱片 + 可编辑歌名/歌手 +
//     上一首/播放暂停/下一首（循环切歌）。歌名/歌手直接点着改（失焦保存），空歌名失焦=删这首；
//     ＋ 加一首、× 删这首（hover 卡片才显形）；点唱片再 Ctrl+V 贴封面（存 99_Attachments/cover-*）；
//     库里有以曲名开头的 mp3/flac 等音频时播放键真的出声，否则只转唱片
//   - Ctrl+E 切编辑模式可写复杂 markdown（列表、图片等）
// 样式：.obsidian/snippets/daily-card.css 的 daily-desk 部分
// ============================================================
const cur = dv.current();
const DateTime = dv.luxon.DateTime;
const M = window.moment;
const CAL = {
  Assignments: { name: "作业", color: "#ffb7c5" },
  Courses:     { name: "课程", color: "#a5cdff" },
  Exams:       { name: "考试", color: "#ffd1a5" },
  Habits:      { name: "习惯", color: "#cdb6f2" },
  Life:        { name: "生活", color: "#cbd5e1" },
  Meetings:    { name: "会议", color: "#a8e0b4" },
};
const WEEK = ["日", "一", "二", "三", "四", "五", "六"];

const dayStr = (cur.file.name.match(/\d{4}-\d{2}-\d{2}/) || [])[0];
const day = dayStr ? DateTime.fromISO(dayStr) : null;

// ---------------- callout 内容读写 ----------------
function extractCallout(text, type) {
  const lines = text.split(/\r?\n/);
  const re = new RegExp("^>\\s*\\[!" + type + "\\]");
  for (let i = 0; i < lines.length; i++) {
    if (re.test(lines[i])) {
      let end = i + 1;
      while (end < lines.length && /^>/.test(lines[end])) end++;
      return { start: i, end, content: lines.slice(i + 1, end).map((l) => l.replace(/^>\s?/, "")) };
    }
  }
  return null;
}
const textOf = (b) => (b ? b.content.join("\n").replace(/\n+$/, "").replace(/^\n+/, "") : "");

let raw = "";
try {
  const f0 = app.vault.getAbstractFileByPath(cur.file.path);
  if (f0) raw = await app.vault.read(f0);
} catch (e) {}
const blocks = { dream: extractCallout(raw, "dream"), essay: extractCallout(raw, "essay"), spark: extractCallout(raw, "spark"), music: extractCallout(raw, "music") };

// 旧日记缺 [!spark]/[!music] 块：自动补在 [!essay] 后面（保持模板顺序，只补一次）
for (const need of ["spark", "music"]) {
  if (blocks.essay && !blocks[need]) {
    try {
      const f = app.vault.getAbstractFileByPath(cur.file.path);
      if (f) {
        await app.vault.process(f, (t) => {
          const lines = t.split(/\r?\n/);
          // 插入点：spark 插在 essay 后；music 优先插在 spark 后（还没有就 essay 后）
          const anchor = extractCallout(t, need === "spark" ? "essay" : "spark") || extractCallout(t, "essay");
          if (!anchor) return t;
          lines.splice(anchor.end, 0, "", "> [!" + need + "] " + (need === "spark" ? "每日积累" : "今日歌曲"), ">");
          return lines.join("\n");
        });
        raw = await app.vault.read(f);
        blocks[need] = extractCallout(raw, need);
      }
    } catch (e) { console.warn("[daily] 自动创建 " + need + " 块失败", e); }
  }
}

async function saveCallout(type, value) {
  const f = app.vault.getAbstractFileByPath(cur.file.path);
  if (!f) return;
  const lines = (await app.vault.read(f)).split(/\r?\n/);
  const b = extractCallout(lines.join("\n"), type);
  if (!b) return;
  const body = value.length ? value.split("\n").map((l) => (l ? "> " + l : ">")) : [">"];
  lines.splice(b.start + 1, b.end - b.start - 1, ...body);
  await app.vault.process(f, (t) => lines.join("\n"));
}

// ---------------- 心情 / 精力 ----------------
const state = {
  mood: typeof cur.mood === "number" ? cur.mood : null,
  energy: typeof cur.energy === "number" ? cur.energy : null,
};
async function writeFM(patch) {
  try {
    const f = app.vault.getAbstractFileByPath(cur.file.path);
    if (!f) return;
    await app.fileManager.processFrontMatter(f, (fm) => {
      for (const [k, v] of Object.entries(patch)) {
        if (v == null) delete fm[k]; else fm[k] = v;
      }
    });
  } catch (e) { console.warn("[daily] frontmatter 写入失败", e); }
}

// ---------------- 桌面骨架 ----------------
const root = dv.container.createDiv({ cls: "daily-desk-root" });
const grid = root.createDiv({ cls: "daily-desk-grid" });

// dataview 会在文件变化后重渲染本块；记录正在编辑的卡片，重建后恢复输入框
const editing = window.__ddEdit && window.__ddEdit.owner === cur.file.path ? window.__ddEdit : null;

/* ---- Hero：大字日期 + 心情/精力 ---- */
const hero = grid.createDiv({ cls: "dd-card dd-hero" });
const hl = hero.createDiv({ cls: "dd-hero-left" });
if (day) {
  hl.createDiv({ cls: "dd-hero-date", text: `${day.month}月${day.day}日` });
  hl.createDiv({ cls: "dd-hero-sub", text: `星期${WEEK[day.weekday % 7]} · ${day.month}月第${Math.ceil(day.day / 7)}周 · 今年第${day.ordinal}天` });
} else {
  hl.createDiv({ cls: "dd-hero-date", text: cur.file.name });
  hl.createDiv({ cls: "dd-hero-sub", text: "文件名需含 YYYY-MM-DD 才能联动日程" });
}

const meters = hero.createDiv({ cls: "dd-meters" });
const moodBox = meters.createDiv({ cls: "daily-meter" });
moodBox.createSpan({ cls: "daily-meter-label", text: "心情" });
const moodRow = moodBox.createDiv({ cls: "daily-meter-row" });
const MOODS = ["😩", "😕", "😐", "🙂", "😄"];
MOODS.forEach((m, i) => {
  const chip = moodRow.createSpan({ cls: "daily-mood" + (state.mood === i + 1 ? " is-on" : ""), text: m });
  chip.addEventListener("click", () => {
    state.mood = state.mood === i + 1 ? null : i + 1;
    [...moodRow.children].forEach((c, k) => c.classList.toggle("is-on", state.mood != null && k === state.mood - 1));
    writeFM({ mood: state.mood });
  });
});

const energyBox = meters.createDiv({ cls: "daily-meter" });
energyBox.createSpan({ cls: "daily-meter-label", text: "精力" });
const energyRow = energyBox.createDiv({ cls: "daily-meter-row" });
for (let i = 1; i <= 5; i++) {
  const seg = energyRow.createSpan({ cls: "daily-energy" + (state.energy >= i ? " is-on" : "") });
  seg.addEventListener("click", () => {
    state.energy = state.energy === i ? null : i;
    [...energyRow.children].forEach((c, k) => c.classList.toggle("is-on", state.energy != null && k < state.energy));
    writeFM({ energy: state.energy });
  });
}

/* ---- 书写卡：梦 / 随笔 ---- */
function writingCard(title, type, placeholder) {
  const card = grid.createDiv({ cls: "dd-card dd-write " + (type === "dream" ? "dd-dream" : "dd-essay") });
  const head = card.createDiv({ cls: "dd-head" });
  head.createDiv({ cls: "dd-title", text: title });
  head.createSpan({ cls: "dd-hint", text: "✎ 点按书写" });
  const body = card.createDiv({ cls: "dd-body" });

  let text = textOf(blocks[type]);

  function renderView() {
    body.textContent = "";
    if (!text) {
      body.createDiv({ cls: "dd-placeholder", text: placeholder });
      return;
    }
    try {
      dv.el("div", text, { container: body, cls: "dd-md" });
    } catch (e) {
      body.createDiv({ cls: "dd-md", text });
    }
  }

  function startEdit(initial) {
    if (card.classList.contains("is-editing")) return;
    card.classList.add("is-editing");
    body.textContent = "";
    const ta = document.createElement("textarea");
    ta.className = "dd-editor";
    ta.value = initial != null ? initial : text;
    ta.spellcheck = false;
    body.appendChild(ta);
    window.__ddEdit = { owner: cur.file.path, type, value: ta.value };
    setTimeout(() => ta.focus(), 0);
    ta.addEventListener("input", () => { if (window.__ddEdit) window.__ddEdit.value = ta.value; });
    ta.addEventListener("blur", async () => {
      const val = ta.value;
      const mine = window.__ddEdit && window.__ddEdit.type === type && window.__ddEdit.owner === cur.file.path;
      window.__ddEdit = null;
      card.classList.remove("is-editing");
      if (mine && val !== text) {
        try { await saveCallout(type, val); } catch (e) { console.warn("[daily] 保存失败", e); }
        text = val;
      }
      renderView();
    });
    ta.addEventListener("keydown", (ev) => {
      if (ev.key === "Escape") { ev.preventDefault(); ta.value = text; ta.blur(); }
      ev.stopPropagation(); // 输入时别让按键冒泡成 Obsidian 快捷键
    });
  }

  card.addEventListener("click", (ev) => {
    if (ev.target.closest("a") || card.classList.contains("is-editing")) return;
    startEdit();
  });

  if (editing && editing.type === type) startEdit(editing.value);
  else renderView();
}
writingCard("梦", "dream", "点击书写…");

/* ---- 随笔：按"次"记录，每段自动盖时间戳（样式同每日积累） ----
   [!essay] callout 里每段之间空行分隔；段落第一行若是 "- HH:mm" 或 "- MM-DD HH:mm"
   （补写旧日记时带日期）即时间戳行，正文跟在同一行后面。时间早的在上，新段落接在最下面。 */
const essayCard = grid.createDiv({ cls: "dd-card dd-write dd-essay" });
const essayHead = essayCard.createDiv({ cls: "dd-head" });
essayHead.createDiv({ cls: "dd-title", text: "随笔" });
const essayAdd = essayHead.createSpan({ cls: "dd-hint dd-essay-add", text: "＋ 接着写" });
essayAdd.title = "新增一段（自动记时间）";
const essayBody = essayCard.createDiv({ cls: "dd-body" });
// 列表滚动位置：保存会让整块重渲染（DOM 重建），所以记在全局里，新 DOM 上还原
const essayKeep = window.__ddEssayKeep && window.__ddEssayKeep.owner === cur.file.path
  ? window.__ddEssayKeep : { owner: cur.file.path, pos: 0 };
window.__ddEssayKeep = essayKeep;
essayBody.addEventListener("scroll", () => {
  if (essayCard.classList.contains("is-editing")) return; // 编辑态列表被换成输入框，别把位置记成 0
  if (essayKeep.restoring) return; // 恢复过程中浏览器自己派发的 scroll 事件，别当成用户操作
  essayKeep.pos = essayBody.scrollTop;
});

const ESSAY_TS = /^-\s+(\d{2}:\d{2}|\d{2}-\d{2}\s+\d{2}:\d{2})\s+([\s\S]*)$/;
function essayParse(text) {
  // 空行分段；无时间戳的连续行合并为一段（兼容旧随笔）
  const paras = [];
  let buf = null;
  for (const l of String(text || "").split("\n")) {
    if (!l.trim()) { if (buf) { paras.push(buf); buf = null; } continue; }
    if (!buf) buf = [];
    buf.push(l);
  }
  if (buf) paras.push(buf);
  // at = 这段所属"一次"的时间：同一次输入里按空行分出的后续段落没有自己的戳，跟着前面最近的带戳段落走
  let at = "";
  return paras.map((lines) => {
    const m = ESSAY_TS.exec(lines[0]);
    if (m) { at = m[1]; return { stamp: m[1], at, lines: [m[2], ...lines.slice(1)] }; }
    return { stamp: "", at, lines };
  }).filter((p) => p.lines.join("\n").trim());
}
// 排序：按 at 时间早的在上，新段落接在最下面；续写段落（无戳）随它所属的那一次一起走。
// 最前面没有归属的无戳旧段落（改版前写的）固定在最上、保持原序；同一时刻也保持原序（Array.sort 稳定）
function essaySortKey(stamp) {
  if (!stamp) return -Infinity;
  const ref = day && day.isValid ? day.toJSDate() : new Date(); // 日记所属日期（以文件名为准）
  const hm = /^(\d{2}):(\d{2})$/.exec(stamp);
  const md = /^(\d{2})-(\d{2})\s+(\d{2}):(\d{2})$/.exec(stamp);
  if (hm) return new Date(ref.getFullYear(), ref.getMonth(), ref.getDate(), +hm[1], +hm[2]).getTime();
  if (md) {
    const at = (y) => new Date(y, +md[1] - 1, +md[2], +md[3], +md[4]).getTime();
    const y = ref.getFullYear();
    // 年份取离日记日期最近的那一年（12-31 的日记里补写 01-01 的戳，算次年）
    return [y - 1, y, y + 1].map(at).reduce((best, c) => (Math.abs(c - ref.getTime()) < Math.abs(best - ref.getTime()) ? c : best));
  }
  return -Infinity;
}
function essaySort(paras) {
  return paras
    .map((p, i) => ({ p, i, k: essaySortKey(p.at) }))
    .sort((a, b) => (a.k === b.k ? a.i - b.i : a.k < b.k ? -1 : 1))
    .map((x) => x.p);
}
function essaySerialize(paras) {
  // 按当前顺序存回（已是时间早→晚）；时间戳段落首行 "- HH:mm 正文"，无戳段落原样
  const out = [];
  paras.forEach((p) => {
    const body = p.lines.join("\n").trim();
    if (p.stamp) out.push(`- ${p.stamp} ${body.split("\n")[0]}`, ...body.split("\n").slice(1));
    else out.push(...body.split("\n"));
    out.push("");
  });
  return out.join("\n").replace(/\n+$/, "");
}
function essayNowStamp() {
  // 当天日记只记 HH:mm；文件名日期 ≠ 今天（补写旧日记）时带 MM-DD
  const now = M();
  if (!dayStr || dayStr === now.format("YYYY-MM-DD")) return now.format("HH:mm");
  return now.format("MM-DD HH:mm");
}

let essayParas = essaySort(essayParse(textOf(blocks.essay)));

function essayRender(to) {
  essayBody.textContent = "";
  if (!essayParas.length) {
    essayBody.createDiv({ cls: "dd-placeholder", text: "点击书写…（点“＋接着写”会自动记下时间）" });
    return;
  }
  for (const p of essayParas) {
    const item = essayBody.createDiv({ cls: "dd-essay-item" + (p.stamp ? " has-stamp" : "") });
    const bodyDiv = item.createDiv({ cls: "dd-essay-text" });
    const raw = p.lines.join("\n");
    if (p.stamp) bodyDiv.createSpan({ cls: "dd-spark-time dd-essay-stamp", text: p.stamp });
    if (raw.trim()) {
      try { dv.el("div", raw, { container: bodyDiv, cls: "dd-md" }); }
      catch (e) { bodyDiv.createDiv({ cls: "dd-md", text: raw }); }
    }
    const foot = item.createDiv({ cls: "dd-essay-foot" });
    const del = foot.createSpan({ cls: "dd-spark-del", text: "删除" });
    del.addEventListener("click", async (ev) => {
      ev.stopPropagation();
      const i = essayParas.indexOf(p);
      if (i < 0) return;
      essayParas.splice(i, 1);
      essayRender();
      try { await saveCallout("essay", essaySerialize(essayParas)); } catch (e) { console.warn("[daily] 随笔删除保存失败", e); }
    });
    // 点段落文字 → 只编辑这一段
    bodyDiv.addEventListener("click", (ev) => {
      if (ev.target.closest("a") || essayCard.classList.contains("is-editing")) return;
      essayEditPara(p);
    });
  }
  // 新增后滚到最下面（新段在最下）；其余情况还原到操作前的位置
  const want = to === "bottom" || essayKeep.pos === "bottom" ? "bottom" : essayKeep.pos;
  let tries = 0;
  const restore = () => {
    if (essayCard.classList.contains("is-editing")) return; // 这期间用户已经点进去编辑了
    if (!essayBody.isConnected || !essayBody.clientHeight) {
      // 块刚重渲染时容器可能还没挂进文档/没排完版（旧闭包里的 essayBody 脱离文档后也会走到这里，几帧后自然放弃）
      if (++tries < 90) requestAnimationFrame(restore); // 最多 ~1.5s，从容应对晚挂载/慢排版
      return;
    }
    // 设置 scrollTop 会异步派发 scroll，这中间 0/中间值都可能冒上来；盖住这一小段，别把它写回 essayKeep
    essayKeep.restoring = true;
    essayBody.scrollTop = want === "bottom" ? essayBody.scrollHeight : want;
    essayKeep.pos = essayBody.scrollTop;
    requestAnimationFrame(() => requestAnimationFrame(() => { essayKeep.restoring = false; }));
  };
  // 用户真正滚过就不该再被晚到的重渲染拉回；只有编程式定位期间才让滚动事件闭嘴
  essayBody.addEventListener("wheel", () => { essayKeep.user = true; }, { passive: true });
  essayBody.addEventListener("touchmove", () => { essayKeep.user = true; }, { passive: true });
  // 用户自己拖滚动条/键盘滚动也要算"user"，否则 250/600ms 的补偿会把位置拉回去
  essayBody.addEventListener("scroll", () => {
    if (essayKeep.restoring || essayCard.classList.contains("is-editing")) return;
    essayKeep.user = true;
  }, { passive: true });
  restore();
  // 图片/markdown 晚排版后列表高度还会变（且卡片在 flex 里被压矮时 scrollHeight 是晚到的），再对几次；
  // 期间用户自己滚过（user）就不追了
  for (const t of [250, 600]) setTimeout(() => { if (!essayKeep.user) restore(); }, t);
}

function essayEditPara(p) {
  if (essayCard.classList.contains("is-editing")) return;
  essayCard.classList.add("is-editing");
  const idx = essayParas.indexOf(p);
  const original = p.lines.join("\n");
  essayBody.textContent = "";
  const ta = document.createElement("textarea");
  ta.className = "dd-editor";
  ta.value = original;
  ta.spellcheck = false;
  essayBody.appendChild(ta);
  window.__ddEdit = { owner: cur.file.path, type: "essay-para", value: ta.value };
  setTimeout(() => ta.focus(), 0);
  ta.addEventListener("input", () => { if (window.__ddEdit) window.__ddEdit.value = ta.value; });
  let cancelled = false;
  ta.addEventListener("keydown", (ev) => {
    if (ev.key === "Escape") { ev.preventDefault(); cancelled = true; ta.blur(); }
    ev.stopPropagation();
  });
  ta.addEventListener("blur", async () => {
    const v = ta.value.replace(/\s+$/, "").trim();
    const mine = window.__ddEdit && window.__ddEdit.type === "essay-para" && window.__ddEdit.owner === cur.file.path;
    window.__ddEdit = null;
    essayCard.classList.remove("is-editing");
    if (mine && !cancelled) {
      if (!v) {
        if (idx >= 0) essayParas.splice(idx, 1); // 清空 = 删除这一段
      } else if (v !== original) {
        p.lines = v.split("\n");
      }
      try { await saveCallout("essay", essaySerialize(essayParas)); } catch (e) { console.warn("[daily] 随笔保存失败", e); }
    }
    essayRender();
  });
}
function essayAddPara() {
  if (essayCard.classList.contains("is-editing")) return;
  essayCard.classList.add("is-editing");
  essayBody.textContent = "";
  const ta = document.createElement("textarea");
  ta.className = "dd-editor";
  ta.placeholder = "写点什么…（Esc 取消）";
  ta.spellcheck = false;
  essayBody.appendChild(ta);
  window.__ddEdit = { owner: cur.file.path, type: "essay-new", value: "" };
  setTimeout(() => ta.focus(), 0);
  ta.addEventListener("input", () => { if (window.__ddEdit) window.__ddEdit.value = ta.value; });
  let cancelled = false;
  ta.addEventListener("keydown", (ev) => {
    if (ev.key === "Escape") { ev.preventDefault(); cancelled = true; ta.blur(); }
    ev.stopPropagation();
  });
  ta.addEventListener("blur", async () => {
    const v = ta.value.replace(/\s+$/, "").trim();
    const mine = window.__ddEdit && window.__ddEdit.type === "essay-new" && window.__ddEdit.owner === cur.file.path;
    window.__ddEdit = null;
    essayCard.classList.remove("is-editing");
    if (cancelled || !mine || !v) { essayRender(); return; }
    const stamp = essayNowStamp();
    essayParas = essaySort([...essayParas, { stamp, at: stamp, lines: v.split("\n") }]);
    essayKeep.pos = "bottom"; // 保存会触发整块重渲染，新 DOM 据此滚到最下面
    try { await saveCallout("essay", essaySerialize(essayParas)); } catch (e) { console.warn("[daily] 随笔保存失败", e); }
    essayRender("bottom");
  });
}
essayAdd.addEventListener("click", (ev) => { ev.stopPropagation(); essayAddPara(); });
essayCard.addEventListener("click", (ev) => {
  // 点卡片空白处（非段落、非按钮）= 新增一段
  if (ev.target.closest("a") || ev.target.closest(".dd-essay-item") || ev.target.closest(".dd-editor")) return;
  essayAddPara();
});
if (editing && editing.type === "essay-para") {
  // 恢复中断的段落编辑：找到对应段落重新进编辑态
  const p = essayParas.find((x) => x.lines.join("\n") === editing.value) || essayParas[essayParas.length - 1];
  essayRender();
  if (p) setTimeout(() => essayEditPara(p), 0);
} else if (editing && editing.type === "essay-new") {
  essayRender();
  setTimeout(() => essayAddPara(), 0);
} else essayRender();

/* ---- 中列：每日积累（好句子 / 好图片 / 好想法） ----
   条目存在 [!spark] callout 里，格式："- HH:mm 文本"（可换行、可 markdown），
   图片条目 "- HH:mm ![[附件.png]]"。按时间倒序渲染，最新在最上。 */
function sparkIsSep(l) { return /^\s*$/.test(l); }
function sparkParse(text) {
  // 返回条目数组 { lines:[...], raw:"原文（不含前导 '- ' 标记）", time:"HH:mm" }
  const items = [];
  let buf = null;
  for (const l of String(text || "").split("\n")) {
    const m = /^-\s+(\d{2}:\d{2})\s?(.*)$/.exec(l);
    if (m) { if (buf) items.push(buf); buf = { time: m[1], lines: [m[2]] }; }
    else if (buf) buf.lines.push(l.replace(/^\s{2}/, ""));
    else if (l.trim()) { buf = { time: "", lines: [l.replace(/^-\s?/, "")] }; } // 兼容手写无时间戳的条目
  }
  if (buf) items.push(buf);
  for (const it of items) {
    while (it.lines.length && sparkIsSep(it.lines[it.lines.length - 1])) it.lines.pop();
    while (it.lines.length && sparkIsSep(it.lines[0])) it.lines.shift();
    it.raw = it.lines.join("\n");
  }
  return items.filter((it) => it.raw.trim());
}
function sparkSerialize(items) {
  // 倒序存回（最新的在最上）；每个条目第一行 "- HH:mm ..."，续行两空格缩进
  const out = [];
  for (const it of items) {
    const head = it.time ? `- ${it.time}` : "-";
    it.lines.forEach((l, i) => out.push(i === 0 ? `${head} ${l}`.trimEnd() : `  ${l}`));
  }
  return out.join("\n");
}
function imageLink(md) {
  // ![[xxx.png|alt]] → {name, alt}
  const m = /^!\[\[([^\]|]+)(?:\|([^\]]*))?\]\]$/.exec(md.trim());
  if (!m) return null;
  return { name: m[1].trim(), alt: m[2] || "" };
}

const spark = grid.createDiv({ cls: "dd-card dd-spark" });
const sparkHead = spark.createDiv({ cls: "dd-head" });
sparkHead.createDiv({ cls: "dd-title", text: "每日积累" });
sparkHead.createSpan({ cls: "dd-hint", text: "✎ 句子 / 图片 / 想法" });
const sparkComposer = spark.createDiv({ cls: "dd-spark-composer" });
const sparkInput = document.createElement("textarea");
sparkInput.className = "dd-spark-input";
sparkInput.placeholder = "记一笔… 回车保存，Shift+回车换行，图片直接粘贴";
sparkInput.rows = 2;
sparkInput.spellcheck = false;
sparkComposer.appendChild(sparkInput);
const sparkPlus = sparkComposer.createSpan({ cls: "dd-spark-add", text: "＋" });
sparkPlus.title = "添加（也可按回车）";
const sparkList = spark.createDiv({ cls: "dd-spark-list" });

let sparkItems = sparkParse(textOf(blocks.spark));
async function sparkSave() {
  await saveCallout("spark", sparkSerialize(sparkItems));
}
function renderSpark() {
  sparkList.textContent = "";
  if (!sparkItems.length) {
    sparkList.createDiv({ cls: "dd-empty", text: "把看到的好句子、好想法丢进来 ✨" });
    return;
  }
  for (const it of sparkItems) {
    const card = sparkList.createDiv({ cls: "dd-spark-item" });
    const body = card.createDiv({ cls: "dd-spark-body" });
    // 图片条目：直接用原生 <img> 渲染附件，加载更快也不依赖 markdown 渲染
    const one = it.lines.length === 1 ? imageLink(it.lines[0]) : null;
    if (one) {
      const f = app.vault.getAbstractFileByPath("99_Attachments/" + one.name)
        || (app.vault.getFiles ? app.vault.getFiles().find((x) => x.name === one.name) : null);
      const img = document.createElement("img");
      img.className = "dd-spark-img";
      if (f) img.src = app.vault.getResourcePath(f);
      img.alt = one.alt || one.name;
      img.addEventListener("click", () => app.workspace.openLinkText(one.name, cur.file.path, false));
      body.appendChild(img);
    } else {
      try { dv.el("div", it.raw, { container: body, cls: "dd-md" }); }
      catch (e) { body.createDiv({ cls: "dd-md", text: it.raw }); }
    }
    const foot = card.createDiv({ cls: "dd-spark-foot" });
    if (it.time) foot.createSpan({ cls: "dd-spark-time", text: it.time });
    const del = foot.createSpan({ cls: "dd-spark-del", text: "删除" });
    del.addEventListener("click", async () => {
      const i = sparkItems.indexOf(it);
      if (i < 0) return;
      sparkItems.splice(i, 1);
      renderSpark();
      try { await sparkSave(); } catch (e) { console.warn("[daily] 积累删除保存失败", e); }
    });
  }
}
async function addSpark(text) {
  const rawIn = String(text || "").replace(/\s+$/, "");
  if (!rawIn.trim()) return;
  sparkItems.unshift({ time: M().format("HH:mm"), lines: rawIn.split("\n"), raw: rawIn.trim() });
  sparkInput.value = "";
  renderSpark();
  try { await sparkSave(); } catch (e) { console.warn("[daily] 积累保存失败", e); }
}
sparkInput.addEventListener("keydown", (ev) => {
  if (ev.key === "Enter" && !ev.shiftKey) { ev.preventDefault(); addSpark(sparkInput.value); }
  ev.stopPropagation();
});
sparkPlus.addEventListener("click", () => addSpark(sparkInput.value));
async function savePastedImage(file) {
  // 图片 → 99_Attachments（或用户配置的附件目录），条目追加到积累顶部
  const ext = (file.name && /\.[a-z0-9]+$/i.exec(file.name)) ? file.name.match(/\.[a-z0-9]+$/i)[0].toLowerCase()
    : (file.type === "image/jpeg" ? ".jpg" : ".png");
  const folder = app.vault.getConfig ? (app.vault.getConfig("attachmentFolderPath") || "99_Attachments") : "99_Attachments";
  const base = `spark-${M().format("YYYYMMDD-HHmmss")}`;
  let name = base + ext, n = 1;
  while (app.vault.getAbstractFileByPath(folder + "/" + name)) name = `${base}-${n++}${ext}`;
  const buf = await file.arrayBuffer();
  await app.vault.createBinary(folder + "/" + name, buf);
  await addSpark(`![[${name}]]`);
}
sparkInput.addEventListener("paste", async (ev) => {
  const files = [...(ev.clipboardData?.files || [])].filter((f) => f.type.startsWith("image/"));
  if (!files.length) return; // 普通文本走默认粘贴
  ev.preventDefault();
  for (const f of files) {
    try { await savePastedImage(f); } catch (e) { console.warn("[daily] 图片保存失败", e); }
  }
});
// 焦点在卡片任意处也能粘图（输入框之外点击卡片再 Ctrl+V）
spark.addEventListener("paste", async (ev) => {
  if (ev.target === sparkInput) return;
  const files = [...(ev.clipboardData?.files || [])].filter((f) => f.type.startsWith("image/"));
  if (!files.length) return;
  ev.preventDefault();
  for (const f of files) {
    try { await savePastedImage(f); } catch (e) { console.warn("[daily] 图片保存失败", e); }
  }
});
renderSpark();

/* ---- 中列顶部：今日歌曲（网易云小组件风播放器，阅读模式直接编辑）----
   存 [!music] callout，每行一首：- 曲名 - 歌手（歌手可省）。
   唱片 + 可编辑歌名/歌手 + 上一首/播放暂停/下一首（循环切歌）；点唱片再 Ctrl+V 贴封面；
   库里有以曲名开头的音频文件时真正播放（HTMLAudio），没有也只转唱片。 */
function musicParse(text) {
  return String(text || "").split("\n").map((l) => {
    const m = /^[-•*]\s+(.+?)(?:\s+-\s+(.+))?$/.exec(l.trim());
    if (!m || !m[1]) return null;
    return { title: m[1].trim(), artist: (m[2] || "").trim() };
  }).filter((x) => x && x.title && !imageLink(x.title));
}
function musicSerialize(items) {
  return items.filter((x) => x.title).map((x) => "- " + x.title + (x.artist ? " - " + x.artist : "")).join("\n");
}
let musicItems = musicParse(textOf(blocks.music));
let musicSaved = textOf(blocks.music); // 上次写进文件的文本：内容没变就不写文件（避免无谓重渲染）
const allFiles = () => (app.vault.getFiles ? app.vault.getFiles() : []);
const coverFolder = () => (app.vault.getConfig ? (app.vault.getConfig("attachmentFolderPath") || "99_Attachments") : "99_Attachments");
function musicFindCover(title) {
  if (!title) return null; // 空曲名会匹配到任何文件，必须挡掉
  return allFiles().find((f) => /^99_Attachments\/cover-/i.test(f.path) && f.name.toLowerCase().includes(title.toLowerCase().slice(0, 4)));
}
function musicFindAudio(title) {
  if (!title) return null;
  return allFiles().find((f) => /\.(mp3|flac|m4a|wav|ogg|opus)$/i.test(f.path) && f.name.toLowerCase().startsWith(title.toLowerCase()));
}
// 每首歌的封面/音频文件只查一次（库大时全库扫描不便宜），存到条目上
function musicFiles(it) {
  if (!it._files) it._files = { cover: musicFindCover(it.title), audio: musicFindAudio(it.title) };
  return it._files;
}
const musicCover = (it) => musicFiles(it).cover;
const musicAudio = (it) => musicFiles(it).audio;
// 播放状态挂全局：保存会让整块重渲染（DOM 重建），当前第几首、是否在播要留住
if (window.__ddMusic && window.__ddMusic.owner !== cur.file.path && window.__ddMusic.audio) {
  try { window.__ddMusic.audio.pause(); } catch (e) {} // 换了一篇日记：上一首别在后台接着响
}
const musicState = window.__ddMusic && window.__ddMusic.owner === cur.file.path
  ? window.__ddMusic : { owner: cur.file.path, idx: 0, playing: false, audio: null, src: "" };
window.__ddMusic = musicState;
if (musicState.idx >= musicItems.length) musicState.idx = Math.max(0, musicItems.length - 1);

const musicCard = grid.createDiv({ cls: "dd-card dd-music" });
const musicDiscWrap = musicCard.createDiv({ cls: "dd-disc-wrap" });
const musicDisc = musicDiscWrap.createDiv({ cls: "dd-disc" });
musicDiscWrap.createSpan({ cls: "dd-disc-arm" });
const musicMain = musicCard.createDiv({ cls: "dd-music-main" });
const musicLine = musicMain.createDiv({ cls: "dd-music-line" });
const musicTitle = musicLine.createDiv({ cls: "dd-music-title" });
const musicArtist = musicLine.createDiv({ cls: "dd-music-artist" });
const musicCtl = musicMain.createDiv({ cls: "dd-music-ctl" });
const ICON = {
  prev: '<svg viewBox="0 0 24 24"><path d="M6 5h2.6v14H6zM20 5v14L9.6 12z"/></svg>',
  next: '<svg viewBox="0 0 24 24"><path d="M18 5h-2.6v14H18zM4 5v14l10.4-7z"/></svg>',
  play: '<svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>',
  pause: '<svg viewBox="0 0 24 24"><path d="M7 5h3.6v14H7zM13.4 5H17v14h-3.6z"/></svg>',
};
const btnPrev = musicCtl.createSpan({ cls: "dd-music-btn is-prev", text: "" });
const btnPlay = musicCtl.createSpan({ cls: "dd-music-btn is-play", text: "" });
const btnNext = musicCtl.createSpan({ cls: "dd-music-btn is-next", text: "" });
const musicCount = musicCtl.createSpan({ cls: "dd-music-count" });
const musicAdd = musicCtl.createSpan({ cls: "dd-music-mini is-add", text: "＋" });
const musicDel = musicCtl.createSpan({ cls: "dd-music-mini is-del", text: "×" });
btnPrev.innerHTML = ICON.prev; btnNext.innerHTML = ICON.next;
btnPrev.title = "上一首"; btnNext.title = "下一首";
musicAdd.title = "加一首"; musicDel.title = "删掉这首";

const musicCur = () => musicItems[musicState.idx] || null;
function musicSave() {
  const ser = musicSerialize(musicItems);
  if (ser === musicSaved) return;
  musicSaved = ser;
  return saveCallout("music", ser).catch((e) => console.warn("[daily] 歌曲保存失败", e));
}
// 让 <audio> 跟着"当前歌曲 + 是否在播"走：当前歌曲有音频就播/停；没有（切到没文件的歌）就把上一首的声音停掉
function musicApply() {
  const it = musicCur();
  const f = it ? musicAudio(it) : null;
  let a = musicState.audio;
  if (f) {
    const url = app.vault.getResourcePath(f);
    if (!a) {
      a = new Audio();
      a.addEventListener("ended", () => { if (musicState.playing) musicSkip(1); }); // 播完自动下一首（已暂停就不动）
      musicState.audio = a;
    }
    if (musicState.src !== url) { a.src = url; musicState.src = url; }
    if (musicState.playing) {
      if (a.paused) {
        const pr = a.play();
        if (pr && pr.catch) pr.catch((e) => { console.warn("[daily] 播放失败", e); musicState.playing = false; musicSync(); });
      }
    } else if (!a.paused) a.pause();
  } else if (a && !a.paused) a.pause();
  musicSync();
}
function musicStop() {
  if (musicState.audio) { try { musicState.audio.pause(); } catch (e) {} }
  musicState.playing = false;
}
// 只动会变的部分（不重建 DOM，编辑中的输入框不会被打断）
function musicSync() {
  const it = musicCur();
  const n = musicItems.length;
  musicCard.classList.toggle("is-playing", musicState.playing && !!it);
  musicDisc.classList.toggle("is-spinning", musicState.playing && !!it);
  btnPlay.innerHTML = musicState.playing ? ICON.pause : ICON.play;
  btnPlay.title = !it ? "还没有歌" : musicAudio(it) ? (musicState.playing ? "暂停" : "播放") : "库里没有以曲名开头的音频文件（只转唱片不出声）";
  btnPlay.classList.toggle("is-off", !it);
  btnPrev.classList.toggle("is-off", n < 2);
  btnNext.classList.toggle("is-off", n < 2);
  musicDel.classList.toggle("is-off", !it);
  musicCount.textContent = n ? (musicState.idx + 1) + " / " + n : "";
}
function musicRender() {
  const it = musicCur();
  // 正在输入的框别覆盖（否则光标/未提交内容会丢）
  if (document.activeElement !== musicTitle) musicTitle.textContent = it ? it.title : "";
  if (document.activeElement !== musicArtist) {
    musicArtist.textContent = it ? it.artist : "";
    musicArtist.classList.toggle("is-empty", !it || !it.artist);
  }
  musicTitle.dataset.placeholder = it ? "曲名" : "点一下添加今日歌曲 🎧";
  musicArtist.dataset.placeholder = it ? "歌手" : "";
  musicTitle.title = it ? it.title : "";
  // 唱片封面
  musicDisc.textContent = "";
  const cover = it ? musicCover(it) : null;
  musicDisc.classList.toggle("has-cover", !!cover);
  if (cover) {
    const img = document.createElement("img");
    img.src = app.vault.getResourcePath(cover);
    img.alt = it.title;
    musicDisc.appendChild(img);
  }
  musicDisc.createSpan({ cls: "dd-disc-hole" });
  musicSync();
}
function musicSkip(d) {
  const n = musicItems.length;
  if (!n) return;
  musicState.idx = (musicState.idx + d + n) % n;
  musicRender();
  musicApply();
}
function musicToggle() {
  if (!musicCur()) return;
  musicState.playing = !musicState.playing;
  musicApply();
}
async function musicCommit() {
  const it = musicCur();
  const title = musicTitle.textContent.replace(/\s+/g, " ").trim();
  const artist = musicArtist.textContent.replace(/\s+/g, " ").trim();
  if (!it) return;
  if (!title && !it.title) return; // 本来就是刚加的空行，没东西可删
  if (!title) { // 曲名清空 = 删掉这一首
    musicItems.splice(musicState.idx, 1);
    if (musicState.idx >= musicItems.length) musicState.idx = Math.max(0, musicItems.length - 1);
    musicStop();
    musicRender();
    musicApply();
    await musicSave();
    return;
  }
  if (title === it.title && artist === it.artist) return;
  it.title = title; it.artist = artist;
  it._files = null; // 曲名改了，封面/音频要重新按新名字找
  musicRender();
  musicApply();
  await musicSave();
}
for (const el of [musicTitle, musicArtist]) {
  el.contentEditable = "true";
  el.spellcheck = false;
  el.addEventListener("keydown", (ev) => {
    if (ev.key === "Enter") { ev.preventDefault(); el.blur(); }
    ev.stopPropagation(); // 输入时别让按键冒泡成 Obsidian 快捷键
  });
  el.addEventListener("blur", musicCommit);
}
musicTitle.addEventListener("focus", () => { if (!musicCur()) addMusic(); });
// 切歌/删除/播放前先提交正在改的歌名（失焦会触发 blur → musicCommit，这里再等它落盘）
const musicSettle = async (fn) => { musicTitle.blur(); musicArtist.blur(); await musicCommit(); await fn(); };
// 点唱片再 Ctrl+V = 换封面
musicDisc.tabIndex = 0;
musicDisc.title = "贴封面：点一下唱片再 Ctrl+V";
musicDisc.addEventListener("paste", async (ev) => {
  const it = musicCur();
  const files = [...(ev.clipboardData?.files || [])].filter((f) => f.type.startsWith("image/"));
  if (!it || !files.length) return;
  ev.preventDefault();
  const f = files[0];
  const ext = (f.name && /\.[a-z0-9]+$/i.exec(f.name)) ? f.name.match(/\.[a-z0-9]+$/i)[0].toLowerCase()
    : (f.type === "image/jpeg" ? ".jpg" : ".png");
  const folder = coverFolder();
  const base = "cover-" + it.title.replace(/[\\/:*?"<>|]/g, "").slice(0, 20) + "-" + M().format("HHmmss");
  let name = base + ext, n = 1;
  while (app.vault.getAbstractFileByPath(folder + "/" + name)) name = `${base}-${n++}${ext}`;
  try {
    await app.vault.createBinary(folder + "/" + name, await f.arrayBuffer());
    it._files = null; // 新封面刚入库，重新查一次
    musicRender();
  } catch (e) { console.warn("[daily] 封面保存失败", e); }
});
btnPrev.addEventListener("click", () => musicSettle(() => musicSkip(-1)));
btnNext.addEventListener("click", () => musicSettle(() => musicSkip(1)));
btnPlay.addEventListener("click", () => musicSettle(musicToggle));
function addMusic() {
  if (musicCur() && !musicCur().title) { musicTitle.focus(); return; } // 上一首还没填，别堆空行
  musicItems.push({ title: "", artist: "" });
  musicState.idx = musicItems.length - 1;
  musicRender();
  musicTitle.focus();
  try { document.execCommand("selectAll", false, null); } catch (e) {}
}
musicAdd.addEventListener("click", (ev) => { ev.stopPropagation(); musicSettle(addMusic); });
musicDel.addEventListener("click", (ev) => {
  ev.stopPropagation();
  musicSettle(() => {
    if (!musicCur()) return;
    musicItems.splice(musicState.idx, 1);
    if (musicState.idx >= musicItems.length) musicState.idx = Math.max(0, musicItems.length - 1);
    musicStop();
    musicRender();
    musicApply();
    return musicSave();
  });
});
// 空歌单时点卡片任意位置 = 加第一首
musicCard.addEventListener("click", (ev) => {
  if (musicItems.length || ev.target.closest(".dd-music-btn") || ev.target.closest(".dd-music-mini")) return;
  addMusic();
});
musicRender();
musicApply(); // 重渲染后把播放状态接回去（正在播就继续播）


/* ---- 右列：今日日程（联动 Full Calendar Remastered）---- */
const sched = grid.createDiv({ cls: "dd-card dd-sched" });
const shead = sched.createDiv({ cls: "dd-head" });
shead.createDiv({ cls: "dd-title", text: "今日日程" });
const snote = shead.createDiv({ cls: "dd-note" });
const sp = shead.createSpan({ cls: "dd-pill", text: "打开日历" });
sp.addEventListener("click", () => app.commands.executeCommandById("full-calendar-remastered:full-calendar-open"));

const list = sched.createDiv({ cls: "dd-list" });
function updateNote(doneCount, total) {
  snote.textContent = total ? `${doneCount}/${total} 完成` : "";
}

if (!day) {
  list.createDiv({ cls: "dd-empty", text: "文件名需含 YYYY-MM-DD 才能联动日程" });
} else {
  const ds = day.startOf("day");
  const de = day.endOf("day");
  const rows = [];
  for (const p of dv.pages('"05_Calendar"')) {
    const folder = (p.file.folder || "").split("/").pop();
    const cal = CAL[folder];
    if (!cal) continue;
    let startDay = null;
    let endDay = null;
    try { startDay = p.date ? dv.date(p.date) : p.file.day; } catch (e) {}
    if (!startDay) continue;
    try { endDay = p.endDate ? dv.date(p.endDate) : startDay; } catch (e) { endDay = startDay; }
    if (startDay > de || endDay < ds) continue;
    rows.push({
      title: p.title ? String(p.title) : p.file.name,
      path: p.file.path,
      color: cal.color,
      calName: cal.name,
      time: p.startTime
        ? String(p.startTime).slice(0, 5) + (p.endTime ? " – " + String(p.endTime).slice(0, 5) : "")
        : "全天",
      done: !!p.completed && p.completed !== "false",
      sort: p.startTime ? String(p.startTime) : "00:00",
    });
  }
  rows.sort((a, b) => a.sort.localeCompare(b.sort));

  let doneCount = rows.filter((r) => r.done).length;
  updateNote(doneCount, rows.length);

  if (!rows.length) {
    list.createDiv({ cls: "dd-empty", text: "☁️ 今天没有日程" });
  } else {
    for (const r of rows) {
      const row = list.createDiv({ cls: "dd-ev" + (r.done ? " is-done" : "") });
      const check = row.createSpan({ cls: "dd-ev-check" });
      check.style.setProperty("--c", r.color);
      check.title = r.done ? "标记为未完成" : "标记为完成";
      const main = row.createDiv({ cls: "dd-ev-main" });
      const tt = main.createSpan({ cls: "dd-ev-title", text: r.title });
      const meta = main.createDiv({ cls: "dd-ev-meta" });
      meta.createSpan({ cls: "dd-ev-time", text: r.time });
      meta.createSpan({ cls: "dd-ev-cal", text: r.calName });
      tt.addEventListener("click", () => app.workspace.openLinkText(r.path, cur.file.path, false));
      check.addEventListener("click", async () => {
        const f = app.vault.getAbstractFileByPath(r.path);
        if (!f) return;
        const nowDone = !r.done;
        try {
          await app.fileManager.processFrontMatter(f, (fm) => {
            // FCR 用 ISO 时间戳表示完成时间，false 表示未完成
            fm.completed = nowDone ? M().format("YYYY-MM-DDTHH:mm:ss") : false;
          });
        } catch (e) { console.warn("[daily] 日程状态写入失败", e); return; }
        r.done = nowDone;
        row.classList.toggle("is-done", nowDone);
        doneCount += nowDone ? 1 : -1;
        updateNote(doneCount, rows.length);
      });
    }
  }
}

/* ---- 打开日记自动切到阅读视图（桌面版式只在阅读模式渲染） ----
   用户主动 Ctrl+E 编辑（焦点在编辑器里）时不弹回，同 Home 的做法 */
function lockDeskToPreview() {
  try {
    for (const leaf of app.workspace.getLeavesOfType("markdown")) {
      const v = leaf.view;
      if (!v || !v.file) continue;
      const fm = app.metadataCache.getFileCache(v.file)?.frontmatter;
      const cls = fm?.cssclasses;
      const list = Array.isArray(cls) ? cls : cls ? String(cls).split(/\s+/) : [];
      if (!list.includes("daily-desk")) continue;
      if (typeof v.getMode === "function" && v.getMode() !== "source") continue;
      const cmEl = v.contentEl?.querySelector?.(".cm-editor");
      if (cmEl && cmEl.contains(document.activeElement)) continue;
      const vs = leaf.getViewState();
      if (vs?.state && vs.state.mode !== "preview") {
        leaf.setViewState({ ...vs, state: { ...vs.state, mode: "preview" } }, { focus: false });
      }
    }
  } catch (e) { console.warn("[daily-desk] lock preview failed", e); }
}
if (!window.__ddDeskModeHook) {
  window.__ddDeskModeHook = true;
  app.workspace.on("file-open", () => setTimeout(lockDeskToPreview, 120));
}
setTimeout(lockDeskToPreview, 200);
```
