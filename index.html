<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>UN GIOCO DA RAGAZZI (식은 죽 먹기)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800;900&family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #070b14;
      --obsidian: rgba(9, 14, 26, 0.92);
      --gold: #e5b95c;
      --gold-bright: #fde68a;
      --gold-deep: #b38025;
      --ivory: #f8f5ee;
      --danger: #ef4444;
      --success: #22c55e;
      --cyan: #38bdf8;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--bg);
      color: var(--ivory);
      font-family: "Noto Sans KR", -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", sans-serif;
      touch-action: none;
    }

    #app {
      position: relative;
      width: 100dvw;
      height: 100dvh;
      overflow: hidden;
      background: var(--bg);
    }

    /* Manual forced landscape mode for portrait devices */
    #app.force-landscape-rotated {
      position: fixed;
      top: 50%;
      left: 50%;
      width: 100dvh;
      height: 100dvw;
      transform: translate(-50%, -50%) rotate(90deg);
      transform-origin: center center;
    }

    canvas#gameCanvas {
      display: block;
      width: 100%;
      height: 100%;
      background: var(--bg);
    }

    /* ===== LUXURY LOBBY ===== */
    #lobby {
      position: absolute;
      inset: 0;
      z-index: 50;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: clamp(8px, 2vw, 22px);
      background:
        radial-gradient(circle at 18% 16%, rgba(229, 185, 92, 0.2), transparent 44%),
        radial-gradient(circle at 82% 84%, rgba(56, 189, 248, 0.14), transparent 46%),
        radial-gradient(circle at 50% 50%, rgba(229, 185, 92, 0.05), transparent 70%),
        linear-gradient(155deg, #0c1322 0%, #05080f 100%);
      overflow: hidden;
    }
    #lobby.hidden { display: none; }

    .lobby-card {
      position: relative;
      width: min(95%, 940px);
      max-height: 96%;
      display: flex;
      flex-direction: column;
      gap: clamp(10px, 1.8vh, 16px);
      padding: clamp(14px, 2.6vw, 26px);
      border-radius: 20px;
      background: linear-gradient(180deg, rgba(13, 19, 34, 0.94) 0%, rgba(7, 11, 20, 0.96) 100%);
      border: 1.5px solid rgba(229, 185, 92, 0.58);
      box-shadow:
        0 28px 80px rgba(0, 0, 0, 0.8),
        0 0 40px rgba(229, 185, 92, 0.12),
        inset 0 1px 0 rgba(253, 230, 138, 0.25);
      backdrop-filter: blur(14px);
      overflow-y: auto;
      overflow-x: hidden;
    }

    .lobby-card::before {
      content: "";
      position: absolute;
      inset: 5px;
      border-radius: 15px;
      border: 1px solid rgba(229, 185, 92, 0.26);
      pointer-events: none;
    }

    .lobby-left {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      gap: clamp(5px, 1.2vh, 10px);
      z-index: 1;
    }

    .brand-eyebrow {
      font-family: "Cinzel", serif;
      font-size: clamp(9px, 1.3vw, 11px);
      font-weight: 600;
      letter-spacing: 0.26em;
      color: rgba(253, 230, 138, 0.78);
      text-transform: uppercase;
    }

    .game-title {
      font-family: "Cinzel", serif;
      font-size: clamp(20px, 4vw, 38px);
      font-weight: 900;
      letter-spacing: 0.08em;
      line-height: 1.12;
      background: linear-gradient(180deg, #fff8d6 0%, #f1ca6d 48%, #b37d1e 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 6px 18px rgba(229, 185, 92, 0.38));
      word-break: keep-all;
    }

    .lobby-divider {
      display: flex;
      align-items: center;
      gap: 10px;
      width: min(200px, 78%);
      margin: 1px 0;
    }
    .lobby-divider::before,
    .lobby-divider::after {
      content: "";
      flex: 1;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--gold), transparent);
    }
    .lobby-divider span {
      color: var(--gold-bright);
      font-size: 9px;
    }

    .game-subtitle {
      font-size: clamp(12px, 1.9vw, 16px);
      font-weight: 700;
      color: var(--ivory);
      letter-spacing: 0.14em;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.6);
      word-break: keep-all;
    }

    .lobby-right {
      display: flex;
      flex-direction: column;
      gap: clamp(6px, 1.2vh, 11px);
      width: 100%;
      z-index: 1;
    }

    .option-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .option-label {
      font-size: clamp(10px, 1.4vw, 11px);
      font-weight: 700;
      letter-spacing: 0.08em;
      color: var(--gold-bright);
      text-transform: uppercase;
    }

    .btn-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(76px, 1fr));
      gap: 6px;
    }

    .opt-btn {
      padding: clamp(6px, 1vh, 9px) 6px;
      border-radius: 9px;
      border: 1px solid rgba(229, 185, 92, 0.25);
      background: linear-gradient(180deg, rgba(22, 32, 52, 0.88), rgba(12, 18, 32, 0.92));
      color: var(--ivory);
      font-size: clamp(10px, 1.5vw, 12px);
      font-weight: 700;
      letter-spacing: 0.01em;
      cursor: pointer;
      white-space: nowrap;
      transition: transform 0.1s, background 0.15s, border-color 0.15s, box-shadow 0.15s;
    }

    .opt-btn.active {
      background: linear-gradient(135deg, #fde68a 0%, #e5b95c 52%, #b38025 100%);
      color: #070b14;
      border-color: #fff6cf;
      box-shadow: 0 4px 14px rgba(229, 185, 92, 0.42), inset 0 1px 0 rgba(255, 255, 255, 0.6);
    }

    .start-btn {
      width: 100%;
      max-width: 240px;
      margin-top: 2px;
      padding: clamp(10px, 1.6vh, 14px) 18px;
      border: 1.5px solid var(--gold-bright);
      border-radius: 12px;
      background: linear-gradient(135deg, #16a34a 0%, #15803d 55%, #166534 100%);
      color: #ffffff;
      font-size: clamp(14px, 2vw, 18px);
      font-weight: 900;
      letter-spacing: 0.06em;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(22, 163, 74, 0.42), inset 0 1px 0 rgba(255, 255, 255, 0.35);
      white-space: nowrap;
      transition: transform 0.12s;
    }
    .start-btn:active { transform: scale(0.96); }

    /* ===== NICKNAME INPUT & RANKING BUTTON ===== */
    .nickname-wrap {
      width: 100%;
      max-width: 240px;
      display: flex;
      flex-direction: column;
      gap: 4px;
      margin-top: 2px;
    }

    .nickname-input {
      width: 100%;
      padding: 8px 12px;
      border-radius: 10px;
      border: 1.5px solid rgba(229, 185, 92, 0.55);
      background: rgba(7, 11, 20, 0.85);
      color: var(--gold-bright);
      font-size: 13px;
      font-weight: 700;
      text-align: center;
      outline: none;
      letter-spacing: 0.04em;
      box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.5);
      transition: border-color 0.15s, box-shadow 0.15s;
    }
    .nickname-input::placeholder {
      color: rgba(248, 245, 238, 0.45);
      font-weight: 500;
    }
    .nickname-input:focus {
      border-color: #fff6cf;
      box-shadow: 0 0 12px rgba(229, 185, 92, 0.4), inset 0 2px 8px rgba(0, 0, 0, 0.5);
    }

    .lobby-actions {
      width: 100%;
      max-width: 240px;
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .rank-open-btn {
      padding: clamp(10px, 1.6vh, 14px) 12px;
      border: 1.5px solid rgba(229, 185, 92, 0.65);
      border-radius: 12px;
      background: linear-gradient(180deg, rgba(229, 185, 92, 0.22), rgba(15, 23, 42, 0.92));
      color: var(--gold-bright);
      font-size: clamp(12px, 1.6vw, 14px);
      font-weight: 900;
      cursor: pointer;
      white-space: nowrap;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.4);
      transition: transform 0.1s;
    }
    .rank-open-btn:active { transform: scale(0.95); }

    /* ===== RANKING MODAL ===== */
    #ranking-modal {
      position: absolute;
      inset: 0;
      z-index: 70;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 14px;
      background: rgba(3, 6, 12, 0.86);
      backdrop-filter: blur(10px);
    }
    #ranking-modal.hidden { display: none; }

    .ranking-card {
      position: relative;
      width: min(96%, 640px);
      max-height: 92%;
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding: 18px 20px;
      border-radius: 20px;
      background: linear-gradient(180deg, rgba(13, 19, 34, 0.97), rgba(7, 11, 20, 0.98));
      border: 1.5px solid rgba(229, 185, 92, 0.65);
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.85), 0 0 36px rgba(229, 185, 92, 0.16);
      overflow: hidden;
    }
    .ranking-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      border-bottom: 1px solid rgba(229, 185, 92, 0.28);
      padding-bottom: 8px;
    }
    .ranking-title {
      font-family: "Cinzel", serif;
      font-size: clamp(18px, 3vw, 24px);
      font-weight: 900;
      color: var(--gold-bright);
      letter-spacing: 0.08em;
    }
    .ranking-table-wrap {
      flex: 1;
      overflow-y: auto;
      overflow-x: auto;
      border-radius: 12px;
      border: 1px solid rgba(229, 185, 92, 0.22);
      background: rgba(5, 8, 15, 0.65);
    }
    table.ranking-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
      text-align: center;
      white-space: nowrap;
    }
    table.ranking-table th {
      position: sticky;
      top: 0;
      background: rgba(20, 29, 48, 0.98);
      color: var(--gold-bright);
      padding: 8px 6px;
      font-weight: 800;
      border-bottom: 1px solid rgba(229, 185, 92, 0.35);
    }
    table.ranking-table td {
      padding: 7px 6px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.06);
      color: var(--ivory);
      font-weight: 600;
    }
    .rank-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 24px;
      height: 22px;
      border-radius: 999px;
      font-weight: 900;
      font-size: 11px;
    }
    .rank-1 { background: linear-gradient(135deg, #fde68a, #d97706); color: #070b14; }
    .rank-2 { background: linear-gradient(135deg, #e2e8f0, #94a3b8); color: #070b14; }
    .rank-3 { background: linear-gradient(135deg, #fdba74, #b45309); color: #070b14; }
    .ranking-empty {
      padding: 28px 12px;
      text-align: center;
      color: rgba(248, 245, 238, 0.55);
      font-size: 13px;
    }
    .ranking-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .rank-clear-btn {
      padding: 7px 14px;
      border-radius: 10px;
      border: 1px solid rgba(239, 68, 68, 0.5);
      background: rgba(127, 29, 29, 0.45);
      color: #fca5a5;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .rank-close-btn {
      padding: 7px 18px;
      border-radius: 10px;
      border: 1px solid rgba(229, 185, 92, 0.6);
      background: linear-gradient(135deg, #fde68a, #b38025);
      color: #070b14;
      font-size: 12px;
      font-weight: 900;
      cursor: pointer;
    }

    /* ===== CRITICAL FIX: COMPACT LANDSCAPE LOBBY (NO OVERFLOW) ===== */
    @media (orientation: landscape) and (max-height: 620px) {
      #lobby {
        padding: 8px 12px;
        overflow: hidden;
      }
      .lobby-card {
        flex-direction: row;
        align-items: center;
        padding: 12px 18px;
        gap: 16px;
        max-height: 96%;
        overflow-y: auto;
        overflow-x: hidden;
      }
      .lobby-left {
        flex: 0.85;
        gap: 4px;
        padding-right: 14px;
        border-right: 1px solid rgba(229, 185, 92, 0.28);
      }
      .lobby-right {
        flex: 1.3;
        gap: 6px;
      }
      .option-group {
        gap: 3px;
      }
      .option-label {
        font-size: 10px;
      }
      .opt-btn {
        padding: 5px 6px;
        font-size: 11px;
        border-radius: 8px;
      }
      .game-title {
        font-size: clamp(18px, 3vw, 25px);
        line-height: 1.1;
      }
      .game-subtitle {
        font-size: 12px;
      }
      .start-btn {
        padding: 9px 18px;
        font-size: 15px;
      }
      .nickname-input {
        padding: 6px 10px;
        font-size: 12px;
      }
      .rank-open-btn {
        padding: 9px 10px;
        font-size: 12px;
      }
    }

    #app.force-landscape-rotated #lobby {
      padding: 8px 12px;
      overflow: hidden;
    }
    #app.force-landscape-rotated .lobby-card {
      flex-direction: row;
      align-items: center;
      padding: 12px 18px;
      gap: 16px;
      max-height: 96%;
      overflow-y: auto;
      overflow-x: hidden;
    }
    #app.force-landscape-rotated .lobby-left {
      flex: 0.85;
      gap: 4px;
      padding-right: 14px;
      border-right: 1px solid rgba(229, 185, 92, 0.28);
    }
    #app.force-landscape-rotated .lobby-right {
      flex: 1.3;
      gap: 6px;
    }
    #app.force-landscape-rotated .option-group {
      gap: 3px;
    }
    #app.force-landscape-rotated .option-label {
      font-size: 10px;
    }
    #app.force-landscape-rotated .opt-btn {
      padding: 5px 6px;
      font-size: 11px;
      border-radius: 8px;
    }
    #app.force-landscape-rotated .game-title {
      font-size: clamp(18px, 3vw, 25px);
      line-height: 1.1;
    }
    #app.force-landscape-rotated .game-subtitle {
      font-size: 12px;
    }
    #app.force-landscape-rotated .start-btn {
      padding: 9px 18px;
      font-size: 15px;
    }
    #app.force-landscape-rotated .nickname-input {
      padding: 6px 10px;
      font-size: 12px;
    }
    #app.force-landscape-rotated .rank-open-btn {
      padding: 9px 10px;
      font-size: 12px;
    }

    /* ===== GLASSMORPHIC TOP HUD ===== */
    #hud {
      position: absolute;
      top: 0; left: 0; right: 0;
      z-index: 20;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 12px;
      pointer-events: none;
    }
    #hud.hidden { display: none; }

    .hud-group {
      display: flex;
      align-items: center;
      gap: 8px;
      pointer-events: auto;
    }

    .hud-pill {
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(7, 11, 20, 0.78);
      border: 1px solid rgba(229, 185, 92, 0.48);
      backdrop-filter: blur(8px);
      font-size: 13px;
      font-weight: 800;
      letter-spacing: 0.05em;
      color: var(--ivory);
      white-space: nowrap;
      box-shadow: 0 4px 16px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.1);
    }

    #timer-pill {
      font-family: "Cinzel", serif;
      color: var(--gold-bright);
    }

    .hud-pill.alarm {
      background: linear-gradient(135deg, rgba(185, 28, 28, 0.92), rgba(127, 29, 29, 0.92));
      border-color: #fca5a5;
      color: #fff;
      animation: pulseAlarm 0.52s infinite alternate;
    }

    @keyframes pulseAlarm {
      from { transform: scale(1); }
      to { transform: scale(1.06); }
    }

    .hud-icon-btn {
      padding: 6px 11px;
      border-radius: 10px;
      background: rgba(7, 11, 20, 0.78);
      border: 1px solid rgba(229, 185, 92, 0.36);
      color: var(--ivory);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      white-space: nowrap;
      backdrop-filter: blur(8px);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
    }

    /* ===== BOTTOM-LEFT JOYSTICK ===== */
    #joystick-zone {
      position: absolute;
      left: 0; bottom: 0;
      width: 45%; height: 55%;
      z-index: 15;
      touch-action: none;
    }

    #joystick-base {
      position: absolute;
      width: 96px; height: 96px;
      border-radius: 50%;
      background: rgba(7, 11, 20, 0.32);
      border: 2px solid rgba(229, 185, 92, 0.45);
      transform: translate(-50%, -50%);
      pointer-events: none;
      backdrop-filter: blur(4px);
    }

    #joystick-knob {
      position: absolute;
      left: 50%; top: 50%;
      width: 42px; height: 42px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #fff8dc, #e5b95c 68%, #9a6c16);
      border: 2px solid rgba(255, 255, 255, 0.9);
      transform: translate(-50%, -50%);
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.45);
    }

    /* ===== COMPACT TRANSLUCENT GLASS SKILL BUTTONS ===== */
    #skills {
      position: absolute;
      right: 14px; bottom: 14px;
      z-index: 25;
      display: flex;
      gap: 10px;
      align-items: flex-end;
    }
    #skills.hidden { display: none; }

    .skill-btn {
      position: relative;
      width: 56px; height: 56px;
      border-radius: 50%;
      border: 1.5px solid rgba(229, 185, 92, 0.5);
      background: rgba(9, 14, 26, 0.44);
      backdrop-filter: blur(6px);
      color: var(--ivory);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      touch-action: none;
      overflow: hidden;
      transition: transform 0.08s;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
    }

    .skill-btn:active { transform: scale(0.9); }
    .skill-btn.active-skill {
      border-color: var(--gold-bright);
      box-shadow: 0 0 16px rgba(253, 230, 138, 0.72);
    }
    .skill-btn.on-cd { opacity: 0.48; }

    .skill-icon { font-size: 18px; line-height: 1; }
    .skill-name { font-size: 9px; font-weight: 800; margin-top: 2px; opacity: 0.95; }
    .skill-cd {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(0, 0, 0, 0.65);
      font-size: 14px;
      font-weight: 900;
      color: var(--gold-bright);
    }
    .skill-cd.hidden { display: none; }

    /* Disguise Prop Picker */
    #disguise-picker {
      position: absolute;
      right: 14px; bottom: 80px;
      z-index: 26;
      display: flex;
      gap: 6px;
      padding: 6px;
      border-radius: 14px;
      background: rgba(9, 14, 26, 0.84);
      border: 1px solid rgba(229, 185, 92, 0.45);
      backdrop-filter: blur(8px);
    }
    #disguise-picker.hidden { display: none; }

    .prop-btn {
      width: 40px; height: 40px;
      border-radius: 10px;
      border: 1px solid rgba(229, 185, 92, 0.28);
      background: rgba(255, 255, 255, 0.08);
      font-size: 19px;
      cursor: pointer;
    }

    /* ===== ELEGANT RESULT OVERLAY ===== */
    #result {
      position: absolute;
      inset: 0;
      z-index: 60;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      text-align: center;
      background: radial-gradient(circle at center, rgba(229, 185, 92, 0.14), rgba(5, 8, 15, 0.94) 68%);
      backdrop-filter: blur(12px);
    }
    #result.hidden { display: none; }

    .result-card {
      position: relative;
      width: min(92%, 520px);
      padding: 28px 24px;
      border-radius: 22px;
      background: rgba(9, 14, 26, 0.92);
      border: 1.5px solid rgba(229, 185, 92, 0.62);
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.82), 0 0 36px rgba(229, 185, 92, 0.16);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 14px;
    }

    .result-card::before {
      content: "";
      position: absolute;
      inset: 6px;
      border-radius: 16px;
      border: 1px solid rgba(229, 185, 92, 0.28);
      pointer-events: none;
    }

    #result-title {
      font-family: "Cinzel", serif;
      font-size: clamp(24px, 5vw, 40px);
      font-weight: 900;
      letter-spacing: 0.08em;
      word-break: keep-all;
    }
    #result-sub {
      font-size: clamp(14px, 2.3vw, 18px);
      color: var(--ivory);
      letter-spacing: 0.04em;
    }
    #retry-btn {
      margin-top: 6px;
      padding: 12px 30px;
      border: 1px solid #fff5cb;
      border-radius: 12px;
      background: linear-gradient(135deg, #fde68a 0%, #e5b95c 52%, #b38025 100%);
      color: #070b14;
      font-size: 15px;
      font-weight: 900;
      letter-spacing: 0.05em;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(229, 185, 92, 0.38);
      z-index: 1;
    }
  </style>
