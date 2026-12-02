<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>真剣白刃取り - 反射神経の極み</title>
<style>
  @import url('https://googleapis.com');

  * {
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    -webkit-touch-callout: none;
  }

  body {
    margin: 0;
    padding: 0;
    background-color: #14110f;
    background-image: radial-gradient(circle at center, #2c241d 0%, #0f0c0a 100%);
    color: #f4ebd9;
    font-family: 'Shippori Mincho', "Hiragino Mincho ProN", "Yu Mincho", serif;
    height: 100vh;
    height: 100dvh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    overflow: hidden;
    touch-action: manipulation;
  }

  /* タイトル画面オーバーレイ */
  #title-screen {
    position: fixed;
    inset: 0;
    background: radial-gradient(circle at center, #2c241d 0%, #0d0a08 100%);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 50;
    padding: 20px;
    text-align: center;
  }

  .title-emblem {
    width: 110px;
    height: 110px;
    border: 2px solid #d4af37;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 20px;
    background: rgba(212, 175, 55, 0.08);
    box-shadow: 0 0 25px rgba(212, 175, 55, 0.2);
  }

  .main-title {
    font-size: 2.8rem;
    font-weight: 900;
    margin: 0;
    letter-spacing: 0.18em;
    color: #f4ebd9;
    text-shadow: 0 4px 15px rgba(0, 0, 0, 0.9);
  }

  .main-sub {
    font-size: 1rem;
    color: #d4af37;
    letter-spacing: 0.25em;
    margin-top: 8px;
    margin-bottom: 28px;
  }

  .rule-box {
    background: rgba(0, 0, 0, 0.45);
    border: 1px solid #5c4d3c;
    border-radius: 6px;
    padding: 14px 20px;
    max-width: 340px;
    font-size: 0.9rem;
    line-height: 1.7;
    color: #d6c8b8;
    margin-bottom: 30px;
  }

  .title-best {
    font-size: 1rem;
    color: #d4af37;
    margin-bottom: 24px;
  }

  .start-btn {
    background: linear-gradient(180deg, #e5c158 0%, #b89028 100%);
    color: #14110f;
    font-family: inherit;
    font-size: 1.3rem;
    font-weight: 900;
    letter-spacing: 0.12em;
    padding: 16px 40px;
    border: 2px solid #fff3c4;
    border-radius: 6px;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(212, 175, 55, 0.4);
    transition: transform 0.1s, box-shadow 0.1s;
  }

  .start-btn:active {
    transform: scale(0.95);
    box-shadow: 0 2px 10px rgba(212, 175, 55, 0.3);
  }

  /* ゲーム画面ヘッダー */
  header {
    width: 100%;
    padding: 15px 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    z-index: 10;
  }

  .best-score {
    font-size: 0.95rem;
    color: #d4af37;
    border: 1px solid #d4af37;
    padding: 4px 10px;
    border-radius: 4px;
    background: rgba(0, 0, 0, 0.5);
  }

  .sound-btn {
    background: none;
    border: 1px solid #8c7a6b;
    color: #f4ebd9;
    padding: 6px 12px;
    border-radius: 4px;
    font-family: inherit;
    cursor: pointer;
    font-size: 0.85rem;
  }

  /* ゲームステージ */
  #stage {
    position: relative;
    width: 100%;
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    -webkit-tap-highlight-color: transparent;
  }

  #flash {
    position: fixed;
    inset: 0;
    background: #fff;
    opacity: 0;
    pointer-events: none;
    z-index: 20;
    transition: opacity 0.15s ease-out;
  }

  .status-box {
    text-align: center;
    z-index: 5;
    margin-bottom: 10px;
    pointer-events: none;
    min-height: 40px;
  }

  .status-text {
    font-size: 1.3rem;
    color: #d4af37;
    font-weight: bold;
    letter-spacing: 0.15em;
  }

  #shout {
    position: absolute;
    top: 12%;
    font-size: 4rem;
    font-weight: 900;
    color: #e63946;
    text-shadow: 0 0 20px rgba(230, 57, 70, 0.8), 2px 2px 0 #000;
    opacity: 0;
    transform: scale(0.5);
    transition: transform 0.08s cubic-bezier(0.175, 0.885, 0.32, 1.275), opacity 0.08s;
    z-index: 15;
    pointer-events: none;
  }

  #shout.active {
    opacity: 1;
    transform: scale(1);
  }

  .scene-svg {
    width: 280px;
    height: 300px;
    overflow: visible;
    pointer-events: none;
  }

  #katana {
    transform-origin: 240px 60px;
    transform: rotate(-75deg);
    transition: transform 0.06s cubic-bezier(0.55, 0.055, 0.675, 0.19);
  }

  #katana.strike {
    transform: rotate(0deg);
  }

  #katana.blocked {
    transform: rotate(-12deg);
  }

  .arms-ready { display: block; }
  .arms-catch { display: none; }
  .state-success .arms-ready { display: none; }
  .state-success .arms-catch { display: block; }

  /* 結果表示パネル */
  #result-panel {
    display: none;
    flex-direction: column;
    align-items: center;
    background: rgba(20, 17, 15, 0.95);
    border: 2px solid #d4af37;
    padding: 20px 24px;
    border-radius: 8px;
    text-align: center;
    z-index: 30;
    box-shadow: 0 10px 30px rgba(0,0,0,0.9);
    max-width: 92%;
  }

  .result-rank {
    font-size: 2rem;
    color: #d4af37;
    font-weight: 900;
    margin: 5px 0;
  }

  .result-time {
    font-size: 1.4rem;
    margin: 5px 0 12px;
  }

  .result-desc {
    font-size: 0.9rem;
    color: #cbbba8;
    margin-bottom: 18px;
    line-height: 1.5;
  }

  .btn-group {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
  }

  .btn {
    padding: 11px 16px;
    font-size: 0.95rem;
    font-family: inherit;
    font-weight: bold;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }

  .btn:active {
    transform: scale(0.95);
  }

  .btn-primary {
    background: #d4af37;
    color: #14110f;
  }

  .btn-secondary {
    background: #3d332a;
    color: #f4ebd9;
    border: 1px solid #8c7a6b;
  }

  .btn-share {
    background: #1da1f2;
    color: #fff;
  }

  footer {
    padding: 15px;
    font-size: 0.85rem;
    color: #9e8e7e;
    text-align: center;
    z-index: 10;
  }

  @keyframes shake {
    0%, 100% { transform: translate(0, 0); }
    20% { transform: translate(-8px, 6px); }
    40% { transform: translate(8px, -6px); }
    60% { transform: translate(-6px, -4px); }
    80% { transform: translate(6px, 4px); }
  }
  .shake {
    animation: shake 0.25s ease-in-out;
  }
