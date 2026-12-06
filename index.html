<!DOCTYPE html>
<html lang="ka">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>სინათლის გზა — მინიმალისტური თავსატეხი</title>
  <style>
    :root {
      --bg: #080c14;
      --surface: #0f1623;
      --surface-2: #151f30;
      --border: rgba(148, 163, 184, 0.14);
      --border-strong: rgba(148, 163, 184, 0.28);
      --text: #f1f5f9;
      --muted: #94a3b8;
      --gold: #fbbf24;
      --gold-glow: rgba(251, 191, 36, 0.22);
      --cyan: #38bdf8;
      --magenta: #f472b6;
      --success: #34d399;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      height: 100%;
      background: radial-gradient(circle at 50% 0%, #111a2c 0%, var(--bg) 68%);
      color: var(--text);
      font-family: "Inter", "Segoe UI", system-ui, -apple-system, sans-serif;
      overflow-x: hidden;
    }

    .app {
      min-height: 100%;
      max-width: 760px;
      margin: 0 auto;
      padding: 16px 16px 24px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    /* Header */
    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, rgba(251, 191, 36, 0.2), rgba(56, 189, 248, 0.12));
      border: 1px solid rgba(251, 191, 36, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 18px rgba(251, 191, 36, 0.16);
      flex-shrink: 0;
    }

    .brand-icon svg {
      width: 18px;
      height: 18px;
    }

    .brand-title {
      font-size: 1.08rem;
      font-weight: 650;
      letter-spacing: -0.01em;
      line-height: 1.2;
    }

    .brand-sub {
      font-size: 0.76rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .actions {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .btn {
      appearance: none;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      border-radius: 10px;
      padding: 8px 12px;
      font-size: 0.82rem;
      font-weight: 500;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: background 0.16s ease, border-color 0.16s ease, transform 0.1s ease, color 0.16s ease;
      font-family: inherit;
    }

    .btn:hover {
      background: var(--surface-2);
      border-color: var(--border-strong);
    }

    .btn:active {
      transform: scale(0.97);
    }

    .btn-icon {
      padding: 8px;
      width: 36px;
      height: 36px;
      justify-content: center;
    }

    .btn-primary {
      background: linear-gradient(135deg, #f59e0b, #fbbf24);
      color: #0b0f17;
      border-color: transparent;
      font-weight: 650;
      box-shadow: 0 4px 16px rgba(251, 191, 36, 0.25);
    }

    .btn-primary:hover {
      background: linear-gradient(135deg, #fbbf24, #fcd34d);
      border-color: transparent;
    }

    .btn-muted {
      color: var(--muted);
    }

    /* Level bar */
    .level-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background: rgba(15, 22, 35, 0.78);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 14px;
      flex-wrap: wrap;
    }

    .level-pills {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .pill {
      appearance: none;
      width: 32px;
      height: 32px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.02);
      color: var(--muted);
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      position: relative;
      transition: all 0.16s ease;
      font-family: inherit;
    }

    .pill:hover {
      border-color: var(--border-strong);
      color: var(--text);
    }

    .pill.active {
      background: rgba(251, 191, 36, 0.15);
      border-color: rgba(251, 191, 36, 0.65);
      color: var(--gold);
      box-shadow: 0 0 12px rgba(251, 191, 36, 0.16);
    }

    .pill.solved::after {
      content: "";
      position: absolute;
      bottom: 3px;
      width: 4px;
      height: 4px;
      border-radius: 99px;
      background: var(--success);
    }

    .level-meta {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 0.82rem;
    }

    .level-name {
      font-weight: 600;
      color: var(--text);
    }

    .stat {
      color: var(--muted);
      white-space: nowrap;
    }

    .stat strong {
      color: var(--text);
      font-weight: 600;
    }

    /* Stage */
    .stage-wrap {
      position: relative;
      width: 100%;
      max-width: 540px;
      margin: 0 auto;
      aspect-ratio: 1 / 1;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 12px;
      box-shadow: 0 18px 48px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.04);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    canvas#gameCanvas {
      width: 100%;
      height: 100%;
      display: block;
      border-radius: 10px;
      cursor: pointer;
      touch-action: manipulation;
    }

    /* Victory Overlay */
    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(8, 12, 20, 0.82);
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.28s ease;
      z-index: 10;
    }

    .overlay.visible {
      opacity: 1;
      pointer-events: auto;
    }

    .modal {
      background: #111827;
      border: 1px solid rgba(251, 191, 36, 0.32);
      border-radius: 16px;
      padding: 24px 22px;
      text-align: center;
      max-width: 310px;
      width: 100%;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55), 0 0 32px rgba(251, 191, 36, 0.1);
      transform: translateY(8px);
      transition: transform 0.28s ease;
    }

    .overlay.visible .modal {
      transform: translateY(0);
    }

    .modal-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.74rem;
      font-weight: 600;
      color: var(--success);
      background: rgba(52, 211, 153, 0.12);
      border: 1px solid rgba(52, 211, 153, 0.3);
      border-radius: 999px;
      padding: 4px 10px;
      margin-bottom: 10px;
    }

    .modal h2 {
      font-size: 1.2rem;
      font-weight: 650;
      margin-bottom: 6px;
    }

    .modal p {
      font-size: 0.85rem;
      color: var(--muted);
      line-height: 1.45;
      margin-bottom: 18px;
    }

    .modal-actions {
      display: flex;
      gap: 8px;
      justify-content: center;
    }

    /* Instruction & Legend */
    .tip-bar {
      max-width: 540px;
      width: 100%;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .level-hint-text {
      font-size: 0.83rem;
      color: #cbd5e1;
      text-align: center;
      line-height: 1.45;
      min-height: 1.3em;
    }

    .legend {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 12px 18px;
      padding: 10px 14px;
      border-radius: 12px;
      background: rgba(15, 22, 35, 0.6);
      border: 1px solid var(--border);
      font-size: 0.76rem;
      color: var(--muted);
    }

    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .swatch {
      width: 10px;
      height: 10px;
      border-radius: 3px;
      display: inline-block;
    }

    .swatch-mirror {
      width: 12px;
      height: 2px;
      background: #e2e8f0;
      transform: rotate(-45deg);
      border-radius: 2px;
    }

    .swatch-splitter {
      width: 10px;
      height: 10px;
      border: 1.5px solid #38bdf8;
      transform: rotate(45deg);
      border-radius: 2px;
    }

    .swatch-node {
      border-radius: 99px;
      border: 2px solid var(--gold);
      background: rgba(251, 191, 36, 0.25);
    }

    .swatch-target {
      border-radius: 99px;
      background: var(--gold);
      box-shadow: 0 0 8px var(--gold);
    }

    .swatch-filter {
      border-radius: 3px;
      background: linear-gradient(135deg, var(--cyan), var(--magenta));
    }

    @media (max-width: 520px) {
      .app {
        padding: 12px 10px 18px;
        gap: 10px;
      }
      .btn-label {
        display: none;
      }
      .level-bar {
        padding: 8px 10px;
      }
      .stage-wrap {
        padding: 8px;
        border-radius: 14px;
      }
    }
  </style>
</head>
<body>
  <div class="app">
    <header class="header">
      <div class="brand">
        <div class="brand-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="#fbbf24" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="3" />
            <path d="M12 2v3M12 19v3M4.93 4.93l2.12 2.12M16.95 16.95l2.12 2.12M2 12h3M19 12h3M4.93 19.07l2.12-2.12M16.95 7.05l2.12-2.12" />
          </svg>
        </div>
        <div>
          <div class="brand-title">სინათლის გზა</div>
          <div class="brand-sub">მინიმალისტური ოპტიკური თავსატეხი</div>
        </div>
      </div>

      <div class="actions">
        <button class="btn" id="hintBtn" type="button" title="მინიშნება (H)">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-4 12.7V17h8v-2.3A7 7 0 0 0 12 2z" />
          </svg>
          <span class="btn-label">მინიშნება</span>
        </button>
        <button class="btn" id="resetBtn" type="button" title="თავიდან დაწყება (R)">
          <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 12a9 9 0 1 0 3-6.7L3 8" />
            <path d="M3 3v5h5" />
          </svg>
          <span class="btn-label">თავიდან</span>
        </button>
        <button class="btn btn-icon" id="soundBtn" type="button" title="ხმის ჩართვა/გამორთვა (M)" aria-label="ხმა">
          <svg id="soundOnIcon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07" />
            <path d="M19.07 4.93a10 10 0 0 1 0 14.14" />
          </svg>
          <svg id="soundOffIcon" style="display:none" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
            <line x1="23" y1="9" x2="17" y2="15" />
            <line x1="17" y1="9" x2="23" y2="15" />
          </svg>
        </button>
      </div>
    </header>

    <section class="level-bar" aria-label="ტურების მართვა">
      <div class="level-pills" id="levelPills"></div>
      <div class="level-meta">
        <span class="level-name" id="levelName">1. პირველი სხივი</span>
        <span class="stat">სვლები: <strong id="movesCount">0</strong> / <span id="parCount">3</span></span>
      </div>
    </section>

    <main class="stage-wrap" id="stageWrap">
      <canvas id="gameCanvas" aria-label="სათამაშო დაფა"></canvas>

      <div class="overlay" id="winOverlay" role="dialog" aria-modal="true" aria-labelledby="winTitle">
        <div class="modal">
          <div class="modal-badge" id="winBadge">ტური გავლილია</div>
          <h2 id="winTitle">გზა განათდა!</h2>
          <p id="winSummary">შენ სხივი მიზნამდე 3 სვლით მიიყვანე.</p>
          <div class="modal-actions">
            <button class="btn" id="replayBtn" type="button">გამეორება</button>
            <button class="btn btn-primary" id="nextLevelBtn" type="button">შემდეგი ტური →</button>
          </div>
        </div>
      </div>
    </main>

    <footer class="tip-bar">
      <div class="level-hint-text" id="levelTip">დააკლიკე სარკეებზე მათ დასატრიალებლად, რომ სხივმა კვანძი და მიზანი აანთოს.</div>
      <div class="legend" aria-label="ელემენტების განმარტება">
        <span class="legend-item"><span class="swatch-mirror"></span> სარკე (დასატრიალებელი)</span>
        <span class="legend-item"><span class="swatch-splitter"></span> გამყოფი (2 სხივი)</span>
        <span class="legend-item"><span class="swatch swatch-node"></span> კვანძი</span>
        <span class="legend-item"><span class="swatch swatch-target"></span> მიზანი</span>
        <span class="legend-item"><span class="swatch swatch-filter"></span> ფერის ფილტრი</span>
      </div>
    </footer>
  </div>

  <script>
    (() => {
      const COLORS = {
        gold: { core: '#fef08a', main: '#fbbf24', glow: 'rgba(251, 191, 36, 0.55)' },
        cyan: { core: '#e0f2fe', main: '#38bdf8', glow: 'rgba(56, 189, 248, 0.55)' },
        magenta: { core: '#fce7f3', main: '#f472b6', glow: 'rgba(244, 114, 182, 0.55)' }
      };

      const DIRS = {
        N: { dr: -1, dc: 0 },
        E: { dr: 0, dc: 1 },
        S: { dr: 1, dc: 0 },
        W: { dr: 0, dc: -1 }
      };

      // Reflection mapping: state 0 = '/', state 1 = '\'
      const REFLECT = {
        0: { E: 'N', N: 'E', W: 'S', S: 'W' },
        1: { E: 'S', S: 'E', W: 'N', N: 'W' }
      };

      const LEVELS = [
        {
          id: 1,
          name: '1. პირველი სხივი',
          size: 5,
          par: 3,
          tip: 'დააკლიკე სარკეებზე მათ დასატრიალებლად — სხივმა უნდა აანთოს კვანძი და მიაღწიოს მიზანს.',
          tiles: [
            { r: 2, c: 0, type: 'source', dir: 'E', color: 'gold' },
            { r: 2, c: 2, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 2, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 3, type: 'node' },
            { r: 0, c: 4, type: 'mirror', state: 0, solvedState: 1 },
            { r: 3, c: 4, type: 'target', color: 'gold' }
          ]
        },
        {
          id: 2,
          name: '2. ბარიერი',
          size: 5,
          par: 4,
          tip: 'კედლები სხივს ბლოკავს. მოძებნე შემოვლითი გზა ორივე კვანძის ასანთებად.',
          tiles: [
            { r: 4, c: 0, type: 'source', dir: 'E', color: 'gold' },
            { r: 4, c: 1, type: 'mirror', state: 1, solvedState: 0 },
            { r: 1, c: 1, type: 'node' },
            { r: 0, c: 1, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 3, type: 'mirror', state: 0, solvedState: 1 },
            { r: 2, c: 3, type: 'node' },
            { r: 3, c: 3, type: 'mirror', state: 0, solvedState: 1 },
            { r: 3, c: 4, type: 'target', color: 'gold' },
            { r: 4, c: 2, type: 'wall' },
            { r: 3, c: 2, type: 'wall' },
            { r: 2, c: 2, type: 'wall' },
            { r: 1, c: 2, type: 'wall' }
          ]
        },
        {
          id: 3,
          name: '3. გაყოფა',
          size: 6,
          par: 5,
          tip: 'რომბის ფორმის გამყოფი სხივს ორად ყოფს: ერთი პირდაპირ გადის, მეორე კი 90°-ით ირეკლება.',
          tiles: [
            { r: 3, c: 0, type: 'source', dir: 'E', color: 'gold' },
            { r: 3, c: 2, type: 'splitter', state: 1, solvedState: 0 },
            { r: 1, c: 2, type: 'node' },
            { r: 0, c: 2, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 4, type: 'mirror', state: 0, solvedState: 1 },
            { r: 2, c: 4, type: 'target', color: 'gold' },
            { r: 3, c: 5, type: 'mirror', state: 0, solvedState: 1 },
            { r: 4, c: 5, type: 'node' },
            { r: 5, c: 5, type: 'mirror', state: 1, solvedState: 0 },
            { r: 5, c: 2, type: 'target', color: 'gold' },
            { r: 2, c: 3, type: 'wall' },
            { r: 4, c: 2, type: 'wall' }
          ]
        },
        {
          id: 4,
          name: '4. გზაჯვარედინი',
          size: 6,
          par: 5,
          tip: 'სხივებს შეუძლია ერთმანეთი გადაკვეთოს. ჩარჩოიანი სარკე უძრავია.',
          tiles: [
            { r: 1, c: 0, type: 'source', dir: 'E', color: 'gold' },
            { r: 1, c: 2, type: 'node' },
            { r: 1, c: 4, type: 'fixed_mirror', state: 1 },
            { r: 4, c: 4, type: 'mirror', state: 1, solvedState: 0 },
            { r: 4, c: 2, type: 'mirror', state: 0, solvedState: 1 },
            { r: 0, c: 2, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 5, type: 'mirror', state: 0, solvedState: 1 },
            { r: 2, c: 5, type: 'node' },
            { r: 3, c: 5, type: 'splitter', state: 1, solvedState: 0 },
            { r: 5, c: 5, type: 'target', color: 'gold' },
            { r: 3, c: 0, type: 'target', color: 'gold' },
            { r: 2, c: 1, type: 'wall' },
            { r: 5, c: 2, type: 'wall' }
          ]
        },
        {
          id: 5,
          name: '5. ცისფერი პრიზმა',
          size: 6,
          par: 5,
          tip: 'ფერის ფილტრი სხივს ცისფრად ღებავს. თითოეულ მიზანს თავისი ფერის სხივი სჭირდება.',
          tiles: [
            { r: 0, c: 1, type: 'source', dir: 'S', color: 'gold' },
            { r: 2, c: 1, type: 'splitter', state: 0, solvedState: 1 },
            { r: 4, c: 1, type: 'node' },
            { r: 5, c: 1, type: 'mirror', state: 0, solvedState: 1 },
            { r: 5, c: 4, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 4, type: 'target', color: 'gold' },
            { r: 2, c: 3, type: 'filter', color: 'cyan' },
            { r: 2, c: 5, type: 'mirror', state: 0, solvedState: 1 },
            { r: 3, c: 5, type: 'node' },
            { r: 4, c: 5, type: 'mirror', state: 1, solvedState: 0 },
            { r: 4, c: 3, type: 'target', color: 'cyan' },
            { r: 1, c: 3, type: 'wall' },
            { r: 3, c: 3, type: 'wall' }
          ]
        },
        {
          id: 6,
          name: '6. სინათლის სიმფონია',
          size: 7,
          par: 7,
          tip: 'ფინალური ტური: ორი გამყოფი, ორი ფერის ფილტრი და სამი მიზანი ერთ სისტემაში.',
          tiles: [
            { r: 3, c: 0, type: 'source', dir: 'E', color: 'gold' },
            { r: 3, c: 2, type: 'splitter', state: 1, solvedState: 0 },
            { r: 2, c: 2, type: 'filter', color: 'cyan' },
            { r: 0, c: 2, type: 'mirror', state: 1, solvedState: 0 },
            { r: 0, c: 4, type: 'node' },
            { r: 0, c: 5, type: 'mirror', state: 0, solvedState: 1 },
            { r: 2, c: 5, type: 'target', color: 'cyan' },
            { r: 3, c: 4, type: 'splitter', state: 0, solvedState: 1 },
            { r: 3, c: 6, type: 'mirror', state: 0, solvedState: 1 },
            { r: 5, c: 6, type: 'node' },
            { r: 6, c: 6, type: 'mirror', state: 1, solvedState: 0 },
            { r: 6, c: 4, type: 'target', color: 'gold' },
            { r: 4, c: 4, type: 'filter', color: 'magenta' },
            { r: 5, c: 4, type: 'fixed_mirror', state: 0 },
            { r: 5, c: 2, type: 'node' },
            { r: 5, c: 1, type: 'mirror', state: 0, solvedState: 1 },
            { r: 1, c: 1, type: 'target', color: 'magenta' },
            { r: 1, c: 3, type: 'wall' },
            { r: 4, c: 2, type: 'wall' },
            { r: 6, c: 2, type: 'wall' }
          ]
        }
      ];

      // State
      let currentLevelIdx = 0;
      let gridSize = 5;
      let tiles = [];
      let tileMap = new Map();
      let moves = 0;
      let levelSolved = false;
      let solvedLevels = new Set();
      let soundEnabled = true;
      let hoverCell = null;
      let hintCell = null;
      let hintTimer = 0;
      let beams = [];
      let litNodes = new Set();
      let litTargets = new Set();
      let particles = [];
      let rafId = null;
      let lastTime = 0;
      let elapsed = 0;

      // Audio
      let audioCtx = null;
      function ensureAudio() {
        if (!soundEnabled) return null;
        if (!audioCtx) {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (Ctx) audioCtx = new Ctx();
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume().catch(() => {});
        }
        return audioCtx;
      }

      function playTone(freq, duration = 0.14, type = 'sine', volume = 0.08, delay = 0) {
        const ctx = ensureAudio();
        if (!ctx) return;
        const now = ctx.currentTime + delay;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.exponentialRampToValueAtTime(volume, now + 0.015);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + duration + 0.02);
      }

      function playRotateSound(state) {
        playTone(state === 0 ? 523.25 : 587.33, 0.11, 'triangle', 0.07);
      }

      function playActivateSound() {
        playTone(783.99, 0.18, 'sine', 0.06, 0.02);
      }

      function playWinSound() {
        const notes = [523.25, 659.25, 783.99, 1046.5];
        notes.forEach((n, i) => playTone(n, 0.42, 'sine', 0.075, i * 0.09));
      }

      // Persistence
      function loadProgress() {
        try {
          const saved = JSON.parse(localStorage.getItem('sinatlis_gza_solved') || '[]');
          if (Array.isArray(saved)) solvedLevels = new Set(saved);
        } catch (e) {}
      }

      function saveProgress() {
        try {
          localStorage.setItem('sinatlis_gza_solved', JSON.stringify([...solvedLevels]));
        } catch (e) {}
      }

      // DOM refs
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const stageWrap = document.getElementById('stageWrap');
      const levelPillsEl = document.getElementById('levelPills');
      const levelNameEl = document.getElementById('levelName');
      const movesCountEl = document.getElementById('movesCount');
      const parCountEl = document.getElementById('parCount');
      const levelTipEl = document.getElementById('levelTip');
      const winOverlay = document.getElementById('winOverlay');
      const winBadge = document.getElementById('winBadge');
      const winTitle = document.getElementById('winTitle');
      const winSummary = document.getElementById('winSummary');
      const nextLevelBtn = document.getElementById('nextLevelBtn');
      const replayBtn = document.getElementById('replayBtn');
      const resetBtn = document.getElementById('resetBtn');
      const hintBtn = document.getElementById('hintBtn');
      const soundBtn = document.getElementById('soundBtn');
      const soundOnIcon = document.getElementById('soundOnIcon');
      const soundOffIcon = document.getElementById('soundOffIcon');

      function keyOf(r, c) {
        return `${r},${c}`;
      }

      function angleForState(state) {
        // state 0 = '/' (-45deg), state 1 = '\' (+45deg)
        return state === 0 ? -Math.PI / 4 : Math.PI / 4;
      }

      function renderLevelPills() {
        levelPillsEl.innerHTML = '';
        LEVELS.forEach((lvl, idx) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'pill' + (idx === currentLevelIdx ? ' active' : '') + (solvedLevels.has(lvl.id) ? ' solved' : '');
          btn.textContent = String(lvl.id);
          btn.title = lvl.name;
          btn.addEventListener('click', () => loadLevel(idx));
          levelPillsEl.appendChild(btn);
        });
      }

      function loadLevel(idx) {
        currentLevelIdx = idx;
        const lvl = LEVELS[idx];
        gridSize = lvl.size;
        moves = 0;
        levelSolved = false;
        hintCell = null;
        hintTimer = 0;
        particles = [];
        tiles = lvl.tiles.map(t => ({
          ...t,
          renderAngle: t.state !== undefined ? angleForState(t.state) : 0
        }));
        tileMap = new Map();
        tiles.forEach(t => tileMap.set(keyOf(t.r, t.c), t));

        levelNameEl.textContent = lvl.name;
        movesCountEl.textContent = '0';
        parCountEl.textContent = String(lvl.par);
        levelTipEl.textContent = lvl.tip;
        winOverlay.classList.remove('visible');

        renderLevelPills();
        recomputeBeams(false);
      }

      function recomputeBeams(triggerEffects = true) {
        const prevLitCount = litNodes.size + litTargets.size;
        beams = [];
        litNodes = new Set();
        litTargets = new Set();

        const visited = new Set();
        const queue = [];

        tiles.forEach(t => {
          if (t.type === 'source') {
            queue.push({ r: t.r, c: t.c, dir: t.dir, color: t.color || 'gold', fromSource: true });
          }
        });

        let safety = 0;
        while (queue.length > 0 && safety < 400) {
          safety++;
          let { r, c, dir, color } = queue.shift();
          const stateKey = `${r},${c},${dir},${color}`;
          if (visited.has(stateKey)) continue;
          visited.add(stateKey);

          const startR = r;
          const startC = c;
          const d = DIRS[dir];

          let curR = r;
          let curC = c;
          let steps = 0;

          while (steps < gridSize * 2) {
            steps++;
            const nr = curR + d.dr;
            const nc = curC + d.dc;

            if (nr < 0 || nr >= gridSize || nc < 0 || nc >= gridSize) {
              // Exit edge of board
              beams.push({
                r1: startR,
                c1: startC,
                r2: curR + d.dr * 0.5,
                c2: curC + d.dc * 0.5,
                color
              });
              break;
            }

            const tile = tileMap.get(keyOf(nr, nc));
            curR = nr;
            curC = nc;

            if (!tile) continue;

            if (tile.type === 'wall' || tile.type === 'source') {
              beams.push({
                r1: startR,
                c1: startC,
                r2: curR - d.dr * 0.45,
                c2: curC - d.dc * 0.45,
                color
              });
              break;
            }

            if (tile.type === 'node') {
              litNodes.add(keyOf(curR, curC));
              continue;
            }

            if (tile.type === 'filter') {
              beams.push({ r1: startR, c1: startC, r2: curR, c2: curC, color });
              queue.push({ r: curR, c: curC, dir, color: tile.color });
              break;
            }

            if (tile.type === 'target') {
              beams.push({ r1: startR, c1: startC, r2: curR, c2: curC, color });
              if (!tile.color || tile.color === color) {
                litTargets.add(keyOf(curR, curC));
              }
              break;
            }

            if (tile.type === 'mirror' || tile.type === 'fixed_mirror') {
              beams.push({ r1: startR, c1: startC, r2: curR, c2: curC, color });
              const nextDir = REFLECT[tile.state][dir];
              queue.push({ r: curR, c: curC, dir: nextDir, color });
              break;
            }

            if (tile.type === 'splitter') {
              beams.push({ r1: startR, c1: startC, r2: curR, c2: curC, color });
              const reflDir = REFLECT[tile.state][dir];
              queue.push({ r: curR, c: curC, dir, color });
              queue.push({ r: curR, c: curC, dir: reflDir, color });
              break;
            }
          }
        }

        const totalNodes = tiles.filter(t => t.type === 'node').length;
        const totalTargets = tiles.filter(t => t.type === 'target').length;
        const newLitCount = litNodes.size + litTargets.size;

        if (triggerEffects && newLitCount > prevLitCount) {
          playActivateSound();
        }

        if (!levelSolved && totalTargets > 0 && litTargets.size === totalTargets && litNodes.size === totalNodes) {
          levelSolved = true;
          const lvl = LEVELS[currentLevelIdx];
          solvedLevels.add(lvl.id);
          saveProgress();
          renderLevelPills();
          if (triggerEffects) {
            playWinSound();
            spawnWinParticles();
            setTimeout(showWinModal, 420);
          }
        }
      }

      function spawnWinParticles() {
        const w = canvas.clientWidth;
        const cell = w / gridSize;
        tiles.forEach(t => {
          if (t.type === 'target' || t.type === 'node') {
            const cx = (t.c + 0.5) * cell;
            const cy = (t.r + 0.5) * cell;
            const col = COLORS[t.color || 'gold'].main;
            for (let i = 0; i < 16; i++) {
              const ang = (Math.PI * 2 * i) / 16 + Math.random() * 0.3;
              const spd = 40 + Math.random() * 90;
              particles.push({
                x: cx,
                y: cy,
                vx: Math.cos(ang) * spd,
                vy: Math.sin(ang) * spd,
                life: 1,
                color: col,
                size: 2 + Math.random() * 2.5
              });
            }
          }
        });
      }

      function showWinModal() {
        const lvl = LEVELS[currentLevelIdx];
        const isLast = currentLevelIdx === LEVELS.length - 1;
        const isPar = moves <= lvl.par;

        winBadge.textContent = isPar ? 'იდეალური ამოხსნა ★' : 'ტური გავლილია';
        winTitle.textContent = isLast ? 'ყველა ტური დასრულდა!' : 'გზა განათდა!';
        winSummary.textContent = isLast
          ? `შენ დაასრულე „სინათლის გზა“ (${moves} სვლა ფინალურ ტურში). შეგიძლია ნებისმიერი ტური გაიმეორო.`
          : `სხივმა ყველა კვანძი და მიზანი აანთო ${moves} სვლით (იდეალური: ${lvl.par}).`;

        nextLevelBtn.textContent = isLast ? 'პირველი ტურიდან ↺' : 'შემდეგი ტური →';
        winOverlay.classList.add('visible');
      }

      function handleTileClick(r, c) {
        if (levelSolved) return;
        const tile = tileMap.get(keyOf(r, c));
        if (!tile || (tile.type !== 'mirror' && tile.type !== 'splitter')) return;

        tile.state = tile.state === 0 ? 1 : 0;
        moves++;
        movesCountEl.textContent = String(moves);
        if (hintCell && hintCell.r === r && hintCell.c === c) {
          hintCell = null;
          hintTimer = 0;
        }
        playRotateSound(tile.state);
        recomputeBeams(true);
      }

      function triggerHint() {
        if (levelSolved) return;
        const wrong = tiles.find(
          t => (t.type === 'mirror' || t.type === 'splitter') && t.solvedState !== undefined && t.state !== t.solvedState
        );
        if (wrong) {
          hintCell = { r: wrong.r, c: wrong.c };
          hintTimer = 2.6;
          playTone(440, 0.14, 'sine', 0.05);
        }
      }

      // Canvas sizing
      function resizeCanvas() {
        const rect = stageWrap.getBoundingClientRect();
        const pad = parseFloat(getComputedStyle(stageWrap).paddingLeft) * 2;
        const size = Math.max(200, Math.floor(Math.min(rect.width, rect.height) - pad));
        const dpr = Math.min(window.devicePixelRatio || 1, 2);
        canvas.style.width = size + 'px';
        canvas.style.height = size + 'px';
        canvas.width = Math.floor(size * dpr);
        canvas.height = Math.floor(size * dpr);
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      }

      function getCellFromPointer(evt) {
        const rect = canvas.getBoundingClientRect();
        const x = evt.clientX - rect.left;
        const y = evt.clientY - rect.top;
        const cell = rect.width / gridSize;
        const c = Math.floor(x / cell);
        const r = Math.floor(y / cell);
        if (r < 0 || r >= gridSize || c < 0 || c >= gridSize) return null;
        return { r, c };
      }

      // Drawing
      function draw(dt) {
        const size = canvas.clientWidth;
        if (!size) return;
        const cell = size / gridSize;

        ctx.clearRect(0, 0, size, size);

        // Background board
        ctx.fillStyle = '#0c1220';
        ctx.fillRect(0, 0, size, size);

        // Grid cells
        for (let r = 0; r < gridSize; r++) {
          for (let c = 0; c < gridSize; c++) {
            const x = c * cell;
            const y = r * cell;
            const tile = tileMap.get(keyOf(r, c));
            const interactive = tile && (tile.type === 'mirror' || tile.type === 'splitter');
            const isHover = hoverCell && hoverCell.r === r && hoverCell.c === c && interactive && !levelSolved;

            ctx.fillStyle = isHover ? 'rgba(251, 191, 36, 0.09)' : ((r + c) % 2 === 0 ? 'rgba(255,255,255,0.015)' : 'rgba(255,255,255,0.005)');
            ctx.fillRect(x + 1, y + 1, cell - 2, cell - 2);

            ctx.strokeStyle = isHover ? 'rgba(251, 191, 36, 0.4)' : 'rgba(148, 163, 184, 0.09)';
            ctx.lineWidth = 1;
            ctx.strokeRect(x + 0.5, y + 0.5, cell - 1, cell - 1);

            // Hint pulse
            if (hintCell && hintCell.r === r && hintCell.c === c && hintTimer > 0) {
              const pulse = 0.5 + 0.5 * Math.sin(elapsed * 8);
              ctx.strokeStyle = `rgba(251, 191, 36, ${0.35 + pulse * 0.6})`;
              ctx.lineWidth = 2.5;
              ctx.strokeRect(x + 3, y + 3, cell - 6, cell - 6);
            }
          }
        }

        // Draw beams
        ctx.save();
        ctx.lineCap = 'round';
        beams.forEach(seg => {
          const pal = COLORS[seg.color] || COLORS.gold;
          const x1 = (seg.c1 + 0.5) * cell;
          const y1 = (seg.r1 + 0.5) * cell;
          const x2 = (seg.c2 + 0.5) * cell;
          const y2 = (seg.r2 + 0.5) * cell;

          // Outer glow
          ctx.shadowColor = pal.main;
          ctx.shadowBlur = 16;
          ctx.strokeStyle = pal.glow;
          ctx.lineWidth = Math.max(6, cell * 0.12);
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x2, y2);
          ctx.stroke();

          // Main beam
          ctx.shadowBlur = 8;
          ctx.strokeStyle = pal.main;
          ctx.lineWidth = Math.max(2.6, cell * 0.05);
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x2, y2);
          ctx.stroke();

          // Bright core
          ctx.shadowBlur = 0;
          ctx.strokeStyle = pal.core;
          ctx.lineWidth = Math.max(1.2, cell * 0.022);
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x2, y2);
          ctx.stroke();

          // Animated light pulse
          ctx.save();
          ctx.strokeStyle = '#ffffff';
          ctx.globalAlpha = 0.55;
          ctx.lineWidth = Math.max(1.4, cell * 0.024);
          ctx.setLineDash([cell * 0.14, cell * 0.55]);
          ctx.lineDashOffset = -elapsed * cell * 1.4;
          ctx.beginPath();
          ctx.moveTo(x1, y1);
          ctx.lineTo(x2, y2);
          ctx.stroke();
          ctx.restore();
        });
        ctx.restore();

        // Draw tiles
        tiles.forEach(t => {
          const cx = (t.c + 0.5) * cell;
          const cy = (t.r + 0.5) * cell;

          if (t.state !== undefined) {
            const targetAngle = angleForState(t.state);
            const diff = targetAngle - t.renderAngle;
            t.renderAngle += diff * Math.min(1, dt * 18);
          }

          if (t.type === 'wall') {
            const pad = cell * 0.12;
            ctx.fillStyle = '#1e293b';
            ctx.strokeStyle = '#334155';
            ctx.lineWidth = 1.5;
            roundRect(ctx, t.c * cell + pad, t.r * cell + pad, cell - pad * 2, cell - pad * 2, 7);
            ctx.fill();
            ctx.stroke();
            // Subtle inner diagonal hatch
            ctx.strokeStyle = 'rgba(148, 163, 184, 0.14)';
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.moveTo(cx - cell * 0.16, cy + cell * 0.16);
            ctx.lineTo(cx + cell * 0.16, cy - cell * 0.16);
            ctx.stroke();
          }

          if (t.type === 'source') {
            const pal = COLORS[t.color || 'gold'];
            ctx.save();
            ctx.translate(cx, cy);
            const dirAngles = { E: 0, S: Math.PI / 2, W: Math.PI, N: -Math.PI / 2 };
            ctx.rotate(dirAngles[t.dir]);

            ctx.shadowColor = pal.main;
            ctx.shadowBlur = 16;
            ctx.fillStyle = '#182235';
            ctx.strokeStyle = pal.main;
            ctx.lineWidth = 2.2;
            ctx.beginPath();
            ctx.arc(0, 0, cell * 0.28, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();

            // Emitter arrow
            ctx.fillStyle = pal.core;
            ctx.beginPath();
            ctx.moveTo(cell * 0.18, 0);
            ctx.lineTo(-cell * 0.08, -cell * 0.11);
            ctx.lineTo(-cell * 0.08, cell * 0.11);
            ctx.closePath();
            ctx.fill();
            ctx.restore();
          }

          if (t.type === 'mirror' || t.type === 'fixed_mirror') {
            const isFixed = t.type === 'fixed_mirror';
            ctx.save();
            ctx.translate(cx, cy);

            if (isFixed) {
              ctx.strokeStyle = 'rgba(148, 163, 184, 0.25)';
              ctx.lineWidth = 1.2;
              ctx.setLineDash([3, 3]);
              ctx.strokeRect(-cell * 0.36, -cell * 0.36, cell * 0.72, cell * 0.72);
              ctx.setLineDash([]);
            } else {
              // Subtle pivot dot ring
              ctx.fillStyle = 'rgba(226, 232, 240, 0.06)';
              ctx.beginPath();
              ctx.arc(0, 0, cell * 0.3, 0, Math.PI * 2);
              ctx.fill();
            }

            ctx.rotate(t.renderAngle);
            const len = cell * 0.36;

            // Mirror body
            ctx.shadowColor = isFixed ? 'rgba(148, 163, 184, 0.3)' : 'rgba(226, 232, 240, 0.45)';
            ctx.shadowBlur = 8;
            ctx.strokeStyle = isFixed ? '#94a3b8' : '#f8fafc';
            ctx.lineWidth = Math.max(4, cell * 0.07);
            ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(-len, 0);
            ctx.lineTo(len, 0);
            ctx.stroke();

            // Center pivot
            ctx.shadowBlur = 0;
            ctx.fillStyle = isFixed ? '#475569' : '#fbbf24';
            ctx.beginPath();
            ctx.arc(0, 0, Math.max(2.5, cell * 0.045), 0, Math.PI * 2);
            ctx.fill();
            ctx.restore();
          }

          if (t.type === 'splitter') {
            ctx.save();
            ctx.translate(cx, cy);
            ctx.fillStyle = 'rgba(56, 189, 248, 0.08)';
            ctx.beginPath();
            ctx.arc(0, 0, cell * 0.31, 0, Math.PI * 2);
            ctx.fill();

            ctx.rotate(t.renderAngle);
            const len = cell * 0.36;

            ctx.shadowColor = 'rgba(56, 189, 248, 0.6)';
            ctx.shadowBlur = 10;
            ctx.strokeStyle = '#7dd3fc';
            ctx.lineWidth = Math.max(3, cell * 0.055);
            ctx.setLineDash([cell * 0.1, cell * 0.07]);
            ctx.beginPath();
            ctx.moveTo(-len, 0);
            ctx.lineTo(len, 0);
            ctx.stroke();
            ctx.setLineDash([]);

            // Diamond core
            ctx.fillStyle = '#0f172a';
            ctx.strokeStyle = '#38bdf8';
            ctx.lineWidth = 2;
            const d = cell * 0.11;
            ctx.beginPath();
            ctx.moveTo(0, -d);
            ctx.lineTo(d, 0);
            ctx.lineTo(0, d);
            ctx.lineTo(-d, 0);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();
            ctx.restore();
          }

          if (t.type === 'filter') {
            const pal = COLORS[t.color || 'cyan'];
            ctx.save();
            ctx.translate(cx, cy);
            const r = cell * 0.24;
            ctx.shadowColor = pal.main;
            ctx.shadowBlur = 12;
            ctx.fillStyle = pal.glow;
            ctx.strokeStyle = pal.main;
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(0, -r);
            ctx.lineTo(r, 0);
            ctx.lineTo(0, r);
            ctx.lineTo(-r, 0);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();
            ctx.restore();
          }

          if (t.type === 'node') {
            const isLit = litNodes.has(keyOf(t.r, t.c));
            ctx.save();
            ctx.translate(cx, cy);
            const rad = cell * 0.17;
            if (isLit) {
              ctx.shadowColor = '#fbbf24';
              ctx.shadowBlur = 16;
            }
            ctx.fillStyle = isLit ? '#fef08a' : '#131c2e';
            ctx.strokeStyle = isLit ? '#fbbf24' : '#64748b';
            ctx.lineWidth = 2.2;
            ctx.beginPath();
            ctx.arc(0, 0, rad, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();
            ctx.restore();
          }

          if (t.type === 'target') {
            const isLit = litTargets.has(keyOf(t.r, t.c));
            const pal = COLORS[t.color || 'gold'];
            const pulse = isLit ? 1 + 0.08 * Math.sin(elapsed * 6) : 1;
            ctx.save();
            ctx.translate(cx, cy);
            ctx.scale(pulse, pulse);

            if (isLit) {
              ctx.shadowColor = pal.main;
              ctx.shadowBlur = 22;
            }
            ctx.strokeStyle = pal.main;
            ctx.lineWidth = isLit ? 3 : 2;
            ctx.fillStyle = isLit ? pal.glow : '#111827';
            ctx.beginPath();
            ctx.arc(0, 0, cell * 0.27, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();

            ctx.fillStyle = isLit ? pal.core : pal.main;
            ctx.globalAlpha = isLit ? 1 : 0.45;
            ctx.beginPath();
            ctx.arc(0, 0, cell * 0.12, 0, Math.PI * 2);
            ctx.fill();
            ctx.restore();
          }
        });

        // Particles
        for (let i = particles.length - 1; i >= 0; i--) {
          const p = particles[i];
          p.x += p.vx * dt;
          p.y += p.vy * dt;
          p.vx *= 0.94;
          p.vy *= 0.94;
          p.life -= dt * 1.15;
          if (p.life <= 0) {
            particles.splice(i, 1);
            continue;
          }
          ctx.save();
          ctx.globalAlpha = Math.max(0, p.life);
          ctx.fillStyle = p.color;
          ctx.shadowColor = p.color;
          ctx.shadowBlur = 8;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.size * p.life, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
        }
      }

      function roundRect(c, x, y, w, h, r) {
        c.beginPath();
        c.moveTo(x + r, y);
        c.arcTo(x + w, y, x + w, y + h, r);
        c.arcTo(x + w, y + h, x, y + h, r);
        c.arcTo(x, y + h, x, y, r);
        c.arcTo(x, y, x + w, y, r);
        c.closePath();
      }

      function loop(ts) {
        if (!lastTime) lastTime = ts;
        const dt = Math.min(0.05, (ts - lastTime) / 1000);
        lastTime = ts;
        elapsed += dt;
        if (hintTimer > 0) {
          hintTimer = Math.max(0, hintTimer - dt);
          if (hintTimer === 0) hintCell = null;
        }
        draw(dt);
        rafId = requestAnimationFrame(loop);
      }

      // Events
      canvas.addEventListener('pointermove', evt => {
        const cell = getCellFromPointer(evt);
        hoverCell = cell;
        if (cell) {
          const t = tileMap.get(keyOf(cell.r, cell.c));
          const clickable = t && (t.type === 'mirror' || t.type === 'splitter') && !levelSolved;
          canvas.style.cursor = clickable ? 'pointer' : 'default';
        } else {
          canvas.style.cursor = 'default';
        }
      });

      canvas.addEventListener('pointerleave', () => {
        hoverCell = null;
      });

      canvas.addEventListener('pointerdown', evt => {
        const cell = getCellFromPointer(evt);
        if (cell) handleTileClick(cell.r, cell.c);
      });

      resetBtn.addEventListener('click', () => {
        playTone(330, 0.1, 'sine', 0.05);
        loadLevel(currentLevelIdx);
      });

      hintBtn.addEventListener('click', triggerHint);

      soundBtn.addEventListener('click', () => {
        soundEnabled = !soundEnabled;
        soundOnIcon.style.display = soundEnabled ? '' : 'none';
        soundOffIcon.style.display = soundEnabled ? 'none' : '';
        soundBtn.classList.toggle('btn-muted', !soundEnabled);
        if (soundEnabled) playTone(587.33, 0.1, 'sine', 0.06);
      });

      replayBtn.addEventListener('click', () => loadLevel(currentLevelIdx));

      nextLevelBtn.addEventListener('click', () => {
        const nextIdx = (currentLevelIdx + 1) % LEVELS.length;
        loadLevel(nextIdx);
      });

      window.addEventListener('keydown', evt => {
        if (evt.key === 'r' || evt.key === 'R') loadLevel(currentLevelIdx);
        if (evt.key === 'h' || evt.key === 'H') triggerHint();
        if (evt.key === 'm' || evt.key === 'M') soundBtn.click();
        if (evt.key === 'ArrowRight' && currentLevelIdx < LEVELS.length - 1) loadLevel(currentLevelIdx + 1);
        if (evt.key === 'ArrowLeft' && currentLevelIdx > 0) loadLevel(currentLevelIdx - 1);
      });

      window.addEventListener('resize', () => {
        resizeCanvas();
        draw(0);
      });

      window.onload = () => {
        loadProgress();
        resizeCanvas();
        loadLevel(0);
        if (rafId) cancelAnimationFrame(rafId);
        rafId = requestAnimationFrame(loop);
      };
    })();
  </script>
</body>
</html>
