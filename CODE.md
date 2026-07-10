# DORA Incident Scenario Generator — Full Source Code

This document contains the complete source of both components described in the
project README: the browser-based generator tool and the standalone CLI script.

- **`dora_generator.html`** (681 lines) — interactive fact-entry form, RTS 2024/1772 rules engine, narrative generator, coverage dashboard
- **`dora_generator_cli.py`** (411 lines) — same rules engine, gap-aware batch generation from the terminal

For the actual runnable files (to open in a browser or execute directly), use
`dora_generator.html` and `dora_generator_cli.py` from the project files —
this document is for reading, reviewing, and reference.

---

## `dora_generator.html`

```html
<div id="dg-root"></div>
<style>
  #dg-root {
    --paper: #EEEBE3; --ink: #171B21; --ink-soft: #4B5259;
    --ledger-bg: #10151F; --ledger-line: #232B38; --ledger-text: #C8D2DC; --ledger-dim: #5B6672;
    --met: #4FA37A; --flag: #C1892F; --major: #B4402C; --notmajor: #3E6E63;
    --doc-bg: #FBF9F4; --rule: #D8D2C4;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    color: var(--ink); background: var(--paper); padding: 26px; border-radius: 4px;
  }
  #dg-root * { box-sizing: border-box; }
  .dg-eyebrow { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 11px; letter-spacing: .12em; text-transform: uppercase; color: var(--ink-soft); margin-bottom: 6px; }
  .dg-title { font-size: 22px; font-weight: 700; letter-spacing: -0.01em; margin: 0 0 4px; }
  .dg-sub { font-size: 13px; color: var(--ink-soft); max-width: 660px; line-height: 1.5; margin-bottom: 22px; }
  .dg-grid { display: grid; grid-template-columns: 340px 1fr; gap: 20px; align-items: start; }
  @media (max-width: 860px) { .dg-grid { grid-template-columns: 1fr; } }
  .dg-panel { background: var(--doc-bg); border: 1px solid var(--rule); border-radius: 6px; padding: 16px 18px; }
  .dg-panel h3 { font-size: 11px; text-transform: uppercase; letter-spacing: .1em; color: var(--ink-soft); margin: 0 0 12px; font-weight: 600; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; }
  .dg-field { margin-bottom: 12px; }
  .dg-field label { display: block; font-size: 12.5px; font-weight: 600; margin-bottom: 4px; }
  .dg-cite { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 10px; color: var(--ink-soft); font-weight: 400; margin-left: 6px; }
  .dg-field select, .dg-field input[type=number] { width: 100%; padding: 6px 8px; font-size: 13px; border: 1px solid var(--rule); border-radius: 4px; background: #fff; font-family: inherit; }
  .dg-check { display: flex; align-items: flex-start; gap: 8px; margin-bottom: 9px; cursor: pointer; }
  .dg-check input { margin-top: 3px; }
  .dg-check .dg-clabel { font-size: 12.5px; line-height: 1.4; }
  .dg-divider { border: none; border-top: 1px solid var(--rule); margin: 16px 0; }
  .dg-row2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .dg-btn { font-family: inherit; font-size: 13px; font-weight: 600; cursor: pointer; border: none; border-radius: 5px; padding: 9px 14px; background: var(--ink); color: #fff; transition: opacity .15s; }
  .dg-btn:hover { opacity: .85; }
  .dg-btn.secondary { background: transparent; color: var(--ink); border: 1px solid var(--rule); }
  .dg-btn:disabled { opacity: .4; cursor: not-allowed; }
  .dg-actions { display: flex; gap: 8px; margin-top: 16px; flex-wrap: wrap; }
  .dg-right { display: flex; flex-direction: column; gap: 18px; }
  .dg-ledger { background: var(--ledger-bg); border-radius: 6px; padding: 18px 20px; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; color: var(--ledger-text); font-size: 12.5px; }
  .dg-lhead { font-size: 10px; text-transform: uppercase; letter-spacing: .12em; color: var(--ledger-dim); margin-bottom: 12px; }
  .dg-lrow { display: flex; justify-content: space-between; align-items: baseline; padding: 6px 0; border-bottom: 1px solid var(--ledger-line); gap: 12px; }
  .dg-lrow:last-child { border-bottom: none; }
  .dg-lart { color: var(--ledger-dim); font-size: 11px; }
  .dg-lstate { font-weight: 600; white-space: nowrap; }
  .dg-lstate.met { color: var(--met); }
  .dg-lstate.unmet { color: var(--ledger-dim); }
  .dg-lstate.flag { color: var(--flag); }
  .dg-verdict { margin-top: 14px; padding-top: 14px; border-top: 1px solid var(--ledger-line); }
  .dg-verdict-label { font-size: 10px; text-transform: uppercase; letter-spacing: .1em; color: var(--ledger-dim); }
  .dg-verdict-value { font-size: 15px; font-weight: 700; font-family: -apple-system, sans-serif; margin-top: 2px; }
  .dg-verdict-value.major { color: #E08066; }
  .dg-verdict-value.notmajor { color: #7FBFAE; }
  .dg-verdict-reason { font-size: 11px; color: var(--ledger-dim); margin-top: 4px; line-height: 1.4; }
  .dg-doc { background: var(--doc-bg); border: 1px solid var(--rule); border-radius: 6px; padding: 20px 22px; min-height: 140px; }
  .dg-doc-head { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 12px; padding-bottom: 10px; border-bottom: 1px dashed var(--rule); flex-wrap: wrap; gap: 6px; }
  .dg-doc-title { font-size: 11px; text-transform: uppercase; letter-spacing: .1em; color: var(--ink-soft); }
  .dg-doc-entity { font-size: 12px; color: var(--ink-soft); font-style: italic; }
  .dg-doc-body { font-family: Georgia, "Times New Roman", serif; font-size: 14.5px; line-height: 1.65; color: var(--ink); white-space: pre-wrap; }
  .dg-doc-placeholder { color: var(--ink-soft); font-size: 13px; font-family: inherit; }
  .dg-batch table { width: 100%; border-collapse: collapse; font-size: 12px; }
  .dg-batch th, .dg-batch td { text-align: left; padding: 6px 8px; border-bottom: 1px solid var(--rule); }
  .dg-batch th { font-size: 10px; text-transform: uppercase; letter-spacing: .06em; color: var(--ink-soft); }
  .dg-tag { font-size: 10px; font-weight: 700; padding: 2px 6px; border-radius: 3px; }
  .dg-tag.major { background: #F3DAD3; color: var(--major); }
  .dg-tag.notmajor { background: #DCE9E4; color: var(--notmajor); }
  .dg-empty { font-size: 12.5px; color: var(--ink-soft); padding: 10px 0; }
  .dg-spinner { display: inline-block; width: 12px; height: 12px; border: 2px solid #ccc; border-top-color: var(--ink); border-radius: 50%; animation: dgspin .7s linear infinite; vertical-align: -2px; margin-right: 6px; }
  @keyframes dgspin { to { transform: rotate(360deg); } }
  .dg-error { color: var(--major); font-size: 12.5px; margin-top: 8px; }
  .dg-keybox { margin-top: 10px; padding: 10px 12px; background: #F5EFDC; border: 1px solid #E0D2A0; border-radius: 5px; }
  .dg-keybox label { font-size: 11.5px; font-weight: 600; display: block; }
  .dg-cov-gaps { font-size: 12px; background: #F5EFDC; border: 1px solid #E0D2A0; border-radius: 5px; padding: 8px 10px; margin-bottom: 12px; line-height: 1.5; }
  .dg-cov-group { margin-bottom: 14px; }
  .dg-cov-glabel { font-size: 10px; text-transform: uppercase; letter-spacing: .08em; color: var(--ink-soft); margin-bottom: 6px; }
  .dg-cov-row { display: grid; grid-template-columns: 150px 1fr 40px; align-items: center; gap: 8px; margin-bottom: 4px; font-size: 12px; }
  .dg-cov-track { background: #E4DFD3; border-radius: 3px; height: 8px; overflow: hidden; position: relative; }
  .dg-cov-fill { background: var(--ink); height: 100%; border-radius: 3px; }
  .dg-cov-fill.under { background: var(--flag); }
  .dg-cov-target { position: absolute; top: -2px; bottom: -2px; width: 2px; background: var(--major); }
  .dg-cov-count { font-family: ui-monospace, monospace; font-size: 11px; color: var(--ink-soft); text-align: right; }
  .dg-cov-pairs { font-size: 11.5px; color: var(--ink-soft); line-height: 1.5; }
</style>
<script>
(function () {
  const SECTORS = ["Credit institution (bank)","Payment institution","E-money institution","Insurance undertaking","Investment firm","Crypto-asset service provider"];
  const ROOT_CAUSES = ["Internal system/software failure","Third-party ICT provider outage","Cyberattack (ransomware/intrusion)","Distributed denial-of-service (DDoS)","Human/process error","Natural or infrastructure event (power, network)"];
  const CYBER_CAUSES = ["Cyberattack (ransomware/intrusion)","Distributed denial-of-service (DDoS)"];
  const NARRATIVE_STYLES = ["Complete", "Vague / hedged", "Internally contradictory"];
  const CRITERION_KEYS = ["clients","reputational","duration","geo","data","economic"];

  // Target shares, roughly reflecting the real ESAs 2025 distribution plus deliberate
  // over-sampling of boundary/incomplete cases for evaluation purposes.
  const TARGETS = {
    sector: { "Credit institution (bank)": [0.50, 0.65] }, // remainder split across other 5
    cyberShare: [0.08, 0.18],
    distance: { clearly_major: [0.25, 0.40], boundary: [0.30, 0.45], clearly_not_major: [0.25, 0.40] },
    style: { "Complete": [0.50, 0.65], "Vague / hedged": [0.25, 0.35], "Internally contradictory": [0.05, 0.15] },
  };

  function distanceBucket(f, ev) {
    if (!ev.gate) return "clearly_not_major";
    if (ev.criteria.find(c => c.special && c.met)) return "clearly_major";
    if (ev.metCount >= 3) return "clearly_major";
    // near-miss check on the numeric criteria specifically
    const ratios = [
      f.pctClientsAffected / 10, f.numClientsAffected / 100000, f.pctCounterpartsAffected / 30,
      f.pctTransactionsCountAffected / 10, f.pctTransactionsValueAffected / 10,
      f.durationHours / 24, (f.serviceCriticalOrImportant ? f.downtimeHours / 2 : 0),
      f.costsLossesEUR / 100000,
    ];
    const nearMiss = ratios.some(r => r >= 0.7 && r < 1.3);
    if (ev.metCount === 2) return "boundary";
    if (ev.metCount <= 1 && nearMiss) return "boundary";
    return "clearly_not_major";
  }
  const NAME_PREFIX = ["North","Baltic","Meridian","Alder","Concordia","Ferro","Solaris","Veridian","Harbor","Kestrel"];
  const NAME_SUFFIX = ["Bank","Payments","Financial","Capital","Trust","Insurance","Markets","Wealth"];
  const rand = (arr) => arr[Math.floor(Math.random() * arr.length)];
  const randomEntity = () => rand(NAME_PREFIX) + " " + rand(NAME_SUFFIX);

  function initialFacts() {
    return {
      sector: SECTORS[0], rootCause: ROOT_CAUSES[0], entity: randomEntity(), narrativeStyle: "Complete",
      serviceCriticalOrImportant: true, serviceRequiresAuthorisation: false, maliciousUnauthorisedAccess: false,
      pctClientsAffected: 4, numClientsAffected: 5000, pctCounterpartsAffected: 0,
      pctTransactionsCountAffected: 3, pctTransactionsValueAffected: 3, relevantClientsAffected: false,
      mediaReflected: false, repetitiveComplaints: false, regulatoryRequirementsAtRisk: false, materialClientLossLikely: false,
      durationHours: 3, downtimeHours: 3, memberStatesAffected: 1,
      adverseImpactDataIntegrityEtc: false, costsLossesEUR: 20000,
    };
  }

  function evaluate(f) {
    const crit1 = f.pctClientsAffected > 10 || f.numClientsAffected > 100000 || f.pctCounterpartsAffected > 30 || f.pctTransactionsCountAffected > 10 || f.pctTransactionsValueAffected > 10 || f.relevantClientsAffected;
    const crit2 = f.mediaReflected || f.repetitiveComplaints || f.regulatoryRequirementsAtRisk || f.materialClientLossLikely;
    const crit3 = f.durationHours > 24 || (f.serviceCriticalOrImportant && f.downtimeHours > 2);
    const crit4 = f.memberStatesAffected >= 2;
    const crit5b = f.maliciousUnauthorisedAccess;
    const crit5 = f.adverseImpactDataIntegrityEtc || crit5b;
    const crit6 = f.costsLossesEUR > 100000;
    const gate = f.serviceCriticalOrImportant || f.serviceRequiresAuthorisation || f.maliciousUnauthorisedAccess;
    const metFlags = [crit1, crit2, crit3, crit4, crit5, crit6];
    const metCount = metFlags.filter(Boolean).length;
    const twoOrMore = metCount >= 2;
    const major = gate && (crit5b || twoOrMore);
    let reason;
    if (!gate) reason = "Gate not met (Art. 6): incident does not affect a critical/important function, authorised service, or involve malicious access — not reportable regardless of other criteria.";
    else if (crit5b) reason = "Art. 8(1)(a): malicious unauthorised access alone is sufficient once the Art. 6 gate is met.";
    else if (twoOrMore) reason = "Art. 8(1)(b): " + metCount + " of 6 materiality thresholds met (\u22652 required).";
    else reason = "Gate met, but only " + metCount + " of 6 thresholds met (2 required, and no standalone trigger).";
    return {
      gate, major, reason, metCount,
      criteria: [
        { key: "clients", label: "Clients / counterparts / transactions", art: "Art. 9(1)", met: crit1 },
        { key: "reputational", label: "Reputational impact", art: "Art. 9(2)", met: crit2 },
        { key: "duration", label: "Duration / service downtime", art: "Art. 9(3)", met: crit3 },
        { key: "geo", label: "Geographical spread", art: "Art. 9(4)", met: crit4 },
        { key: "data", label: "Data losses", art: "Art. 9(5)", met: crit5, special: crit5b },
        { key: "economic", label: "Economic impact", art: "Art. 9(6)", met: crit6 },
      ],
    };
  }

  function factsSummaryForPrompt(f) {
    return [
      "Entity: " + f.entity + ", a " + f.sector + " operating in the EU.",
      "Root cause category (internal — do not name this category explicitly in the narrative): " + f.rootCause + ".",
      "Affected service is a critical/important function: " + (f.serviceCriticalOrImportant ? "yes" : "no") + ".",
      "Affected service requires authorisation/supervision: " + (f.serviceRequiresAuthorisation ? "yes" : "no") + ".",
      "Malicious unauthorised access occurred: " + (f.maliciousUnauthorisedAccess ? "yes" : "no") + ".",
      "Clients affected: ~" + f.pctClientsAffected + "% of the client base using the service (~" + f.numClientsAffected + " clients).",
      "Financial counterparts affected: ~" + f.pctCounterpartsAffected + "%.",
      "Transactions affected: ~" + f.pctTransactionsCountAffected + "% of daily transaction count, ~" + f.pctTransactionsValueAffected + "% of daily transaction value.",
      "A specially-identified/relevant client or counterpart was affected: " + (f.relevantClientsAffected ? "yes" : "no") + ".",
      "Media coverage occurred or is plausible: " + (f.mediaReflected ? "yes" : "no") + ".",
      "Repetitive customer/counterpart complaints: " + (f.repetitiveComplaints ? "yes" : "no") + ".",
      "Entity may fail to meet regulatory requirements as a result: " + (f.regulatoryRequirementsAtRisk ? "yes" : "no") + ".",
      "Material client/counterpart loss likely: " + (f.materialClientLossLikely ? "yes" : "no") + ".",
      "Total incident duration: ~" + f.durationHours + " hours. Service downtime: ~" + f.downtimeHours + " hours.",
      "Member states with a significant impact: " + f.memberStatesAffected + ".",
      "Adverse impact on data availability/authenticity/integrity/confidentiality affecting business objectives or regulatory compliance: " + (f.adverseImpactDataIntegrityEtc ? "yes" : "no") + ".",
      "Estimated direct+indirect costs and losses: approximately \u20ac" + Number(f.costsLossesEUR).toLocaleString() + ".",
    ].join("\n");
  }

  function buildPrompt(f) {
    const styleInstructions = {
      "Complete": "Most key facts should be present and reasonably clear, though phrase some precisely and others approximately, the way a real analyst would under time pressure.",
      "Vague / hedged": "Deliberately state MOST of the facts vaguely or approximately (\"somewhere around\", \"a chunk of\", \"we think\", \"still being confirmed\") rather than with precise numbers, even though you know the precise figures above \u2014 simulate an analyst writing before all facts are confirmed. Leave at least one fact (e.g. exact duration or exact client count) unstated or only implied.",
      "Internally contradictory": "Include one genuine internal inconsistency: for example, describe the incident early on with a downplaying word (\"briefly\", \"minor\", \"quickly resolved\") while the specific numbers or timeline given later in the narrative actually indicate something more serious than that framing suggests. Do not resolve or flag the contradiction yourself \u2014 just let it sit in the text the way a rushed real report might.",
    };
    const styleNote = styleInstructions[f.narrativeStyle] || styleInstructions["Complete"];
    return "You are helping build a test dataset for a DORA (EU Digital Operational Resilience Act) incident-classification training tool. Write a realistic, slightly messy internal incident narrative \u2014 the kind a second-line ICT risk/compliance analyst would jot down for a colleague, NOT a polished regulatory filing.\n\n" +
      "Ground truth facts you must reflect faithfully (the narrative's framing/precision can vary per the style note below, but must not contradict these underlying numbers):\n" +
      factsSummaryForPrompt(f) + "\n\n" +
      "Style for this narrative: " + styleNote + "\n\n" +
      "Rules:\n" +
      "- Do NOT mention DORA, \"major incident\", article numbers, or any classification conclusion. This narrative is meant to be classified by someone else afterward \u2014 it must read as raw, unlabeled incident notes.\n" +
      "- Do NOT use bullet points or headers \u2014 write it as prose, the way someone typing quickly would.\n" +
      "- Vary sentence length and include 1-2 incidental realistic details (time of day, which system, how it was discovered) that are not part of the facts above but don't contradict them.\n" +
      "- Length: 110-180 words.\n" +
      "- Output ONLY the narrative text, nothing else \u2014 no preamble, no title, no quotation marks around it.";
  }

  let userApiKey = null;
  let needsApiKey = false;
  let manualMode = false;      // true once we detect direct calls are blocked (CORS) in this environment
  let manualPrompt = "";       // the prompt text to copy when in manual mode
  let manualPasteValue = "";

  function isNetworkLevelFailure(msg) {
    return /load failed|failed to fetch|networkerror|network request failed/i.test(msg || "");
  }

  async function callClaude(prompt) {
    const headers = { "Content-Type": "application/json", "anthropic-version": "2023-06-01" };
    if (userApiKey) headers["x-api-key"] = userApiKey;
    let resp;
    try {
      resp = await fetch("https://api.anthropic.com/v1/messages", {
        method: "POST",
        headers,
        body: JSON.stringify({ model: "claude-sonnet-4-6", max_tokens: 1000, messages: [{ role: "user", content: prompt }] }),
      });
    } catch (networkErr) {
      // This is almost always the browser blocking a cross-origin request (CORS), not a server error.
      manualMode = true;
      manualPrompt = prompt;
      throw new Error("Direct generation isn't available in this environment (the browser is blocking the cross-origin request to Anthropic's API). Switched to copy/paste mode below \u2014 no bug on your end.");
    }
    if (resp.status === 401) {
      needsApiKey = true;
      throw new Error("This tool needs an Anthropic API key when run outside the Claude.ai artifact viewer. Paste one below and try again.");
    }
    if (!resp.ok) {
      const errBody = await resp.text().catch(() => "");
      throw new Error("API error " + resp.status + (errBody ? ": " + errBody.slice(0, 200) : ""));
    }
    const data = await resp.json();
    const text = (data.content || []).map(b => b.text || "").join("\n").trim();
    if (!text) throw new Error("Empty response");
    return text;
  }

  function coverageStats() {
    const total = batch.length;
    const sectorCounts = {}; SECTORS.forEach(s => sectorCounts[s] = 0);
    const causeCounts = {}; ROOT_CAUSES.forEach(c => causeCounts[c] = 0);
    const distCounts = { clearly_major: 0, boundary: 0, clearly_not_major: 0 };
    const styleCounts = {}; NARRATIVE_STYLES.forEach(s => styleCounts[s] = 0);
    const critCounts = {}; CRITERION_KEYS.forEach(k => critCounts[k] = 0);
    const pairCounts = {};
    CRITERION_KEYS.forEach((a,i) => CRITERION_KEYS.forEach((b,j) => { if (j>i) pairCounts[a+"|"+b] = 0; }));
    batch.forEach(row => {
      sectorCounts[row.facts.sector] = (sectorCounts[row.facts.sector]||0) + 1;
      causeCounts[row.facts.rootCause] = (causeCounts[row.facts.rootCause]||0) + 1;
      const db = row.distanceBucket || distanceBucket(row.facts, row.evalResult);
      distCounts[db] = (distCounts[db]||0) + 1;
      styleCounts[row.facts.narrativeStyle || "Complete"] = (styleCounts[row.facts.narrativeStyle||"Complete"]||0) + 1;
      const metKeys = row.evalResult.criteria.filter(c => c.met).map(c => c.key);
      metKeys.forEach(k => critCounts[k] = (critCounts[k]||0) + 1);
      metKeys.forEach((a,i) => metKeys.forEach((b,j) => { if (j>i) { const key = [a,b].sort().join("|"); if (pairCounts[key] !== undefined) pairCounts[key]++; } }));
    });
    return { total, sectorCounts, causeCounts, distCounts, styleCounts, critCounts, pairCounts };
  }

  function pickGapAware(categories, counts, total, targetRanges, fallbackWeights) {
    if (total < 3) return fallbackWeights ? weightedPick(categories, fallbackWeights) : rand(categories);
    let best = null, bestGap = -Infinity;
    categories.forEach(cat => {
      const actual = (counts[cat] || 0) / total;
      const range = targetRanges[cat];
      let gap;
      if (range) gap = range[0] - actual; // how far below the minimum target
      else gap = (1/categories.length) - actual; // no explicit target: aim for even share
      if (gap > bestGap) { bestGap = gap; best = cat; }
    });
    return best;
  }

  function weightedPick(items, weights) {
    const total = weights.reduce((a,b) => a+b, 0);
    let r = Math.random() * total;
    for (let i = 0; i < items.length; i++) { r -= weights[i]; if (r <= 0) return items[i]; }
    return items[items.length - 1];
  }

  function randomizedFacts() {
    const f = initialFacts();
    f.entity = randomEntity();

    const stats = coverageStats();
    // sector: gap-aware between "credit institution" vs "other 5" per target share
    const nonCreditSectors = SECTORS.filter(s => s !== "Credit institution (bank)");
    const creditShare = stats.total ? (stats.sectorCounts["Credit institution (bank)"]||0) / stats.total : 0;
    if (stats.total >= 3 && creditShare < TARGETS.sector["Credit institution (bank)"][0]) {
      f.sector = "Credit institution (bank)";
    } else if (stats.total >= 3 && creditShare > TARGETS.sector["Credit institution (bank)"][1]) {
      f.sector = rand(nonCreditSectors);
    } else {
      f.sector = weightedPick(SECTORS, SECTORS.map(s => s === "Credit institution (bank)" ? 1.7 : 1));
    }

    // root cause: gap-aware between cyber vs non-cyber share
    const cyberCount = ROOT_CAUSES.filter(c => CYBER_CAUSES.includes(c)).reduce((a,c) => a + (stats.causeCounts[c]||0), 0);
    const cyberShare = stats.total ? cyberCount / stats.total : 0;
    if (stats.total >= 3 && cyberShare < TARGETS.cyberShare[0]) f.rootCause = rand(CYBER_CAUSES);
    else if (stats.total >= 3 && cyberShare > TARGETS.cyberShare[1]) f.rootCause = rand(ROOT_CAUSES.filter(c => !CYBER_CAUSES.includes(c)));
    else f.rootCause = weightedPick(ROOT_CAUSES, ROOT_CAUSES.map(c => CYBER_CAUSES.includes(c) ? 0.6 : 1));

    f.serviceCriticalOrImportant = Math.random() > 0.2;
    f.maliciousUnauthorisedAccess = f.rootCause.startsWith("Cyberattack") && Math.random() > 0.4;

    // narrative style: gap-aware
    f.narrativeStyle = pickGapAware(NARRATIVE_STYLES, stats.styleCounts, stats.total, TARGETS.style, [0.55, 0.30, 0.15]);

    // distance bucket target: gap-aware, then generate facts to hit it
    const targetBucket = pickGapAware(["clearly_major","boundary","clearly_not_major"], stats.distCounts, stats.total, TARGETS.distance, [0.33,0.34,0.33]);

    const pool = CRITERION_KEYS.slice().sort(() => Math.random()-0.5);
    if (targetBucket === "clearly_major") {
      const n = 2 + Math.floor(Math.random()*3); // 2-4 criteria pushed well above threshold
      applyCriteria(f, pool.slice(0, n), "high");
    } else if (targetBucket === "boundary") {
      if (Math.random() > 0.5) applyCriteria(f, pool.slice(0, 2), "atLine"); // exactly-2 boundary
      else applyCriteria(f, pool.slice(0, 1), "nearMiss"); // near-miss single-criterion boundary
    } else {
      applyCriteria(f, [], "low");
    }
    return f;
  }

  function applyCriteria(f, criteriaToHit, intensity) {
    const hit = (key) => criteriaToHit.includes(key);
    const scale = intensity === "high" ? 1.6 : intensity === "atLine" ? 1.15 : intensity === "nearMiss" ? 0.85 : 0.3;
    f.pctClientsAffected = hit("clients") ? Math.round(10 * scale * 10)/10 : Math.round(Math.random()*6*10)/10;
    f.numClientsAffected = Math.round(f.pctClientsAffected/100 * (20000 + Math.random()*300000));
    f.mediaReflected = hit("reputational") && Math.random() > 0.4;
    f.repetitiveComplaints = hit("reputational") && Math.random() > 0.4;
    f.regulatoryRequirementsAtRisk = hit("reputational") && Math.random() > 0.7;
    f.durationHours = Math.round((hit("duration") ? 24*scale : Math.random()*18) * 10)/10;
    f.downtimeHours = Math.round((hit("duration") ? 2*scale + Math.random()*2 : Math.random()*1.5) * 10)/10;
    f.memberStatesAffected = hit("geo") ? (intensity === "high" ? 2 + Math.floor(Math.random()*3) : 2) : 1;
    f.adverseImpactDataIntegrityEtc = hit("data") && Math.random() > 0.5;
    f.costsLossesEUR = Math.round((hit("economic") ? 100000*scale : Math.random()*80000));
  }


  // ---- state ----
  let facts = initialFacts();
  let narrative = "";
  let loading = false;
  let error = "";
  let batch = [];
  let batchLoading = false;
  let batchProgress = null;

  const root = document.getElementById("dg-root");

  function covRow(label, count, total, targetRange) {
    const pct = total ? (count/total) : 0;
    const pctDisplay = Math.round(pct*100);
    const under = targetRange && pct < targetRange[0] && total >= 3;
    const targetMinPct = targetRange ? Math.round(targetRange[0]*100) : null;
    return `<div class="dg-cov-row">
      <span>${label}</span>
      <span class="dg-cov-track">
        <span class="dg-cov-fill ${under ? "under" : ""}" style="width:${Math.min(100,pctDisplay)}%"></span>
        ${targetMinPct !== null ? `<span class="dg-cov-target" style="left:${targetMinPct}%"></span>` : ""}
      </span>
      <span class="dg-cov-count">${count}</span>
    </div>`;
  }

  function renderCoverageDashboard() {
    const s = coverageStats();
    if (s.total === 0) return `<div class="dg-empty">Coverage tracking will appear here once you have a few scenarios in the batch.</div>`;

    const gaps = [];
    if (s.total >= 3) {
      const creditShare = (s.sectorCounts["Credit institution (bank)"]||0)/s.total;
      if (creditShare < TARGETS.sector["Credit institution (bank)"][0]) gaps.push("credit-institution share is below target (real-world incidents skew heavily toward banks)");
      const cyberShare = ROOT_CAUSES.filter(c=>CYBER_CAUSES.includes(c)).reduce((a,c)=>a+(s.causeCounts[c]||0),0)/s.total;
      if (cyberShare > TARGETS.cyberShare[1]) gaps.push("cyber-cause share is above target (real incidents are mostly non-cyber)");
      ["clearly_major","boundary","clearly_not_major"].forEach(b => {
        const share = (s.distCounts[b]||0)/s.total;
        if (share < TARGETS.distance[b][0]) gaps.push(`too few "${b.replace(/_/g," ")}" cases`);
      });
      NARRATIVE_STYLES.forEach(st => {
        const share = (s.styleCounts[st]||0)/s.total;
        if (share < TARGETS.style[st][0]) gaps.push(`too few "${st}" narratives`);
      });
    }
    const uncoveredPairs = Object.keys(s.pairCounts).filter(k => s.pairCounts[k] === 0).map(k => k.split("|").join(" + "));

    return `
      ${gaps.length || uncoveredPairs.length ? `<div class="dg-cov-gaps"><strong>Biggest gaps:</strong> ${gaps.length ? gaps.join("; ") : "distribution looks reasonable"}${uncoveredPairs.length ? `. Never-co-occurring criterion pairs: ${uncoveredPairs.slice(0,6).join(", ")}${uncoveredPairs.length>6 ? " \u2026" : ""}` : ""}</div>` : `<div class="dg-cov-gaps">No major gaps detected against targets.</div>`}
      <div class="dg-cov-group">
        <div class="dg-cov-glabel">Sector (target: credit institution ~50\u201365%, red line = minimum target)</div>
        ${SECTORS.map(sec => covRow(sec, s.sectorCounts[sec]||0, s.total, sec==="Credit institution (bank)" ? TARGETS.sector["Credit institution (bank)"] : null)).join("")}
      </div>
      <div class="dg-cov-group">
        <div class="dg-cov-glabel">Root cause (cyber target: 8\u201318% combined)</div>
        ${ROOT_CAUSES.map(c => covRow(c, s.causeCounts[c]||0, s.total, null)).join("")}
      </div>
      <div class="dg-cov-group">
        <div class="dg-cov-glabel">Threshold distance (target: roughly even thirds)</div>
        ${covRow("Clearly major", s.distCounts.clearly_major, s.total, TARGETS.distance.clearly_major)}
        ${covRow("Boundary / near-miss", s.distCounts.boundary, s.total, TARGETS.distance.boundary)}
        ${covRow("Clearly not major", s.distCounts.clearly_not_major, s.total, TARGETS.distance.clearly_not_major)}
      </div>
      <div class="dg-cov-group">
        <div class="dg-cov-glabel">Narrative style (target: ~55% complete / ~30% vague / ~15% contradictory)</div>
        ${NARRATIVE_STYLES.map(st => covRow(st, s.styleCounts[st]||0, s.total, TARGETS.style[st])).join("")}
      </div>
      <div class="dg-cov-group">
        <div class="dg-cov-glabel">Criterion co-occurrence (pairs with zero coverage so far)</div>
        <div class="dg-cov-pairs">${uncoveredPairs.length ? uncoveredPairs.join(", ") : "All criterion pairs have co-occurred at least once."}</div>
      </div>
    `;
  }

  function fieldHTML(id, label, cite, inner) {
    return '<div class="dg-field"><label>' + label + (cite ? '<span class="dg-cite">' + cite + '</span>' : '') + '</label>' + inner + '</div>';
  }
  function checkHTML(id, checked, label, cite) {
    return '<label class="dg-check"><input type="checkbox" data-check="' + id + '" ' + (checked ? "checked" : "") + '/><span class="dg-clabel">' + label + (cite ? '<span class="dg-cite">' + cite + '</span>' : '') + '</span></label>';
  }

  function render() {
    const ev = evaluate(facts);
    root.innerHTML = `
      <div class="dg-eyebrow">DORA \u00b7 Incident Scenario Generator</div>
      <div class="dg-title">Facts \u2192 Ledger \u2192 Narrative</div>
      <div class="dg-sub">Set the facts on the left. The ledger computes the classification directly from RTS 2024/1772 Article 9 thresholds \u2014 deterministic, not guessed. Then generate a realistic, unlabeled narrative from those same facts.</div>
      <div class="dg-grid">
        <div class="dg-panel">
          <h3>Facts</h3>
          ${fieldHTML("sector", "Sector", "", `<select data-field="sector">${SECTORS.map(s => `<option ${s===facts.sector?"selected":""}>${s}</option>`).join("")}</select>`)}
          ${fieldHTML("rootCause", "Root cause", "", `<select data-field="rootCause">${ROOT_CAUSES.map(s => `<option ${s===facts.rootCause?"selected":""}>${s}</option>`).join("")}</select>`)}
          ${fieldHTML("narrativeStyle", "Narrative style", "coverage axis", `<select data-field="narrativeStyle">${NARRATIVE_STYLES.map(s => `<option ${s===facts.narrativeStyle?"selected":""}>${s}</option>`).join("")}</select>`)}
          <hr class="dg-divider"/>
          ${checkHTML("serviceCriticalOrImportant", facts.serviceCriticalOrImportant, "Affects a critical/important function", "Art. 6(a) \u2014 gate")}
          ${checkHTML("serviceRequiresAuthorisation", facts.serviceRequiresAuthorisation, "Affects an authorised/supervised service", "Art. 6(b) \u2014 gate")}
          ${checkHTML("maliciousUnauthorisedAccess", facts.maliciousUnauthorisedAccess, "Successful malicious unauthorised access occurred", "Art. 6(c) + 9(5)(b) \u2014 standalone trigger")}
          <hr class="dg-divider"/>
          <div class="dg-row2">
            ${fieldHTML("pctClientsAffected", "Clients affected (%)", "Art.9(1)(a) &gt;10%", `<input type="number" data-field="pctClientsAffected" value="${facts.pctClientsAffected}"/>`)}
            ${fieldHTML("numClientsAffected", "Clients affected (#)", "Art.9(1)(b) &gt;100,000", `<input type="number" data-field="numClientsAffected" value="${facts.numClientsAffected}"/>`)}
          </div>
          <div class="dg-row2">
            ${fieldHTML("pctCounterpartsAffected", "Counterparts (%)", "Art.9(1)(c) &gt;30%", `<input type="number" data-field="pctCounterpartsAffected" value="${facts.pctCounterpartsAffected}"/>`)}
            ${fieldHTML("pctTransactionsCountAffected", "Txn count (%)", "Art.9(1)(d) &gt;10%", `<input type="number" data-field="pctTransactionsCountAffected" value="${facts.pctTransactionsCountAffected}"/>`)}
          </div>
          ${fieldHTML("pctTransactionsValueAffected", "Txn value affected (%)", "Art.9(1)(e) &gt;10%", `<input type="number" data-field="pctTransactionsValueAffected" value="${facts.pctTransactionsValueAffected}"/>`)}
          ${checkHTML("relevantClientsAffected", facts.relevantClientsAffected, "A specially-identified 'relevant' client/counterpart affected", "Art. 9(1)(f)")}
          <hr class="dg-divider"/>
          ${checkHTML("mediaReflected", facts.mediaReflected, "Reflected in media", "Art. 2(a)")}
          ${checkHTML("repetitiveComplaints", facts.repetitiveComplaints, "Repetitive client/counterpart complaints", "Art. 2(b)")}
          ${checkHTML("regulatoryRequirementsAtRisk", facts.regulatoryRequirementsAtRisk, "May fail to meet regulatory requirements", "Art. 2(c)")}
          ${checkHTML("materialClientLossLikely", facts.materialClientLossLikely, "Material client/counterpart loss likely", "Art. 2(d)")}
          <hr class="dg-divider"/>
          <div class="dg-row2">
            ${fieldHTML("durationHours", "Duration (hrs)", "Art.9(3)(a) &gt;24h", `<input type="number" data-field="durationHours" value="${facts.durationHours}"/>`)}
            ${fieldHTML("downtimeHours", "Downtime (hrs)", "Art.9(3)(b) &gt;2h", `<input type="number" data-field="downtimeHours" value="${facts.downtimeHours}"/>`)}
          </div>
          ${fieldHTML("memberStatesAffected", "Member states with significant impact", "Art.9(4) \u22652", `<input type="number" data-field="memberStatesAffected" value="${facts.memberStatesAffected}"/>`)}
          ${checkHTML("adverseImpactDataIntegrityEtc", facts.adverseImpactDataIntegrityEtc, "Adverse impact on data availability/integrity/confidentiality/authenticity", "Art. 9(5)(a)")}
          ${fieldHTML("costsLossesEUR", "Costs & losses (\u20ac)", "Art.9(6) &gt;\u20ac100,000", `<input type="number" data-field="costsLossesEUR" value="${facts.costsLossesEUR}"/>`)}
          <div class="dg-actions">
            <button class="dg-btn secondary" id="dg-randomize">Randomize (coverage-style)</button>
          </div>
        </div>

        <div class="dg-right">
          <div class="dg-ledger">
            <div class="dg-lhead">Computed classification \u2014 RTS 2024/1772</div>
            ${ev.criteria.map(c => `
              <div class="dg-lrow">
                <span>${c.label} <span class="dg-lart">${c.art}</span></span>
                <span class="dg-lstate ${c.special && c.met ? "flag" : c.met ? "met" : "unmet"}">${c.special && c.met ? "TRIGGERS ALONE" : c.met ? "MET" : "not met"}</span>
              </div>`).join("")}
            <div class="dg-verdict">
              <div class="dg-verdict-label">Classification</div>
              <div class="dg-verdict-value ${ev.major ? "major" : "notmajor"}">${ev.major ? "MAJOR INCIDENT" : "NOT MAJOR"}</div>
              <div class="dg-verdict-reason">${ev.reason}</div>
            </div>
          </div>

          <div class="dg-doc">
            <div class="dg-doc-head">
              <span class="dg-doc-title">Generated narrative (unlabeled)</span>
              <span class="dg-doc-entity">${facts.entity} \u00b7 ${facts.sector}</span>
            </div>
            ${narrative ? `<div class="dg-doc-body">${narrative.replace(/</g,"&lt;")}</div>` : `<div class="dg-doc-placeholder">No narrative yet \u2014 click "Generate narrative" to write one from the facts above.</div>`}
            ${error ? `<div class="dg-error">${error}</div>` : ""}
            ${needsApiKey && !manualMode ? `
              <div class="dg-keybox">
                <label>Anthropic API key <span class="dg-cite">used only in your browser, kept in memory, never saved or sent anywhere but api.anthropic.com</span></label>
                <div style="display:flex; gap:8px; margin-top:4px;">
                  <input type="password" id="dg-apikey-input" placeholder="sk-ant-..." style="flex:1; padding:7px 9px; border:1px solid var(--rule); border-radius:4px; font-family:ui-monospace,monospace; font-size:12px;"/>
                  <button class="dg-btn" id="dg-apikey-save">Save key</button>
                </div>
              </div>` : ""}
            ${manualMode ? `
              <div class="dg-keybox">
                <label>1. Copy this prompt and run it in a Claude.ai chat, Claude Code, or the API \u2014 then paste the result back below.</label>
                <textarea id="dg-manual-prompt" readonly style="width:100%; height:90px; margin-top:6px; font-family:ui-monospace,monospace; font-size:11px; padding:8px; border:1px solid var(--rule); border-radius:4px;">${manualPrompt.replace(/</g,"&lt;")}</textarea>
                <div style="margin-top:6px;"><button class="dg-btn secondary" id="dg-copy-prompt">Copy prompt</button></div>
                <label style="margin-top:12px; display:block;">2. Paste the generated narrative here</label>
                <textarea id="dg-manual-paste" placeholder="Paste the narrative text here..." style="width:100%; height:90px; margin-top:6px; font-family:inherit; font-size:13px; padding:8px; border:1px solid var(--rule); border-radius:4px;">${manualPasteValue.replace(/</g,"&lt;")}</textarea>
                <div style="margin-top:6px;"><button class="dg-btn" id="dg-use-pasted">Use this narrative</button></div>
              </div>` : ""}
            <div class="dg-actions">
              <button class="dg-btn" id="dg-generate" ${loading ? "disabled" : ""}>${loading ? '<span class="dg-spinner"></span>Writing...' : "Generate narrative"}</button>
              <button class="dg-btn secondary" id="dg-add-batch" ${batchLoading || loading ? "disabled" : ""}>Add to batch</button>
            </div>
          </div>

          <div class="dg-panel dg-batch">
            <h3>
              <span>Batch (${batch.length})</span>
              <span>
                <button class="dg-btn secondary" id="dg-batch10" ${batchLoading ? "disabled" : ""} style="margin-right:8px;">${batchLoading ? "Generating " + (batchProgress ? batchProgress.done + "/" + batchProgress.total : "") : "Generate 10 more"}</button>
                <button class="dg-btn" id="dg-download" ${batch.length === 0 ? "disabled" : ""}>Download JSON</button>
              </span>
            </h3>
            ${batch.length === 0 ? `<div class="dg-empty">No scenarios in the batch yet. Generate a narrative and click "Add to batch", or generate a random batch of 10.</div>` : `
              <table>
                <thead><tr><th>Entity</th><th>Sector</th><th>Root cause</th><th>Criteria met</th><th>Label</th></tr></thead>
                <tbody>
                  ${batch.map(row => `
                    <tr>
                      <td>${row.facts.entity}</td>
                      <td>${row.facts.sector}</td>
                      <td>${row.facts.rootCause}</td>
                      <td>${row.evalResult.metCount}/6</td>
                      <td><span class="dg-tag ${row.evalResult.major ? "major" : "notmajor"}">${row.evalResult.major ? "MAJOR" : "NOT MAJOR"}</span></td>
                    </tr>`).join("")}
                </tbody>
              </table>`}
          </div>

          <div class="dg-panel">
            <h3><span>Coverage dashboard</span></h3>
            ${renderCoverageDashboard()}
          </div>
        </div>
      </div>
    `;
    attachHandlers();
  }

  function attachHandlers() {
    root.querySelectorAll("[data-field]").forEach(el => {
      el.addEventListener("change", (e) => {
        const key = e.target.getAttribute("data-field");
        const val = e.target.tagName === "SELECT" ? e.target.value : parseFloat(e.target.value) || 0;
        facts[key] = val;
        render();
      });
    });
    root.querySelectorAll("[data-check]").forEach(el => {
      el.addEventListener("change", (e) => {
        const key = e.target.getAttribute("data-check");
        facts[key] = e.target.checked;
        render();
      });
    });
    const randBtn = document.getElementById("dg-randomize");
    if (randBtn) randBtn.addEventListener("click", () => { facts = randomizedFacts(); narrative = ""; error = ""; render(); });

    const keyBtn = document.getElementById("dg-apikey-save");
    if (keyBtn) keyBtn.addEventListener("click", () => {
      const input = document.getElementById("dg-apikey-input");
      if (input && input.value.trim()) {
        userApiKey = input.value.trim();
        needsApiKey = false;
        error = "";
        render();
      }
    });

    const copyBtn = document.getElementById("dg-copy-prompt");
    if (copyBtn) copyBtn.addEventListener("click", () => {
      const ta = document.getElementById("dg-manual-prompt");
      if (ta) {
        ta.select();
        try { document.execCommand("copy"); } catch (e) {}
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(manualPrompt).catch(() => {});
        }
      }
    });

    const pasteArea = document.getElementById("dg-manual-paste");
    if (pasteArea) pasteArea.addEventListener("input", (e) => { manualPasteValue = e.target.value; });

    const useBtn = document.getElementById("dg-use-pasted");
    if (useBtn) useBtn.addEventListener("click", () => {
      const ta = document.getElementById("dg-manual-paste");
      const val = ta ? ta.value.trim() : "";
      if (val) {
        narrative = val;
        error = "";
        manualMode = false;
        manualPasteValue = "";
        render();
      }
    });

    const genBtn = document.getElementById("dg-generate");
    if (genBtn) genBtn.addEventListener("click", async () => {
      loading = true; error = ""; narrative = ""; render();
      try {
        const text = await callClaude(buildPrompt(facts));
        narrative = text;
      } catch (e) {
        error = "Couldn't generate narrative: " + e.message;
      } finally {
        loading = false; render();
      }
    });

    const addBtn = document.getElementById("dg-add-batch");
    if (addBtn) addBtn.addEventListener("click", async () => {
      batchLoading = true; error = ""; render();
      try {
        let text = narrative;
        if (!text) text = await callClaude(buildPrompt(facts));
        narrative = text;
        batch.push({ facts: Object.assign({}, facts), evalResult: evaluate(facts), distanceBucket: distanceBucket(facts, evaluate(facts)), narrative: text, id: Date.now() });
      } catch (e) {
        error = "Couldn't add to batch: " + e.message;
      } finally {
        batchLoading = false; render();
      }
    });

    const batch10Btn = document.getElementById("dg-batch10");
    if (batch10Btn) batch10Btn.addEventListener("click", async () => {
      batchLoading = true; error = ""; batchProgress = { done: 0, total: 10 }; render();
      const results = [];
      try {
        for (let i = 0; i < 10; i++) {
          const f = randomizedFacts();
          const ev = evaluate(f);
          const text = await callClaude(buildPrompt(f));
          results.push({ facts: f, evalResult: ev, distanceBucket: distanceBucket(f, ev), narrative: text, id: Date.now() + i });
          batch = batch.concat(results.slice(-1)); // update incrementally so the dashboard reflects gap-awareness live
          batchProgress = { done: i + 1, total: 10 };
          render();
        }
      } catch (e) {
        if (manualMode) {
          error = "Batch (multi-call) generation can't run automatically in this environment \u2014 each of the 10 would need the same copy/paste step. Use \"Generate narrative\" + \"Add to batch\" one at a time instead (still fast), or run the copied prompt pattern in your own script with an API key, outside the browser.";
          manualMode = false;
        } else {
          error = "Batch generation stopped early: " + e.message;
        }
      } finally {
        batchLoading = false; batchProgress = null; render();
      }
    });

    const dlBtn = document.getElementById("dg-download");
    if (dlBtn) dlBtn.addEventListener("click", () => {
      const payload = batch.map(row => ({
        entity: row.facts.entity, sector: row.facts.sector, root_cause: row.facts.rootCause,
        facts: row.facts, classification: row.evalResult.major ? "major" : "not_major",
        classification_reason: row.evalResult.reason,
        criteria_triggered: row.evalResult.criteria.filter(c => c.met).map(c => c.label),
        narrative: row.narrative,
      }));
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url; a.download = "dora_scenarios.json"; a.click();
      URL.revokeObjectURL(url);
    });
  }

  render();
})();
</script>

```

