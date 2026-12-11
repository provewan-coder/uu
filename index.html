from pathlib import Path
import json, textwrap, zipfile, os

root = Path("/mnt/data/careexpo")
(root / "data").mkdir(parents=True, exist_ok=True)
(root / "crawler").mkdir(parents=True, exist_ok=True)
(root / ".github" / "workflows").mkdir(parents=True, exist_ok=True)

files = {}

files["index.html"] = r'''<!doctype html>
<html lang="zh-Hant">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <meta name="description" content="CareExpo 全球輔具、長照、遠距醫療與智慧醫療展覽情報站。">
  <meta name="theme-color" content="#10283b">
  <title>CareExpo｜全球照護展覽情報站</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
<header class="site-header">
  <a class="brand" href="./" aria-label="CareExpo 首頁">
    <span class="brand-mark">✚</span><span>CareExpo<small>GLOBAL CARE EXHIBITION DIRECTORY</small></span>
  </a>
  <nav><a href="#exhibitions">展覽列表</a><a href="#about">關於平台</a><a href="https://github.com/" target="_blank" rel="noopener">GitHub</a></nav>
</header>

<main>
  <section class="hero">
    <div class="hero-inner">
      <p class="eyebrow">GLOBAL CARE & SMART HEALTH EXHIBITIONS</p>
      <h1>探索全球照護科技新趨勢</h1>
      <p class="hero-copy">掌握國內外輔具、長照、遠距醫療與智慧醫療展覽資訊。</p>
      <form id="search-form" class="searchbar" role="search">
        <span aria-hidden="true">⌕</span>
        <input id="keyword" type="search" placeholder="搜尋展覽名稱、國家、城市或關鍵字…" aria-label="搜尋展覽">
        <button type="submit">搜尋</button>
      </form>
      <div class="hero-tags"><span>Assistive Technology</span><span>Long-term Care</span><span>Telemedicine</span><span>Smart Healthcare</span></div>
    </div>
  </section>

  <section class="stats" aria-label="展覽統計">
    <div><strong id="stat-total">—</strong><span>收錄展覽</span></div>
    <div><strong id="stat-upcoming">—</strong><span>即將舉辦</span></div>
    <div><strong id="stat-countries">—</strong><span>國家／地區</span></div>
    <div><strong id="stat-updated">—</strong><span>資料更新</span></div>
  </section>

  <section class="content-section" id="exhibitions">
    <div class="section-heading">
      <div><p class="eyebrow dark">EXHIBITION DIRECTORY</p><h2>展覽資訊</h2><p class="muted">只呈現展覽、博覽會及相關產業實體／線上展會。</p></div>
      <button id="reset-filters" class="button button-light" type="button">清除篩選</button>
    </div>

    <div class="filter-panel">
      <label>產業分類<select id="category"><option value="">全部分類</option></select></label>
      <label>國家／地區<select id="country"><option value="">全部國家／地區</option></select></label>
      <label>展覽狀態<select id="status"><option value="">全部狀態</option><option value="upcoming">即將舉辦</option><option value="ongoing">展覽中</option><option value="past">已結束</option></select></label>
      <label>舉辦月份<input id="month" type="month"></label>
      <label>排序<select id="sort"><option value="date-asc">日期：由近到遠</option><option value="date-desc">日期：由遠到近</option><option value="name-asc">名稱：A–Z</option><option value="country-asc">國家：A–Z</option></select></label>
    </div>

    <div class="results-bar"><p id="results-count">載入展覽資料中…</p><p class="source-note">資料來源以主辦單位官方公告為準</p></div>
    <div id="exhibition-grid" class="exhibition-grid" aria-live="polite"></div>
    <div id="empty-state" class="empty-state" hidden><div>⌕</div><h3>找不到符合條件的展覽</h3><p>試試其他關鍵字或清除篩選條件。</p></div>
    <p id="load-error" class="error-message" hidden>目前無法讀取展覽資料，請稍後重新整理。</p>
  </section>

  <section class="about-section" id="about">
    <div><p class="eyebrow">ABOUT CAREEXPO</p><h2>讓產業展覽資訊<br>更容易被找到。</h2></div>
    <p>CareExpo 聚焦輔具、長期照護、遠距醫療與智慧醫療展覽。資料由自動化工作流程定期蒐集與整理，並保留來源連結及更新時間，方便讀者回到主辦單位確認最新資訊。</p>
  </section>
</main>

<footer><a class="footer-brand" href="./">CareExpo</a><span>展期、地點及參觀規定可能異動，請以主辦單位官方公告為準。</span><span>© <span id="year"></span> CareExpo</span></footer>
<script src="script.js"></script>
</body>
</html>'''

