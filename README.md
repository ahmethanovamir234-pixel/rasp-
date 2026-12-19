<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=360, initial-scale=1.0">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html {
    background: #0b0f19;
  }
  body {
    color: #fff;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    width: 360px;
    height: 175px;
    overflow: hidden;
    background-color: #0b0f19;
    background-image:
      radial-gradient(circle at 85% 20%, rgba(120, 80, 255, 0.45), transparent 55%),
      radial-gradient(circle at 15% 85%, rgba(0, 180, 255, 0.35), transparent 50%),
      linear-gradient(135deg, #0b0f19 0%, #161b33 50%, #1d1536 100%);
    background-repeat: no-repeat;
  }
  body.holiday-bg {
    background-color: #0d1f1a;
    background-image:
      radial-gradient(circle at 80% 15%, rgba(255, 200, 0, 0.35), transparent 50%),
      radial-gradient(circle at 20% 85%, rgba(0, 210, 120, 0.35), transparent 55%),
      linear-gradient(135deg, #0d1f1a 0%, #142b29 50%, #1c1838 100%);
  }
  body.newyear-bg {
    background-color: #1f0c1d;
    background-image:
      radial-gradient(circle at 85% 15%, rgba(255, 60, 100, 0.45), transparent 55%),
      radial-gradient(circle at 15% 85%, rgba(255, 215, 0, 0.4), transparent 55%),
      linear-gradient(135deg, #1f0c1d 0%, #2b1230 50%, #141936 100%);
  }
  table.main {
    width: 360px;
    height: 175px;
    border-collapse: collapse;
    table-layout: fixed;
  }
  td.left {
    width: 192px;
    padding: 12px 8px 12px 14px;
    vertical-align: top;
  }
  td.right {
    width: 168px;
    padding: 8px 10px;
    background: rgba(255, 255, 255, 0.06);
    border-left: 1px solid rgba(255, 255, 255, 0.12);
    vertical-align: middle;
  }
  .badge {
    color: #ffd60a;
    font-size: 9px;
    font-weight: bold;
    text-transform: uppercase;
    letter-spacing: 0.4px;
    margin-bottom: 4px;
    text-shadow: 0 1px 4px rgba(0,0,0,0.5);
  }
  .main-status {
    font-size: 15.5px;
    font-weight: bold;
    line-height: 1.15;
    margin-bottom: 3px;
    text-shadow: 0 1px 6px rgba(0,0,0,0.5);
  }
  .sub-status {
    color: #b8c0d4;
    font-size: 10.5px;
    line-height: 1.2;
    height: 26px;
    overflow: hidden;
  }
  table.timer {
    margin-top: 12px;
    border-collapse: collapse;
  }
  .ring-wrap {
    position: relative;
    width: 44px;
    height: 44px;
  }
  svg {
    transform: rotate(-90deg);
    width: 44px;
    height: 44px;
    display: block;
  }
  circle { fill: none; stroke-width: 4.5; }
  .bg-ring { stroke: rgba(255, 255, 255, 0.14); }
  .fg-ring { stroke: #32d74b; stroke-linecap: round; }
  .ring-text {
    position: absolute;
    top: 0; left: 0; width: 44px; height: 44px;
    line-height: 44px;
    text-align: center;
    font-size: 11px;
    font-weight: bold;
  }
  .t-info { padding-left: 9px; vertical-align: middle; }
  .t-label { color: #b8c0d4; font-size: 10px; }
  .t-val { font-size: 13px; font-weight: bold; margin-top: 1px; }
  .lesson-item {
    font-size: 11px;
    line-height: 1.42;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    color: #f2f4f8;
  }
  .room { color: #9ea8c0; }
  .active { color: #32d74b; font-weight: bold; }
  .past { color: rgba(255, 255, 255, 0.35); }
</style>
</head>
<body>
  <table class="main">
    <tr>
      <td class="left">
        <div class="badge" id="badge">6В</div>
        <div class="main-status" id="mainStatus">Загрузка...</div>
        <div class="sub-status" id="subStatus"></div>
        <table class="timer">
          <tr>
            <td>
              <div class="ring-wrap">
                <svg viewBox="0 0 46 46">
                  <circle class="bg-ring" cx="23" cy="23" r="19"></circle>
                  <circle class="fg-ring" id="progressRing" cx="23" cy="23" r="19" stroke-dasharray="119.38" stroke-dashoffset="0"></circle>
                </svg>
                <div class="ring-text" id="ringText">--</div>
              </div>
            </td>
            <td class="t-info">
              <div class="t-label" id="timerLabel">До начала</div>
              <div class="t-val" id="timerVal">--</div>
            </td>
          </tr>
        </table>
      </td>
      <td class="right" id="lessonList"></td>
    </tr>
  </table>

<script>
const bells = [
  { num: 1, start: "08:30", end: "09:15" },
  { num: 2, start: "09:25", end: "10:10" },
  { num: 3, start: "10:20", end: "11:05" },
  { num: 4, start: "11:20", end: "12:05" },
  { num: 5, start: "12:25", end: "13:10" },
  { num: 6, start: "13:25", end: "14:10" },
  { num: 7, start: "14:20", end: "15:05" }
];

function getIcon(name) {
  const n = name.toLowerCase();
  if (n.includes("разг")) return "💬";
  if (n.includes("фр") || n.includes("англ") || n.includes("яз")) return "🗣️";
  if (n.includes("рус")) return "✍️";
  if (n.includes("лит")) return "📖";
  if (n.includes("ист")) return "🏛️";
  if (n.includes("мат") || n.includes("алг") || n.includes("геом")) return "📐";
  if (n.includes("физ-ра") || n.includes("физк")) return "🏃";
  if (n.includes("био") || n.includes("окр")) return "🌿";
  if (n.includes("геог")) return "🌍";
  if (n.includes("изо") || n.includes("рис")) return "🎨";
  if (n.includes("муз")) return "🎵";
  if (n.includes("техн") || n.includes("труд")) return "🛠️";
  if (n.includes("инф")) return "💻";
  return "📘";
}

function formatLessonText(l) {
  return l.room ? `${l.name} (${l.room})` : l.name;
}

const schedule = {
  1: [
    { name: "Разговоры о важном", room: "40" },
    { name: "География", room: "31" },
    { name: "Математика", room: "40" },
    { name: "Лит-ра", room: "21" },
    { name: "Фр. язык", room: "34/17" },
    { name: "Рус. язык", room: "10" }
  ],
  2: [
    { name: "Фр. язык", room: "17/34" },
    { name: "Род. язык", room: "7/29" },
    { name: "Лит-ра", room: "18" },
    { name: "История", room: "15" },
    { name: "Рус. язык", room: "10" }
  ],
  3: [
    { name: "Фр. язык", room: "17/34" },
    { name: "Род. язык", room: "7/29" },
    { name: "Лит-ра", room: "18" },
    { name: "История", room: "15" },
    { name: "Рус. язык", room: "10" }
  ],
  4: [
    { name: "Фр. язык", room: "17/34" },
    { name: "Род. язык", room: "7/29" },
    { name: "Лит-ра", room: "18" },
    { name: "История", room: "15" },
    { name: "Рус. язык", room: "10" }
  ],
  5: [
    { name: "Фр. язык", room: "17/34" },
    { name: "Род. язык", room: "7/29" },
    { name: "Лит-ра", room: "18" },
    { name: "История", room: "15" },
    { name: "Рус. язык", room: "10" }
  ],
  6: [
    { name: "Математика", room: "40" },
    { name: "Физ-ра", room: "" },
    { name: "Биология", room: "41" },
    { name: "История", room: "15" }
  ]
};

const daysNames = ["ВОСКРЕСЕНЬЕ", "ПОНЕДЕЛЬНИК", "ВТОРНИК", "СРЕДА", "ЧЕТВЕРГ", "ПЯТНИЦА", "СУББОТА"];

function toMin(t) {
  const parts = t.split(":");
  return Number(parts[0]) * 60 + Number(parts[1]);
}

function formatDiff(mins) {
  const h = Math.floor(mins / 60);
  const m = mins % 60;
  if (h > 0) return { short: h + "ч", full: h + " ч " + m + " мин" };
  return { short: m + "м", full: m + " мин" };
}

function updateWidget() {
  const now = new Date();
  const month = now.getMonth();
  const date = now.getDate();
  const year = now.getFullYear();

  const badgeEl = document.getElementById("badge");
  const mainEl = document.getElementById("mainStatus");
  const subEl = document.getElementById("subStatus");
  const ringTextEl = document.getElementById("ringText");
  const timerLabelEl = document.getElementById("timerLabel");
  const timerValEl = document.getElementById("timerVal");
  const ringEl = document.getElementById("progressRing");
  const listEl = document.getElementById("lessonList");
  const circumference = 119.38;

  document.body.className = "";

  if (month === 0 && date === 1) {
    document.body.className = "newyear-bg";
    badgeEl.innerText = "1 ЯНВАРЯ • " + year + " ГОД";
    mainEl.innerText = "С Новым годом! 🎄";
    subEl.innerText = "Пусть в новом году всё будет на пятёрки ✨";
    ringTextEl.innerText = "🥳";
    ringEl.style.stroke = "#ffd60a";
    ringEl.style.strokeDashoffset = 0;
    timerLabelEl.innerText = "Праздник";
    timerValEl.innerText = "С Новым " + year + "!";
    listEl.innerHTML =
      '<div class="lesson-item">🎄 Ура, наступил ' + year + '!</div>' +
      '<div class="lesson-item">🎁 Желаем крутых побед</div>' +
      '<div class="lesson-item">❄️ Отличных каникул</div>' +
      '<div class="lesson-item">✨ Исполнения желаний</div>' +
      '<div class="lesson-item">🍊 Мандаринов и отдыха</div>';
    return;
  }

  if ((month === 11 && date >= 27) || (month === 0 && date >= 2 && date <= 10)) {
    document.body.className = "holiday-bg";
    const targetYear = month === 11 ? year + 1 : year;
    const newYear = new Date(targetYear, 0, 1, 0, 0, 0);
    const diffMs = newYear - now;

    badgeEl.innerText = "6В • ЗИМНИЕ КАНИКУЛЫ";
    mainEl.innerText = "Ура, каникулы! 🎉";
    subEl.innerText = "Никаких уроков — отдыхай и набирайся сил ❄️";
    ringEl.style.stroke = "#32d74b";

    if (diffMs > 0) {
      const totalMins = Math.floor(diffMs / 60000);
      const daysLeft = Math.floor(totalMins / 1440);
      const hoursLeft = Math.floor((totalMins % 1440) / 60);
      ringTextEl.innerText = daysLeft > 0 ? daysLeft + "д" : hoursLeft + "ч";
      timerLabelEl.innerText = "До Нового года";
      timerValEl.innerText = daysLeft > 0 ? daysLeft + " дн. " + hoursLeft + " ч" : hoursLeft + " ч " + (totalMins % 60) + " мин";
      ringEl.style.strokeDashoffset = circumference * Math.max(0.05, Math.min(1, daysLeft / 5));
    } else {
      ringTextEl.innerText = "❄️";
      timerLabelEl.innerText = "Статус";
      timerValEl.innerText = "Отдыхаем!";
      ringEl.style.strokeDashoffset = 0;
    }

    listEl.innerHTML =
      '<div class="lesson-item active">🎉 Каникулы начались!</div>' +
      '<div class="lesson-item">🛌 Высыпаться до обеда</div>' + 