</head>
<body>
  <div id="app">
    <canvas id="gameCanvas"></canvas>

    <!-- Lobby -->
    <div id="lobby">
      <div class="lobby-card">
        <div class="lobby-left">
          <div class="brand-eyebrow">GRAND HEIST COLLECTION</div>
          <div class="game-title">UN GIOCO DA RAGAZZI</div>
          <div class="lobby-divider"><span>◆</span></div>
          <div class="game-subtitle">(식은 죽 먹기)</div>
          <div class="nickname-wrap">
            <input id="nickname-input" class="nickname-input" type="text" maxlength="10" placeholder="닉네임 입력 (최대 10자)" autocomplete="off" />
          </div>
          <div class="lobby-actions">
            <button id="start-btn" class="start-btn" style="flex:1;">▶ 작전 개시</button>
            <button id="open-rank-btn" class="rank-open-btn">🏆 랭킹</button>
          </div>
        </div>
        <div class="lobby-right">
          <div class="option-group">
            <div class="option-label">플레이 모드</div>
            <div class="btn-row" data-group="mode">
              <button class="opt-btn active" data-val="solo">1인 플레이</button>
              <button class="opt-btn" data-val="duo">2인 협동</button>
            </div>
          </div>
          <div class="option-group">
            <div class="option-label">난이도 (경호원 수)</div>
            <div class="btn-row" data-group="diff">
              <button class="opt-btn active" data-val="easy">쉬움 (3명)</button>
              <button class="opt-btn" data-val="normal">보통 (5명)</button>
              <button class="opt-btn" data-val="hard">어려움 (7명)</button>
            </div>
          </div>
          <div class="option-group">
            <div class="option-label">목표 보석 (제한 시간)</div>
            <div class="btn-row" data-group="jewel">
              <button class="opt-btn active" data-val="ruby">블러드 루비 (5분)</button>
              <button class="opt-btn" data-val="crown">황금 왕관 (4분)</button>
              <button class="opt-btn" data-val="diamond">블루 다이아 (3분)</button>
            </div>
          </div>
          <div class="option-group">
            <div class="option-label">맵 테마</div>
            <div class="btn-row" data-group="map">
              <button class="opt-btn active" data-val="emerald">에메랄드 온실</button>
              <button class="opt-btn" data-val="sapphire">사파이어 금고</button>
              <button class="opt-btn" data-val="royal">로열 루비 갤러리</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Top HUD -->
    <div id="hud" class="hidden">
      <div class="hud-group">
        <div id="timer-pill" class="hud-pill">05:00</div>
        <div id="status-pill" class="hud-pill">보석을 찾아라</div>
      </div>
      <div class="hud-group">
        <button id="joy-mode-btn" class="hud-icon-btn">🕹️유동</button>
        <button id="rotate-btn" class="hud-icon-btn">🔄 가로/세로</button>
        <button id="sound-btn" class="hud-icon-btn">🔊</button>
      </div>
    </div>

    <!-- Joystick -->
    <div id="joystick-zone" class="hidden">
      <div id="joystick-base">
        <div id="joystick-knob"></div>
      </div>
    </div>

    <!-- Disguise Prop Picker -->
    <div id="disguise-picker" class="hidden">
      <button class="prop-btn" data-prop="plant" title="화분">🪴</button>
      <button class="prop-btn" data-prop="crate" title="상자">📦</button>
      <button class="prop-btn" data-prop="statue" title="조각상">🗿</button>
      <button class="prop-btn" data-prop="chair" title="의자">🪑</button>
    </div>

    <!-- Skills -->
    <div id="skills" class="hidden">
      <button id="btn-disguise" class="skill-btn">
        <span class="skill-icon">🎭</span>
        <span class="skill-name">변신</span>
        <span class="skill-cd hidden"></span>
      </button>
      <button id="btn-blackout" class="skill-btn">
        <span class="skill-icon">⚡</span>
        <span class="skill-name">정전</span>
        <span class="skill-cd hidden"></span>
      </button>
      <button id="btn-freeze" class="skill-btn">
        <span class="skill-icon">❄️</span>
        <span class="skill-name">정지</span>
        <span class="skill-cd hidden"></span>
      </button>
    </div>

    <!-- Result -->
    <div id="result" class="hidden">
      <div class="result-card">
        <div id="result-title"></div>
        <div class="lobby-divider"><span>◆</span></div>
        <div id="result-sub"></div>
        <div id="result-stats" style="font-size:13px; color:#fde68a; font-weight:800; letter-spacing:0.04em;"></div>
        <div style="display:flex; gap:10px; margin-top:6px; z-index:1;">
          <button id="retry-btn">로비로 돌아가기</button>
          <button id="result-rank-btn" class="rank-open-btn">🏆 랭킹 보기</button>
        </div>
      </div>
    </div>

    <!-- Ranking Modal -->
    <div id="ranking-modal" class="hidden">
      <div class="ranking-card">
        <div class="ranking-header">
          <div class="ranking-title">🏆 HALL OF FAME</div>
          <span style="font-size:11px; color:rgba(253,230,138,0.75); font-weight:700;">TOP 15</span>
        </div>
        <div class="ranking-table-wrap">
          <table class="ranking-table">
            <thead>
              <tr>
                <th>순위</th>
                <th>닉네임</th>
                <th>점수</th>
                <th>클리어</th>
                <th>난이도 / 보석</th>
                <th>맵</th>
              </tr>
            </thead>
            <tbody id="ranking-tbody"></tbody>
          </table>
          <div id="ranking-empty" class="ranking-empty hidden">아직 등록된 기록이 없습니다. 첫 번째 괴도가 되어보세요!</div>
        </div>
        <div class="ranking-footer">
          <button id="rank-clear-btn" class="rank-clear-btn">기록 초기화</button>
          <button id="rank-close-btn" class="rank-close-btn">닫기</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    (() => {
      const app = document.getElementById('app');
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');

      const lobby = document.getElementById('lobby');
      const hud = document.getElementById('hud');
      const timerPill = document.getElementById('timer-pill');
      const statusPill = document.getElementById('status-pill');
      const joyZone = document.getElementById('joystick-zone');
      const joyBase = document.getElementById('joystick-base');
      const joyKnob = document.getElementById('joystick-knob');
      const skillsEl = document.getElementById('skills');
      const picker = document.getElementById('disguise-picker');
      const resultEl = document.getElementById('result');
      const resultTitle = document.getElementById('result-title');
      const resultSub = document.getElementById('result-sub');
      const resultStats = document.getElementById('result-stats');

      const nicknameInput = document.getElementById('nickname-input');
      const rankingModal = document.getElementById('ranking-modal');
      const rankingTbody = document.getElementById('ranking-tbody');
      const rankingEmpty = document.getElementById('ranking-empty');

      const btnDisguise = document.getElementById('btn-disguise');
      const btnBlackout = document.getElementById('btn-blackout');
      const btnFreeze = document.getElementById('btn-freeze');
      const soundBtn = document.getElementById('sound-btn');
      const rotateBtn = document.getElementById('rotate-btn');
      const joyModeBtn = document.getElementById('joy-mode-btn');

      const config = { mode: 'solo', diff: 'easy', jewel: 'ruby', map: 'emerald' };
      const GUARD_COUNT = { easy: 3, normal: 5, hard: 7 };
      const JEWEL_TIME = { ruby: 300, crown: 240, diamond: 180 };
      const DIFF_LABEL = { easy: '쉬움', normal: '보통', hard: '어려움' };
      const DIFF_MULT = { easy: 1, normal: 1.5, hard: 2.2 };
      const JEWEL_LABEL = { ruby: '블러드 루비', crown: '황금 왕관', diamond: '블루 다이아' };
      const JEWEL_BONUS = { ruby: 500, crown: 800, diamond: 1200 };
      const MAP_LABEL = { emerald: '에메랄드 온실', sapphire: '사파이어 금고', royal: '로열 루비 갤러리' };

      const LS_NICK = 'ragazzi_last_nick_v1';
      const LS_RANK = 'ragazzi_rankings_v1';

      // Load saved nickname
      try {
        const savedNick = localStorage.getItem(LS_NICK);
        if (savedNick) nicknameInput.value = savedNick;
      } catch (e) {}

      function getCurrentNickname() {
        const raw = (nicknameInput.value || '').trim().slice(0, 10);
        const nick = raw || '무명 괴도';
        try { localStorage.setItem(LS_NICK, raw); } catch (e) {}
        return nick;
      }

      function loadRankings() {
        try {
          const data = JSON.parse(localStorage.getItem(LS_RANK) || '[]');
          return Array.isArray(data) ? data : [];
        } catch (e) {
          return [];
        }
      }

      function saveRankings(list) {
        try { localStorage.setItem(LS_RANK, JSON.stringify(list)); } catch (e) {}
      }

      function formatTime(sec) {
        const s = Math.max(0, Math.round(sec));
        return `${String(Math.floor(s / 60)).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`;
      }

      function renderRankingModal() {
        const list = loadRankings();
        rankingTbody.innerHTML = '';
        if (list.length === 0) {
          rankingEmpty.classList.remove('hidden');
          return;
        }
        rankingEmpty.classList.add('hidden');
        list.forEach((entry, idx) => {
          const tr = document.createElement('tr');
          const badgeClass = idx === 0 ? 'rank-1' : idx === 1 ? 'rank-2' : idx === 2 ? 'rank-3' : '';
          tr.innerHTML = `
            <td><span class="rank-badge ${badgeClass}">${idx + 1}</span></td>
            <td style="color:#fde68a; font-weight:800;">${escapeHtml(entry.nickname)}</td>
            <td style="color:#34d399; font-weight:900;">${entry.score.toLocaleString()}</td>
            <td>${formatTime(entry.timeUsed)}</td>
            <td>${DIFF_LABEL[entry.diff] || entry.diff} / ${JEWEL_LABEL[entry.jewel] || entry.jewel}</td>
            <td>${MAP_LABEL[entry.map] || entry.map}</td>
          `;
          rankingTbody.appendChild(tr);
        });
      }

      function escapeHtml(str) {
        return String(str).replace(/[&<>"']/g, m => ({
          '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
        })[m]);
      }

      function openRanking() {
        unlockAudio();
        renderRankingModal();
        rankingModal.classList.remove('hidden');
      }

      // Balanced skills (Disguise shortened to 5 seconds)
      const SKILL = {
        disguise: { dur: 5,  cd: 22 },
        blackout: { dur: 10, cd: 22 },
        freeze:   { dur: 5,  cd: 20 }
      };

      const MAP_THEMES = {
        emerald: {
          floorA: '#0d4a44', floorB: '#125c54',
          grout: 'rgba(212, 175, 55, 0.2)',
          wall: '#26211e', wallTop: '#4c4640',
          trim: '#e5b95c', accent: '#34d399'
        },
        sapphire: {
          floorA: '#132046', floorB: '#1b2d5f',
          grout: 'rgba(56, 189, 248, 0.22)',
          wall: '#0c1220', wallTop: '#2b384e',
          trim: '#38bdf8', accent: '#60a5fa'
        },
        royal: {
          floorA: '#4a0618', floorB: '#621026',
          grout: 'rgba(251, 191, 36, 0.18)',
          wall: '#321810', wallTop: '#5e3122',
          trim: '#fbbf24', accent: '#f43f5e'
        }
      };

      const PROP_EMOJI = { plant: '🪴', crate: '📦', statue: '🗿', chair: '🪑' };

      // ===== WEB AUDIO API =====
      let audioCtx = null;
      let soundOn = true;
      let bgmTimer = null;
      let bgmStep = 0;

      function unlockAudio() {
        try {
          if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          if (audioCtx.state === 'suspended') audioCtx.resume();
        } catch (e) {}
      }

      function playTone(freq, dur = 0.12, type = 'triangle', gainVal = 0.08) {
        if (!soundOn || !audioCtx || audioCtx.state !== 'running') return;
        const osc = audioCtx.createOscillator();
        const g = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        g.gain.setValueAtTime(gainVal, audioCtx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
        osc.connect(g);
        g.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + dur);
      }

      function startBgm() {
        stopBgm();
        bgmStep = 0;
        bgmTimer = setInterval(() => {
          if (!game || game.state !== 'play' || !soundOn) return;
          if (game.alarm) {
            const notes = [880, 620, 880, 520];
            playTone(notes[bgmStep % 4], 0.18, 'sawtooth', 0.055);
          } else {
            const notes = [220, 261, 247, 196, 220, 293, 261, 247];
            playTone(notes[bgmStep % 8], 0.22, 'triangle', 0.04);
          }
          bgmStep++;
        }, 360);
      }

      function stopBgm() {
        if (bgmTimer) { clearInterval(bgmTimer); bgmTimer = null; }
      }

      function speakVictory() {
        if (!soundOn) return;
        try {
          if ('speechSynthesis' in window) {
            window.speechSynthesis.cancel();
            const u = new SpeechSynthesisUtterance('Un gioco da ragazzi! 식은 죽 먹기!');
            u.lang = 'it-IT';
            u.rate = 0.98;
            window.speechSynthesis.speak(u);
          }
        } catch (e) {}
      }

      // ===== COMPACT WORLD (1160 x 740) =====
      const WORLD_W = 1160;
      const WORLD_H = 740;
      const PLAYER_START = { x: 88, y: 370 };

      function buildWalls(theme) {
        const border = [
          { x: 0, y: 0, w: WORLD_W, h: 30 },
          { x: 0, y: WORLD_H - 30, w: WORLD_W, h: 30 },
          { x: 0, y: 0, w: 30, h: WORLD_H },
          { x: WORLD_W - 30, y: 0, w: 30, h: WORLD_H }
        ];
        if (theme === 'emerald') {
          return border.concat([
            { x: 190, y: 135, w: 165, h: 30 },
            { x: 190, y: 135, w: 30, h: 175 },
            { x: 465, y: 220, w: 230, h: 32 },
            { x: 465, y: 465, w: 230, h: 32 },
            { x: 810, y: 135, w: 165, h: 30 },
            { x: 945, y: 135, w: 30, h: 185 },
            { x: 215, y: 480, w: 150, h: 30 },
            { x: 810, y: 505, w: 165, h: 30 }
          ]);
        }
        if (theme === 'sapphire') {
          return border.concat([
            { x: 235, y: 110, w: 32, h: 245 },
            { x: 235, y: 425, w: 32, h: 205 },
            { x: 435, y: 195, w: 290, h: 32 },
            { x: 435, y: 195, w: 32, h: 145 },
            { x: 693, y: 400, w: 32, h: 145 },
            { x: 435, y: 515, w: 290, h: 32 },
            { x: 885, y: 120, w: 32, h: 235 },
            { x: 885, y: 445, w: 32, h: 195 }
          ]);
        }
        return border.concat([
          { x: 205, y: 165, w: 190, h: 34 },
          { x: 205, y: 535, w: 190, h: 34 },
          { x: 495, y: 295, w: 170, h: 150 },
          { x: 765, y: 165, w: 190, h: 34 },
          { x: 765, y: 535, w: 190, h: 34 }
        ]);
      }

      function buildProps(theme) {
        if (theme === 'emerald') {
          return [
            { type: 'skylight', x: 580, y: 360, r: 80 },
            { type: 'planter', x: 135, y: 95 },
            { type: 'planter', x: 135, y: 645 },
            { type: 'planter', x: 1060, y: 95 },
            { type: 'planter', x: 1060, y: 645 },
            { type: 'planter', x: 580, y: 95 },
            { type: 'fern', x: 380, y: 195 },
            { type: 'fern', x: 760, y: 550 },
            { type: 'fern', x: 380, y: 560 },
            { type: 'fern', x: 760, y: 185 },
            { type: 'fern', x: 295, y: 370 },
            { type: 'fern', x: 865, y: 370 }
          ];
        }
        if (theme === 'sapphire') {
          return [
            { type: 'laser', x1: 267, y1: 390, x2: 435, y2: 390 },
            { type: 'laser', x1: 725, y1: 350, x2: 885, y2: 350 },
            { type: 'terminal', x: 350, y: 105 },
            { type: 'terminal', x: 810, y: 635 },
            { type: 'terminal', x: 580, y: 365 },
            { type: 'locker', x: 105, y: 110 },
            { type: 'locker', x: 105, y: 625 },
            { type: 'locker', x: 1055, y: 110 },
            { type: 'locker', x: 1055, y: 625 }
          ];
        }
        return [
          { type: 'carpet', x: 85, y: 324, w: 990, h: 92 },
          { type: 'pedestal', x: 295, y: 105 },
          { type: 'pedestal', x: 865, y: 105 },
          { type: 'pedestal', x: 295, y: 635 },
          { type: 'pedestal', x: 865, y: 635 },
          { type: 'candle', x: 470, y: 278 },
          { type: 'candle', x: 690, y: 278 },
          { type: 'candle', x: 470, y: 462 },
          { type: 'candle', x: 690, y: 462 },
          { type: 'candle', x: 185, y: 315 },
          { type: 'candle', x: 185, y: 425 },
          { type: 'candle', x: 975, y: 315 },
          { type: 'candle', x: 975, y: 425 }
        ];
      }

      // Distant jewel spots (guaranteed >= 650px away from player spawn (88, 370))
      const JEWEL_SPOTS = [
        { x: 1030, y: 370 },
        { x: 1015, y: 115 },
        { x: 1015, y: 625 },
        { x: 890,  y: 100 },
        { x: 890,  y: 640 }
      ];

      function pickJewelSpot(walls) {
        const candidates = JEWEL_SPOTS.filter(s => {
          const dist = Math.hypot(s.x - PLAYER_START.x, s.y - PLAYER_START.y);
          const hitsWall = walls.some(w => rectCircleHit(w, s.x, s.y, 24));
          return dist >= 650 && !hitsWall;
        });
        if (candidates.length > 0) {
          return candidates[Math.floor(Math.random() * candidates.length)];
        }
        return { x: 1030, y: 370 };
      }

      let game = null;
      let forceLandscape = false;
      let joyFloating = true;
      const keys = {};

      // Brawl Stars-style joystick with limited origin drag
      const joy = {
        active: false, id: null,
        originX: 84, originY: 0, startX: 84, startY: 0,
        dx: 0, dy: 0, maxR: 44, maxDrag: 18
      };

      function resetJoyVisual() {
        const rect = joyZone.getBoundingClientRect();
        const x = 82;
        const y = Math.max(70, rect.height - 82);
        joyBase.style.left = x + 'px';
        joyBase.style.top = y + 'px';
        joyKnob.style.transform = 'translate(-50%, -50%)';
      }

      function mapPointerToZone(e) {
        const rect = joyZone.getBoundingClientRect();
        if (!forceLandscape) return { x: e.clientX - rect.left, y: e.clientY - rect.top };
        return { x: e.clientY - rect.top, y: rect.right - e.clientX };
      }

      joyZone.addEventListener('pointerdown', (e) => {
        if (!game || game.state !== 'play' || joy.active) return;
        unlockAudio();
        e.preventDefault();
        joyZone.setPointerCapture(e.pointerId);
        const p = mapPointerToZone(e);
        joy.active = true;
        joy.id = e.pointerId;
        if (joyFloating) {
          joy.originX = p.x; joy.originY = p.y;
          joy.startX = p.x; joy.startY = p.y;
        } else {
          const rect = joyZone.getBoundingClientRect();
          joy.originX = 82; joy.originY = Math.max(70, rect.height - 82);
          joy.startX = joy.originX; joy.startY = joy.originY;
        }
        joyBase.style.left = joy.originX + 'px';
        joyBase.style.top = joy.originY + 'px';
        updateJoy(p.x, p.y);
      });

      joyZone.addEventListener('pointermove', (e) => {
        if (!joy.active || e.pointerId !== joy.id) return;
        e.preventDefault();
        updateJoy(mapPointerToZone(e).x, mapPointerToZone(e).y);
      });

      function endJoy(e) {
        if (!joy.active || e.pointerId !== joy.id) return;
        joy.active = false; joy.id = null;
        joy.dx = 0; joy.dy = 0;
        resetJoyVisual();
      }
      joyZone.addEventListener('pointerup', endJoy);
      joyZone.addEventListener('pointercancel', endJoy);

      function updateJoy(px, py) {
        let vx = px - joy.originX;
        let vy = py - joy.originY;
        let dist = Math.hypot(vx, vy);
        if (dist > joy.maxR && joyFloating) {
          const shift = dist - joy.maxR;
          joy.originX += (vx / dist) * shift;
          joy.originY += (vy / dist) * shift;
          const ox = joy.originX - joy.startX;
          const oy = joy.originY - joy.startY;
          const od = Math.hypot(ox, oy);
          if (od > joy.maxDrag) {
            joy.originX = joy.startX + (ox / od) * joy.maxDrag;
            joy.originY = joy.startY + (oy / od) * joy.maxDrag;
          }
          joyBase.style.left = joy.originX + 'px';
          joyBase.style.top = joy.originY + 'px';
          vx = px - joy.originX;
          vy = py - joy.originY;
          dist = Math.hypot(vx, vy);
        }
        const clamped = Math.min(dist, joy.maxR);
        const angle = Math.atan2(vy, vx);
        joyKnob.style.transform = `translate(calc(-50% + ${Math.cos(angle) * clamped}px), calc(-50% + ${Math.sin(angle) * clamped}px))`;
        if (dist < 6) {
          joy.dx = 0; joy.dy = 0;
        } else {
          const mag = Math.min(1, clamped / joy.maxR);
          joy.dx = Math.cos(angle) * mag;
          joy.dy = Math.sin(angle) * mag;
        }
      }

      function rectCircleHit(r, cx, cy, cr) {
        const nx = Math.max(r.x, Math.min(cx, r.x + r.w));
        const ny = Math.max(r.y, Math.min(cy, r.y + r.h));
        return Math.hypot(cx - nx, cy - ny) < cr;
      }

      function moveWithWalls(ent, dx, dy, walls) {
        let moved = false;
        const nx = ent.x + dx;
        if (!walls.some(w => rectCircleHit(w, nx, ent.y, ent.r))) { ent.x = nx; moved = true; }
        const ny = ent.y + dy;
        if (!walls.some(w => rectCircleHit(w, ent.x, ny, ent.r))) { ent.y = ny; moved = true; }
        return moved;
      }

      function lineIntersectsRect(x1, y1, x2, y2, r) {
        const steps = 12;
        for (let i = 1; i < steps; i++) {
          const t = i / steps;
          const x = x1 + (x2 - x1) * t;
          const y = y1 + (y2 - y1) * t;
          if (x >= r.x && x <= r.x + r.w && y >= r.y && y <= r.y + r.h) return true;
        }
        return false;
      }

      function startGame() {
        unlockAudio();
        const theme = config.map;
        const walls = buildWalls(theme);
        const props = buildProps(theme);
        const spot = pickJewelSpot(walls);
        const count = GUARD_COUNT[config.diff];
        const guards = [];
        const spawns = [
          { x: 435, y: 135 }, { x: 725, y: 135 }, { x: 580, y: 370 },
          { x: 435, y: 605 }, { x: 725, y: 605 }, { x: 865, y: 295 },
          { x: 865, y: 475 }
        ];
        for (let i = 0; i < count; i++) {
          const s = spawns[i % spawns.length];
          guards.push({
            x: s.x, y: s.y, r: 16,
            angle: Math.random() * Math.PI * 2,
            speed: 98 + i * 5,
            dirTimer: 0,
            state: 'patrol', // patrol | search | chase
            lastSeen: null,
            searchTimer: 0,
            scanPhase: 0,
            flankAngle: ((i / count) - 0.5) * 1.5
          });
        }

        game = {
          state: 'play',
          theme, walls, props,
          nickname: getCurrentNickname(),
          diff: config.diff,
          jewelType: config.jewel,
          player: { x: PLAYER_START.x, y: PLAYER_START.y, r: 15, speed: 195, angle: 0, moving: false },
          exit: { x: 76, y: 370, r: 42 },
          jewel: { x: spot.x, y: spot.y, type: config.jewel, taken: false },
          guards,
          totalTime: JEWEL_TIME[config.jewel],
          timeLeft: JEWEL_TIME[config.jewel],
          alarm: false,
          disguiseLeft: 0, disguiseProp: 'plant',
          blackoutLeft: 0, freezeLeft: 0,
          cd: { disguise: 0, blackout: 0, freeze: 0 }
        };

        lobby.classList.add('hidden');
        resultEl.classList.add('hidden');
        hud.classList.remove('hidden');
        joyZone.classList.remove('hidden');
        skillsEl.classList.remove('hidden');
        picker.classList.add('hidden');
        statusPill.classList.remove('alarm');
        statusPill.textContent = '보석을 찾아라';

        resize();
        resetJoyVisual();
        startBgm();
        playTone(523, 0.12);
      }

      function endGame(win, msg) {
        if (!game) return;
        game.state = win ? 'win' : 'lose';
        stopBgm();
        joy.active = false; joy.dx = 0; joy.dy = 0;
        hud.classList.add('hidden');
        joyZone.classList.add('hidden');
        skillsEl.classList.add('hidden');
        picker.classList.add('hidden');
        resultEl.classList.remove('hidden');

        if (win) {
          const timeUsed = Math.max(1, game.totalTime - game.timeLeft);
          const remainingBonus = Math.round(game.timeLeft * 12);
          const score = Math.round((remainingBonus + (JEWEL_BONUS[game.jewelType] || 500)) * (DIFF_MULT[game.diff] || 1));

          const entry = {
            nickname: game.nickname || '무명 괴도',
            score,
            timeUsed,
            diff: game.diff,
            jewel: game.jewelType,
            map: game.theme,
            date: new Date().toISOString()
          };
          const list = loadRankings();
          list.push(entry);
          list.sort((a, b) => (b.score - a.score) || (a.timeUsed - b.timeUsed));
          const rankIdx = list.indexOf(entry);
          const trimmed = list.slice(0, 15);
          saveRankings(trimmed);

          resultTitle.textContent = 'UN GIOCO DA RAGAZZI!';
          resultTitle.style.color = '#fde68a';
          resultSub.textContent = `(${entry.nickname}) 완벽한 탈출에 성공했습니다!`;
          resultStats.textContent = `점수: ${score.toLocaleString()}점 · 클리어: ${formatTime(timeUsed)} · 🏆 현재 순위: ${rankIdx < 15 ? (rankIdx + 1) + '위!' : '순위권 밖'}`;
          playTone(523, 0.15);
          setTimeout(() => playTone(659, 0.15), 130);
          setTimeout(() => playTone(784, 0.25), 260);
          speakVictory();
        } else {
          resultTitle.textContent = 'MISSION FAILED';
          resultTitle.style.color = '#f87171';
          resultSub.textContent = msg;
          resultStats.textContent = '';
          playTone(180, 0.4, 'sawtooth', 0.1);
        }
      }

      function triggerDisguise(prop) {
        if (!game || game.state !== 'play' || game.cd.disguise > 0) return;
        game.disguiseProp = prop || game.disguiseProp;
        game.disguiseLeft = SKILL.disguise.dur;
        game.cd.disguise = SKILL.disguise.cd;
        picker.classList.add('hidden');
        // Immediately break guard lock-on so chasing guards switch to '?' search
        for (const g of game.guards) {
          if (g.state === 'chase') {
            g.state = 'search';
            g.lastSeen = { x: g.x + Math.cos(g.angle) * 60, y: g.y + Math.sin(g.angle) * 60 };
            g.searchTimer = 2.8;
          }
        }
        playTone(440, 0.15, 'sine', 0.08);
      }

      function triggerBlackout() {
        if (!game || game.state !== 'play' || game.cd.blackout > 0) return;
        game.blackoutLeft = SKILL.blackout.dur;
        game.cd.blackout = SKILL.blackout.cd;
        playTone(160, 0.35, 'sawtooth', 0.08);
      }

      function triggerFreeze() {
        if (!game || game.state !== 'play' || game.cd.freeze > 0) return;
        game.freezeLeft = SKILL.freeze.dur;
        game.cd.freeze = SKILL.freeze.cd;
        playTone(720, 0.22, 'triangle', 0.08);
      }

      document.querySelectorAll('.btn-row').forEach(row => {
        const group = row.dataset.group;
        row.querySelectorAll('.opt-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            unlockAudio();
            row.querySelectorAll('.opt-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            config[group] = btn.dataset.val;
            playTone(420, 0.06);
          });
        });
      });

      document.getElementById('start-btn').addEventListener('click', startGame);
      document.getElementById('retry-btn').addEventListener('click', () => {
        resultEl.classList.add('hidden');
        lobby.classList.remove('hidden');
      });
      document.getElementById('open-rank-btn').addEventListener('click', openRanking);
      document.getElementById('result-rank-btn').addEventListener('click', openRanking);
      document.getElementById('rank-close-btn').addEventListener('click', () => rankingModal.classList.add('hidden'));
      document.getElementById('rank-clear-btn').addEventListener('click', () => {
        saveRankings([]);
        renderRankingModal();
      });

      btnDisguise.addEventListener('pointerdown', (e) => {
        e.preventDefault(); unlockAudio();
        if (!game || game.cd.disguise > 0) return;
        picker.classList.toggle('hidden');
      });
      picker.querySelectorAll('.prop-btn').forEach(b => {
        b.addEventListener('pointerdown', (e) => {
          e.preventDefault(); unlockAudio();
          triggerDisguise(b.dataset.prop);
        });
      });
      btnBlackout.addEventListener('pointerdown', (e) => { e.preventDefault(); unlockAudio(); triggerBlackout(); });
      btnFreeze.addEventListener('pointerdown', (e) => { e.preventDefault(); unlockAudio(); triggerFreeze(); });

      soundBtn.addEventListener('click', () => {
        unlockAudio(); soundOn = !soundOn;
        soundBtn.textContent = soundOn ? '🔊' : '🔇';
      });
      joyModeBtn.addEventListener('click', () => {
        joyFloating = !joyFloating;
        joyModeBtn.textContent = joyFloating ? '🕹️유동' : '🕹️고정';
      });
      rotateBtn.addEventListener('click', () => {
        forceLandscape = !forceLandscape;
        app.classList.toggle('force-landscape-rotated', forceLandscape);
        setTimeout(() => { resize(); resetJoyVisual(); }, 50);
      });

      window.addEventListener('keydown', (e) => {
        if (document.activeElement === nicknameInput) return;
        keys[e.code] = true;
        if (e.code === 'Space' || e.code === 'KeyL') triggerDisguise();
        if (e.code === 'Digit1' || e.code === 'KeyJ') triggerBlackout();
        if (e.code === 'Digit2' || e.code === 'KeyK') triggerFreeze();
        if ((e.code === 'Enter' || e.code === 'Space') && !lobby.classList.contains('hidden')) startGame();
      });
      window.addEventListener('keyup', (e) => { keys[e.code] = false; });

      function resize() {
        canvas.width = app.clientWidth;
        canvas.height = app.clientHeight;
      }
      window.addEventListener('resize', () => { resize(); resetJoyVisual(); });
      resize();

      function updateSkillBtn(btn, cdVal, activeVal) {
        const cdEl = btn.querySelector('.skill-cd');
        btn.classList.toggle('active-skill', activeVal > 0);
        btn.classList.toggle('on-cd', cdVal > 0);
        if (cdVal > 0) {
          cdEl.classList.remove('hidden');
          cdEl.textContent = Math.ceil(cdVal);
        } else {
          cdEl.classList.add('hidden');
        }
      }

      // ===== SMARTER GUARD AI: Whisker obstacle-avoidance steering =====
      function isBlockedAhead(g, ang, dist) {
        const px = g.x + Math.cos(ang) * dist;
        const py = g.y + Math.sin(ang) * dist;
        return game.walls.some(w => rectCircleHit(w, px, py, g.r * 0.9));
      }

      function steerGuardToward(g, tx, ty, spd, dt) {
        const baseAng = Math.atan2(ty - g.y, tx - g.x);
        const probeDist = 34;
        let chosenAng = baseAng;

        if (isBlockedAhead(g, baseAng, probeDist)) {
          const offsets = [0.65, -0.65, 1.15, -1.15, 1.6, -1.6];
          for (const off of offsets) {
            if (!isBlockedAhead(g, baseAng + off, probeDist)) {
              chosenAng = baseAng + off;
              break;
            }
          }
        }
        g.angle = chosenAng;
        moveWithWalls(g, Math.cos(chosenAng) * spd * dt, Math.sin(chosenAng) * spd * dt, game.walls);
      }

      let last = performance.now();
      function loop(now) {
        const dt = Math.min(0.05, (now - last) / 1000);
        last = now;
        if (game && game.state === 'play') update(dt);
        render();
        requestAnimationFrame(loop);
      }

      function update(dt) {
        game.timeLeft -= dt;
        if (game.timeLeft <= 0) return endGame(false, '제한 시간이 초과되었습니다!');
        const mm = String(Math.floor(game.timeLeft / 60)).padStart(2, '0');
        const ss = String(Math.floor(game.timeLeft % 60)).padStart(2, '0');
        timerPill.textContent = `${mm}:${ss}`;

        if (game.disguiseLeft > 0) game.disguiseLeft -= dt;
        if (game.blackoutLeft > 0) game.blackoutLeft -= dt;
        if (game.freezeLeft > 0) game.freezeLeft -= dt;
        game.cd.disguise = Math.max(0, game.cd.disguise - dt);
        game.cd.blackout = Math.max(0, game.cd.blackout - dt);
        game.cd.freeze = Math.max(0, game.cd.freeze - dt);
        updateSkillBtn(btnDisguise, game.cd.disguise, game.disguiseLeft);
        updateSkillBtn(btnBlackout, game.cd.blackout, game.blackoutLeft);
        updateSkillBtn(btnFreeze, game.cd.freeze, game.freezeLeft);

        let mx = joy.dx, my = joy.dy;
        if (keys.KeyW || keys.ArrowUp) my -= 1;
        if (keys.KeyS || keys.ArrowDown) my += 1;
        if (keys.KeyA || keys.ArrowLeft) mx -= 1;
        if (keys.KeyD || keys.ArrowRight) mx += 1;
        const ml = Math.hypot(mx, my);
        if (ml > 1) { mx /= ml; my /= ml; }
        game.player.moving = ml > 0.08;
        if (game.player.moving) game.player.angle = Math.atan2(my, mx);
        const pSpd = game.disguiseLeft > 0 ? game.player.speed * 0.78 : game.player.speed;
        moveWithWalls(game.player, mx * pSpd * dt, my * pSpd * dt, game.walls);

        if (!game.jewel.taken && Math.hypot(game.player.x - game.jewel.x, game.player.y - game.jewel.y) < 34) {
          game.jewel.taken = true;
          game.alarm = true;
          statusPill.textContent = '🚨 비상! 탈출구로!';
          statusPill.classList.add('alarm');
          playTone(900, 0.25, 'sawtooth', 0.12);
          game.guards.forEach(g => {
            if (game.disguiseLeft <= 0) {
              g.lastSeen = { x: game.player.x, y: game.player.y };
              g.state = 'chase';
            } else {
              g.state = 'search';
              g.lastSeen = { x: game.jewel.x, y: game.jewel.y };
              g.searchTimer = 2.8;
            }
          });
        }

        if (game.jewel.taken && Math.hypot(game.player.x - game.exit.x, game.player.y - game.exit.y) < game.exit.r) {
          return endGame(true);
        }

        const isBlackout = game.blackoutLeft > 0;
        const isFreeze = game.freezeLeft > 0;
        const isDisguised = game.disguiseLeft > 0;
        const viewDist = isBlackout ? 65 : 230;
        const viewHalfAngle = isBlackout ? 0.36 : 0.54;

        for (const g of game.guards) {
          if (!isFreeze) {
            if (game.alarm && !isDisguised) {
              g.state = 'chase';
              const targetX = game.player.x + Math.cos(g.flankAngle + Math.PI) * 34;
              const targetY = game.player.y + Math.sin(g.flankAngle + Math.PI) * 34;
              steerGuardToward(g, targetX, targetY, g.speed + 26, dt);
            } else if (g.state === 'search' && g.lastSeen) {
              const distToLast = Math.hypot(g.lastSeen.x - g.x, g.lastSeen.y - g.y);
              if (distToLast > 24) {
                steerGuardToward(g, g.lastSeen.x, g.lastSeen.y, g.speed + 12, dt);
              } else {
                g.scanPhase += dt * 3.2;
                g.angle += Math.sin(g.scanPhase) * dt * 2.4;
                g.searchTimer -= dt;
                if (g.searchTimer <= 0) { g.state = 'patrol'; g.lastSeen = null; }
              }
            } else {
              if (g.state === 'chase' && isDisguised) {
                g.state = 'search';
                g.lastSeen = { x: g.x + Math.cos(g.angle) * 50, y: g.y + Math.sin(g.angle) * 50 };
                g.searchTimer = 2.8;
              } else {
                g.state = 'patrol';
                g.dirTimer -= dt;
                if (g.dirTimer <= 0 || isBlockedAhead(g, g.angle, 36)) {
                  g.angle += (Math.random() > 0.5 ? 1 : -1) * (0.9 + Math.random() * 1.1);
                  g.dirTimer = 1.6 + Math.random() * 1.8;
                }
                moveWithWalls(g, Math.cos(g.angle) * g.speed * dt, Math.sin(g.angle) * g.speed * dt, game.walls);
              }
            }
          }

          // 100% absolute stealth while disguised: never detected or caught
          if (isDisguised) continue;

          const d = Math.hypot(game.player.x - g.x, game.player.y - g.y);
          if (d < viewDist) {
            const angToP = Math.atan2(game.player.y - g.y, game.player.x - g.x);
            let diff = angToP - g.angle;
            while (diff > Math.PI) diff -= Math.PI * 2;
            while (diff < -Math.PI) diff += Math.PI * 2;
            if (Math.abs(diff) < viewHalfAngle) {
              const blocked = game.walls.some(w => lineIntersectsRect(g.x, g.y, game.player.x, game.player.y, w));
              if (!blocked) {
                g.lastSeen = { x: game.player.x, y: game.player.y };
                g.state = 'search';
                g.searchTimer = 3.2;
                return endGame(false, '경호원의 시야에 발각되었습니다!');
              }
            }
          }
        }
      }

      // ===== RICH MAP FLOORS & THEMED PROPS =====
      function drawFloor(themeKey) {
        const theme = MAP_THEMES[themeKey];
        const tile = 80;
        for (let y = 0; y < WORLD_H; y += tile) {
          for (let x = 0; x < WORLD_W; x += tile) {
            ctx.fillStyle = ((x / tile + y / tile) % 2 === 0) ? theme.floorA : theme.floorB;
            ctx.fillRect(x, y, tile, tile);

            ctx.strokeStyle = theme.grout;
            ctx.lineWidth = themeKey === 'sapphire' ? 1.5 : 1;
            ctx.strokeRect(x, y, tile, tile);

            if (themeKey === 'sapphire') {
              ctx.fillStyle = 'rgba(148, 163, 184, 0.28)';
              ctx.fillRect(x + 5, y + 5, 3, 3);
              ctx.fillRect(x + tile - 8, y + 5, 3, 3);
              ctx.fillRect(x + 5, y + tile - 8, 3, 3);
              ctx.fillRect(x + tile - 8, y + tile - 8, 3, 3);
            }
          }
        }
      }

      function drawProps(props) {
        const t = performance.now() * 0.004;
        for (const p of props) {
          ctx.save();
          if (p.type === 'skylight') {
            const grad = ctx.createRadialGradient(p.x, p.y, 12, p.x, p.y, p.r);
            grad.addColorStop(0, 'rgba(110, 231, 183, 0.32)');
            grad.addColorStop(0.7, 'rgba(16, 185, 129, 0.14)');
            grad.addColorStop(1, 'rgba(16, 185, 129, 0.02)');
            ctx.fillStyle = grad;
            ctx.beginPath(); ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2); ctx.fill();
            ctx.strokeStyle = 'rgba(229, 185, 92, 0.65)';
            ctx.lineWidth = 3.5; ctx.stroke();
            ctx.strokeStyle = 'rgba(229, 185, 92, 0.32)';
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(p.x - p.r, p.y); ctx.lineTo(p.x + p.r, p.y);
            ctx.moveTo(p.x, p.y - p.r); ctx.lineTo(p.x, p.y + p.r);
            ctx.stroke();
          } else if (p.type === 'planter') {
            ctx.fillStyle = 'rgba(0,0,0,0.3)';
            ctx.beginPath(); ctx.arc(p.x + 3, p.y + 4, 26, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#78350f';
            ctx.beginPath(); ctx.arc(p.x, p.y, 25, 0, Math.PI * 2); ctx.fill();
            ctx.strokeStyle = '#d4a243'; ctx.lineWidth = 2; ctx.stroke();
            ctx.fillStyle = '#14532d';
            ctx.beginPath(); ctx.arc(p.x, p.y, 19, 0, Math.PI * 2); ctx.fill();
            for (let i = 0; i < 6; i++) {
              ctx.save(); ctx.translate(p.x, p.y); ctx.rotate((i / 6) * Math.PI * 2 + 0.2);
              ctx.fillStyle = i % 2 === 0 ? '#22c55e' : '#4ade80';
              ctx.beginPath(); ctx.ellipse(10, 0, 12, 5, 0, 0, Math.PI * 2); ctx.fill();
              ctx.restore();
            }
          } else if (p.type === 'fern') {
            for (let i = 0; i < 5; i++) {
              ctx.save(); ctx.translate(p.x, p.y); ctx.rotate((i / 5) * Math.PI * 2);
              ctx.fillStyle = 'rgba(52, 211, 153, 0.72)';
              ctx.beginPath(); ctx.ellipse(11, 0, 12, 4.5, 0, 0, Math.PI * 2); ctx.fill();
              ctx.restore();
            }
          } else if (p.type === 'laser') {
            const pulse = 0.45 + Math.sin(t * 2.4) * 0.25;
            ctx.strokeStyle = `rgba(244, 63, 94, ${pulse})`;
            ctx.lineWidth = 3.5;
            ctx.setLineDash([10, 6]);
            ctx.beginPath(); ctx.moveTo(p.x1, p.y1); ctx.lineTo(p.x2, p.y2); ctx.stroke();
            ctx.setLineDash([]);
            ctx.fillStyle = '#ef4444';
            ctx.beginPath(); ctx.arc(p.x1, p.y1, 5, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.arc(p.x2, p.y2, 5, 0, Math.PI * 2); ctx.fill();
          } else if (p.type === 'terminal') {
            ctx.fillStyle = '#0f172a'; ctx.fillRect(p.x - 22, p.y - 16, 44, 32);
            ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 1.5; ctx.strokeRect(p.x - 22, p.y - 16, 44, 32);
            ctx.fillStyle = 'rgba(56, 189, 248, 0.85)';
            ctx.fillRect(p.x - 16, p.y - 10, 32, 13);
            ctx.fillStyle = '#22c55e';
            ctx.fillRect(p.x - 14, p.y + 7, 6, 4);
            ctx.fillRect(p.x - 4, p.y + 7, 6, 4);
          } else if (p.type === 'locker') {
            ctx.fillStyle = '#1e293b'; ctx.fillRect(p.x - 24, p.y - 18, 48, 36);
            ctx.strokeStyle = '#60a5fa'; ctx.lineWidth = 1.8; ctx.strokeRect(p.x - 24, p.y - 18, 48, 36);
            ctx.strokeStyle = '#94a3b8'; ctx.lineWidth = 1.2;
            ctx.beginPath(); ctx.moveTo(p.x, p.y - 18); ctx.lineTo(p.x, p.y + 18); ctx.stroke();
            ctx.fillStyle = '#fde047';
            ctx.beginPath(); ctx.arc(p.x - 5, p.y, 2.5, 0, Math.PI * 2); ctx.fill();
            ctx.beginPath(); ctx.arc(p.x + 5, p.y, 2.5, 0, Math.PI * 2); ctx.fill();
          } else if (p.type === 'carpet') {
            ctx.fillStyle = '#7f1d1d';
            ctx.fillRect(p.x, p.y, p.w, p.h);
            ctx.strokeStyle = '#fbbf24';
            ctx.lineWidth = 3; ctx.strokeRect(p.x + 6, p.y + 6, p.w - 12, p.h - 12);
            ctx.fillStyle = '#facc15';
            for (let ty = p.y + 12; ty < p.y + p.h - 6; ty += 16) {
              ctx.fillRect(p.x - 6, ty, 6, 5);
              ctx.fillRect(p.x + p.w, ty, 6, 5);
            }
          } else if (p.type === 'pedestal') {
            ctx.fillStyle = '#f5f0e1'; ctx.fillRect(p.x - 20, p.y - 20, 40, 40);
            ctx.strokeStyle = '#b45309'; ctx.lineWidth = 2.5; ctx.strokeRect(p.x - 20, p.y - 20, 40, 40);
            ctx.fillStyle = '#d4af37';
            ctx.beginPath(); ctx.arc(p.x, p.y, 8, 0, Math.PI * 2); ctx.fill();
          } else if (p.type === 'candle') {
            const flicker = 16 + Math.sin(t * 3 + p.x) * 3;
            const cg = ctx.createRadialGradient(p.x, p.y, 2, p.x, p.y, flicker);
            cg.addColorStop(0, 'rgba(254, 240, 138, 0.72)');
            cg.addColorStop(1, 'rgba(251, 191, 36, 0)');
            ctx.fillStyle = cg;
            ctx.beginPath(); ctx.arc(p.x, p.y, flicker, 0, Math.PI * 2); ctx.fill();
            ctx.fillStyle = '#fef08a';
            ctx.beginPath(); ctx.arc(p.x, p.y, 4.5, 0, Math.PI * 2); ctx.fill();
          }
          ctx.restore();
        }
      }

      // Detailed top-down vector Thief
      function drawThief(p) {
        ctx.save();
        ctx.translate(p.x, p.y);
        ctx.rotate(p.angle);
        const wave = p.moving ? Math.sin(performance.now() * 0.015) * 6 : 0;
        ctx.strokeStyle = '#ef4444';
        ctx.lineWidth = 5;
        ctx.lineCap = 'round';
        ctx.beginPath();
        ctx.moveTo(-6, 0);
        ctx.quadraticCurveTo(-19, wave, -30, wave * 0.55);
        ctx.stroke();

        ctx.fillStyle = '#1e293b';
        ctx.beginPath(); ctx.ellipse(-2, 0, 14, 17, 0, 0, Math.PI * 2); ctx.fill();
        ctx.strokeStyle = '#38bdf8'; ctx.lineWidth = 1.6; ctx.stroke();

        ctx.fillStyle = '#0f172a';
        ctx.beginPath(); ctx.arc(2, 0, 11, 0, Math.PI * 2); ctx.fill();

        ctx.fillStyle = '#38bdf8';
        ctx.beginPath(); ctx.roundRect(6, -6, 6, 12, 3); ctx.fill();
        ctx.restore();
      }

      // Detailed top-down vector Guard with floating state icon
      function drawGuard(g, isFreeze) {
        ctx.save();
        ctx.translate(g.x, g.y);
        ctx.rotate(g.angle);

        ctx.fillStyle = isFreeze ? '#0284c7' : '#7f1d1d';
        ctx.beginPath(); ctx.ellipse(-2, 0, 14, 18, 0, 0, Math.PI * 2); ctx.fill();

        ctx.fillStyle = '#facc15';
        ctx.fillRect(-5, -15, 7, 5);
        ctx.fillRect(-5, 10, 7, 5);

        ctx.fillStyle = isFreeze ? '#38bdf8' : '#111827';
        ctx.beginPath(); ctx.arc(2, 0, 11, 0, Math.PI * 2); ctx.fill();
        ctx.fillRect(8, -7, 7, 14);
        ctx.fillStyle = '#fde047';
        ctx.beginPath(); ctx.arc(7, 0, 3, 0, Math.PI * 2); ctx.fill();
        ctx.restore();

        let mark = '';
        if (isFreeze) mark = '❄️';
        else if (g.state === 'chase') mark = '!';
        else if (g.state === 'search') mark = '?';
        if (mark) {
          ctx.save();
          ctx.font = '900 19px sans-serif';
          ctx.textAlign = 'center';
          ctx.fillStyle = mark === '!' ? '#ef4444' : '#fde047';
          ctx.strokeStyle = 'rgba(0,0,0,0.75)';
          ctx.lineWidth = 3;
          ctx.strokeText(mark, g.x, g.y - 25);
          ctx.fillText(mark, g.x, g.y - 25);
          ctx.restore();
        }
      }

      function drawJewel(x, y, type) {
        ctx.save();
        ctx.translate(x, y);
        const pulse = 1 + Math.sin(performance.now() * 0.006) * 0.08;
        ctx.scale(pulse, pulse);
        if (type === 'ruby') {
          ctx.fillStyle = '#ef4444'; ctx.strokeStyle = '#fecaca'; ctx.lineWidth = 2.5;
          ctx.beginPath();
          for (let i = 0; i < 8; i++) {
            const a = (i / 8) * Math.PI * 2 - Math.PI / 8;
            i === 0 ? ctx.moveTo(Math.cos(a) * 18, Math.sin(a) * 18) : ctx.lineTo(Math.cos(a) * 18, Math.sin(a) * 18);
          }
          ctx.closePath(); ctx.fill(); ctx.stroke();
        } else if (type === 'crown') {
          ctx.fillStyle = '#facc15'; ctx.strokeStyle = '#fef08a'; ctx.lineWidth = 2;
          ctx.beginPath();
          ctx.moveTo(-18, 12); ctx.lineTo(-14, -10); ctx.lineTo(-4, 2);
          ctx.lineTo(0, -14); ctx.lineTo(4, 2); ctx.lineTo(14, -10); ctx.lineTo(18, 12);
          ctx.closePath(); ctx.fill(); ctx.stroke();
        } else {
          ctx.fillStyle = '#38bdf8'; ctx.strokeStyle = '#e0f2fe'; ctx.lineWidth = 2.2;
          ctx.beginPath();
          ctx.moveTo(0, -18); ctx.lineTo(18, 0); ctx.lineTo(0, 18); ctx.lineTo(-18, 0);
          ctx.closePath(); ctx.fill(); ctx.stroke();
        }
        ctx.restore();
      }

      function render() {
        const w = canvas.width, h = canvas.height;
        ctx.clearRect(0, 0, w, h);
        if (!game) return;

        const theme = MAP_THEMES[game.theme];
        const zoom = Math.max(0.68, Math.min(1.05, Math.min(w / 920, h / 560)));
        const camX = game.player.x - w / (2 * zoom);
        const camY = game.player.y - h / (2 * zoom);

        ctx.save();
        ctx.scale(zoom, zoom);
        ctx.translate(-camX, -camY);

        drawFloor(game.theme);
        drawProps(game.props);

        // Exit zone
        ctx.save();
        ctx.beginPath();
        ctx.arc(game.exit.x, game.exit.y, game.exit.r, 0, Math.PI * 2);
        ctx.fillStyle = game.jewel.taken ? 'rgba(34, 197, 94, 0.35)' : 'rgba(148, 163, 184, 0.2)';
        ctx.fill();
        ctx.strokeStyle = game.jewel.taken ? '#22c55e' : '#94a3b8';
        ctx.lineWidth = 3; ctx.stroke();
        ctx.fillStyle = '#fff'; ctx.font = 'bold 13px sans-serif'; ctx.textAlign = 'center';
        ctx.fillText('EXIT', game.exit.x, game.exit.y + 5);
        ctx.restore();

        if (!game.jewel.taken) drawJewel(game.jewel.x, game.jewel.y, game.jewel.type);

        const isBlackout = game.blackoutLeft > 0;
        const isFreeze = game.freezeLeft > 0;
        const viewDist = isBlackout ? 65 : 230;
        const viewHalfAngle = isBlackout ? 0.36 : 0.54;

        for (const g of game.guards) {
          ctx.beginPath();
          ctx.moveTo(g.x, g.y);
          ctx.arc(g.x, g.y, viewDist, g.angle - viewHalfAngle, g.angle + viewHalfAngle);
          ctx.closePath();
          ctx.fillStyle = isFreeze ? 'rgba(56, 189, 248, 0.2)'
            : game.alarm ? 'rgba(239, 68, 68, 0.28)' : 'rgba(250, 204, 21, 0.22)';
          ctx.fill();
          drawGuard(g, isFreeze);
        }

        for (const wl of game.walls) {
          ctx.fillStyle = theme.wall; ctx.fillRect(wl.x, wl.y, wl.w, wl.h);
          ctx.fillStyle = theme.wallTop; ctx.fillRect(wl.x + 2, wl.y + 2, wl.w - 4, Math.max(8, wl.h - 8));
          ctx.strokeStyle = theme.trim; ctx.lineWidth = 1.6; ctx.strokeRect(wl.x, wl.y, wl.w, wl.h);
        }

        if (game.disguiseLeft > 0) {
          // Subtle golden/emerald stealth shimmer ring around disguised prop
          const pulse = 22 + Math.sin(performance.now() * 0.008) * 3;
          ctx.save();
          ctx.beginPath();
          ctx.arc(game.player.x, game.player.y, pulse, 0, Math.PI * 2);
          ctx.fillStyle = 'rgba(52, 211, 153, 0.16)';
          ctx.fill();
          ctx.strokeStyle = 'rgba(253, 230, 138, 0.72)';
          ctx.lineWidth = 2;
          ctx.setLineDash([5, 4]);
          ctx.stroke();
          ctx.restore();

          ctx.font = '32px sans-serif';
          ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
          ctx.fillText(PROP_EMOJI[game.disguiseProp] || '🪴', game.player.x, game.player.y);
        } else {
          drawThief(game.player);
        }

        ctx.restore();

        if (isBlackout) {
          ctx.fillStyle = 'rgba(2, 6, 23, 0.62)';
          ctx.fillRect(0, 0, w, h);
        }
      }

      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