files["style.css"] = r'''@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Noto+Sans+TC:wght@400;500;600;700;800&display=swap');
:root{--navy:#10283b;--teal:#2f9d8d;--ink:#172b3a;--muted:#71808b;--line:#e4eaed;--paper:#f5f8f8;--white:#fff}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:#fff;color:var(--ink);font-family:"DM Sans","Noto Sans TC",sans-serif;line-height:1.6}
a{color:inherit}.site-header{height:76px;padding:0 max(5vw,24px);display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);background:#fff}
.brand{display:flex;gap:11px;align-items:center;text-decoration:none;font-weight:800;font-size:21px;letter-spacing:-.5px}.brand small{display:block;font-size:8px;letter-spacing:1.35px;color:#82909a;font-weight:600}.brand-mark{width:36px;height:36px;border-radius:11px;background:var(--teal);color:#fff;display:grid;place-items:center;font-size:23px}
nav{display:flex;gap:28px;font-size:13px;color:#53636e}nav a{text-decoration:none}nav a:hover{color:var(--teal)}
.hero{background:linear-gradient(110deg,rgba(13,37,55,.98),rgba(21,64,77,.94)),radial-gradient(circle at 80% 20%,#387d7b,transparent 40%);color:white;padding:78px 24px 72px}.hero-inner{max-width:1120px;margin:auto}.eyebrow{font-size:10px;letter-spacing:2px;font-weight:700;color:#7fd3c4;margin:0 0 14px}.hero h1{font-size:clamp(32px,5vw,54px);line-height:1.2;letter-spacing:-1.6px;margin:0 0 16px}.hero-copy{color:#d0dfe4;font-size:16px;margin:0 0 30px}.searchbar{height:58px;max-width:680px;background:white;border-radius:9px;display:flex;align-items:center;padding:6px 7px 6px 18px;color:#62727d;gap:12px}.searchbar span{font-size:28px}.searchbar input{border:0;outline:0;flex:1;min-width:0;font:inherit;color:var(--ink)}.searchbar button,.button{border:0;border-radius:7px;padding:12px 22px;background:var(--teal);color:#fff;font:600 13px inherit;cursor:pointer}.searchbar button:hover{background:#237e72}.hero-tags{display:flex;flex-wrap:wrap;gap:9px;margin-top:20px}.hero-tags span{font-size:10px;color:#d6e6e8;border:1px solid #54717c;border-radius:30px;padding:5px 11px}
.stats{max-width:1120px;margin:-1px auto 0;padding:26px 24px;display:grid;grid-template-columns:repeat(4,1fr);border-bottom:1px solid var(--line)}.stats div{display:flex;flex-direction:column;gap:2px;padding-left:25px;border-left:1px solid var(--line)}.stats div:first-child{border:0;padding-left:0}.stats strong{font-size:25px;color:var(--navy)}.stats span{font-size:11px;color:var(--muted)}
.content-section{max-width:1120px;margin:0 auto;padding:68px 24px 80px}.section-heading{display:flex;justify-content:space-between;align-items:end;margin-bottom:27px}.eyebrow.dark{color:var(--teal)}h2{font-size:30px;letter-spacing:-.8px;margin:0 0 5px}.muted{font-size:13px;color:var(--muted);margin:0}.button-light{background:#eef4f3;color:#326e68}.button-light:hover{background:#e1eeeb}
.filter-panel{display:grid;grid-template-columns:1.2fr 1fr 1fr 1fr 1.2fr;gap:12px;padding:18px;background:#f6f8f8;border:1px solid var(--line);border-radius:10px}.filter-panel label{display:flex;flex-direction:column;gap:6px;font-size:11px;font-weight:700;color:#52636e}.filter-panel select,.filter-panel input{width:100%;height:40px;border:1px solid #dce4e6;border-radius:6px;background:white;padding:0 10px;color:#334650;font:12px inherit;outline-color:var(--teal)}
.results-bar{display:flex;justify-content:space-between;align-items:center;margin:25px 0 15px}.results-bar p{font-size:12px;color:var(--muted);margin:0}.results-bar #results-count{font-weight:700;color:#314550}.exhibition-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:17px}.event-card{border:1px solid var(--line);border-radius:10px;padding:20px;display:flex;flex-direction:column;min-height:260px;transition:.2s;background:white}.event-card:hover{transform:translateY(-3px);box-shadow:0 10px 28px #1b39400d;border-color:#b9d8d2}.card-top{display:flex;justify-content:space-between;gap:8px;align-items:center;margin-bottom:17px}.category-pill,.status-pill{font-size:10px;border-radius:30px;padding:5px 9px;background:#eaf5f2;color:#28796e;white-space:nowrap}.status-pill.ongoing{background:#fff4df;color:#996a19}.status-pill.past{background:#f0f1f2;color:#7d858b}.event-card h3{font-size:17px;line-height:1.45;margin:0 0 7px}.event-card .english-name{font-size:11px;color:#89959b;margin:0 0 15px}.event-meta{display:grid;gap:7px;margin-top:auto;padding-top:12px}.event-meta div{font-size:11px;color:#687983;display:flex;gap:8px}.event-meta b{font-weight:600;color:#435762}.card-bottom{border-top:1px solid #edf0f1;margin-top:15px;padding-top:13px;display:flex;justify-content:space-between;align-items:center}.card-bottom small{font-size:10px;color:#99a3a8}.card-bottom a{font-size:11px;text-decoration:none;color:#238879;font-weight:700}.card-bottom a:hover{text-decoration:underline}
.empty-state{text-align:center;padding:60px 20px;color:var(--muted)}.empty-state div{font-size:35px}.empty-state h3{color:var(--ink);margin:8px}.empty-state p{font-size:13px}.error-message{color:#a33;text-align:center;font-size:13px}
.about-section{background:var(--navy);color:white;padding:58px max( calc((100% - 1072px)/2),24px);display:grid;grid-template-columns:1fr 1fr;gap:70px;align-items:center}.about-section h2{font-size:30px;line-height:1.4}.about-section>p{font-size:13px;color:#c5d5dc;line-height:2;margin:0}
footer{max-width:1120px;margin:auto;padding:25px 24px;display:flex;justify-content:space-between;align-items:center;gap:20px;color:#8b989e;font-size:10px}.footer-brand{font-size:16px;font-weight:800;color:var(--navy);text-decoration:none}
@media(max-width:850px){.filter-panel{grid-template-columns:repeat(2,1fr)}.exhibition-grid{grid-template-columns:repeat(2,1fr)}.about-section{gap:30px;padding:48px 24px}}
@media(max-width:600px){.site-header{height:64px}nav{gap:13px;font-size:11px}nav a:last-child{display:none}.brand{font-size:18px}.hero{padding:58px 22px}.hero-copy{font-size:14px}.stats{grid-template-columns:repeat(2,1fr);gap:18px}.stats div:nth-child(3){border:0;padding-left:0}.content-section{padding:48px 18px}.section-heading{align-items:start;gap:12px}.section-heading h2{font-size:26px}.filter-panel{grid-template-columns:1fr 1fr;padding:13px;gap:10px}.exhibition-grid{grid-template-columns:1fr}.event-card{min-height:235px}.results-bar{align-items:start;gap:8px;flex-direction:column}.about-section{grid-template-columns:1fr;gap:15px}footer{align-items:flex-start;flex-direction:column;gap:8px}}
'''

