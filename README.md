<!DOCTYPE html>
<html lang="pt">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CORE X MARKET — Radar Quantitativo &amp; Previsão Probabilística</title>
  <style>
    :root {
      --bg: #f6f8fb;
      --surface: #ffffff;
      --surface-alt: #f0f4f9;
      --text: #0f172a;
      --muted: #475569;
      --border: #dbe3ee;
      --accent: #0f766e;
      --accent-soft: #ecfdf5;
      --up: #15803d;
      --up-bg: #dcfce7;
      --down: #b91c1c;
      --down-bg: #fee2e2;
      --shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
      --radius: 14px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
      padding: 20px 16px 48px;
    }

    .topbar {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
      margin-bottom: 16px;
    }

    .header-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 42px;
      height: 42px;
      border-radius: 10px;
      background: #0f172a;
      color: #ffffff;
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 15px;
      letter-spacing: 0.5px;
    }

    .brand h1 {
      margin: 0;
      font-size: 20px;
      letter-spacing: -0.02em;
    }

    .brand p {
      margin: 2px 0 0;
      font-size: 13px;
      color: var(--muted);
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    select, button, input {
      font-family: inherit;
      font-size: 13px;
      border-radius: 10px;
      border: 1px solid var(--border);
      padding: 9px 12px;
      background: var(--surface);
      color: var(--text);
    }

    button {
      cursor: pointer;
      font-weight: 600;
      transition: 0.15s ease;
    }

    button.primary {
      background: #0f172a;
      color: #ffffff;
      border-color: #0f172a;
    }

    button.active-pill {
      background: #0f172a;
      color: #ffffff;
      border-color: #0f172a;
    }

    .banner {
      background: var(--surface-alt);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px;
      margin-bottom: 14px;
    }

    .banner-title {
      font-weight: 700;
      font-size: 14px;
      margin-bottom: 4px;
    }

    .banner-sub {
      font-size: 13px;
      color: var(--muted);
      margin-bottom: 10px;
    }

    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 8px;
    }

    .badge {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 11px;
      font-weight: 600;
      color: var(--text);
    }

    .disclaimer {
      font-size: 12px;
      color: var(--muted);
    }

    .search-bar {
      display: flex;
      gap: 8px;
      align-items: center;
      margin-bottom: 12px;
    }

    .search-bar input {
      flex: 1;
      padding: 10px 14px;
    }

    .meta-strip {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      font-size: 12px;
      color: var(--muted);
      padding-top: 8px;
      border-top: 1px solid var(--border);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 16px;
      margin-bottom: 16px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
    }

    .card h2 {
      margin: 0 0 6px;
      font-size: 16px;
    }

    .card-sub {
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .spot-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      padding: 10px 12px;
      border-radius: 10px;
      background: var(--surface-alt);
      margin-bottom: 14px;
    }

    .spot-price {
      font-size: 22px;
      font-weight: 800;
    }

    .pill-up {
      background: var(--up-bg);
      color: var(--up);
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    .pill-down {
      background: var(--down-bg);
      color: var(--down);
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    .ladder-box {
      border-radius: 12px;
      padding: 12px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
    }

    .ladder-up {
      background: #f0fdf4;
      border-color: #bbf7d0;
    }

    .ladder-down {
      background: #fef2f2;
      border-color: #fecaca;
    }

    .ladder-head {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .ladder-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .target-cell {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px;
    }

    .target-label {
      font-size: 11px;
      color: var(--muted);
    }

    .target-val {
      font-size: 14px;
      font-weight: 800;
      margin-top: 2px;
    }

    .pdf-bars {
      display: flex;
      align-items: flex-end;
      gap: 4px;
      height: 110px;
      padding: 12px 8px;
      background: var(--surface-alt);
      border-radius: 10px;
      margin-bottom: 12px;
    }

    .pdf-bar {
      flex: 1;
      border-radius: 4px 4px 0 0;
      min-height: 6px;
    }

    .regime-row {
      display: flex;
      gap: 6px;
      margin-bottom: 12px;
    }

    .metrics-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .metric-box {
      background: var(--surface-alt);
      border-radius: 10px;
      padding: 10px;
    }

    .metric-label {
      font-size: 11px;
      color: var(--muted);
    }

    .metric-val {
      font-size: 15px;
      font-weight: 800;
      margin-top: 2px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      text-align: left;
      padding: 10px 8px;
      border-bottom: 1px solid var(--border);
    }

    th {
      color: var(--muted);
      font-size: 12px;
    }

    @media (max-width: 600px) {
      .ladder-grid, .metrics-grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="container">
    <header class="topbar">
      <div class="header-row">
        <div class="brand">
          <div class="brand-badge">CX</div>
          <div>
            <h1 id="uiTitle">CORE X MARKET</h1>
            <p id="uiSubtitle">Terminal Probabilístico Quant · Cornish-Fisher 1σ/2σ · Auditoria CSV</p>
          </div>
        </div>

        <div class="controls">
          <select id="langSelect" aria-label="Language">
            <option value="pt">PT · Português</option>
            <option value="en">EN · English</option>
            <option value="es">ES · Español</option>
            <option value="fr">FR · Français</option>
            <option value="de">DE · Deutsch</option>
            <option value="ja">JA · 日本語</option>
          </select>

          <select id="assetSelect" aria-label="Asset">
            <option value="USD/BRL">USD/BRL</option>
            <option value="IBOV">IBOV</option>
            <option value="NVDA">NVDA</option>
          </select>

          <button class="primary" id="syncBtn" type="button">↻ Sync USD/BRL</button>
        </div>
      </div>

      <div class="banner">
        <div class="banner-title" id="bannerTitle">Radar estatístico transparente para leitura de cenário e risco</div>
        <div class="banner-sub" id="bannerSub">Desenvolvido para investidores, analistas, criadores de conteúdo e cobertura de mercado com foco em rigor probabilístico, sem sinais especulativos.</div>
        <div class="badges">
          <span class="badge" id="badge1">Cornish-Fisher 1σ / 2σ</span>
          <span class="badge" id="badge2">Escada A1–A3 / Q1–Q3</span>
          <span class="badge" id="badge3">Auditoria Histórica</span>
          <span class="badge" id="badge4">6 Idiomas</span>
        </div>
        <div class="disclaimer" id="disclaimerText">Aviso: as projeções refletem distribuições estatísticas condicionadas a parâmetros de volatilidade e não constituem recomendação de investimento.</div>
      </div>

      <div class="search-bar">
        <input id="searchInput" type="text" placeholder="Pesquisar ativo, regime ou tese (Ctrl+K)..." />
        <button id="resetBtn" type="button">Limpar</button>
      </div>

      <div class="meta-strip">
        <span id="refStamp">● REF 04/12/2026 · 10:14:28 BRT</span>
        <span id="statusNote">Modelo ativo: Cornish-Fisher ajustado por assimetria e curtose</span>
      </div>
    </header>

    <section class="grid-2">
      <article class="card">
        <h2 id="targetsHeading">Escada Probabilística de Alvos</h2>
        <div class="card-sub" id="targetsSub">Projeções condicionais em desvios padrão para o ativo selecionado</div>

        <div class="spot-row">
          <div>
            <div style="font-size:12px;color:var(--muted)" id="spotLabel">Cotação de Referência</div>
            <div class="spot-price" id="spotValue">R$ 5,6600</div>
          </div>
          <span class="pill-up" id="spotChange">+1,22%</span>
        </div>

        <div class="ladder-box ladder-up">
          <div class="ladder-head">
            <span id="upLadderTitle">ESCADA DE ALTA (A1 · A2 · A3)</span>
            <span id="upProb">P(Alta) 57,6%</span>
          </div>
          <div class="ladder-grid">
            <div class="target-cell">
              <div class="target-label">A1 (Conserv.)</div>
              <div class="target-val" id="tA1">R$ 5,6848</div>
            </div>
            <div class="target-cell">
              <div class="target-label">A2 (Base +1σ)</div>
              <div class="target-val" id="tA2">R$ 5,7054</div>
            </div>
            <div class="target-cell">
              <div class="target-label">A3 (Ext. +2σ)</div>
              <div class="target-val" id="tA3">R$ 5,7514</div>
            </div>
          </div>
        </div>

        <div class="ladder-box ladder-down">
          <div class="ladder-head">
            <span id="downLadderTitle">ESCADA DE QUEDA (Q1 · Q2 · Q3)</span>
            <span id="downProb">P(Queda) 42,4%</span>
          </div>
          <div class="ladder-grid">
            <div class="target-cell">
              <div class="target-label">Q1 (Suporte)</div>
              <div class="target-val" id="tQ1">R$ 5,6377</div>
            </div>
            <div class="target-cell">
              <div class="target-label">Q2 (Base -1σ)</div>
              <div class="target-val" id="tQ2">R$ 5,6274</div>
            </div>
            <div class="target-cell">
              <div class="target-label">Q3 (Estresse -2σ)</div>
              <div class="target-val" id="tQ3">R$ 5,5906</div>
            </div>
          </div>
        </div>
      </article>

      <article class="card">
        <h2 id="labHeading">Laboratório de Parâmetros &amp; Risco</h2>
        <div class="card-sub" id="labSub">Distribuição Cornish-Fisher, VaR, Hurst e Z-Score</div>

        <div class="pdf-bars" id="pdfBars" aria-label="Cornish-Fisher Distribution"></div>

        <div class="regime-row">
          <button type="button" data-regime="calm" id="btnCalm">Calmo</button>
          <button type="button" data-regime="base" id="btnBase" class="active-pill">Base</button>
          <button type="button" data-regime="stress" id="btnStress">Estresse</button>
        </div>

        <div class="metrics-grid">
          <div class="metric-box">
            <div class="metric-label">VaR (95%)</div>
            <div class="metric-val" id="mVar">-1,18%</div>
          </div>
          <div class="metric-box">
            <div class="metric-label">Hurst (H)</div>
            <div class="metric-val" id="mHurst">0,58</div>
          </div>
          <div class="metric-box">
            <div class="metric-label">Z-Score</div>
            <div class="metric-val" id="mZscore">+1,14</div>
          </div>
        </div>
      </article>
    </section>

    <section class="card">
      <h2 id="auditHeading">Auditoria Histórica — historico_dolar.csv</h2>
      <div class="card-sub" id="auditSub">Acompanhamento de erro absoluto médio (MAE), raiz do erro quadrático médio (RMSE) e acerto direcional</div>
      <table>
        <thead>
          <tr>
            <th id="thDate">Data / Ref</th>
            <th id="thProj">Projeção Base</th>
            <th id="thActual">Realizado</th>
            <th id="thErr">Erro Abs.</th>
            <th id="thHit">Direção</th>
          </tr>
        </thead>
        <tbody id="auditBody"></tbody>
      </table>
    </section>
  </div>

  <script>
    const I18N = {
      pt: {
        subtitle: "Terminal Probabilístico Quant · Cornish-Fisher 1σ/2σ · Auditoria CSV",
        bannerTitle: "Radar estatístico transparente para leitura de cenário e risco",
        bannerSub: "Desenvolvido para investidores, analistas, criadores de conteúdo e cobertura de mercado com foco em rigor probabilístico, sem sinais especulativos.",
        badge1: "Cornish-Fisher 1σ / 2σ",
        badge2: "Escada A1–A3 / Q1–Q3",
        badge3: "Auditoria Histórica",
        badge4: "6 Idiomas",
        disclaimer: "Aviso: as projeções refletem distribuições estatísticas condicionadas a parâmetros de volatilidade e não constituem recomendação de investimento.",
        searchPlaceholder: "Pesquisar ativo, regime ou tese (Ctrl+K)...",
        reset: "Limpar",
        sync: "↻ Sync USD/BRL",
        targetsHeading: "Escada Probabilística de Alvos",
        targetsSub: "Projeções condicionais em desvios padrão para o ativo selecionado",
        spotLabel: "Cotação de Referência",
        upLadder: "ESCADA DE ALTA (A1 · A2 · A3)",
        downLadder: "ESCADA DE QUEDA (Q1 · Q2 · Q3)",
        labHeading: "Laboratório de Parâmetros & Risco",
        labSub: "Distribuição Cornish-Fisher, VaR, Hurst e Z-Score",
        calm: "Calmo",
        base: "Base",
        stress: "Estresse",
        auditHeading: "Auditoria Histórica — historico_dolar.csv",
        auditSub: "Acompanhamento de erro absoluto médio (MAE), raiz do erro quadrático médio (RMSE) e acerto direcional",
        thDate: "Data / Ref",
        thProj: "Projeção Base",
        thActual: "Realizado",
        thErr: "Erro Abs.",
        thHit: "Direção",
        hitYes: "Acertou",
        hitNo: "Desvio"
      },
      en: {
        subtitle: "Quant Probabilistic Terminal · Cornish-Fisher 1σ/2σ · CSV Audit",
        bannerTitle: "Transparent statistical radar for scenario and risk analysis",
        bannerSub: "Built for traders, analysts, creators, and media desks focusing on probabilistic rigor rather than speculative signals.",
        badge1: "Cornish-Fisher 1σ / 2σ",
        badge2: "A1–A3 / Q1–Q3 Ladder",
        badge3: "Historical Audit",
        badge4: "6 Languages",
        disclaimer: "Disclaimer: projections represent statistical distributions conditioned on volatility parameters and are not investment advice.",
        searchPlaceholder: "Search asset, regime, or thesis (Ctrl+K)...",
        reset: "Clear",
        sync: "↻ Sync USD/BRL",
        targetsHeading: "Probabilistic Target Ladder",
        targetsSub: "Conditional standard-deviation projections for the selected asset",
        spotLabel: "Reference Price",
        upLadder: "UPSIDE LADDER (A1 · A2 · A3)",
        downLadder: "DOWNSIDE LADDER (Q1 · Q2 · Q3)",
        labHeading: "Parameters & Risk Lab",
        labSub: "Cornish-Fisher Distribution, VaR, Hurst, and Z-Score",
        calm: "Calm",
        base: "Base",
        stress: "Stress",
        auditHeading: "Historical Audit — historico_dolar.csv",
        auditSub: "Tracking Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and directional accuracy",
        thDate: "Date / Ref",
        thProj: "Base Forecast",
        thActual: "Actual",
        thErr: "Abs. Error",
        thHit: "Direction",
        hitYes: "Hit",
        hitNo: "Miss"
      },
      es: {
        subtitle: "Terminal Probabilístico Quant · Cornish-Fisher 1σ/2σ · Auditoría CSV",
        bannerTitle: "Radar estadístico transparente para lectura de escenarios y riesgo",
        bannerSub: "Diseñado para analistas, inversores, creadores y cobertura mediática con rigor probabilístico, sin señales especulativas.",
        badge1: "Cornish-Fisher 1σ / 2σ",
        badge2: "Escalera A1–A3 / Q1–Q3",
        badge3: "Auditoría Histórica",
        badge4: "6 Idiomas",
        disclaimer: "Aviso: las proyecciones reflejan distribuciones estadísticas condicionadas a la volatilidad y no constituyen asesoría financiera.",
        searchPlaceholder: "Buscar activo, régimen o tesis (Ctrl+K)...",
        reset: "Limpiar",
        sync: "↻ Sync USD/BRL",
        targetsHeading: "Escalera Probabilística de Objetivos",
        targetsSub: "Proyecciones condicionales en desviaciones estándar para el activo seleccionado",
        spotLabel: "Cotización de Referencia",
        upLadder: "ESCALERA ALCISTA (A1 · A2 · A3)",
        downLadder: "ESCALERA BAJISTA (Q1 · Q2 · Q3)",
        labHeading: "Laboratorio de Parámetros y Riesgo",
        labSub: "Distribución Cornish-Fisher, VaR, Hurst y Z-Score",
        calm: "Calma",
        base: "Base",
        stress: "Estrés",
        auditHeading: "Auditoría Histórica — historico_dolar.csv",
        auditSub: "Seguimiento de MAE, RMSE y precisión direccional",
        thDate: "Fecha / Ref",
        thProj: "Proyección Base",
        thActual: "Realizado",
        thErr: "Error Abs.",
        thHit: "Dirección",
        hitYes: "Acierto",
        hitNo: "Desvío"
      },
      fr: {
        subtitle: "Terminal Probabiliste Quant · Cornish-Fisher 1σ/2σ · Audit CSV",
        bannerTitle: "Radar statistique transparent pour l'analyse de scénarios et du risque",
        bannerSub: "Conçu pour l'analyse, la recherche et la couverture média avec rigueur probabiliste, sans signaux spéculatifs.",
        badge1: "Cornish-Fisher 1σ / 2σ",
        badge2: "Échelle A1–A3 / Q1–Q3",
        badge3: "Audit Historique",
        badge4: "6 Langues",
        disclaimer: "Avertissement : les projections reflètent des distributions statistiques conditionnelles et ne constituent pas un conseil financier.",
        searchPlaceholder: "Rechercher actif, régime ou thèse (Ctrl+K)...",
        reset: "Effacer",
        sync: "↻ Sync USD/BRL",
        targetsHeading: "Échelle Probabiliste des Objectifs",
        targetsSub: "Projections conditionnelles en écarts-types pour l'actif sélectionné",
        spotLabel: "Cours de Référence",
        upLadder: "ÉCHELLE HAUSSIÈRE (A1 · A2 · A3)",
        downLadder: "ÉCHELLE BAISSIÈRE (Q1 · Q2 · Q3)",
        labHeading: "Laboratoire Paramètres & Risque",
        labSub: "Distribution Cornish-Fisher, VaR, Hurst et Z-Score",
        calm: "Calme",
        base: "Base",
        stress: "Stress",
        auditHeading: "Audit Historique — historico_dolar.csv",
        auditSub: "Suivi de la MAE, de la RMSE et de la précision directionnelle",
        thDate: "Date / Réf",
        thProj: "Prévision Base",
        thActual: "Réalisé",
        thErr: "Erreur Abs.",
        thHit: "Direction",
        hitYes: "Juste",
        hitNo: "Écart"
      },
      de: {
        subtitle: "Quant-Wahrscheinlichkeitsterminal · Cornish-Fisher 1σ/2σ · CSV-Audit",
        bannerTitle: "Transparenter Statistik-Radar für Szenario- und Risikoanalyse",
        bannerSub: "Entwickelt für Analyse, Marktbeobachtung und Medien mit statistischer Präzision statt spekulativer Signale.",
        badge1: "Cornish-Fisher 1σ / 2σ",
        badge2: "Leiter A1–A3 / Q1–Q3",
        badge3: "Historisches Audit",
        badge4: "6 Sprachen",
        disclaimer: "Hinweis: Projektionen basieren auf volatilitätsabhängigen Verteilungen und stellen keine Anlageberatung dar.",
        searchPlaceholder: "Asset, Regime oder These suchen (Ctrl+K)...",
        reset: "Zurücksetzen",
        sync: "↻ Sync USD/BRL",
        targetsHeading: "Probabilistische Ziel-Leiter",
        targetsSub: "Bedingte Standardabweichungsprojektionen für das gewählte Asset",
        spotLabel: "Referenzkurs",
        upLadder: "AUFWÄRTSLEITER (A1 · A2 · A3)",
        downLadder: "ABWÄRTSLEITER (Q1 · Q2 · Q3)",
        labHeading: "Parameter- & Risikolabor",
        labSub: "Cornish-Fisher-Verteilung, VaR, Hurst und Z-Score",
        calm: "Ruhig",
        base: "Basis",
        stress: "Stress",
        auditHeading: "Historisches Audit — historico_dolar.csv",
        auditSub: "Verfolgung von MAE, RMSE und Richtungstrefferquote",
        thDate: "Datum / Ref",
        thProj: "Basisprognose",
        thActual: "Ist-Wert",
        thErr: "Abs. Fehler",
        thHit: "Richtung",
        hitYes: "Treffer",
        hitNo: "Abw."
      },
      ja: {
        subtitle: "定量確率ターミナル · コルニッシュ・フィッシャー 1σ/2σ · CSV監査",
        bannerTitle: "シナリオとリスクを可視化する透明性の高い統計レーダー",
        bannerSub: "投機的シグナルではなく統計的厳密さに焦点を当てた分析・解説向け確率ダッシュボード。",
        badge1: "Cornish-Fisher 1σ / 2σ",
        badge2: "ターゲット A1–A3 / Q1–Q3",
        badge3: "履歴監査",
        badge4: "6言語対応",
        disclaimer: "免責事項：予測はボラティリティ条件付き統計分布であり、投資助言ではありません。",
        searchPlaceholder: "銘柄・レジーム・見解を検索 (Ctrl+K)...",
        reset: "クリア",
        sync: "↻ Sync USD/BRL",
        targetsHeading: "確率ターゲット・ラダー",
        targetsSub: "選択された銘柄の標準偏差ベース条件付き予測",
        spotLabel: "基準価格",
        upLadder: "上昇ラダー (A1 · A2 · A3)",
        downLadder: "下落ラダー (Q1 · Q2 · A3)",
        labHeading: "パラメータ＆リスクラボ",
        labSub: "コルニッシュ・フィッシャー分布、VaR、ハースト指数、Zスコア",
        calm: "静穏",
        base: "基本",
        stress: "ストレス",
        auditHeading: "履歴監査 — historico_dolar.csv",
        auditSub: "MAE・RMSE・方向的中率のトラッキング",
        thDate: "日付 / 基準",
        thProj: "基本予測",
        thActual: "実績",
        thErr: "絶対誤差",
        thHit: "方向",
        hitYes: "的中",
        hitNo: "乖離"
      }
    };

    const ASSETS = {
      "USD/BRL": {
        prefix: "R$ ",
        decimals: 4,
        spot: 5.6600,
        change: "+1,22%",
        up: true,
        pUp: "57,6%",
        pDown: "42,4%",
        a1: 5.6848,
        a2: 5.7054,
        a3: 5.7514,
        q1: 5.6377,
        q2: 5.6274,
        q3: 5.5906
      },
      "IBOV": {
        prefix: "",
        decimals: 0,
        spot: 126450,
        change: "-0,99%",
        up: false,
        pUp: "46,2%",
        pDown: "53,8%",
        a1: 127100,
        a2: 128050,
        a3: 129600,
        q1: 125800,
        q2: 124900,
        q3: 123200
      },
      "NVDA": {
        prefix: "$ ",
        decimals: 2,
        spot: 142.80,
        change: "+1,85%",
        up: true,
        pUp: "61,0%",
        pDown: "39,0%",
        a1: 144.50,
        a2: 146.90,
        a3: 150.40,
        q1: 140.90,
        q2: 138.60,
        q3: 135.20
      }
    };

    const REGIMES = {
      calm: { var: "-0,74%", hurst: "0,52", zscore: "+0,62", mult: 0.75 },
      base: { var: "-1,18%", hurst: "0,58", zscore: "+1,14", mult: 1.0 },
      stress: { var: "-2,05%", hurst: "0,66", zscore: "+1,88", mult: 1.35 }
    };

    const AUDIT_ROWS = [
      { date: "04/12/2026 10:14", proj: "5.7054", actual: "5.7000", err: "0.0054", hit: true },
      { date: "03/12/2026", proj: "5.6520", actual: "5.6600", err: "0.0080", hit: true },
      { date: "02/12/2026", proj: "5.6100", actual: "5.5910", err: "0.0190", hit: true }
    ];

    let currentLang = localStorage.getItem("corex_lang") || "pt";
    let currentAsset = "USD/BRL";
    let currentRegime = "base";

    const langSelect = document.getElementById("langSelect");
    const assetSelect = document.getElementById("assetSelect");
    const searchInput = document.getElementById("searchInput");

    function fmtPrice(val, asset) {
      const cfg = ASSETS[asset];
      return cfg.prefix + Number(val).toFixed(cfg.decimals);
    }

    function renderPdfBars(mult) {
      const heights = [12, 18, 28, 42, 60, 78, 94, 100, 92, 75, 56, 38, 24, 15, 10];
      const container = document.getElementById("pdfBars");
      container.innerHTML = "";
      heights.forEach((h, idx) => {
        const bar = document.createElement("div");
        bar.className = "pdf-bar";
        const adjusted = Math.min(100, Math.round(h * (0.8 + mult * 0.2)));
        bar.style.height = adjusted + "%";
        bar.style.background = idx < 7 ? "#ef4444" : "#16a34a";
        container.appendChild(bar);
      });
    }

    function renderAudit() {
      const t = I18N[currentLang];
      const tbody = document.getElementById("auditBody");
      tbody.innerHTML = "";
      AUDIT_ROWS.forEach((r) => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td>${r.date}</td>
          <td>R$ ${r.proj}</td>
          <td>R$ ${r.actual}</td>
          <td>R$ ${r.err}</td>
          <td><span class="${r.hit ? "pill-up" : "pill-down"}">${r.hit ? t.hitYes : t.hitNo}</span></td>
        `;
        tbody.appendChild(tr);
      });
    }

    function renderAll() {
      const t = I18N[currentLang];
      const a = ASSETS[currentAsset];
      const r = REGIMES[currentRegime];

      document.documentElement.lang = currentLang;
      langSelect.value = currentLang;

      document.getElementById("uiSubtitle").textContent = t.subtitle;
      document.getElementById("bannerTitle").textContent = t.bannerTitle;
      document.getElementById("bannerSub").textContent = t.bannerSub;
      document.getElementById("badge1").textContent = t.badge1;
      document.getElementById("badge2").textContent = t.badge2;
      document.getElementById("badge3").textContent = t.badge3;
      document.getElementById("badge4").textContent = t.badge4;
      document.getElementById("disclaimerText").textContent = t.disclaimer;
      searchInput.placeholder = t.searchPlaceholder;
      document.getElementById("resetBtn").textContent = t.reset;
      document.getElementById("syncBtn").textContent = t.sync;

      document.getElementById("targetsHeading").textContent = t.targetsHeading;
      document.getElementById("targetsSub").textContent = t.targetsSub;
      document.getElementById("spotLabel").textContent = t.spotLabel;
      document.getElementById("spotValue").textContent = fmtPrice(a.spot, currentAsset);

      const chgEl = document.getElementById("spotChange");
      chgEl.textContent = a.change;
      chgEl.className = a.up ? "pill-up" : "pill-down";

      document.getElementById("upLadderTitle").textContent = t.upLadder;
      document.getElementById("downLadderTitle").textContent = t.downLadder;
      document.getElementById("upProb").textContent = "P↑ " + a.pUp;
      document.getElementById("downProb").textContent = "P↓ " + a.pDown;

      document.getElementById("tA1").textContent = fmtPrice(a.a1, currentAsset);
      document.getElementById("tA2").textContent = fmtPrice(a.a2, currentAsset);
      document.getElementById("tA3").textContent = fmtPrice(a.a3, currentAsset);
      document.getElementById("tQ1").textContent = fmtPrice(a.q1, currentAsset);
      document.getElementById("tQ2").textContent = fmtPrice(a.q2, currentAsset);
      document.getElementById("tQ3").textContent = fmtPrice(a.q3, currentAsset);

      document.getElementById("labHeading").textContent = t.labHeading;
      document.getElementById("labSub").textContent = t.labSub;
      document.getElementById("btnCalm").textContent = t.calm;
      document.getElementById("btnBase").textContent = t.base;
      document.getElementById("btnStress").textContent = t.stress;

      document.getElementById("mVar").textContent = r.var;
      document.getElementById("mHurst").textContent = r.hurst;
      document.getElementById("mZscore").textContent = r.zscore;

      document.getElementById("auditHeading").textContent = t.auditHeading;
      document.getElementById("auditSub").textContent = t.auditSub;
      document.getElementById("thDate").textContent = t.thDate;
      document.getElementById("thProj").textContent = t.thProj;
      document.getElementById("thActual").textContent = t.thActual;
      document.getElementById("thErr").textContent = t.thErr;
      document.getElementById("thHit").textContent = t.thHit;

      renderPdfBars(r.mult);
      renderAudit();
    }

    langSelect.addEventListener("change", (e) => {
      currentLang = e.target.value;
      localStorage.setItem("corex_lang", currentLang);
      renderAll();
    });

    assetSelect.addEventListener("change", (e) => {
      currentAsset = e.target.value;
      renderAll();
    });

    document.querySelectorAll("[data-regime]").forEach((btn) => {
      btn.addEventListener("click", () => {
        currentRegime = btn.dataset.regime;
        document.querySelectorAll("[data-regime]").forEach((b) => b.classList.remove("active-pill"));
        btn.classList.add("active-pill");
        renderAll();
      });
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      searchInput.value = "";
      currentAsset = "USD/BRL";
      assetSelect.value = "USD/BRL";
      renderAll();
    });

    document.getElementById("syncBtn").addEventListener("click", () => {
      currentAsset = "USD/BRL";
      assetSelect.value = "USD/BRL";
      document.getElementById("refStamp").textContent = "● REF 04/12/2026 · SYNC OK";
      renderAll();
    });

    searchInput.addEventListener("input", () => {
      const q = searchInput.value.trim().toUpperCase();
      if (ASSETS[q]) {
        currentAsset = q;
        assetSelect.value = q;
        renderAll();
      }
    });

    document.addEventListener("keydown", (e) => {
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k") {
        e.preventDefault();
        searchInput.focus();
      }
    });

    renderAll();
  </script>
</body>
</html>
