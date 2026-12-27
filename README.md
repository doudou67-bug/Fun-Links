<!DOCTYPE html>
<html lang="zh-CN" data-theme="dark" data-lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>我做的网址集合</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;700;900&display=swap">
<style>
  :root{
    --bg:#07080c;
    --bg-soft:#0d0f16;
    --text:#eef1f7;
    --muted:#8b93a7;
    --dim:#5d6478;
    --line:rgba(255,255,255,.09);
    --line-strong:rgba(255,255,255,.18);
    --nav-bg:rgba(7,8,12,.72);
    --card-bg:linear-gradient(160deg,rgba(255,255,255,.075),rgba(255,255,255,.022) 46%,rgba(255,255,255,.04));
    --card-hover-bg:linear-gradient(160deg,rgba(255,255,255,.10),rgba(255,255,255,.03) 46%,rgba(255,255,255,.05));
    --card-title:#f4f6fb;
    --card-desc:#98a0b4;
    --foot-line:rgba(255,255,255,.07);
    --chip-hover-bg:rgba(255,255,255,.06);
    --on-chip-bg:#eef1f7;
    --on-chip-fg:#0a0b10;
    --search-bg:rgba(255,255,255,.04);
    --grid-line:rgba(255,255,255,.035);
    --glow-a:rgba(139,92,246,.28);
    --glow-b:rgba(34,211,238,.20);
    --glow-c:rgba(244,114,182,.14);
    --tag-color:color-mix(in srgb,var(--accent) 86%,#ffffff);
    --accent: #8b5cf6;
    --radius:20px;
  }
  [data-theme="light"]{
    --bg:#f4f5fa;
    --bg-soft:#ffffff;
    --text:#11131b;
    --muted:#565e72;
    --dim:#858da1;
    --line:rgba(12,16,28,.12);
    --line-strong:rgba(12,16,28,.26);
    --nav-bg:rgba(244,245,250,.8);
    --card-bg:#ffffff;
    --card-hover-bg:#ffffff;
    --card-title:#141721;
    --card-desc:#5a6276;
    --foot-line:rgba(12,16,28,.09);
    --chip-hover-bg:rgba(12,16,28,.06);
    --on-chip-bg:#141721;
    --on-chip-fg:#f7f8fc;
    --search-bg:#ffffff;
    --grid-line:rgba(15,20,35,.05);
    --glow-a:rgba(139,92,246,.16);
    --glow-b:rgba(34,211,238,.12);
    --glow-c:rgba(244,114,182,.10);
    --tag-color:color-mix(in srgb,var(--accent) 74%,#05070d);
  }

  *{box-sizing:border-box;margin:0;padding:0;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:"Noto Sans SC",-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",system-ui,sans-serif;
    line-height:1.6;
    min-height:100vh;
    overflow-x:hidden;
    -webkit-font-smoothing:antialiased;
    transition:background-color .35s ease,color .35s ease;
  }

  .backdrop{
    position:fixed;inset:0;z-index:0;pointer-events:none;
    background:
      radial-gradient(900px 520px at 12% -6%, var(--glow-a), transparent 62%),
      radial-gradient(820px 480px at 88% 2%, var(--glow-b), transparent 60%),
      radial-gradient(760px 520px at 50% 108%, var(--glow-c), transparent 65%);
  }
  .grain{
    position:fixed;inset:0;z-index:0;pointer-events:none;opacity:.4;
    background-image:
      linear-gradient(var(--grid-line) 1px, transparent 1px),
      linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
    background-size:56px 56px;
    mask-image:radial-gradient(circle at 50% 20%, #000 0%, transparent 78%);
    -webkit-mask-image:radial-gradient(circle at 50% 20%, #000 0%, transparent 78%);
  }

  .nav{
    position:sticky;top:0;z-index:20;
    display:flex;align-items:center;justify-content:space-between;gap:16px;
    padding:14px clamp(16px,4vw,48px);
    background:var(--nav-bg);
    backdrop-filter:blur(18px) saturate(140%);
    -webkit-backdrop-filter:blur(18px) saturate(140%);
    border-bottom:1px solid var(--line);
  }
  .brand{display:flex;align-items:center;gap:10px;text-decoration:none;color:var(--text);}
  .brand-mark{
    width:26px;height:26px;border-radius:8px;
    background:linear-gradient(135deg,#8b5cf6,#22d3ee);
    display:flex;align-items:center;justify-content:center;
    font-size:13px;font-weight:900;color:#07080c;
    box-shadow:0 6px 18px -6px rgba(139,92,246,.9);
  }
  .brand-text{font-size:15px;font-weight:700;letter-spacing:.02em;}
  .nav-tools{display:flex;align-items:center;gap:10px;}
  .nav-meta{display:none;font-size:12px;color:var(--dim);letter-spacing:.14em;text-transform:uppercase;}
  @media(min-width:860px){.nav-meta{display:inline;}}
  .icon-btn{
    width:38px;height:38px;border-radius:12px;
    display:inline-flex;align-items:center;justify-content:center;
    border:1px solid var(--line);background:var(--search-bg);
    color:var(--text);font-size:15px;cursor:pointer;
    transition:.22s ease;
  }
  .icon-btn:hover{border-color:var(--line-strong);transform:translateY(-1px);}
  .lang-btn{width:auto;min-width:38px;padding:0 10px;font-size:12px;font-weight:700;letter-spacing:.04em;}
  .btn-shuffle{
    display:inline-flex;align-items:center;gap:7px;
    padding:9px 16px;border-radius:999px;
    border:1px solid var(--line-strong);background:var(--search-bg);
    color:var(--text);font-family:inherit;font-size:13px;font-weight:500;
    cursor:pointer;transition:.25s ease;white-space:nowrap;
  }
  .btn-shuffle:hover{
    border-color:rgba(139,92,246,.7);
    background:rgba(139,92,246,.14);
    box-shadow:0 10px 26px -14px rgba(139,92,246,.9);
  }
  .btn-shuffle:active{transform:scale(.97);}

  .wrap{
    position:relative;z-index:1;max-width:1200px;margin:0 auto;
    padding:clamp(40px,7vw,88px) clamp(16px,4vw,48px) 96px;
  }
  .hero{padding-bottom:clamp(24px,4vw,40px);}
  .eyebrow{
    display:inline-flex;align-items:center;gap:8px;
    padding:6px 14px;border-radius:999px;
    border:1px solid var(--line);background:var(--search-bg);
    font-size:12px;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);
    margin-bottom:22px;
  }
  .dot{width:6px;height:6px;border-radius:50%;background:#22d3ee;box-shadow:0 0 10px 2px rgba(34,211,238,.7);}
  .title{
    font-size:clamp(40px,8.6vw,78px);line-height:1.04;font-weight:900;letter-spacing:-.02em;
    background:linear-gradient(100deg,#ffffff 8%,#d9d5ff 38%,#8b5cf6 66%,#22d3ee 96%);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  [data-theme="light"] .title{
    background:linear-gradient(100deg,#1a1c26 6%,#4c3fa8 40%,#7c3aed 68%,#0891b2 96%);
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .subtitle{
    display:block;margin-top:18px;max-width:640px;
    font-size:clamp(14px,1.8vw,17px);line-height:1.75;color:var(--muted);font-weight:300;
  }
  .subtitle em{font-style:normal;color:var(--text);font-weight:500;}
  .stats{display:flex;flex-wrap:wrap;gap:10px;margin-top:26px;}
  .stat{
    display:flex;align-items:baseline;gap:7px;padding:8px 15px;
    border-radius:12px;border:1px solid var(--line);background:var(--search-bg);
  }
  .stat-num{font-size:20px;font-weight:900;color:var(--text);font-variant-numeric:tabular-nums;}
  .stat-label{font-size:12px;color:var(--muted);letter-spacing:.06em;}

  .toolbar{
    display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:14px;
    margin-top:clamp(10px,2vw,18px);padding-top:26px;border-top:1px solid var(--line);
  }
  .chips{display:flex;flex-wrap:wrap;gap:8px;}
  .chip{
    display:inline-flex;align-items:center;gap:6px;
    padding:8px 14px;border-radius:999px;
    border:1px solid var(--line);background:transparent;
    color:var(--muted);font-family:inherit;font-size:13px;cursor:pointer;transition:.2s ease;
  }
  .chip b{font-weight:700;font-size:11px;color:var(--dim);}
  .chip:hover{color:var(--text);border-color:var(--line-strong);background:var(--chip-hover-bg);}
  .chip.is-on{color:var(--on-chip-fg);background:var(--on-chip-bg);border-color:var(--on-chip-bg);font-weight:700;}
  .chip.is-on b{color:color-mix(in srgb,var(--on-chip-fg) 55%,transparent);}

  .search{
    display:flex;align-items:center;gap:9px;flex:1 1 260px;max-width:380px;
    padding:9px 14px;border-radius:12px;border:1px solid var(--line);
    background:var(--search-bg);transition:.2s ease;
  }
  .search:focus-within{
    border-color:rgba(139,92,246,.65);
    box-shadow:0 0 0 4px rgba(139,92,246,.12);
  }
  .search svg{flex:none;opacity:.5;}
  .search input{
    flex:1;min-width:0;border:0;background:transparent;color:var(--text);
    font-family:inherit;font-size:13.5px;outline:none;
  }
  .search input::placeholder{color:var(--dim);}

  .grid{
    display:grid;grid-template-columns:repeat(auto-fill,minmax(288px,1fr));
    gap:18px;margin-top:28px;
  }
  .card{
    position:relative;display:flex;flex-direction:column;gap:12px;
    min-height:220px;padding:24px 22px 20px;
    border-radius:var(--radius);border:1px solid var(--line);
    background:var(--card-bg);
    text-decoration:none;color:inherit;overflow:hidden;isolation:isolate;
    transition:transform .32s cubic-bezier(.2,.8,.2,1),border-color .32s ease,box-shadow .32s ease,background .35s ease;
  }
  .card::before{
    content:"";position:absolute;inset:0 0 auto 0;height:2px;
    background:linear-gradient(90deg,transparent,var(--accent),transparent);opacity:.85;
  }
  .card::after{
    content:"";position:absolute;width:220px;height:220px;right:-90px;bottom:-120px;border-radius:50%;
    background:radial-gradient(circle,var(--accent),transparent 66%);
    opacity:.16;filter:blur(8px);z-index:-1;transition:opacity .32s ease,transform .32s ease;
  }
  .card:hover,.card:focus-visible{
    transform:translateY(-6px);
    border-color:color-mix(in srgb,var(--accent) 55%,transparent);
    box-shadow:0 28px 50px -28px color-mix(in srgb,var(--accent) 70%,transparent);
  }
  [data-theme="light"] .card:hover{
    box-shadow:0 22px 44px -24px color-mix(in srgb,var(--accent) 55%,rgba(20,24,40,.3));
  }
  .card:hover::after{opacity:.3;transform:scale(1.15);}
  .card:focus-visible{outline:2px solid var(--accent);outline-offset:3px;}

  .card-top{display:flex;align-items:center;justify-content:space-between;gap:10px;}
  .idx{
    font-size:12px;font-weight:700;letter-spacing:.14em;color:var(--dim);
    font-variant-numeric:tabular-nums;
  }
  .card.is-seen .idx{color:var(--accent);}
  .tag{
    display:inline-flex;align-items:center;padding:3px 10px;border-radius:999px;
    font-size:11px;font-weight:500;letter-spacing:.04em;
    color:var(--tag-color);
    background:color-mix(in srgb,var(--accent) 16%,transparent);
    border:1px solid color-mix(in srgb,var(--accent) 36%,transparent);
    white-space:nowrap;
  }
  .card-title{
    display:block;font-size:20px;line-height:1.34;font-weight:700;
    letter-spacing:-.01em;color:var(--card-title);
  }
  .card-desc{
    display:block;flex:1;font-size:13.5px;line-height:1.72;font-weight:300;color:var(--card-desc);
  }
  .card-foot{
    display:flex;align-items:center;justify-content:space-between;gap:8px;
    padding-top:12px;border-top:1px solid var(--foot-line);
  }
  .host{display:inline-flex;align-items:center;gap:6px;font-size:12px;color:var(--dim);letter-spacing:.02em;}
  .host-dot{
    width:5px;height:5px;border-radius:50%;
    background:color-mix(in srgb,var(--accent) 80%,#ffffff);
    box-shadow:0 0 8px 1px color-mix(in srgb,var(--accent) 70%,transparent);
  }
  .go{
    font-size:12px;font-weight:500;color:var(--accent);
    display:inline-flex;align-items:center;gap:4px;transition:gap .25s ease;
  }
  .card:hover .go{gap:8px;}
  .card.is-down{opacity:.62;}
  .card.is-down:hover{opacity:.9;}

  .card.is-soon{
    border-style:dashed;
    border-color:color-mix(in srgb,var(--accent) 45%,var(--line));
    background:transparent;
    cursor:default;
  }
  .card.is-soon::after{opacity:.08;}
  .card.is-soon:hover{transform:none;box-shadow:none;border-color:color-mix(in srgb,var(--accent) 45%,var(--line));}
  .card.is-soon:hover::after{opacity:.08;transform:none;}
  .card.is-soon .go{color:var(--dim);}

  mark{
    background:color-mix(in srgb,var(--accent) 38%,transparent);
    color:inherit;border-radius:3px;padding:0 2px;
  }

  .empty{
    display:none;margin-top:56px;padding:46px 20px;text-align:center;
    border:1px dashed var(--line-strong);border-radius:var(--radius);
  }
  .empty-title{display:block;font-size:15px;font-weight:500;color:var(--text);}
  .empty-sub{display:block;margin-top:8px;font-size:12.5px;color:var(--dim);}

  .foot{
    position:relative;z-index:1;max-width:1200px;margin:0 auto;
    padding:0 clamp(16px,4vw,48px) 60px;
    display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px;
    font-size:12px;color:var(--dim);letter-spacing:.04em;
  }
  .foot-note{display:block;max-width:620px;line-height:1.8;}
  .foot-mark{display:inline-flex;align-items:center;gap:6px;}

  @keyframes rise{from{opacity:0;transform:translateY(18px);}to{opacity:1;transform:translateY(0);}}
  .card{animation:rise .5s cubic-bezier(.2,.8,.2,1) both;}
  .hero > *{animation:rise .6s cubic-bezier(.2,.8,.2,1) both;}
  .hero .title{animation-delay:.06s;}
  .hero .subtitle{animation-delay:.12s;}
  .hero .stats{animation-delay:.18s;}
  @media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important;}}
</style>
</head>
<body>
<div class="backdrop"></div>
<div class="grain"></div>

<header class="nav">
  <a class="brand" href="#top">
    <span class="brand-mark">网</span>
    <span class="brand-text" id="brandText">我做的网址集合</span>
  </a>
  <div class="nav-tools">
    <span class="nav-meta" id="navMeta">Personal Site Index</span>
    <button class="icon-btn lang-btn" id="langBtn" type="button" aria-label="切换语言">中</button>
    <button class="icon-btn" id="themeBtn" type="button" aria-label="切换主题"><span>☀</span></button>
    <button class="btn-shuffle" id="shuffleBtn" type="button">
      <span id="shuffleText">随便逛一个</span><span aria-hidden="true">↗</span>
    </button>
  </div>
</header>

<main class="wrap" id="top">
  <section class="hero">
    <span class="eyebrow"><span class="dot"></span><span id="eyebrowText">My Web Projects</span></span>
    <h1 class="title" id="titleEl">我做的<br>网址集合</h1>
    <p class="subtitle" id="subEl">这些都是我自己动手做的小站：<em>小游戏、实用工具、资源导航</em>。有的用来玩，有的用来自学，有的纯粹是想试试能不能做出来。点卡片就能打开。</p>
    <div class="stats">
      <div class="stat"><span class="stat-num" id="statTotal">13</span><span class="stat-label" id="lbSites">个站点</span></div>
      <div class="stat"><span class="stat-num" id="statLive">13</span><span class="stat-label" id="lbLive">个可打开</span></div>
      <div class="stat"><span class="stat-num" id="statSeen">0</span><span class="stat-label" id="lbSeen">个已看过</span></div>
    </div>
  </section>

  <section class="toolbar" aria-label="筛选与搜索">
    <div class="chips" id="chips"></div>
    <label class="search">
      <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"></circle><path d="M20 20l-4-4"></path></svg>
      <input id="searchInput" type="search" placeholder="搜索标题、描述或域名…（按 / 快速聚焦）" autocomplete="off">
    </label>
  </section>

  <section class="grid" id="grid" aria-live="polite"></section>
  <div class="empty" id="empty">
    <span class="empty-title" id="emptyTitle">没有找到匹配的站点</span>
    <span class="empty-sub" id="emptySub">换个关键词，或者点「全部」看看所有站点</span>
  </div>
</main>

<footer class="foot">
  <span class="foot-note" id="footNote">共 <span id="footCount">13</span> 个页面 · 点击卡片在新窗口打开 · 已看过的会留下记号</span>
  <span class="foot-mark"><span aria-hidden="true">✦</span><span id="footMarkText">全部由我亲手制作</span></span>
</footer>

<script>
/* ===== 语言 ===== */
var LANGS = ['zh','tw','en'];
var BADGE = { zh:'中', tw:'繁', en:'EN' };
var TAG   = { zh:'zh-CN', tw:'zh-Hant', en:'en' };

var UI = {
  zh:{
    brand:'我做的网址集合', meta:'Personal Site Index', eyebrow:'My Web Projects',
    title1:'我做的', title2:'网址集合',
    sub1:'这些都是我自己动手做的小站：', subEm:'小游戏、实用工具、资源导航',
    sub2:'。有的用来玩，有的用来自学，有的纯粹是想试试能不能做出来。点卡片就能打开。',
    sites:'个站点', live:'个可打开', seen:'个已看过',
    search:'搜索标题、描述或域名…（按 / 快速聚焦）',
    emptyTitle:'没有找到匹配的站点', emptySub:'换个关键词，或者点「全部」看看所有站点',
    foot:'共 {n} 个页面 · 点击卡片在新窗口打开 · 已看过的会留下记号',
    footMark:'全部由我亲手制作', shuffle:'随便逛一个',
    open:'打开', again:'再看', soon:'敬请期待', down:'暂不可访问',
    themeAria:'切换主题', langAria:'切换语言：中文 / 繁體 / English',
    cats:{ all:'全部', game:'小游戏', tool:'工具', nav:'导航', other:'其他' }
  },
  tw:{
    brand:'我做的網址集合', meta:'Personal Site Index', eyebrow:'My Web Projects',
    title1:'我做的', title2:'網址集合',
    sub1:'這些都是我自己動手做的小站：', subEm:'小遊戲、實用工具、資源導航',
    sub2:'。有的用來玩，有的用來自學，有的純粹是想試試能不能做出來。點卡片就能打開。',
    sites:'個站點', live:'個可開啟', seen:'個已看過',
    search:'搜尋標題、描述或網域…（按 / 快速聚焦）',
    emptyTitle:'沒有找到符合的站點', emptySub:'換個關鍵字，或點「全部」看所有站點',
    foot:'共 {n} 個頁面 · 點卡片在新視窗開啟 · 看過的會留下記號',
    footMark:'全部由我親手製作', shuffle:'隨便逛一個',
    open:'開啟', again:'再看', soon:'敬請期待', down:'暫時無法訪問',
    themeAria:'切換主題', langAria:'切換語言：中文 / 繁體 / English',
    cats:{ all:'全部', game:'小遊戲', tool:'工具', nav:'導航', other:'其他' }
  },
  en:{
    brand:'My Site Collection', meta:'Personal Site Index', eyebrow:'My Web Projects',
    title1:'My', title2:'Sites',
    sub1:'Every site here I built myself: ', subEm:'games, tools, link hubs',
    sub2:'. Some to play with, some to learn from, some just to see if I could. Click a card to open it.',
    sites:'sites', live:'live', seen:'visited',
    search:'Search title, description or domain… ( press / to focus )',
    emptyTitle:'No matching site', emptySub:'Try another keyword, or hit “All” to see everything',
    foot:'{n} pages · click a card to open in a new tab · visited ones get a check',
    footMark:'All made by me', shuffle:'Surprise me',
    open:'Open', again:'Open again', soon:'Coming soon', down:'Unavailable',
    themeAria:'Toggle theme', langAria:'Switch language: 中文 / 繁體 / English',
    cats:{ all:'All', game:'Games', tool:'Tools', nav:'Hubs', other:'Other' }
  }
};

var CATS = ['all','game','tool','nav','other'];

/* ===== 站点 ===== */
var SITES = [
  { cat:'game', host:'gicp.fun', url:'https://gicp.fun/s/47leem/', accent:'#8b5cf6',
    zh:{ title:'PONG · 1972', desc:'街机时代的乒乓复刻：W/S 或 ↑/↓ 控拍，空格发球，P 暂停。支持双人同屏，手机上用手指拖动也行。' },
    tw:{ title:'PONG · 1972', desc:'街機時代的乒乓復刻：W/S 或 ↑/↓ 控拍，空白鍵發球，P 暫停。支援雙人同屏，手機上用手指拖動也行。' },
    en:{ title:'PONG · 1972', desc:'Arcade Pong rebuilt: W/S or ↑/↓ to move, Space to serve, P to pause. Two players on one screen, or drag with a finger on a phone.' } },

  { cat:'game', host:'gicp.fun', url:'https://gicp.fun/s/eti0pg/', accent:'#a855f7',
    zh:{ title:'霓虹弹球 · Neon Breakout', desc:'霓虹光效的打砖块：用挡板接住弹球，一块一块把整屏砖块清空，越往后球速越快。' },
    tw:{ title:'霓虹彈球 · Neon Breakout', desc:'霓虹光效的打磚塊：用擋板接住彈球，一塊一塊把整屏磚塊清空，越往後球速越快。' },
    en:{ title:'Neon Breakout', desc:'A neon-lit brick breaker: keep the ball alive with the paddle and clear the wall block by block; it speeds up as you go.' } },

  { cat:'game', host:'z.wiki', url:'https://z.wiki/u/sAbuNceOv', accent:'#60a5fa',
    zh:{ title:'Mini MC · 迷你我的世界', desc:'浏览器里开一个方块世界：WASD 移动、空格跳跃、左键挖掘、右键放置，数字键 1–6 换手里的方块。' },
    tw:{ title:'Mini MC · 迷你我的世界', desc:'瀏覽器裡開一個方塊世界：WASD 移動、空白鍵跳躍、左鍵挖掘、右鍵放置，數字鍵 1–6 換手裡的方塊。' },
    en:{ title:'Mini MC', desc:'A block world right in the browser: WASD to move, Space to jump, left click to mine, right click to place, keys 1–6 to switch blocks.' } },

  { cat:'game', host:'z.wiki', url:'https://z.wiki/u/7Lt1un2Nw', accent:'#c084fc',
    zh:{ title:'棋台 2.0 · 国际象棋', desc:'能跟电脑下棋的棋盘：四档难度对应 800 到 2000 分，带等级分战绩、棋谱回放和 8 道一步杀残局题，吃过路兵、易位、升变都齐。' },
    tw:{ title:'棋台 2.0 · 國際象棋', desc:'能跟電腦下棋的棋盤：四檔難度對應 800 到 2000 分，帶等級分戰績、棋譜回放和 8 道一步殺殘局題，吃過路兵、易位、升變都齊。' },
    en:{ title:'Chessboard 2.0', desc:'Play chess against the engine: four levels from 800 to 2000, an Elo record, move-list replay and 8 mate-in-one puzzles; castling, en passant and promotion all work.' } },

  { cat:'tool', host:'gicp.fun', url:'https://gicp.fun/s/cfdgoh/', accent:'#22d3ee',
    zh:{ title:'群问答板 · 稳定版', desc:'群友提问、管理员回复的在线问答板：分类标签、点赞排序、紧急置顶、关键词搜索和解决率统计都齐了。' },
    tw:{ title:'群問答板 · 穩定版', desc:'群友提問、管理員回覆的線上問答板：分類標籤、按讚排序、緊急置頂、關鍵字搜尋和解決率統計都齊了。' },
    en:{ title:'Group Q&A Board', desc:'A question board for group chats: categories, upvote sorting, urgent pins, keyword search and a solved-rate summary.' } },

  { cat:'tool', host:'z.wiki', url:'https://z.wiki/u/3xgzDeqvL', accent:'#2dd4bf',
    zh:{ title:'多语言翻译聚合工具', desc:'把百度、DeepL、Yandex、Reverso、Linguee、阿里翻译六家放在一页，同一个词换着翻，挑最顺的那句。' },
    tw:{ title:'多語言翻譯聚合工具', desc:'把百度、DeepL、Yandex、Reverso、Linguee、阿里翻譯六家放在一頁，同一個詞換著翻，挑最順的那句。' },
    en:{ title:'Translation Hub', desc:'Baidu, DeepL, Yandex, Reverso, Linguee and Alibaba Translate on one page — run the same word through all of them and pick the best.' } },

  { cat:'tool', host:'z.wiki', url:'https://z.wiki/u/Hxg52pCFX', accent:'#38bdf8',
    zh:{ title:'星核助手 · 浏览器离线 AI', desc:'Qwen2.5 小模型直接跑在网页里，首次下载模型后就能断网聊天，还能上传 txt/md 文档让它读着回答。' },
    tw:{ title:'星核助手 · 瀏覽器離線 AI', desc:'Qwen2.5 小模型直接在網頁裡跑，首次下載模型後就能離線聊天，還能上傳 txt/md 文件讓它讀著回答。' },
    en:{ title:'Offline AI (in-browser)', desc:'A small Qwen2.5 model runs inside the page: after the first download it chats offline and can read a txt/md file you upload.' } },

  { cat:'tool', host:'z.wiki', url:'https://z.wiki/u/7X3gDdHl2', accent:'#06b6d4',
    zh:{ title:'大文件扫描器 · 150MB 起', desc:'一段 Python 脚本：扫桌面、下载、文档三个文件夹，把 150MB 以上的大文件按体积从大到小列出来，顺手告诉你总共占了多少。' },
    tw:{ title:'大檔案掃描器 · 150MB 起', desc:'一段 Python 腳本：掃桌面、下載、文件三個資料夾，把 150MB 以上的大檔案按體積從大到小列出來，順手告訴你總共佔了多少。' },
    en:{ title:'Big File Scanner · 150MB+', desc:'A Python script that walks Desktop, Downloads and Documents and lists every file over 150MB, largest first, plus the total size.' } },

  { cat:'tool', host:'z.wiki', url:'https://z.wiki/u/TQUmapVF7', accent:'#14b8a6',
    zh:{ title:'大文件扫描器 · 目录占用版', desc:'同一个想法的加强版：先算三个文件夹各占多少，列出每个目录里最大的 10 项，再单独揪出 50MB–150MB 的中等文件。' },
    tw:{ title:'大檔案掃描器 · 目錄佔用版', desc:'同一個想法的加強版：先算三個資料夾各佔多少，列出每個資料夾裡最大的 10 項，再單獨揪出 50MB–150MB 的中等檔案。' },
    en:{ title:'Big File Scanner · Folder View', desc:'The upgraded version: folder totals first, the top 10 items inside each folder, then a separate list of 50–150MB files.' } },

  { cat:'tool', host:'z.wiki', url:'https://z.wiki/u/S3F3iqo1o', accent:'#84cc16',
    zh:{ title:'MC 整蛊指令台', desc:'84 条我的世界整蛊指令，按药水、粒子、标题、音效、生物、地形分好类，风险分三档标清楚，点一下就复制，还能自己改数字生成指令。' },
    tw:{ title:'MC 整蠱指令台', desc:'84 條我的世界整蠱指令，按藥水、粒子、標題、音效、生物、地形分好類，風險分三檔標清楚，點一下就複製，還能自己改數字生成指令。' },
    en:{ title:'MC Prank Console', desc:'84 Minecraft prank commands sorted into potions, particles, titles, sounds, mobs and terrain, each labelled by risk, one click to copy, plus a generator for custom values.' } },

  { cat:'nav', host:'z.wiki', url:'https://z.wiki/u/CI2JIu4zg', accent:'#a3e635',
    zh:{ title:'Fun Links · Minecraft Collection', desc:'23 个 Minecraft 相关站点的收藏夹：Eaglercraft 网页版、启动器、资源下载、小游戏和几个本地小脚本。' },
    tw:{ title:'Fun Links · Minecraft Collection', desc:'23 個 Minecraft 相關站點的收藏夾：Eaglercraft 網頁版、啟動器、資源下載、小遊戲和幾個本機小腳本。' },
    en:{ title:'Fun Links · Minecraft Collection', desc:'A bookmark wall of 23 Minecraft sites: Eaglercraft in the browser, launchers, resource downloads, mini games and a few local scripts.' } },

  { cat:'nav', host:'gicp.fun', url:'https://gicp.fun/s/3qb0kq/', accent:'#84cc16',
    zh:{ title:'奇猫宇宙 · 猫小九资源导航', desc:'猫小九的全渠道入口：18 个链接覆盖小说、漫画、有声书和周边，还顺带收进猫七夜、猫天一等同宇宙作品。' },
    tw:{ title:'奇貓宇宙 · 貓小九資源導航', desc:'貓小九的全渠道入口：18 個連結涵蓋小說、漫畫、有聲書和周邊，還順帶收進貓七夜、貓天一等同宇宙作品。' },
    en:{ title:'Qimiao Universe · Link Index', desc:'Every channel for the Qimiao universe in one place: 18 links across novels, comics, audiobooks and merch, plus sibling series.' } },

  { cat:'other', host:'axxiu.cn', url:'https://www.axxiu.cn/project/ddLFiUU1/', accent:'#f59e0b',
    zh:{ title:'我的世界下载页', desc:'我的世界客户端、启动器和资源下载都收在这一页，装什么版本、下哪个启动器，从这里进去就行。' },
    tw:{ title:'我的世界下載頁', desc:'我的世界客戶端、啟動器和資源下載都收在這一頁，裝什麼版本、下哪個啟動器，從這裡進去就行。' },
    en:{ title:'Minecraft Download Page', desc:'Minecraft clients, launchers and resources collected on one page — pick a version, pick a launcher, start here.' } }
];

/* ===== 状态 ===== */
var SEEN_KEY  = 'site_index_seen_v1';
var THEME_KEY = 'site_index_theme_v1';
var LANG_KEY  = 'site_index_lang_v1';

var state = { cat:'all', q:'' };
var seen  = loadSeen();
var lang  = loadLang();

var gridEl    = document.getElementById('grid');
var emptyEl   = document.getElementById('empty');
var chipsEl   = document.getElementById('chips');
var searchEl  = document.getElementById('searchInput');
var countEl   = document.getElementById('footCount');
var seenEl    = document.getElementById('statSeen');
var liveEl    = document.getElementById('statLive');
var totalEl   = document.getElementById('statTotal');
var themeBtn  = document.getElementById('themeBtn');
var langBtn   = document.getElementById('langBtn');
var root      = document.documentElement;

/* ===== 工具 ===== */
function esc(s){
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}
function pad2(n){ return n < 10 ? '0' + n : '' + n; }
function ui(){ return UI[lang]; }
function highlight(text, q){
  var safe = esc(text);
  if (!q) return safe;
  var pattern = q.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  try {
    return safe.replace(new RegExp('(' + pattern + ')', 'gi'), '<mark>$1</mark>');
  } catch (e) {
    return safe;
  }
}
function loadSeen(){
  try { return JSON.parse(localStorage.getItem(SEEN_KEY) || '{}'); } catch (e) { return {}; }
}
function saveSeen(){
  try { localStorage.setItem(SEEN_KEY, JSON.stringify(seen)); } catch (e) {}
}
function loadLang(){
  var v = '';
  try { v = localStorage.getItem(LANG_KEY) || ''; } catch (e) {}
  if (LANGS.indexOf(v) === -1) {
    var nav = (navigator.language || 'zh').toLowerCase();
    if (nav.indexOf('zh-tw') === 0 || nav.indexOf('zh-hk') === 0 || nav.indexOf('zh-hant') === 0) v = 'tw';
    else if (nav.indexOf('zh') === 0) v = 'zh';
    else v = 'en';
  }
  return v;
}
function seenCount(){
  var n = 0;
  for (var i = 0; i < SITES.length; i++) { if (seen[SITES[i].url]) n++; }
  return n;
}

/* ===== 主题 ===== */
function applyTheme(t){
  root.setAttribute('data-theme', t);
  themeBtn.innerHTML = '<span>' + (t === 'light' ? '☾' : '☀') + '</span>';
  themeBtn.setAttribute('aria-label', ui().themeAria);
  try { localStorage.setItem(THEME_KEY, t); } catch (e) {}
}
themeBtn.addEventListener('click', function(){
  applyTheme(root.getAttribute('data-theme') === 'light' ? 'dark' : 'light');
});

/* ===== 语言 ===== */
function applyLang(){
  var S = ui();
  root.setAttribute('lang', TAG[lang]);
  root.setAttribute('data-lang', lang);
  document.title = S.brand;

  document.getElementById('brandText').textContent = S.brand;
  document.getElementById('navMeta').textContent = S.meta;
  document.getElementById('eyebrowText').textContent = S.eyebrow;
  document.getElementById('titleEl').innerHTML = S.title1 + '<br>' + S.title2;
  document.getElementById('subEl').innerHTML = S.sub1 + '<em>' + S.subEm + '</em>' + S.sub2;
  document.getElementById('lbSites').textContent = S.sites;
  document.getElementById('lbLive').textContent = S.live;
  document.getElementById('lbSeen').textContent = S.seen;
  searchEl.placeholder = S.search;
  document.getElementById('emptyTitle').textContent = S.emptyTitle;
  document.getElementById('emptySub').textContent = S.emptySub;
  document.getElementById('shuffleText').textContent = S.shuffle;
  document.getElementById('footMarkText').textContent = S.footMark;
  document.getElementById('footNote').innerHTML = S.foot.replace('{n}', '<span id="footCount">' + SITES.length + '</span>');
  countEl = document.getElementById('footCount');

  langBtn.textContent = BADGE[lang];
  langBtn.setAttribute('aria-label', S.langAria);
  themeBtn.setAttribute('aria-label', S.themeAria);

  try { localStorage.setItem(LANG_KEY, lang); } catch (e) {}
}
langBtn.addEventListener('click', function(){
  lang = LANGS[(LANGS.indexOf(lang) + 1) % LANGS.length];
  applyLang();
  buildChips();
  render();
});

/* ===== 分类 ===== */
function buildChips(){
  var S = ui(), html = '';
  for (var i = 0; i < CATS.length; i++) {
    var id = CATS[i];
    var n = id === 'all' ? SITES.length : SITES.filter(function(s){ return s.cat === id; }).length;
    html += '<button class="chip' + (state.cat === id ? ' is-on' : '') + '" type="button" data-cat="' + id + '">'
          + '<span>' + esc(S.cats[id]) + '</span><b>' + n + '</b></button>';
  }
  chipsEl.innerHTML = html;
}

/* ===== 卡片 ===== */
function cardHTML(s, index){
  var S = ui();
  var q = state.q.trim();
  var isSeen = !!seen[s.url];
  var c = s[lang];
  var tag = s.soon
    ? '<span class="tag">' + esc(S.soon) + '</span>'
    : s.down
      ? '<span class="tag" style="--accent:#f87171;--tag-color:#fca5a5;background:rgba(248,113,113,.12);border-color:rgba(248,113,113,.32)">' + esc(S.down) + '</span>'
      : '<span class="tag">' + esc(S.cats[s.cat]) + '</span>';

  var cls = 'card' + (s.down ? ' is-down' : '') + (s.soon ? ' is-soon' : '') + (isSeen ? ' is-seen' : '');
  var style = 'style="--accent:' + s.accent + ';animation-delay:' + (index * 0.045) + 's"';
  var idxHTML = '<span class="card-top"><span class="idx">' + (isSeen ? '✓' : pad2(index + 1)) + '</span>' + tag + '</span>';
  var bodyHTML = '<span class="card-title">' + highlight(c.title, q) + '</span>'
    + '<span class="card-desc">' + highlight(c.desc, q) + '</span>'
    + '<span class="card-foot">'
    +   '<span class="host"><span class="host-dot"></span><span>' + esc(s.host) + '</span></span>'
    +   '<span class="go"><span>' + (s.soon ? esc(S.soon) : (isSeen ? esc(S.again) : esc(S.open))) + '</span>'
    +   (s.soon ? '' : '<span aria-hidden="true">↗</span>') + '</span>'
    + '</span>';

  if (s.soon) {
    return '<div class="' + cls + '" ' + style + '>' + idxHTML + bodyHTML + '</div>';
  }
  return '<a class="' + cls + '" href="' + esc(s.url) + '" data-url="' + esc(s.url) + '" '
    + 'target="_blank" rel="noopener noreferrer" ' + style + '>' + idxHTML + bodyHTML + '</a>';
}

/* ===== 渲染 ===== */
function render(){
  var q = state.q.trim().toLowerCase();
  var list = SITES.filter(function(s){
    if (state.cat !== 'all' && s.cat !== state.cat) return false;
    if (!q) return true;
    var hay = (s.zh.title + ' ' + s.zh.desc + ' ' + s.tw.title + ' ' + s.tw.desc + ' '
             + s.en.title + ' ' + s.en.desc + ' ' + s.host).toLowerCase();
    return hay.indexOf(q) !== -1;
  });

  gridEl.innerHTML = list.map(cardHTML).join('');
  emptyEl.style.display = list.length ? 'none' : 'block';
  if (countEl) countEl.textContent = list.length;
  seenEl.textContent = seenCount();
  totalEl.textContent = SITES.length;
  liveEl.textContent = SITES.filter(function(s){ return s.url && !s.down; }).length;
}

/* ===== 交互 ===== */
chipsEl.addEventListener('click', function(e){
  var btn = e.target.closest('.chip');
  if (!btn) return;
  state.cat = btn.getAttribute('data-cat');
  buildChips();
  render();
});

searchEl.addEventListener('input', function(){
  state.q = searchEl.value;
  render();
});

searchEl.addEventListener('keydown', function(e){
  if (e.key === 'Escape') {
    searchEl.value = '';
    state.q = '';
    render();
  }
});

document.addEventListener('keydown', function(e){
  if (e.key === '/' && document.activeElement !== searchEl) {
    e.preventDefault();
    searchEl.focus();
  }
  if (e.key === 'Escape' && document.activeElement === searchEl) {
    searchEl.blur();
  }
});

gridEl.addEventListener('click', function(e){
  var card = e.target.closest('.card');
  if (!card) return;
  var url = card.getAttribute('data-url');
  if (!url || seen[url]) return;
  seen[url] = 1;
  saveSeen();
  card.classList.add('is-seen');
  var idx = card.querySelector('.idx');
  var go  = card.querySelector('.go');
  if (idx) idx.textContent = '✓';
  if (go) go.firstChild.textContent = ui().again;
  seenEl.textContent = seenCount();
});

document.getElementById('shuffleBtn').addEventListener('click', function(){
  var live = SITES.filter(function(s){ return s.url && !s.down; });
  if (!live.length) return;
  var pick = live[Math.floor(Math.random() * live.length)];
  window.open(pick.url, '_blank', 'noopener');
});

/* ===== 启动 ===== */
(function(){
  var t = '';
  try { t = localStorage.getItem(THEME_KEY) || ''; } catch (e) {}
  if (!t) t = window.matchMedia && window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark';
  applyTheme(t);
})();
applyLang();
buildChips();
render();
</script>
</body>
</html>