files["script.js"] = r'''const DATA_URL = "data/exhibitions.json";
const state = { all: [], filtered: [] };
const $ = (id) => document.getElementById(id);
const categories = {
  assistive: "輔具展覽", long_term_care: "長照展覽",
  telemedicine: "遠距醫療", smart_healthcare: "智慧醫療",
  general_medical: "綜合醫療"
};
const today = new Date(); today.setHours(0,0,0,0);
const dateFmt = new Intl.DateTimeFormat("zh-TW", {year:"numeric",month:"2-digit",day:"2-digit"});

function parseDate(value) {
  if (!value) return null;
  const d = new Date(`${value}T00:00:00`);
  return Number.isNaN(d.getTime()) ? null : d;
}
function statusOf(event) {
  const start = parseDate(event.start_date), end = parseDate(event.end_date || event.start_date);
  if (!start || !end) return "unknown";
  if (today < start) return "upcoming";
  if (today > end) return "past";
  return "ongoing";
}
function statusLabel(status) {
  return ({upcoming:"即將舉辦",ongoing:"展覽中",past:"已結束",unknown:"日期待確認"})[status] || status;
}
function dateLabel(event) {
  const start = event.start_date, end = event.end_date;
  if (!start) return "日期待確認";
  if (!end || end === start) return dateFmt.format(parseDate(start));
  return `${dateFmt.format(parseDate(start))} – ${dateFmt.format(parseDate(end))}`;
}
function populateFilters() {
  const cats = [...new Set(state.all.flatMap(e => e.categories || []))].sort();
  cats.forEach(c => $("category").add(new Option(categories[c] || c, c)));
  const countries = [...new Set(state.all.map(e => e.country).filter(Boolean))].sort((a,b)=>a.localeCompare(b));
  countries.forEach(c => $("country").add(new Option(c,c)));
}
function render() {
  const keyword = $("keyword").value.trim().toLocaleLowerCase();
  const category = $("category").value, country = $("country").value;
  const status = $("status").value, month = $("month").value;
  let list = state.all.filter(e => {
    const haystack = [e.name_zh,e.name_en,e.country,e.city,e.venue,e.description,...(e.categories||[])].join(" ").toLocaleLowerCase();
    const s = statusOf(e);
    const monthMatch = !month || (e.start_date || "").startsWith(month) || (e.end_date || "").startsWith(month);
    return (!keyword || haystack.includes(keyword)) &&
      (!category || (e.categories||[]).includes(category)) &&
      (!country || e.country === country) && (!status || s === status) && monthMatch;
  });
  const sort = $("sort").value;
  list.sort((a,b) => {
    if (sort === "name-asc") return (a.name_zh||a.name_en||"").localeCompare(b.name_zh||b.name_en||"");
    if (sort === "country-asc") return (a.country||"").localeCompare(b.country||"");
    const da = a.start_date || "9999-99-99", db = b.start_date || "9999-99-99";
    return sort === "date-desc" ? db.localeCompare(da) : da.localeCompare(db);
  });
  state.filtered = list;
  $("results-count").textContent = `找到 ${list.length} 筆展覽`;
  $("empty-state").hidden = list.length !== 0;
  const grid = $("exhibition-grid");
  grid.innerHTML = list.map(cardHTML).join("");
}
function escapeHTML(value="") {
  return String(value).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
function cardHTML(e) {
  const s = statusOf(e);
  const cats = (e.categories||[]).map(c=>categories[c]||c).join("・") || "醫療照護";
  const name = e.name_zh || e.name_en || "未命名展覽";
  const english = e.name_en && e.name_zh ? `<p class="english-name">${escapeHTML(e.name_en)}</p>` : "";
  const source = e.official_url || e.source_url || "#";
  const venue = [e.city,e.venue].filter(Boolean).join("・") || "地點待確認";
  const verified = e.verification === "official" ? "官方來源" : "來源資訊";
  return `<article class="event-card">
    <div class="card-top"><span class="category-pill">${escapeHTML(cats)}</span><span class="status-pill ${s}">${statusLabel(s)}</span></div>
    <h3>${escapeHTML(name)}</h3>${english}
    <div class="event-meta">
      <div>▦ <b>${escapeHTML(dateLabel(e))}</b></div>
      <div>⌖ ${escapeHTML([e.country,venue].filter(Boolean).join("・"))}</div>
    </div>
    <div class="card-bottom"><small>${verified}${e.updated_at ? " · 更新 "+escapeHTML(e.updated_at.slice(0,10)) : ""}</small><a href="${escapeHTML(source)}" target="_blank" rel="noopener noreferrer">官方展覽資訊 ↗</a></div>
  </article>`;
}
function updateStats(meta) {
  $("stat-total").textContent = state.all.length;
  $("stat-upcoming").textContent = state.all.filter(e=>statusOf(e)==="upcoming").length;
  $("stat-countries").textContent = new Set(state.all.map(e=>e.country).filter(Boolean)).size;
  $("stat-updated").textContent = meta.last_updated ? meta.last_updated.slice(0,10) : "—";
}
async function init() {
  $("year").textContent = new Date().getFullYear();
  try {
    const response = await fetch(DATA_URL, {cache:"no-store"});
    if (!response.ok) throw new Error("資料讀取失敗");
    const payload = await response.json();
    state.all = (payload.exhibitions || []).filter(e => e && (e.name_zh || e.name_en));
    populateFilters(); updateStats(payload.meta || {}); render();
  } catch (err) {
    console.error(err); $("load-error").hidden = false;
    $("results-count").textContent = "展覽資料暫時無法載入";
    $("empty-state").hidden = true;
  }
}
["category","country","status","month","sort"].forEach(id => $(id).addEventListener("change",render));
$("keyword").addEventListener("input",render);
$("search-form").addEventListener("submit",e=>{e.preventDefault();render();});
$("reset-filters").addEventListener("click",()=>{
  ["keyword","category","country","status","month"].forEach(id=>$(id).value="");
  $("sort").value="date-asc"; render();
});
init();
'''