</style>
</head>
<body>

<div id="flash"></div>

<!-- タイトル画面 -->
<div id="title-screen">
  <div class="title-emblem">
    <!-- 交差する刀のアイコン -->
    <svg width="64" height="64" viewBox="0 0 64 64">
      <line x1="12" y1="52" x2="52" y2="12" stroke="#d4af37" stroke-width="4" stroke-linecap="round"/>
      <line x1="16" y1="42" x2="22" y2="48" stroke="#f4ebd9" stroke-width="3" stroke-linecap="round"/>
      <line x1="52" y1="52" x2="12" y2="12" stroke="#d4af37" stroke-width="4" stroke-linecap="round"/>
      <line x1="48" y1="42" x2="42" y2="48" stroke="#f4ebd9" stroke-width="3" stroke-linecap="round"/>
    </svg>
  </div>
  <h1 class="main-title">真剣白刃取り</h1>
  <div class="main-sub">反射神経の極み</div>
  <div class="rule-box">
    一、合図があるまで動かずに気配を読め<br>
    二、「斬！」の声と同時に画面をタップせよ<br>
    三、早すぎればお手つき、遅ければ斬られる
  </div>
  <div class="title-best">最速記録：<span id="title-best-val">--</span> ms</div>
  <button class="start-btn" id="start-btn" type="button">いざ尋常に勝負</button>
</div>

<!-- ゲーム画面 -->
<header>
  <div class="best-score">最速記録: <span id="best-val">--</span> ms</div>
  <button class="sound-btn" id="sound-toggle" type="button">音：入</button>
</header>

<div id="stage">
  <div class="status-box" id="status-box">
    <div class="status-text" id="guide-text">……気配を読め……</div>
  </div>

  <div id="shout">斬！</div>

  <svg class="scene-svg" id="samurai-svg" viewBox="0 0 300 300">
    <circle cx="150" cy="130" r="95" fill="rgba(212, 175, 55, 0.08)" />
    <path d="M95,280 L110,185 L190,185 L205,280 Z" fill="#2b3a4a" stroke="#111" stroke-width="3"/>
    <path d="M130,185 L150,225 L170,185" fill="none" stroke="#f4ebd9" stroke-width="5"/>
    <rect x="105" y="245" width="90" height="22" fill="#4a3525" />
    <circle cx="150" cy="145" r="32" fill="#e8c39e" stroke="#111" stroke-width="3"/>
    <path d="M118,140 C118,110 182,110 182,140 C182,125 118,125 118,140 Z" fill="#1a1a1a"/>
    <rect x="142" y="98" width="16" height="20" rx="5" fill="#1a1a1a"/>
    <rect x="118" y="130" width="64" height="8" fill="#f4ebd9"/>
    <path d="M130,145 L143,149 M170,145 L157,149" stroke="#111" stroke-width="3" stroke-linecap="round"/>
    <circle cx="137" cy="152" r="2.5" fill="#111"/>
    <circle cx="163" cy="152" r="2.5" fill="#111"/>
    <path d="M143,165 L157,165" stroke="#111" stroke-width="2.5" stroke-linecap="round"/>

    <g class="arms-ready">
      <path d="M110,195 Q85,220 115,235" fill="none" stroke="#2b3a4a" stroke-width="18" stroke-linecap="round"/>
      <path d="M190,195 Q215,220 185,235" fill="none" stroke="#2b3a4a" stroke-width="18" stroke-linecap="round"/>
      <circle cx="118" cy="235" r="8" fill="#e8c39e"/>
      <circle cx="182" cy="235" r="8" fill="#e8c39e"/>
    </g>

    <g class="arms-catch">
      <path d="M110,195 Q95,130 142,88" fill="none" stroke="#2b3a4a" stroke-width="18" stroke-linecap="round"/>
      <path d="M190,195 Q205,130 158,88" fill="none" stroke="#2b3a4a" stroke-width="18" stroke-linecap="round"/>
      <circle cx="143" cy="85" r="9" fill="#e8c39e" stroke="#111" stroke-width="2"/>
      <circle cx="157" cy="85" r="9" fill="#e8c39e" stroke="#111" stroke-width="2"/>
      <circle cx="150" cy="85" r="28" fill="none" stroke="#d4af37" stroke-width="3" stroke-dasharray="8 6"/>
    </g>

    <g id="katana">
      <path d="M240,56 L115,82 L120,89 L240,64 Z" fill="#e0e6ed" stroke="#7f8c8d" stroke-width="1.5"/>
      <rect x="238" y="48" width="6" height="24" rx="2" fill="#d4af37"/>