---

## `dora_generator_cli.py`

```python
#!/usr/bin/env python3
"""
DORA Incident Scenario Generator — standalone CLI

Same rules engine and gap-aware coverage sampling as the browser tool, but runs
in a terminal with your own Anthropic API key. No CORS restriction applies here
because this isn't a browser — a plain HTTPS call from a script is fine.

Setup:
    pip install anthropic
    export ANTHROPIC_API_KEY=sk-ant-...

Usage:
    python dora_generator.py --count 50 --output scenarios.json
    python dora_generator.py --count 200 --output scenarios.json   # run again to append more

Each run appends to the output file and re-computes coverage stats from
everything already in it, so gap-aware sampling keeps improving the mix
across multiple runs, not just within one.
"""

import argparse
import json
import os
import random
import sys
import time
from pathlib import Path

try:
    import anthropic
except ImportError:
    print("Missing dependency. Run: pip install anthropic", file=sys.stderr)
    sys.exit(1)

MODEL = "claude-sonnet-5"

SECTORS = [
    "Credit institution (bank)", "Payment institution", "E-money institution",
    "Insurance undertaking", "Investment firm", "Crypto-asset service provider",
]
ROOT_CAUSES = [
    "Internal system/software failure", "Third-party ICT provider outage",
    "Cyberattack (ransomware/intrusion)", "Distributed denial-of-service (DDoS)",
    "Human/process error", "Natural or infrastructure event (power, network)",
]
CYBER_CAUSES = {"Cyberattack (ransomware/intrusion)", "Distributed denial-of-service (DDoS)"}
NARRATIVE_STYLES = ["Complete", "Vague / hedged", "Internally contradictory"]
CRITERION_KEYS = ["clients", "reputational", "duration", "geo", "data", "economic"]
NAME_PREFIX = ["North", "Baltic", "Meridian", "Alder", "Concordia", "Ferro", "Solaris", "Veridian", "Harbor", "Kestrel"]
NAME_SUFFIX = ["Bank", "Payments", "Financial", "Capital", "Trust", "Insurance", "Markets", "Wealth"]

# Target shares — same as the browser tool. Adjust here if your view of a
# realistic/desired mix changes; both tools should be kept in sync manually.
TARGETS = {
    "credit_share": (0.50, 0.65),
    "cyber_share": (0.08, 0.18),
    "distance": {"clearly_major": (0.25, 0.40), "boundary": (0.30, 0.45), "clearly_not_major": (0.25, 0.40)},
    "style": {"Complete": (0.50, 0.65), "Vague / hedged": (0.25, 0.35), "Internally contradictory": (0.05, 0.15)},
}


def random_entity():
    return f"{random.choice(NAME_PREFIX)} {random.choice(NAME_SUFFIX)}"


def initial_facts():
    return {
        "sector": SECTORS[0], "rootCause": ROOT_CAUSES[0], "entity": random_entity(), "narrativeStyle": "Complete",
        "serviceCriticalOrImportant": True, "serviceRequiresAuthorisation": False, "maliciousUnauthorisedAccess": False,
        "pctClientsAffected": 4, "numClientsAffected": 5000, "pctCounterpartsAffected": 0,
        "pctTransactionsCountAffected": 3, "pctTransactionsValueAffected": 3, "relevantClientsAffected": False,
        "mediaReflected": False, "repetitiveComplaints": False, "regulatoryRequirementsAtRisk": False,
        "materialClientLossLikely": False, "durationHours": 3, "downtimeHours": 3, "memberStatesAffected": 1,
        "adverseImpactDataIntegrityEtc": False, "costsLossesEUR": 20000,
    }


def evaluate(f):
    """Article 6/8/9 of RTS 2024/1772, ported directly from the browser tool's rules engine."""
    crit1 = (f["pctClientsAffected"] > 10 or f["numClientsAffected"] > 100000 or
              f["pctCounterpartsAffected"] > 30 or f["pctTransactionsCountAffected"] > 10 or
              f["pctTransactionsValueAffected"] > 10 or f["relevantClientsAffected"])
    crit2 = (f["mediaReflected"] or f["repetitiveComplaints"] or
              f["regulatoryRequirementsAtRisk"] or f["materialClientLossLikely"])
    crit3 = f["durationHours"] > 24 or (f["serviceCriticalOrImportant"] and f["downtimeHours"] > 2)
    crit4 = f["memberStatesAffected"] >= 2
    crit5b = f["maliciousUnauthorisedAccess"]
    crit5 = f["adverseImpactDataIntegrityEtc"] or crit5b
    crit6 = f["costsLossesEUR"] > 100000
    gate = f["serviceCriticalOrImportant"] or f["serviceRequiresAuthorisation"] or f["maliciousUnauthorisedAccess"]
    flags = {"clients": crit1, "reputational": crit2, "duration": crit3, "geo": crit4, "data": crit5, "economic": crit6}
    met_count = sum(flags.values())
    two_or_more = met_count >= 2
    major = gate and (crit5b or two_or_more)

    if not gate:
        reason = "Gate not met (Art. 6): not a critical/important function, authorised service, or malicious access."
    elif crit5b:
        reason = "Art. 8(1)(a): malicious unauthorised access alone is sufficient once the Art. 6 gate is met."
    elif two_or_more:
        reason = f"Art. 8(1)(b): {met_count} of 6 materiality thresholds met (>=2 required)."
    else:
        reason = f"Gate met, but only {met_count} of 6 thresholds met (2 required, no standalone trigger)."

    return {
        "gate": gate, "major": major, "reason": reason, "metCount": met_count,
        "flags": flags, "specialTrigger": crit5b,
    }


def distance_bucket(f, ev):
    if not ev["gate"]:
        return "clearly_not_major"
    if ev["specialTrigger"]:
        return "clearly_major"
    if ev["metCount"] >= 3:
        return "clearly_major"
    ratios = [
        f["pctClientsAffected"] / 10, f["numClientsAffected"] / 100000, f["pctCounterpartsAffected"] / 30,
        f["pctTransactionsCountAffected"] / 10, f["pctTransactionsValueAffected"] / 10,
        f["durationHours"] / 24, (f["downtimeHours"] / 2 if f["serviceCriticalOrImportant"] else 0),
        f["costsLossesEUR"] / 100000,
    ]
    near_miss = any(0.7 <= r < 1.3 for r in ratios)
    if ev["metCount"] == 2:
        return "boundary"
    if ev["metCount"] <= 1 and near_miss:
        return "boundary"
    return "clearly_not_major"


def facts_summary(f):
    lines = [
        f"Entity: {f['entity']}, a {f['sector']} operating in the EU.",
        f"Root cause category (internal — do not name this explicitly in the narrative): {f['rootCause']}.",
        f"Affected service is a critical/important function: {'yes' if f['serviceCriticalOrImportant'] else 'no'}.",
        f"Affected service requires authorisation/supervision: {'yes' if f['serviceRequiresAuthorisation'] else 'no'}.",
        f"Malicious unauthorised access occurred: {'yes' if f['maliciousUnauthorisedAccess'] else 'no'}.",
        f"Clients affected: ~{f['pctClientsAffected']}% of the client base (~{f['numClientsAffected']} clients).",
        f"Financial counterparts affected: ~{f['pctCounterpartsAffected']}%.",
        f"Transactions affected: ~{f['pctTransactionsCountAffected']}% of daily count, ~{f['pctTransactionsValueAffected']}% of daily value.",
        f"A specially-identified 'relevant' client/counterpart affected: {'yes' if f['relevantClientsAffected'] else 'no'}.",
        f"Media coverage occurred or is plausible: {'yes' if f['mediaReflected'] else 'no'}.",
        f"Repetitive customer/counterpart complaints: {'yes' if f['repetitiveComplaints'] else 'no'}.",
        f"Entity may fail to meet regulatory requirements as a result: {'yes' if f['regulatoryRequirementsAtRisk'] else 'no'}.",
        f"Material client/counterpart loss likely: {'yes' if f['materialClientLossLikely'] else 'no'}.",
        f"Total incident duration: ~{f['durationHours']} hours. Service downtime: ~{f['downtimeHours']} hours.",
        f"Member states with a significant impact: {f['memberStatesAffected']}.",
        f"Adverse impact on data availability/authenticity/integrity/confidentiality: {'yes' if f['adverseImpactDataIntegrityEtc'] else 'no'}.",
        f"Estimated direct+indirect costs and losses: approximately EUR {f['costsLossesEUR']:,}.",
    ]
    return "\n".join(lines)


STYLE_INSTRUCTIONS = {
    "Complete": "Most key facts should be present and reasonably clear, though phrase some precisely and others approximately, the way a real analyst would under time pressure.",
    "Vague / hedged": "Deliberately state MOST facts vaguely or approximately (\"somewhere around\", \"a chunk of\", \"we think\", \"still being confirmed\") even though you know the precise figures. Leave at least one fact unstated or only implied.",
    "Internally contradictory": "Include one genuine internal inconsistency: describe the incident early on with a downplaying word (\"briefly\", \"minor\", \"quickly resolved\") while later numbers/timeline indicate something more serious. Do not resolve the contradiction — let it sit in the text.",
}


def build_prompt(f):
    style_note = STYLE_INSTRUCTIONS.get(f["narrativeStyle"], STYLE_INSTRUCTIONS["Complete"])
    return (
        "You are helping build a test dataset for a DORA (EU Digital Operational Resilience Act) "
        "incident-classification training tool. Write a realistic, slightly messy internal incident "
        "narrative — the kind a second-line ICT risk/compliance analyst would jot down for a colleague, "
        "NOT a polished regulatory filing.\n\n"
        "Ground truth facts you must reflect faithfully (framing/precision can vary per the style note, "
        "but must not contradict these underlying numbers):\n"
        f"{facts_summary(f)}\n\n"
        f"Style for this narrative: {style_note}\n\n"
        "Rules:\n"
        "- Do NOT mention DORA, \"major incident\", article numbers, or any classification conclusion.\n"
        "- Do NOT use bullet points or headers — write it as prose.\n"
        "- Vary sentence length and include 1-2 incidental realistic details not in the facts above (that don't contradict them).\n"
        "- Length: 110-180 words.\n"
        "- Output ONLY the narrative text — no preamble, no title, no quotation marks."
    )


def apply_criteria(f, criteria_to_hit, intensity):
    scale = {"high": 1.6, "atLine": 1.15, "nearMiss": 0.85, "low": 0.3}[intensity]
    hit = lambda k: k in criteria_to_hit
    f["pctClientsAffected"] = round(10 * scale, 1) if hit("clients") else round(random.random() * 6, 1)
    f["numClientsAffected"] = round(f["pctClientsAffected"] / 100 * (20000 + random.random() * 300000))
    f["mediaReflected"] = hit("reputational") and random.random() > 0.4
    f["repetitiveComplaints"] = hit("reputational") and random.random() > 0.4
    f["regulatoryRequirementsAtRisk"] = hit("reputational") and random.random() > 0.7
    f["durationHours"] = round((24 * scale if hit("duration") else random.random() * 18), 1)
    f["downtimeHours"] = round((2 * scale + random.random() * 2 if hit("duration") else random.random() * 1.5), 1)
    f["memberStatesAffected"] = (2 + random.randint(0, 2)) if (hit("geo") and intensity == "high") else (2 if hit("geo") else 1)
    f["adverseImpactDataIntegrityEtc"] = hit("data") and random.random() > 0.5
    f["costsLossesEUR"] = round(100000 * scale if hit("economic") else random.random() * 80000)


def coverage_stats(existing):
    total = len(existing)
    sector_counts = {s: 0 for s in SECTORS}
    cause_counts = {c: 0 for c in ROOT_CAUSES}
    dist_counts = {"clearly_major": 0, "boundary": 0, "clearly_not_major": 0}
    style_counts = {s: 0 for s in NARRATIVE_STYLES}
    pair_counts = {}
    for a_i, a in enumerate(CRITERION_KEYS):
        for b in CRITERION_KEYS[a_i + 1:]:
            pair_counts[f"{a}|{b}"] = 0
    for row in existing:
        f, ev = row["facts"], row["_eval"]
        sector_counts[f["sector"]] = sector_counts.get(f["sector"], 0) + 1
        cause_counts[f["rootCause"]] = cause_counts.get(f["rootCause"], 0) + 1
        db = row.get("distanceBucket") or distance_bucket(f, ev)
        dist_counts[db] = dist_counts.get(db, 0) + 1
        style_counts[f.get("narrativeStyle", "Complete")] = style_counts.get(f.get("narrativeStyle", "Complete"), 0) + 1
        met = [k for k, v in ev["flags"].items() if v]
        for i, a in enumerate(met):
            for b in met[i + 1:]:
                key = "|".join(sorted([a, b]))
                if key in pair_counts:
                    pair_counts[key] += 1
    return {"total": total, "sector": sector_counts, "cause": cause_counts, "dist": dist_counts,
            "style": style_counts, "pairs": pair_counts}


def weighted_pick(items, weights):
    return random.choices(items, weights=weights, k=1)[0]


def pick_gap_aware(categories, counts, total, target_ranges, fallback_weights):
    if total < 3:
        return weighted_pick(categories, fallback_weights)
    best, best_gap = None, -float("inf")
    for cat in categories:
        actual = (counts.get(cat, 0) / total) if total else 0
        rng = target_ranges.get(cat) if isinstance(target_ranges, dict) else None
        gap = (rng[0] - actual) if rng else ((1 / len(categories)) - actual)
        if gap > best_gap:
            best_gap, best = gap, cat
    return best


def randomized_facts(stats):
    f = initial_facts()
    f["entity"] = random_entity()
    total = stats["total"]

    non_credit = [s for s in SECTORS if s != "Credit institution (bank)"]
    credit_share = (stats["sector"].get("Credit institution (bank)", 0) / total) if total else 0
    if total >= 3 and credit_share < TARGETS["credit_share"][0]:
        f["sector"] = "Credit institution (bank)"
    elif total >= 3 and credit_share > TARGETS["credit_share"][1]:
        f["sector"] = random.choice(non_credit)
    else:
        f["sector"] = weighted_pick(SECTORS, [1.7 if s == "Credit institution (bank)" else 1 for s in SECTORS])

    cyber_count = sum(stats["cause"].get(c, 0) for c in CYBER_CAUSES)
    cyber_share = (cyber_count / total) if total else 0
    if total >= 3 and cyber_share < TARGETS["cyber_share"][0]:
        f["rootCause"] = random.choice(list(CYBER_CAUSES))
    elif total >= 3 and cyber_share > TARGETS["cyber_share"][1]:
        f["rootCause"] = random.choice([c for c in ROOT_CAUSES if c not in CYBER_CAUSES])
    else:
        f["rootCause"] = weighted_pick(ROOT_CAUSES, [0.6 if c in CYBER_CAUSES else 1 for c in ROOT_CAUSES])

    f["serviceCriticalOrImportant"] = random.random() > 0.2
    f["maliciousUnauthorisedAccess"] = f["rootCause"].startswith("Cyberattack") and random.random() > 0.4
    f["narrativeStyle"] = pick_gap_aware(NARRATIVE_STYLES, stats["style"], total, TARGETS["style"], [0.55, 0.30, 0.15])

    target_bucket = pick_gap_aware(
        ["clearly_major", "boundary", "clearly_not_major"], stats["dist"], total, TARGETS["distance"], [0.33, 0.34, 0.33]
    )
    pool = CRITERION_KEYS[:]
    random.shuffle(pool)
    if target_bucket == "clearly_major":
        apply_criteria(f, pool[:random.randint(2, 4)], "high")
    elif target_bucket == "boundary":
        if random.random() > 0.5:
            apply_criteria(f, pool[:2], "atLine")
        else:
            apply_criteria(f, pool[:1], "nearMiss")
    else:
        apply_criteria(f, [], "low")
    return f


def call_claude(client, prompt, max_retries=5):
    for attempt in range(max_retries):
        try:
            resp = client.messages.create(model=MODEL, max_tokens=1000, messages=[{"role": "user", "content": prompt}])
            text = "".join(b.text for b in resp.content if hasattr(b, "text")).strip()
            if not text:
                raise ValueError("Empty response")
            usage = getattr(resp, "usage", None)
            in_tok = getattr(usage, "input_tokens", 0) if usage else 0
            out_tok = getattr(usage, "output_tokens", 0) if usage else 0
            return text, in_tok, out_tok
        except anthropic.RateLimitError:
            wait = min(60, 2 ** (attempt + 2))
            print(f"    rate limited, waiting {wait}s (attempt {attempt+1}/{max_retries})...", file=sys.stderr)
            time.sleep(wait)
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            wait = 2 ** attempt
            print(f"    retry {attempt+1}/{max_retries} after error ({e}), waiting {wait}s...", file=sys.stderr)
            time.sleep(wait)
    raise RuntimeError("Exceeded max retries")


# Approximate list pricing (USD per million tokens) — update if Anthropic's pricing changes.
PRICE_PER_MTOK = {"claude-sonnet-5": (3.0, 15.0), "claude-haiku-4-5-20251001": (1.0, 5.0), "claude-opus-4-8": (5.0, 25.0)}


def print_coverage_summary(existing):
    stats = coverage_stats(existing)
    total = stats["total"]
    if total == 0:
        print("No scenarios yet.")
        return
    print(f"\n=== Coverage summary (n={total}) ===")
    print("Sector:")
    for s in SECTORS:
        print(f"  {s:38s} {stats['sector'].get(s,0):4d}  ({100*stats['sector'].get(s,0)/total:.0f}%)")
    print("Root cause:")
    for c in ROOT_CAUSES:
        print(f"  {c:38s} {stats['cause'].get(c,0):4d}  ({100*stats['cause'].get(c,0)/total:.0f}%)")
    print("Threshold distance:")
    for b in ["clearly_major", "boundary", "clearly_not_major"]:
        print(f"  {b:38s} {stats['dist'].get(b,0):4d}  ({100*stats['dist'].get(b,0)/total:.0f}%)")
    print("Narrative style:")
    for st in NARRATIVE_STYLES:
        print(f"  {st:38s} {stats['style'].get(st,0):4d}  ({100*stats['style'].get(st,0)/total:.0f}%)")
    uncovered = [k for k, v in stats["pairs"].items() if v == 0]
    if uncovered:
        print(f"Criterion pairs never co-occurring: {', '.join(k.replace('|',' + ') for k in uncovered)}")


def main():
    ap = argparse.ArgumentParser(description="Generate DORA incident scenarios with gap-aware coverage sampling.")
    ap.add_argument("--count", type=int, default=20, help="Number of NEW scenarios to generate this run")
    ap.add_argument("--output", type=str, default="dora_scenarios.json", help="Output JSON file (appended to if it exists)")
    ap.add_argument("--api-key", type=str, default=None, help="Anthropic API key (defaults to ANTHROPIC_API_KEY env var)")
    ap.add_argument("--delay", type=float, default=0.3, help="Seconds to pause between calls (gentler on rate limits; increase if you hit 429s)")
    args = ap.parse_args()

    api_key = args.api_key or os.environ.get("ANTHROPIC_API_KEY")
    if args.count > 0 and not api_key:
        print("No API key found. Set ANTHROPIC_API_KEY or pass --api-key.", file=sys.stderr)
        sys.exit(1)
    client = anthropic.Anthropic(api_key=api_key) if args.count > 0 else None

    out_path = Path(args.output)
    existing = []
    if out_path.exists():
        with open(out_path) as fh:
            raw = json.load(fh)
        for row in raw:
            ev = evaluate(row["facts"])
            existing.append({"facts": row["facts"], "_eval": ev, "distanceBucket": row.get("classification_bucket"),
                              "narrative": row.get("narrative")})
        print(f"Loaded {len(existing)} existing scenarios from {out_path}")

    print(f"Generating {args.count} new scenarios (model: {MODEL})...")
    total_in_tok, total_out_tok = 0, 0
    for i in range(args.count):
        stats = coverage_stats(existing)
        f = randomized_facts(stats)
        ev = evaluate(f)
        db = distance_bucket(f, ev)
        prompt = build_prompt(f)
        try:
            narrative, in_tok, out_tok = call_claude(client, prompt)
            total_in_tok += in_tok
            total_out_tok += out_tok
        except Exception as e:
            print(f"  [{i+1}/{args.count}] FAILED: {e}", file=sys.stderr)
            continue
        existing.append({"facts": f, "_eval": ev, "distanceBucket": db, "narrative": narrative})
        label = "MAJOR" if ev["major"] else "not major"
        price_in, price_out = PRICE_PER_MTOK.get(MODEL, (3.0, 15.0))
        running_cost = (total_in_tok/1e6)*price_in + (total_out_tok/1e6)*price_out
        print(f"  [{i+1}/{args.count}] {f['sector']:32s} {f['rootCause'][:28]:28s} -> {label:9s} ({db})  ~${running_cost:.3f} so far")

        # Save incrementally so an interrupted run doesn't lose progress.
        serializable = [
            {
                "entity": r["facts"]["entity"], "sector": r["facts"]["sector"], "root_cause": r["facts"]["rootCause"],
                "narrative_style": r["facts"].get("narrativeStyle", "Complete"),
                "facts": r["facts"], "classification": "major" if r["_eval"]["major"] else "not_major",
                "classification_reason": r["_eval"]["reason"], "classification_bucket": r["distanceBucket"],
                "criteria_triggered": [k for k, v in r["_eval"]["flags"].items() if v],
                "narrative": r["narrative"],
            }
            for r in existing
        ]
        with open(out_path, "w") as fh:
            json.dump(serializable, fh, indent=2)

        if args.delay > 0 and i < args.count - 1:
            time.sleep(args.delay)

    print_coverage_summary(existing)
    price_in, price_out = PRICE_PER_MTOK.get(MODEL, (3.0, 15.0))
    final_cost = (total_in_tok/1e6)*price_in + (total_out_tok/1e6)*price_out
    print(f"\nThis run used ~{total_in_tok:,} input + {total_out_tok:,} output tokens \u2248 ${final_cost:.3f}")
    print(f"Saved {len(existing)} total scenarios to {out_path}")


if __name__ == "__main__":
    main()

```