files["data/exhibitions.json"] = json.dumps({
  "meta": {"last_updated": None, "total": 0, "note": "尚未蒐集到通過基本展覽條件的資料。"},
  "exhibitions": []
}, ensure_ascii=False, indent=2)

files["crawler/sources.json"] = json.dumps({
  "settings": {
    "language": "zh-en",
    "require_event_dates": True,
    "max_items_per_source": 100,
    "request_timeout_seconds": 25,
    "user_agent": "CareExpoBot/1.0 (+GitHub Actions; exhibition directory)"
  },
  "sources": [
    {
      "id": "google-news-tw-assistive",
      "name": "Google News RSS - Taiwan assistive technology exhibitions",
      "type": "rss",
      "url": "https://news.google.com/rss/search?q=%28%E8%BC%94%E5%85%B7+OR+%E5%BE%A9%E健+OR+%E7%A6%8F%E7%A5%89%29+%28%E5%B1%95%E8%A6%BD+OR+%E5%8D%9A%E8%A6%BD%E6%9C%83%29&hl=zh-TW&gl=TW&ceid=TW:zh-Hant",
      "categories": ["assistive"],
      "country_hint": "台灣",
      "verification": "discovery"
    },
    {
      "id": "google-news-global-care",
      "name": "Google News RSS - Global care technology exhibitions",
      "type": "rss",
      "url": "https://news.google.com/rss/search?q=%28assistive+technology+OR+elderly+care+OR+long-term+care%29+%28exhibition+OR+expo+OR+trade+show%29&hl=en-US&gl=US&ceid=US:en",
      "categories": ["assistive", "long_term_care"],
      "verification": "discovery"
    },
    {
      "id": "google-news-telemedicine",
      "name": "Google News RSS - Telemedicine exhibitions",
      "type": "rss",
      "url": "https://news.google.com/rss/search?q=%28telemedicine+OR+digital+health%29+%28exhibition+OR+expo+OR+trade+show%29&hl=en-US&gl=US&ceid=US:en",
      "categories": ["telemedicine"],
      "verification": "discovery"
    },
    {
      "id": "google-news-smart-health",
      "name": "Google News RSS - Smart healthcare exhibitions",
      "type": "rss",
      "url": "https://news.google.com/rss/search?q=%28smart+healthcare+OR+medical+technology+OR+smart+hospital%29+%28exhibition+OR+expo+OR+trade+show%29&hl=en-US&gl=US&ceid=US:en",
      "categories": ["smart_healthcare", "general_medical"],
      "verification": "discovery"
    }
  ],
  "source_notes": [
    "RSS discovery feeds are discovery channels, not proof of an official event date.",
    "For higher confidence, add organizer-owned RSS, ICS, JSON or HTML sources and set verification to official.",
    "RSS entries without a confidently parsed future/current event date are not published to the public directory."
  ]
}, ensure_ascii=False, indent=2)

files["crawler/requirements.txt"] = """feedparser==6.0.11
requests==2.32.3
beautifulsoup4==4.12.3
python-dateutil==2.9.0.post0
dateparser==1.2.0
"""

files["crawler/main.py"] = r'''#!/usr/bin/env python3
"""CareExpo exhibition collector.

Supports RSS/Atom, ICS calendars, JSON feeds, and configurable HTML pages.
Only records that look like exhibitions and have an event date are published.
RSS discovery results are marked as discovery; organizer feeds can be marked official.
"""
from __future__ import annotations
import hashlib
import json
import logging
import os
import re
import sys
from datetime import date, datetime, timezone
from pathlib import Path
from urllib.parse import urlparse
import requests
import feedparser
import dateparser
from dateparser.search import search_dates
from bs4 import BeautifulSoup
from dateutil import parser as dateutil_parser

ROOT = Path(__file__).resolve().parents[1]
CONFIG_PATH = ROOT / "crawler" / "sources.json"
OUTPUT_PATH = ROOT / "data" / "exhibitions.json"
LOG = logging.getLogger("careexpo")

EXHIBITION_TERMS = re.compile(
    r"\b(exhibition|expo|exposition|trade show|trade fair|conference\s*&\s*exhibition)\b|"
    r"(展覽|博覽會|展会|展覽會|展销会)", re.I
)
SECTOR_TERMS = re.compile(
    r"(assistive|rehabilitation|accessibility|elderly care|aged care|long.?term care|"
    r"nursing|caregiving|telemedicine|telehealth|digital health|smart healthcare|"
    r"medical device|medical technology|hospital technology|"
    r"輔具|復健|復康|長照|長期照護|高齡|老人照護|遠距醫療|遠距照護|"
    r"智慧醫療|智慧醫院|醫療器材|醫療科技)", re.I
)
CATEGORY_RULES = {
    "assistive": re.compile(r"(assistive|rehabilitation|accessibility|mobility|wheelchair|輔具|復健|復康|無障礙)", re.I),
    "long_term_care": re.compile(r"(elderly|aged care|long.?term care|nursing|caregiving|senior care|長照|長期照護|高齡|老人照護|護理)", re.I),
    "telemedicine": re.compile(r"(telemedicine|telehealth|remote patient|遠距醫療|遠距照護|遠距診療)", re.I),
    "smart_healthcare": re.compile(r"(smart healthcare|digital health|AI healthcare|smart hospital|智慧醫療|智慧醫院|數位健康|醫療AI)", re.I),
    "general_medical": re.compile(r"(medical device|medical technology|healthcare|醫療器材|醫療科技|醫療展)", re.I),
}
DATE_RANGE_PATTERNS = [
    re.compile(r"(?P<a>20\d{2}[./年-]\d{1,2}[./月-]\d{1,2}日?)\s*(?:至|到|–|—|~|～|-|to)\s*(?P<b>20\d{2}[./年-]\d{1,2}[./月-]\d{1,2}日?)", re.I),
    re.compile(r"(?P<a>\d{1,2}[./月-]\d{1,2}日?)\s*(?:至|到|–|—|~|～|-|to)\s*(?P<b>\d{1,2}[./月-]\d{1,2}日?)"),
]
DATE_TOKEN = re.compile(r"20\d{2}[./年-]\d{1,2}[./月-]\d{1,2}日?|\d{1,2}[./月-]\d{1,2}日?")

def iso_date(value):
    if not value:
        return None
    try:
        dt = dateutil_parser.parse(str(value), fuzzy=True, yearfirst=True)
        return dt.date().isoformat()
    except Exception:
        return None

def parse_event_dates(text):
    """Extract explicit event dates; never substitute the RSS publication date."""
    text = BeautifulSoup(text or "", "html.parser").get_text(" ", strip=True)
    for pattern in DATE_RANGE_PATTERNS:
        match = pattern.search(text)
        if match:
            a, b = match.group("a"), match.group("b")
            start = iso_date(a)
            if len(re.findall(r"20\d{2}", b)) == 0:
                year = date.fromisoformat(start).year if start else datetime.now().year
                b = f"{year}-{b}"
            end = iso_date(b)
            if start and end:
                # If a short range crosses a year boundary, adjust end year.
                if end < start and len(re.findall(r"20\d{2}", match.group("b"))) == 0:
                    end = f"{int(start[:4])+1}{end[4:]}"
                return start, end
    # Single explicit date. Avoid using feed publication metadata.
    matches = search_dates(text, languages=["zh-TW", "en"], settings={
        "PREFER_DATES_FROM": "future", "RETURN_AS_TIMEZONE_AWARE": False,
        "STRICT_PARSING": True
    }) or []
    for phrase, dt in matches:
        if DATE_TOKEN.search(phrase) or re.search(r"\b20\d{2}\b", phrase):
            d = dt.date().isoformat()
            return d, d
    return None, None

def clean_text(value):
    return BeautifulSoup(str(value or ""), "html.parser").get_text(" ", strip=True).strip()

def infer_country(text, hint=None):
    if hint:
        return hint
    mapping = [
        (r"\bTaiwan\b|台灣|臺灣", "台灣"), (r"\bJapan\b|日本", "日本"),
        (r"\bKorea\b|韓國|南韓", "韓國"), (r"\bGermany\b|德國", "德國"),
        (r"\bUnited States\b|\bUSA\b|\bUS\b|美國", "美國"),
        (r"\bSingapore\b|新加坡", "新加坡"), (r"\bChina\b|中國", "中國"),
        (r"\bThailand\b|泰國", "泰國"), (r"\bFrance\b|法國", "法國"),
        (r"\bUnited Kingdom\b|\bUK\b|英國", "英國"), (r"\bItaly\b|義大利", "義大利"),
        (r"\bSpain\b|西班牙", "西班牙"), (r"\bNetherlands\b|荷蘭", "荷蘭"),
        (r"\bSwitzerland\b|瑞士", "瑞士"), (r"\bAustralia\b|澳洲", "澳洲")
    ]
    for pattern, country in mapping:
        if re.search(pattern, text, re.I):
            return country
    return ""

def infer_city(text):
    cities = ["台北","台中","高雄","東京","大阪","京都","首爾","釜山","柏林","杜塞道夫",
              "慕尼黑","倫敦","巴黎","新加坡","紐約","芝加哥","拉斯維加斯","上海","深圳"]
    for city in cities:
        if city in text:
            return city
    return ""

def infer_categories(text, defaults):
    found = [key for key, pattern in CATEGORY_RULES.items() if pattern.search(text)]
    if not found:
        found = list(defaults or [])
    return list(dict.fromkeys(found))

def normalize_url(url):
    return (url or "").split("#")[0].strip()

def make_id(url, title):
    basis = normalize_url(url) or title
    return hashlib.sha1(basis.encode("utf-8")).hexdigest()[:16]

def event_record(title, summary, url, source, cfg, venue="", city="", country=""):
    title, summary = clean_text(title), clean_text(summary)
    combined = f"{title} {summary} {venue} {city} {country}"
    if not title or not EXHIBITION_TERMS.search(combined) or not SECTOR_TERMS.search(combined):
        return None
    start, end = parse_event_dates(combined)
    if cfg.get("require_event_dates", True) and not start:
        return None
    if not start:
        return None
    cats = infer_categories(combined, cfg.get("categories", []))
    if not cats:
        return None
    today = date.today().isoformat()
    # Drop events that ended more than 18 months ago; retain recent past editions for reference.
    if end and end < (date.today().replace(year=date.today().year-2).isoformat()):
        return None
    official_url = normalize_url(url)
    return {
        "id": make_id(official_url, title),
        "name_zh": title if re.search(r"[\u4e00-\u9fff]", title) else "",
        "name_en": title if not re.search(r"[\u4e00-\u9fff]", title) else "",
        "start_date": start, "end_date": end or start,
        "country": country or infer_country(combined, cfg.get("country_hint")),
        "city": city or infer_city(combined), "venue": clean_text(venue),
        "categories": cats, "official_url": official_url, "source_url": official_url,
        "description": summary[:500], "source_name": source.get("name", ""),
        "verification": cfg.get("verification", "discovery"),
        "updated_at": datetime.now(timezone.utc).isoformat()
    }

def fetch(session, url, timeout):
    response = session.get(url, timeout=timeout)
    response.raise_for_status()
    return response

def parse_rss(session, source, cfg, timeout):
    response = fetch(session, source["url"], timeout)
    feed = feedparser.parse(response.content)
    out = []
    for entry in feed.entries[:cfg.get("max_items_per_source", 100)]:
        title = entry.get("title", "")
        summary = entry.get("summary", "") or entry.get("description", "")
        link = entry.get("link", source["url"])
        rec = event_record(title, summary, link, source, cfg)
        if rec:
            out.append(rec)
    return out

def parse_json(session, source, cfg, timeout):
    response = fetch(session, source["url"], timeout)
    payload = response.json()
    rows = payload if isinstance(payload, list) else payload.get(source.get("items_path", "events"), [])
    out = []
    for row in rows[:cfg.get("max_items_per_source", 100)]:
        title = row.get(source.get("title_field", "title"), "")
        summary = row.get(source.get("summary_field", "description"), "")
        url = row.get(source.get("url_field", "url"), source["url"])
        combined = f"{title} {summary}"
        rec = event_record(title, combined, url, source, cfg,
                           venue=row.get(source.get("venue_field", "venue"), ""),
                           city=row.get(source.get("city_field", "city"), ""),
                           country=row.get(source.get("country_field", "country"), ""))
        if rec:
            rec["start_date"] = iso_date(row.get(source.get("start_field", "start_date"))) or rec["start_date"]
            rec["end_date"] = iso_date(row.get(source.get("end_field", "end_date"))) or rec["end_date"]
            out.append(rec)
    return out

def parse_ics(session, source, cfg, timeout):
    from dateutil.rrule import rrulestr
    from datetime import timedelta
    response = fetch(session, source["url"], timeout)
    text = response.text.replace("\r\n ", "").replace("\n ", "")
    blocks = re.findall(r"BEGIN:VEVENT(.*?)END:VEVENT", text, re.S)
    out = []
    for block in blocks[:cfg.get("max_items_per_source", 100)]:
        def field(name):
            m = re.search(rf"^{name}(?:;[^:]*)?:(.*)$", block, re.M)
            return m.group(1).strip() if m else ""
        title, desc, url = field("SUMMARY"), field("DESCRIPTION"), field("URL") or source["url"]
        raw_start, raw_end = field("DTSTART"), field("DTEND")
        def icsdate(v):
            if not v: return None
            v = v.split(":")[-1]
            try:
                return datetime.strptime(v[:8], "%Y%m%d").date().isoformat()
            except Exception: return None
        start, end = icsdate(raw_start), icsdate(raw_end)
        if start:
            desc += f" {start} {end or start}"
        rec = event_record(title, desc, url, source, cfg)
        if rec and start:
            rec["start_date"], rec["end_date"] = start, end or start
            out.append(rec)
    return out

def parse_html(session, source, cfg, timeout):
    response = fetch(session, source["url"], timeout)
    soup = BeautifulSoup(response.text, "html.parser")
    selector = source.get("item_selector", "article")
    out = []
    for item in soup.select(selector)[:cfg.get("max_items_per_source", 100)]:
        def text_for(key, default=""):
            selector = source.get(key)
            node = item.select_one(selector) if selector else None
            return node.get_text(" ", strip=True) if node else default
        title_node = item.select_one(source.get("title_selector", "h2, h3, a"))
        if not title_node: continue
        title = title_node.get_text(" ", strip=True)
        link_node = item.select_one(source.get("link_selector", "a[href]"))
        url = link_node.get("href", "") if link_node else source["url"]
        if url.startswith("/"):
            from urllib.parse import urljoin
            url = urljoin(source["url"], url)
        summary = text_for("summary_selector")
        rec = event_record(title, summary, url, source, cfg,
                           venue=text_for("venue_selector"), city=text_for("city_selector"),
                           country=text_for("country_selector", cfg.get("country_hint", "")))
        if rec: out.append(rec)
    return out

def load_existing():
    if OUTPUT_PATH.exists():
        try:
            return json.loads(OUTPUT_PATH.read_text(encoding="utf-8")).get("exhibitions", [])
        except Exception:
            LOG.exception("Could not read existing data")
    return []

def main():
    logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
    config = json.loads(CONFIG_PATH.read_text(encoding="utf-8"))
    settings = config.get("settings", {})
    session = requests.Session()
    session.headers.update({"User-Agent": settings.get("user_agent", "CareExpoBot/1.0")})
    timeout = settings.get("request_timeout_seconds", 25)
    records = {}
    for old in load_existing():
        if old.get("id"): records[old["id"]] = old
    successful = 0
    for source in config.get("sources", []):
        try:
            kind = source.get("type", "rss").lower()
            parser = {"rss":parse_rss,"atom":parse_rss,"json":parse_json,"ics":parse_ics,"html":parse_html}.get(kind)
            if not parser:
                LOG.warning("Skip unsupported source type %s", kind); continue
            found = parser(session, source, settings, timeout)
            successful += 1
            for item in found:
                # Prefer organizer-confirmed data over discovery-source duplicates.
                old = records.get(item["id"])
                if old and old.get("verification") == "official" and item.get("verification") != "official":
                    continue
                records[item["id"]] = item
            LOG.info("%s: %d qualifying entries", source.get("id"), len(found))
        except Exception as exc:
            LOG.warning("Source failed (%s): %s", source.get("id"), exc)
    ordered = sorted(records.values(), key=lambda x: (x.get("start_date") or "9999", x.get("name_zh") or x.get("name_en") or ""))
    payload = {
        "meta": {
            "last_updated": datetime.now(timezone.utc).isoformat(),
            "total": len(ordered),
            "sources_configured": len(config.get("sources", [])),
            "sources_successful": successful,
            "note": "自動蒐集結果；展期與地點請以主辦單位官方公告為準。"
        },
        "exhibitions": ordered
    }
    OUTPUT_PATH.parent.mkdir(parents=True, exist_ok=True)
    OUTPUT_PATH.write_text(json.dumps(payload, ensure_ascii=False, indent=2), encoding="utf-8")
    LOG.info("Wrote %d records to %s", len(ordered), OUTPUT_PATH)
    if successful == 0:
        LOG.error("All sources failed")
        sys.exit(1)

if __name__ == "__main__":
    main()
'''

files[".github/workflows/auto-update.yml"] = r'''name: Update exhibition data

on:
  schedule:
    # Daily at 02:20 UTC = 10:20 Taiwan time
    - cron: "20 2 * * *"
  workflow_dispatch:
  push:
    paths:
      - "crawler/**"
      - ".github/workflows/auto-update.yml"

permissions:
  contents: write

jobs:
  collect:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"
          cache-dependency-path: crawler/requirements.txt
      - name: Install dependencies
        run: pip install -r crawler/requirements.txt
      - name: Collect exhibition information
        run: python crawler/main.py
      - name: Commit updated data
        run: |
          if [[ -n "$(git status --porcelain data/exhibitions.json)" ]]; then
            git config user.name "github-actions[bot]"
            git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
            git add data/exhibitions.json
            git commit -m "chore: update exhibition data"
            git push
          else
            echo "No data changes."
          fi
'''

files[".github/workflows/deploy.yml"] = r'''name: Deploy CareExpo to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Configure Pages
        uses: actions/configure-pages@v5
      - name: Upload site artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: "."
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
'''

files["README.md"] = r'''# CareExpo｜全球照護展覽情報站

繁體中文＋英文介面架構，聚焦全球：
- 輔具展覽（Assistive Technology）
- 長照展覽（Long-term Care）
- 遠距醫療（Telemedicine）
- 智慧醫療（Smart Healthcare）
- 綜合醫療展（General Medical）

## 1. 專案內容

```text
careexpo/
├── index.html
├── style.css
├── script.js
├── data/exhibitions.json
├── crawler/main.py
├── crawler/sources.json
├── crawler/requirements.txt
└── .github/workflows/
    ├── auto-update.yml
    └── deploy.yml
```

## 2. 用 GitHub 架設

1. 登入 GitHub，建立一個新的 **Public repository**，名稱例如 `careexpo`。
2. 將本專案全部檔案上傳至 repository 根目錄，確認 `index.html` 位於根目錄。
3. 到 **Settings → Actions → General → Workflow permissions**，允許 workflow 讀寫 repository（Read and write permissions）。
4. 到 **Settings → Pages**，在 Build and deployment 選擇 **GitHub Actions**。
5. 到 **Actions**，手動執行 `Deploy CareExpo to GitHub Pages`。
6. 部署完成後，網站網址通常為 `https://你的GitHub帳號.github.io/careexpo/`。

## 3. 自動更新

`Update exhibition data` 每天台灣時間約 10:20 執行一次，也可在 Actions 手動觸發。

更新流程：
1. 讀取 `crawler/sources.json`。
2. 擷取 RSS/Atom、ICS、JSON 或可設定 CSS selector 的 HTML 頁面。
3. 篩選出包含展覽字詞與輔具／長照／遠距醫療／智慧醫療相關字詞的項目。
4. 必須能解析出明確展期，才寫入公開資料。
5. 以來源網址產生 ID，合併重複資料並更新 `data/exhibitions.json`。
6. GitHub Actions 自動 commit 更新資料；該 commit 會觸發 Pages 部署。

## 4. 加入官方資料來源

編輯 `crawler/sources.json` 的 `sources` 陣列。支援四種來源：

### RSS / Atom
```json
{
  "id": "organizer-rss",
  "name": "主辦單位 RSS",
  "type": "rss",
  "url": "https://example.org/events.xml",
  "categories": ["assistive"],
  "verification": "official"
}
```

### ICS 行事曆
```json
{
  "id": "organizer-calendar",
  "name": "主辦單位展覽行事曆",
  "type": "ics",
  "url": "https://example.org/calendar.ics",
  "categories": ["long_term_care"],
  "verification": "official"
}
```

### JSON API
```json
{
  "id": "organizer-api",
  "name": "主辦單位 API",
  "type": "json",
  "url": "https://example.org/api/events",
  "items_path": "events",
  "title_field": "title",
  "summary_field": "description",
  "url_field": "url",
  "start_field": "start_date",
  "end_field": "end_date",
  "country_field": "country",
  "city_field": "city",
  "venue_field": "venue",
  "categories": ["smart_healthcare"],
  "verification": "official"
}
```

### HTML（需確認網站允許自動讀取）
```json
{
  "id": "organizer-html",
  "name": "主辦單位展覽頁",
  "type": "html",
  "url": "https://example.org/exhibitions",
  "item_selector": ".event-card",
  "title_selector": "h2",
  "link_selector": "a[href]",
  "summary_selector": ".description",
  "venue_selector": ".venue",
  "categories": ["telemedicine"],
  "verification": "official"
}
```

`verification` 可設為 `official`（主辦單位官方來源）或 `discovery`（搜尋／發現來源）。只有確認由主辦單位提供的資料才應標記 `official`。

## 5. 重要資料品質說明

- 目前 `sources.json` 的 Google News RSS 是「發現型來源」，不是主辦單位官方資料庫。
- 自動程式只用 RSS 標題／摘要中的日期判斷展期，不把新聞發布日期直接當作展覽日期。
- RSS 摘要若沒有明確展期，該筆資料會被略過；因此初次執行可能沒有資料。
- 若要穩定涵蓋全球展覽，應持續加入主辦單位官方 RSS、ICS、API 或允許擷取的展覽頁面。
- HTML 擷取器是通用範本；不同網站的結構不同，必須針對其公開頁面設定 selector。
- 自動化不能保證每個國家／主辦單位都有公開資料介面，也不能保證即時捕捉臨時改期。網站卡片保留來源連結，訪客應以主辦單位公告為準。
- 請遵守來源網站服務條款、robots.txt、著作權及合理請求頻率；不要繞過登入、付費牆或反爬措施。

## 6. 本機測試

需要 Python 3.11：

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r crawler/requirements.txt
python crawler/main.py
```

開啟本機網站時，請在專案根目錄執行：

```bash
python -m http.server 8000
```

再瀏覽 `http://localhost:8000`。直接雙擊 `index.html` 可能因瀏覽器 fetch 安全限制而無法讀取 JSON。

## 7. GitHub Actions 注意事項

- GitHub Actions 的排程可能延遲，且公開 repository 的排程工作可能受 GitHub 服務負載影響。
- 若 workflow 沒有權限 push，請檢查 Workflow permissions 是否為 Read and write。
- Actions 預設排程使用 UTC；本專案 cron `20 2 * * *` 相當於台灣時間 10:20。
- GitHub Pages 公開網站不適合放置 API 金鑰、個資或機密資料。
'''

for rel, content in files.items():
    p = root / rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content, encoding="utf-8")

zip_path = Path("/mnt/data/CareExpo_GitHub_Project.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, Path("careexpo") / p.relative_to(root))

print(f"Created {len(files)} project files")
print(f"ZIP: {zip_path} ({zip_path.stat().st_size:,} bytes)")
print("Project folder:", root)
