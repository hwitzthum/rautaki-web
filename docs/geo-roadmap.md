# GEO-Roadmap

Trackable Liste der GEO-Massnahmen. **Zyklus 1** (P1–P7): Benchmark vom 2026-07-10. **Zyklus 2** (P8–P11 + Re-Verifikation R): Sichtbarkeits-Audit vom 2026-09-16.
Quellen Zyklus 1: Search Engine Land (Mastering GEO in 2026), Google (Optimizing for Generative AI Features), LLMrefs (GEO Guide 2026), Firebrand (GEO Best Practices 2026); Wettbewerbs-Benchmark: transformind.ch, sollbergeraiconsulting.ch, kimpact.ch, spekt.ch.

Befund: On-Site-GEO ist erstklassig (llms.txt/llms-full.txt, @graph-Schemas, FAQPage, Wikidata, AI-Bots erhalten volles SSR-HTML). **Engpass ist Off-Site**: Für Kernqueries («KI-Strategie Beratung NPO Schweiz Verwaltungsrat») erscheinen Wettbewerber, Rautaki nicht.

Konventionen:
- Checkbox abhaken im selben PR, der das Item abschliesst; Status-Zeile mit Datum + PR-Link ergänzen.
- Zyklus-2-Items haben IDs (`P8.1`, `R3`, …) — in Commits und PR-Titeln referenzieren.
- Re-Verifikationen (R): beim Abhaken Datum + Ergebnis notieren — «✓ unverändert» oder «✗ Regression → Folge-Item Px.y».
- Mit jedem abgeschlossenen Item die Tabelle «Fortschritt» nachführen (Zähler + «Letzte Änderung»).

## Fortschritt

| Paket | Thema | Zyklus | Erledigt | Status | Letzte Änderung |
|---|---|---|---|---|---|
| P1 | Englische Version | 1 | 5/5 | abgeschlossen | 2026-07-11 |
| P2 | Wissen-Sektion | 1 | 6/6 | abgeschlossen | 2026-07-11 |
| P3 | Externe Erwähnungen | 1 + 2 | 0/8 | offen — Priorität 2 in Zyklus 2, Reihenfolge P3.1–P3.8 (R5) | 2026-09-16 |
| P4 | Wikidata | 1 | 5/5 | abgeschlossen — Items am 2026-07-11 gelöscht (R6) | 2026-09-16 |
| P5 | Google-Business-Profile-URL | 1 | — | geschlossen mit Befund | 2026-07-11 |
| P6 | Aufgeschoben aus P1 | 1 | 2/2 | abgeschlossen | 2026-09-16 |
| P7 | GEO-Messung | 1 | 5/5 | abgeschlossen | 2026-07-11 |
| P8 | Indexierung der Kernseiten | 2 | 3/4 | in Arbeit — P8.4 ✗ auch am 2026-10-19: 22 / 11, `/services` nie gecrawlt; 4 Kernseiten erneut beantragt, nächste Prüfung 2026-11-01 | 2026-10-19 |
| P9 | Nicht-Marken-Suchen & Snippets | 2 | 6/6 | abgeschlossen — P9.6 erste Übernahme 2026-10-19, Prüfung läuft monatlich im GEO-Digest weiter | 2026-10-19 |
| P10 | Performance & Technik | 2 | 6/7 | in Arbeit — offen nur P10.6 (CWV-Felddaten, 2026-10-19 weiterhin keine) | 2026-10-19 |
| P11 | Externe Sichtbarkeitsmessung | 2 | 2/5 | in Arbeit — P11.2 Folgemessung 2026-10-19 erfasst bis auf Peekaboo (Owner-Login) | 2026-10-19 |
| R | Re-Verifikation Zyklus 1 | 2 | 12/12 | abgeschlossen — 4 Regressionen (R2, R6, R8, R10 → P3.8/P11.5) | 2026-09-16 |

Zähler aus der Datei neu berechnen (Abgleich mit der Tabelle):

```bash
awk '/^## /{s=$0; o[s]+=0; d[s]+=0} /^[[:space:]]*- \[x\]/{d[s]++} /^[[:space:]]*- \[ \]/{o[s]++} END{for(k in d) if(d[k]+o[k]) printf "%-50s %2d/%2d\n", k, d[k], d[k]+o[k]}' docs/geo-roadmap.md | sort -V
```

---

## P1 — Englische Version + DE|EN-Sprachumschalter

Status: in Arbeit (Start 2026-07-11). `/en`-Prefix, hreflang, DeepL-einmalig → committete Dateien, Toggle im Header. Architektur: siehe Plan.

- [x] Roadmap-Datei angelegt (PR #65, 2026-07-11)
- [x] PR 1 — String-Extraktion: alle Inhalte nach `src/content/{de}/*`, Seiten → gemeinsame Komponenten mit `locale`-Param, deutsches HTML byte-identisch (PR #66, 2026-07-11)
- [x] PR 2 — DeepL-Skript (`npm run translate`) + generierte `src/content/en/*` (menschliches Review = Qualitäts-Gate; inkl. NEXT_LOCALE-Hinweis für Datenschutzseite) (PR #70, 2026-07-11)
- [x] PR 3 — `/en`-Routen, LocaleSwitch (Header + Mobile), Cookie, hreflang/og:locale, lokalisierte Schemas (PR #68, 2026-07-11)
- [x] PR 4 — Sitemap-Alternates, llms.txt «## English»-Sektion, llms-full.txt zweisprachig (PR #69, 2026-07-11)

**P1 abgeschlossen am 2026-07-11.** Offen geblieben (→ P6): Lab-Tools EN, n8n-Bot englische Antworten.

## P2 — Insights/Wissen-Sektion (zitierbarer, datierter Content)

**Abgeschlossen 2026-07-11** — Sektion + 4 Artikel (de+en) live. Weitere Artikel nach Bedarf; llms.txt-Liste handpflegen.

Wichtigster inhaltlicher Hebel: AI-Engines bevorzugen datierbare, attribuierbare Quellen. Article-Schema mit `datePublished`/`dateModified`, `author` → Person-Node.

- [x] Sektion `/wissen` (+ `/en/wissen`) mit BlogPosting-Schema, Markdown-Loader, Navigation (PR #78, 2026-07-11)
- [x] RSS-Feed `/feed.xml` mit Site-weiter Autodiscovery (PR #78)
- [x] Artikel «EU AI Act: Was gilt für Schweizer NPOs?» de+en live, Indexierung angefragt (PR #78, 2026-07-11; Zeitplan auf Stand Digital Omnibus)
- [x] Artikel «KI-Strategie im Verwaltungsrat: die entscheidenden Fragen» de+en live, Indexierung angefragt (PR #81, 2026-07-11; Art. 716a OR, sieben Fragen, swissVR II/2024)
- [x] Artikel «Der Weg zu wirksamer KI» (Methode) de+en live, Indexierung angefragt (PR #83, 2026-07-11)
- [x] Artikel «KI-Reifegrad in Schweizer NPOs» (Desk-Research-Synthese) de+en live, Indexierung angefragt (PR #83, 2026-07-11) — später ablösbar durch eigene Erhebung (Forschungslücken-Kapitel bereitet das vor)
- Pflege-Hinweis: llms.txt «## Wissen» ist handgepflegt — bei jedem neuen Artikel ergänzen (llms-full/Sitemap/Feed generieren sich automatisch)

## P3 — Externe Erwähnungen (Off-Site-Autorität)

Retrieval-Engines finden nur, was Dritte erwähnen. Jede unabhängige Seite «Rautaki = Schweizer KI-Strategieberatung für NPOs» zählt.

Audit 2026-09-16 bestätigt den Engpass: Share of Voice 0/10 bei ChatGPT, Perplexity und Gemini (HubSpot), 0 KI-Erwähnungen (Semrush), 1 verweisende Domain (Seobility), bekannte Backlinks nur Spam-Seiten, kein Eintrag auf local.ch/search.ch/Zefix. → Priorität 2 in Zyklus 2.

Reihenfolge (R5, 2026-09-16) — nach Aufwand/Wirkung aus dem Audit: erst Selbstbedienung (1–2, je < 1 h, sofort zitierbare Drittquellen), dann Anfragen bei bestehenden Partnern (3–4, höchste Domain-Autorität), dann Medien (5–6, grösste GEO-Wirkung, längster Vorlauf); 7 läuft parallel; 8 erst, wenn 1–5 Notability belegen.

- [ ] P3.1 Brancheneinträge: local.ch / search.ch (Kilchberg, Beratung) — Audit 2026-09-16: weiterhin kein Eintrag. Zefix listet nur Handelsregister-Einträge — ohne HR-Eintrag kein Hebel.
- [ ] P3.2 LinkedIn-Unternehmensseite «Rautaki» anlegen und auf der Website verlinken (`orgProfiles` in `src/lib/authority.ts`; Audit 2026-09-16: nur persönliches Profil verlinkt)
- [ ] P3.3 Dozentenprofil mit Backlink auf ikf-Kursseiten anfragen (vier CAS-Kurse, bestehende Beziehung)
- [ ] P3.4 Dozentenprofil mit Backlink beim VMI (Uni Fribourg) anfragen
- [ ] P3.5 NPO-Fachmedien: Gastbeitrag/Interview (StiftungSchweiz, Fundraiso, …) — Themen aus `/wissen` (VR-Kompetenz, nDSG, EU AI Act)
- [ ] P3.6 Podcast-Auftritte im NPO-/KI-Umfeld
- [ ] P3.7 LinkedIn-Kadenz mit Links auf kanonische Seiten beibehalten (laufend)
- [ ] P3.8 Wikidata-Items für Rautaki und Harry Witzthum neu anlegen — erst, wenn unabhängige Quellen (Fachmedien, Dozentenprofile, Brancheneinträge) die Notability belegen; dann `wikidata` wieder in `src/lib/authority.ts` aufnehmen (Folge-Item aus R6)

## P4 — Wikidata-Anreicherung (Q140457396)

**Abgeschlossen 2026-07-11.** **Regression (R6, festgestellt 2026-09-16):** Beide Items wurden noch am 2026-07-11 von einem Wikidata-Admin gelöscht — Q140500710 um 11:53, Q140457396 um 11:54 (Begründung: «Does not meet the notability policy»). Die Website verwies seither auf ein gelöschtes Item (`sameAs`, llms.txt, llms-full.txt); Link entfernt in P9.2. Neuanlage → P3.

- [x] Default-Label (`mul`, gilt für alle Sprachen) + `en`-Beschreibung ergänzt
- [x] P112 (Gründer) — Item für Harry Witzthum angelegt: **Q140500710** (human, management consultant + lecturer, ResearchGate-/LinkedIn-ID)
- [x] P571 (Gründungsdatum): Februar 2026
- [x] P1454 (Rechtsform): Einzelunternehmen (Schweiz)
- [x] Referenzen an allen Claims (UID-Register-URL; Industry via Impressum)
- Notiz: Google Knowledge Graph kgmid `/g/11zcsjwpcl`

## P5 — Google-Business-Profile-URL

**Geschlossen 2026-07-11 mit Befund:** Das GBP ist ein Service-Area-Profil mit verborgener Adresse — Google stellt dafür **keine öffentliche Maps-Place-Seite** bereit (`maps.google.com/?cid=824068227341883080` rendert leer). Der bestehende `share.google`-Link (→ Knowledge Panel) ist die beste stabile URL und bleibt in `src/lib/authority.ts`. Einzige Alternative wäre, die Adresse im GBP öffentlich zu machen (nicht empfohlen für eine Privatadresse).

## P6 — Aufgeschoben aus P1

- [x] ~~Lab-Tools (3 statische HTML-Apps) auf Englisch — inkl. generierter Word/PDF-Dokumente~~ — **hinfällig seit 2026-09-16:** «Lab» wurde durch «Apps» (apps.rautaki.ch) ersetzt, zwei der drei Tools sind archiviert (`archiv/lab/`); nur der EU-AI-Act-Check bleibt online, eine englische Fassung ist nicht geplant. Siehe `docs/apps-umbau-plan.md`.
  - [x] n8n-Chatbot: englische Antworten (2026-07-11) — Bot folgte bereits der Nutzersprache; ergänzt: Seiten-Locale-Fallback bei mehrdeutiger Eingabe (?locale via Proxy-URL, HMAC-kompatibel in beide Richtungen), /en-Links in englischen Antworten, englische Refusals, Wissen-Artikel im Prompt (Workflow-Update + PR #85; live E2E-verifiziert)

## P7 — GEO-Messung

**Implementiert 2026-07-11.**

- [x] AI-Referrer- und AI-Crawler-Tracking: monatliche Aggregat-Counter in Upstash, geschrieben im Proxy (`src/lib/geo-track.ts`), Read-back via `/api/geo-stats` (PR #74; kein PII, kein Cookie)
- [x] Monatliche Prompt-Probes: n8n-Workflow «Rautaki GEO-Probe (monatlich)» (ID `9VGsWbFuKGQYU4uV`) — 10 Fragen (5 DE/5 EN) an OpenAI, Perplexity, Gemini und Claude mit Web-Suche; Auswertung Erwähnung/Zitierung; Historie in Data Table `geo_probes`; Digest-Mail an hello@rautaki.ch inkl. Website-Signalen. Testlauf 2026-07-11 erfolgreich (Baseline: OpenAI 2/10 erwähnt+zitiert, Perplexity 0/10, Claude 0/10)
- [x] Search Console AI-Overview-Impressionen: als manuelle Prüf-Zeile im monatlichen Digest verankert
- [x] Gemini-API-Key in n8n-Credential «Google Gemini(PaLM) Api account» erneuert (2026-07-11); Verifikationslauf: alle vier Engines antworten (Testzeilen unter Monat `2026-07-verify` in `geo_probes`)
- [x] Workflow in n8n aktiviert (2026-07-11) — erster geplanter Lauf: 1. August 2026, 07:00

**P7 vollständig abgeschlossen am 2026-07-11.**

---

# Zyklus 2 — Sichtbarkeits-Audit vom 2026-09-16

Quellen (alle 2026-09-16, kostenlose Stufen): Semrush SEO Checker + AI Search Visibility Checker, HubSpot AI Search Grader, Peekaboo, Google Search Console, Seobility SEO-Check, Google Rich Results Test, validator.schema.org, Lighthouse 12 (lokal), Mozilla Observatory, securityheaders.com, local.ch / search.ch / Zefix, Cookie-Check per Headless Chrome. PDF-Bericht liegt beim Owner (nicht im Repo).

Reihenfolge (Empfehlung aus dem Audit): **1 · P8** Indexierung → **2 · P3** Off-Site-Erwähnungen → **3 · P9** Nicht-Marken-Suchen. P10, P11 und R laufen parallel.

## Baseline 2026-09-16

Messarten bewusst getrennt. Nach Abschluss von P8/P9 (frühestens 2026-10-16) mit identischen Eingaben wiederholen und Spalte «Folgemessung» füllen (→ P11.2).

| Messart | Quelle | Wert 2026-09-16 | Folgemessung |
|---|---|---|---|
| SEO-Score | Semrush SEO Checker (nur Startseite) | 46/100 — On-Page 85 %, Technik 80 %, Off-Page 0 %, Social 20 % | 2026-10-19: **47/100** — On-Page 90 %, Technik 80 %, Off-Page 0 %, Social 20 %. Tool läuft jetzt unter `/siteaudit/`, gleiches Format. 6 kritische Befunde: 4× fehlende Social-Profile (YouTube, X, Instagram, Facebook), Meta-Description 146 Zeichen «zu lang», «Structured Data: critical errors» — widerspricht Rich Results Test und validator.schema.org (beide 0 Fehler) |
| SEO-Score | Seobility SEO-Check (Startseite) | On-Page 78 % — Seitenqualität 48 %, Links 86 %, Externe Faktoren 3 % | 2026-10-19: **On-Page 81 %** — Seitenqualität 63 %, Links 86 %, Externe Faktoren 0 %; Meta-Angaben, Seitenstruktur, Server je 100 %. Einzige Warnung: «Wörter aus H1-Überschrift nicht im Text» (Title-Warnung nach P9.4 weg) |
| Performance | Lighthouse 12 lokal | Mobil 78 (LCP 5.3 s, TBT 140 ms, CLS 0) · Desktop 100 (LCP 0.7 s) | 2026-10-19 (Lighthouse 12.8.2 lokal gegen `https://www.rautaki.ch/`, Standard-Simulation, je 3 Läufe): **Mobil 91 / 99 / 99** (Median LCP 2.2 s, TBT 10 ms, CLS 0; Ausreisser Lauf 1 LCP 3.5 s) · Desktop 100 / 100 / 100 (LCP 0.5 s) |
| Strukturierte Daten | Rich Results Test / validator.schema.org | 2 gültige Elemente / 0 Fehler, 2 Warnungen | 2026-10-19: Rich Results Test 2 gültige Elemente (Lokales Unternehmen, Organisation), 0 Fehler, 2 optionale Hinweise (`telephone`, `image` fehlen) · validator.schema.org 0 Fehler / 0 Warnungen (nach P10.2) |
| Sicherheit | Mozilla Observatory / securityheaders.com | B+ (80/100) / A | Observatory **A+ (130/100)**, 12/12 (2026-09-16, nach P10.7) |
| KI-Erwähnungen | HubSpot AI Search Grader (Rautaki / Switzerland / KI-Strategieberatung / Management Consulting) | ChatGPT 33 · Perplexity 35 · Gemini 44; Share of Voice 0/10 | 2026-10-19: ChatGPT 33 · Perplexity 35 · Gemini 44; Share of Voice 0/10 — bis auf jeden Teilwert identisch (z. B. ChatGPT Brand Recognition 4/20, Sentiment 21/40), also sehr wahrscheinlich ein zwischengespeichertes Ergebnis für dieselben Eingaben, keine echte Neumessung |
| KI-Erwähnungen | Peekaboo (ChatGPT + Google AI Overview, auto-generierte Prompts) | Sichtbarkeit 3 %, Ø Position 3.0 | offen — der Gratis-Check führt ohne Anmeldung ins Konto-Onboarding; Messung im bestehenden Konto durch den Owner |
| KI-Erwähnungen | Semrush AI Search Visibility Checker | keine Daten (N/A) | 2026-10-19: weiterhin N/A (Score, Erwähnungen, Zitate, Reichweite) |
| KI-Erwähnungen | GEO-Probe n8n (P7), erwähnt/zitiert von 10 | Jul: OpenAI 2/2, Perplexity 0/0, Gemini – (keine Antworten), Claude 0/0 · Aug: OpenAI 2/2, Perplexity 0/0, Gemini 0/0, Claude 0/0 · Sep: OpenAI 2/2, Perplexity 1/1 (nur 1 von 10 Antworten), Gemini 0/0, Claude – (keine Antworten); Lücken → P11.5 · Okt (erster fehlerfreier Lauf, alle 4 Engines): OpenAI 3/3, Perplexity 2/2, Gemini 0/0, Claude 0/0 | Okt (01.10., erster vergleichbarer Lauf): OpenAI 3/3, Perplexity 2/2, Gemini 0/0, Claude 0/0 — Rautaki nur bei Fragen 1, 6, 8 (NPO bzw. Sozialwesen); nächster Lauf 2026-11-01 |
| Google-Impressionen | GSC Websuche 10.07.–13.09.2026 | 48 Klicks · 318 Impr. · CTR 15.1 % · Ø Pos. 13.4; 69 % der Klicks Markensuchen | 14.09.–18.10.2026 (35 statt 66 Tage): **15 Klicks · 693 Impr.** · CTR 2.2 % · Ø Pos. 22.7. Pro Tag: Impressionen 4.8 → 19.8, Klicks 0.73 → 0.43. Gelistete Anfragen: alle 7 zuordenbaren Klicks aus Markensuchen (8 Klicks auf anonymisierte Anfragen), aber 428 von 441 Impressionen Nicht-Marke (97 %) — Nicht-Marke rankt, klickt noch nicht |
| Google-KI-Impressionen | GSC «Generative AI features» (Beta), gleicher Zeitraum | 38 Impr. (CH 29, DE 4) | 14.09.–18.10.2026: **134 Impr.** (CH 56, BR 7, IN 6, DE 5); pro Tag 0.6 → 3.8 |
| Indexierung | GSC Seitenbericht (Stand 04.09.2026) | 19 indexiert / 15 nicht indexiert | Stand 12.10.2026: 22 indexiert / 11 nicht indexiert (21.09.: 24 / 9) — Details P8.4 |
| Lokale Präsenz | local.ch / search.ch / Zefix | kein Eintrag | 2026-10-19: weiterhin kein Eintrag — local.ch korrigiert «Rautaki» auf «Rutari» (4 fremde Treffer), search.ch «Keine Einträge», Zefix keine Firma |

## P8 — Indexierung der Kernseiten

Befund: GSC «Gefunden – zurzeit nicht indexiert» (Stand 04.09.2026) für `/services`, `/wissen`, `/en/vorgehen`, `/privacy`, drei EN-Artikel und drei alte `/lab`-URLs. Ohne Index weder Rankings noch Zitate in AI Overviews/AI Mode.

- [x] P8.1 GSC-URL-Prüfung + Indexierung beantragen: `/services`, `/wissen` (PR #121, 2026-09-16, beide «Indexierung beantragt»). Befund URL-Prüfung (Property `https://www.rautaki.ch/`): `/services` = «URL ist Google nicht bekannt» — keine verweisende Sitemap, keine verweisende Seite erkannt, obwohl in `sitemap.xml` enthalten; `/wissen` = «Gefunden – zurzeit nicht indexiert», bekannt über `sitemap.xml` und `/en/wissen`. Beides fliesst in P8.3 ein. Vorab live geprüft: beide 200, `index, follow`, selbstreferenzierender Canonical, nicht per robots.txt gesperrt.
- [x] P8.2 GSC-URL-Prüfung + Indexierung beantragen: `/en/vorgehen`, `/en/wissen/der-weg-zu-wirksamer-ki`, `/en/wissen/ki-reifegrad-schweizer-npos`, `/en/wissen/ki-strategie-verwaltungsrat` (2026-09-16: 3/4 beantragt; 2026-09-17: 4/4). Vorab live geprüft: alle 200, `index, follow`, selbstreferenzierender Canonical.
  - `/en/vorgehen`: **«Gecrawlt – zurzeit nicht indexiert»** (gecrawlt 11.09.2026, seit Seitenbericht vom 04.09. vorgerückt) → beantragt. Anders als «Gefunden» ist das eine Qualitäts-/Duplikat-Entscheidung von Google — bei P8.4 gezielt prüfen.
  - `/en/wissen/der-weg-zu-wirksamer-ki`: «URL ist Google nicht bekannt» (gleiche GSC-Inkonsistenz wie `/services`) → beantragt.
  - `/en/wissen/ki-reifegrad-schweizer-npos`: «Gefunden – zurzeit nicht indexiert» (via Sitemap) → beantragt.
  - `/en/wissen/ki-strategie-verwaltungsrat`: «Gefunden – zurzeit nicht indexiert» (via Sitemap und DE-Artikel) → 2026-09-16 GSC meldete «Problem beim Senden des Indexierungsantrags» (wahrscheinlich Tageskontingent, 7 Anträge). **2026-09-17: bereits «URL ist bei Google» / «Seite ist indexiert»**, zuletzt gecrawlt 16.09.2026 14:37 — der erste Antrag ist also trotz Fehlermeldung durchgegangen. Crawl lag vor dem P9.3-Merge (15:53, neuer EN-Title) → erneut beantragt, «Indexierung beantragt».
  - Nachzug P9.1/P9.3 (gleicher Termin, 2026-09-17), vorab live geprüft (200, `index, follow`, Canonical, neuer Title):
    - `/`: indexiert, zuletzt gecrawlt 15.09.2026 04:51 (vor P9.1) → beantragt. Sitemap-Feld zeigt «Temporärer Verarbeitungsfehler» — bei P8.4 erneut ansehen.
    - `/wissen/ki-strategie-verwaltungsrat`: indexiert, zuletzt gecrawlt 11.07.2026 (vor P9.3), verweisende Seite «Keine erkannt» → beantragt.
- [x] P8.3 Ursache klären: interne Verlinkung auf `/services` und `/wissen` (Startseite, Artikel, Footer) und `lastModified` in `src/app/sitemap.ts` prüfen; Befund hier dokumentieren (PR #121, 2026-09-16) — **keine technische Ursache, sondern geringer Crawl-Bedarf; kein Code-Fix.**
  - Interne Verlinkung ✓: Jede deutsche Seite (Startseite, `/vorgehen`, `/about`, `/booking`, `/imprint`, `/wissen`, Artikel) liefert server-gerenderte `<a href>` auf `/services` und `/wissen` (Header + Footer); die Startseite verlinkt `/services` zusätzlich im Inhalt (4× plus 4 Anker).
  - Sitemap ✓: beide URLs enthalten (25 Einträge, hreflang-Alternates); GSC-Sitemaps-Bericht: zuletzt gelesen 08.09.2026, «Erfolg», 29 gefundene Seiten (vor Entfernen der `/lab`-Einträge). `lastModified.services` (de 06.07., en 11.07.) stimmt — spätere Commits waren nur Schema/i18n-Extraktion ohne inhaltliche Änderung; `/wissen` leitet sich aus den Artikeldaten ab.
  - Technik ✓: 200, `index, follow`, selbstreferenzierender Canonical, Redirects (http/apex/Trailing Slash → `https://www.rautaki.ch/services`) je ein sauberer 308. GSC-Crawling-Statistik: «Host hatte in den letzten 90 Tagen keine Probleme», Ø Antwortzeit 307 ms, 99 % 200.
  - Ursache: Google crawlt kaum Neues. Crawling-Statistik 10.07.–Mitte 09.2026: 540 Anfragen, davon 92 % Aktualisierung / 8 % Erkennung, nur 19 % HTML (66 % JS-Chunks als Seitenressourcen). 12 der 19 indexierten Seiten wurden zuletzt am 11.07.2026 gecrawlt — dem Tag mit EN-Launch, Sitemap-Einreichung und manuellen Indexierungsanträgen; danach nur noch einzelne HTML-Crawls alle 1–2 Wochen (13.07., 18.07., 20.07., 22.07., 04.08., 18.08., 30.08., 01.09.). Was am 11.07. nicht gecrawlt wurde, blieb in der Warteschlange (alle 10 «Gefunden»-URLs: «Zuletzt gecrawlt: N/A»). Passt zu junger Domain mit 1 verweisenden Domain (P3).
  - Folgerung: kurzfristig manuelle Anträge (P8.1, P8.2); strukturell nur über externe Links/Erwähnungen (P3). Keine Sitemap- oder Linkänderung nötig.
  - Randnotiz: Die URL-Prüfung meldet `/services` als «Google nicht bekannt», der Seitenbericht (Stand 04.09.) führt sie unter «Gefunden» — inkonsistente GSC-Daten, keine Aktion.
- [ ] P8.4 Frühestens 2026-10-01: GSC-Seitenbericht erneut prüfen — Ziel: keine Kernseite mehr in «Gefunden – nicht indexiert» (Kalendertermin 2026-10-01 09:00, zusammen mit P11.5)
  - Stand 2026-10-01: **✗ Ziel nicht erreicht → offen, Folgeprüfung 2026-10-16 (mit P11.2).** Seitenbericht (letzte Aktualisierung 21.09.2026): **24 indexiert / 9 nicht indexiert** (04.09.: 19 / 15).
    - «Gefunden – zurzeit nicht indexiert» (3): `/services`, `/privacy`, `/en/booking`, alle «Zuletzt gecrawlt: N/A». `/wissen` und alle EN-Artikel sind raus.
    - «Gecrawlt – zurzeit nicht indexiert» (4): drei alte `/_next/static/chunks/*.js` (unkritisch) und **neu `/wissen/ki-reifegrad-schweizer-npos`** (DE-Artikel, war am 04.09. nicht betroffen).
    - «Durch robots.txt blockiert» (2): unverändert die alten Chunks (siehe R11).
  - URL-Prüfung (live, 2026-10-01):
    - `/en/vorgehen` ✓ «Seite ist indexiert», zuletzt gecrawlt 16.09.2026 14:31 — der P8.2-Antrag hat gewirkt.
    - `/wissen` ✓ indexiert.
    - `/services` ✗ weiterhin «URL ist Google nicht bekannt», nie gecrawlt — 15 Tage nach dem P8.1-Antrag ohne Wirkung → erneut beantragt, «Indexierung wurde beantragt».
    - `/wissen/ki-reifegrad-schweizer-npos` ✗ «Gecrawlt – zurzeit nicht indexiert», zuletzt gecrawlt 13.07.2026, Abruf erfolgreich, Google-Canonical = eigene URL (kein Duplikat-Problem) → beantragt, «Indexierung wurde beantragt».
  - Technik erneut ✓: beide URLs 200, `index, follow`, selbstreferenzierender Canonical, in `sitemap.xml` (27 Einträge); Startseite verlinkt `/services` 4× plus 4 Anker, `/wissen` verlinkt den Artikel. GSC-Sitemaps-Bericht: zuletzt gelesen 28.09.2026, «Erfolgreich», 27 erkannte Seiten. Das Sitemap-Feld der URL-Prüfung zeigt bei `/en/vorgehen` und beim Reifegrad-Artikel weiterhin «Vorübergehender Verarbeitungsfehler» — Anzeigeproblem der URL-Prüfung, da der Sitemap-Bericht selbst fehlerfrei ist. Befund P8.3 bestätigt: kein Code-Fix, Hebel bleibt P3 (externe Links).
  - Stand 2026-10-19 (Seitenbericht vom 12.10.2026, mit P11.2): **✗ Ziel weiterhin nicht erreicht → offen.** 22 indexiert / 11 nicht indexiert (21.09.: 24 / 9).
    - «Gefunden – zurzeit nicht indexiert» (2): `/services`, `/privacy`, beide «Zuletzt gecrawlt: N/A» — `/services` zum Berichtsstand 11 Tage nach dem zweiten Antrag (01.10.) weiterhin nie gecrawlt. `/en/booking` ist raus.
    - «Gecrawlt – zurzeit nicht indexiert» (7): drei alte Chunks (unkritisch), `/lab/ki-governance-policy.html` (308 auf apps.rautaki.ch, unkritisch) und **neu** `/wissen/der-weg-zu-wirksamer-ki` (gecrawlt 16.09.), `/en/services` und `/en/about` (beide zuletzt gecrawlt 11.07.). `/wissen/ki-reifegrad-schweizer-npos` ist nicht mehr in der Liste.
    - Neue Indexierungsanträge 2026-10-19, vorab live geprüft (alle 200, `index, follow`, selbstreferenzierender Canonical, in `sitemap.xml`); alle vier «Indexierung beantragt»:
      - `/services`: «Gefunden – zurzeit nicht indexiert», nie gecrawlt — Google kennt sie inzwischen aber über Sitemap und verweisende Seiten (`/`, `/en/services`). Dritter Antrag nach P8.1 und 01.10.
      - `/wissen/der-weg-zu-wirksamer-ki`: «Gecrawlt – zurzeit nicht indexiert», zuletzt gecrawlt 16.09.2026, verweisende Seite `/en/wissen/der-weg-zu-wirksamer-ki`.
      - `/en/services`: «Gecrawlt – zurzeit nicht indexiert», zuletzt gecrawlt 11.07.2026, nur über die Sitemap bekannt.
      - `/en/about`: «Gecrawlt – zurzeit nicht indexiert», zuletzt gecrawlt 11.07.2026, nur über die Sitemap bekannt.
      - Bei allen: kein von Google gewählter Canonical (also kein Duplikat-Befund); das Sitemap-Feld zeigt bei drei URLs weiterhin «Vorübergehender Verarbeitungsfehler» (Anzeigeproblem, siehe 2026-10-01). `/privacy` bewusst nicht beantragt (keine Kernseite).
    - Befund P8.3 (geringer Crawl-Bedarf, Hebel P3) gilt weiter. Nächste Prüfung mit dem Digest 2026-11-01.
- Hinweis: `/lab`-URLs leiten per 308 auf apps.rautaki.ch um — keine Aktion. «Gecrawlt – nicht indexiert» betraf am 04.09. nur `/_next/static/chunks/*.js` — unkritisch; seit dem Bericht vom 21.09. auch `/wissen/ki-reifegrad-schweizer-npos` (siehe P8.4).

## P9 — Nicht-Marken-Suchen & Snippets

Befund: 69 % der Klicks stammen aus Markensuchen. «verwaltungsrat ki kompetenz» hat 21 Impressionen, 0 Klicks. Startseiten-Title nur 38 Zeichen; Meta-Description spricht «Unternehmen» statt NPO/Verwaltungsrat an; Seobility: Title-/H1-Begriffe kaum im Fliesstext. Peekaboo ordnete Rautaki neben McKinsey/BCG statt im Schweizer NPO-/VR-Umfeld ein.

Zielanfragen (Empfehlung) → beste Seite:

| Anfrage (Schweiz) | Seite | Beleg |
|---|---|---|
| KI-Strategie Beratung für NPO Schweiz | `/services` (P8.1) | Kernquery Benchmark 2026-07 · Digest 2026-10-01: «ai consultant lugano», «ai consulting companies lugano» (je 1 Impr., Pos. 44/74, ranken mit `/en` statt `/services`) |
| KI-Kompetenz im Verwaltungsrat | `/wissen/ki-strategie-verwaltungsrat` | GSC: 21 Impr., 0 Klicks · Digest 2026-10-01: 57 Impr., Pos. 18.0, rankt mit Zielseite; Varianten «ki briefing verwaltungsrat» (12 Impr.), «ki vr sitzung vorbereitung» (4), «ki wissen geschäftsleitung» (1) |
| EU AI Act: Was gilt in der Schweiz? | `/wissen/eu-ai-act-schweizer-npos` | GSC-Query + 9 KI-Impressionen |
| Wie KI-bereit ist unsere Organisation? | `/wissen/ki-reifegrad-schweizer-npos` | Themen-Fit |
| KI-Tools und Datenschutz (nDSG) in Verein/Stiftung | `/wissen/ki-tools-datenschutz-vereine-stiftungen` (P9.5) | keine passende Seite bis 2026-09-16 · Digest 2026-10-01: «datenschutzfolgenabschätzung ki schweiz» (9 Impr., Pos. 2.0), «datenschutz tools» (1 Impr., Pos. 3.0), beide ranken mit Zielseite |
| KI-Mentoring für Führungsteams | `/services#ki-mentoring` | GSC 2026-09-16: 1–2 Impr., Ø Pos. 55–62, rankt mit Startseite statt `/services` |

- [x] P9.1 Startseite: Title (50–60 Zeichen) und Meta-Description auf NPO · Verwaltungsrat · Schweiz schärfen, de + en (Entwurf zur Freigabe vor Umsetzung) (PR #122, 2026-09-16, Variante A freigegeben). Title/Description wirken auf `<title>`, `description`, `og:*` und `twitter:*` der Startseite; `lastModified.home` auf 2026-09-16.
  - DE: «KI-Strategie für Schweizer NPOs & Verwaltungsräte | Rautaki» (59) · «KI-Strategieberatung für Verwaltungsräte und Geschäftsleitungen in der Schweiz, mit Schwerpunkt NPO: von der Standortbestimmung bis zur Umsetzung.» (146)
  - EN: «AI Strategy for Swiss Non-Profits and Boards | Rautaki» (54) · «AI strategy consulting for boards and senior management in Switzerland, with a focus on non-profits: from assessing where you stand to implementation.» (150)
  - Vorher: «Rautaki — KI-Strategie für Entscheider» (38) · «Rautaki begleitet Unternehmen …» — der alte Text lebt noch in `common.graph.orgDescription` (Organization-Schema) und im `/wissen`-Title → P9.2
- [x] P9.2 Positionierung konsistent nachziehen: Organization-Schema `description`, llms.txt, Wikidata-Beschreibung, LinkedIn — alle Flächen gleichzeitig (Regionsbehauptung nur CH) — Website-Flächen 2026-09-16 (PR #123), LinkedIn 2026-09-16 abends (PR #137).
  - Kernsatz (freigegeben 2026-09-16, Zielgruppe ohne KMU): «Rautaki ist eine Schweizer KI-Strategieberatung für Verwaltungsräte und Geschäftsleitungen, mit Schwerpunkt NPO, Sozialwesen und öffentlicher Sektor — von der Standortbestimmung bis zur Umsetzung.» / «Rautaki is a Swiss AI strategy consultancy for boards and senior management, with a focus on non-profits, the social sector and the public sector — from assessing where you stand to implementation.»
  - Nachtrag 2026-12-06 (Entscheid Harry): KMU wieder als Zweitzielgruppe. Kernsatz bleibt unverändert; «ebenso KMU» / «as well as SMEs» steht nur dort, wo die Zielgruppe beschrieben wird (Startseite «Zuhause, wo Wirkung zählt», Leistungen-Hero, FAQ «Für wen», llms.txt, llms-full.txt). ✓ Chatbot-Prompt (Workflow `lIPMcSi2yljEbfPJ`, Version «Zielgruppe: KMU als Zweitzielgruppe ergänzt», publiziert 2026-12-06): nur der Satz «Target audience» um «Ebenso berät Rautaki KMU.» ergänzt; live DE und EN getestet. LinkedIn-Info-Abschnitt: nach dem ersten Satz «Denselben Weg gehen wir mit KMU.» einfügen (trägt Harry selbst ein).
  - ✓ Website (de + en): Organization-Schema `description`, llms.txt (Summary, English-Absatz, Home-Link), llms-full.txt (Summaries), FAQ «Was macht Rautaki?» und «Für wen …» (KMU gestrichen), `/wissen` Title + Description, `/services` Description, RSS-Feed-Description, About-CTA «Ihr Unternehmen» → «Ihre Organisation»; `lastModified.services` → 2026-09-16
  - ✓ Wikidata: entfällt — Items gelöscht (siehe P4/R6); toter Link aus `sameAs`, llms.txt und llms-full.txt entfernt
  - LinkedIn (persönliches Profil), Stand 2026-09-16 (abends): ✓ Headline bereits «Gründer Rautaki - KI-Strategie für Organisationen | Schwerpunkt im NPO-, Sozial- und öffentlichen Sektor | Dozent am IKF» (entspricht der Positionierung, kein KMU). Info-Abschnitt fehlte ganz → ✓ eingetragen (Text unten, vier Absätze, 819 Zeichen; LinkedIn bestätigte «Your about section has been updated»).
  - Info-Text: «Ich bin Gründer von Rautaki, einer Schweizer KI-Strategieberatung für Verwaltungsräte und Geschäftsleitungen — mit Schwerpunkt NPO, Sozialwesen und öffentlicher Sektor. Wir begleiten Organisationen von der Standortbestimmung bis zur Umsetzung: Wo steht die Organisation, welche Chancen und Risiken bringt KI für Auftrag und Governance, und welche Schritte lohnen sich wirklich? Strategie zählt für mich erst, wenn sie Verhalten verändert — deshalb bleiben wir nah dran, bis Pläne in Routinen, Governance und Anreizen verankert sind. Daneben lehre ich in CAS-Programmen am Institut für Kommunikation und Führung ikf (u. a. CAS Chief AI Officer, CAS KI-Transformation) und am Verbandsmanagement Institut der Universität Fribourg (Digitale Transformation und KI in NPO). Fachartikel und Werkzeuge: www.rautaki.ch/wissen»
  - Bewusst unverändert: Apps-Beschreibungen (Zielgruppe der Apps inkl. Schulen und KMU) und Artikel «Der Weg zu wirksamer KI» (nennt KMU im publizierten Text); n8n-Chatbot-Prompt nicht geprüft
- [x] P9.3 VR-Artikel: Title/Description auf «KI-Kompetenz im Verwaltungsrat» ausrichten (CTR-Hebel) (PR #124, 2026-09-16, Umfang «Title + Abschnitt» freigegeben)
  - GSC vorher (3 Monate bis 13.09.2026): 56 Impr., 1 Klick, Ø Pos. 16.4; «verwaltungsrat ki kompetenz» 21 Impr., 0 Klicks, Ø Pos. **22.6** (Seite 3) — bei dieser Position wirkt der Title vor allem auf Relevanz, kaum auf CTR.
  - Inhaltslücke geschlossen: Artikel behandelte nur die KI-Kompetenz von GL/Mitarbeitenden (Frage 5), nicht die des Gremiums selbst → neuer Abschnitt «Welche KI-Kompetenz braucht der Verwaltungsrat selbst?» (de + en, ohne neue Zahlen/Quellen); `dateModified` → 2026-09-16.
  - DE: «KI-Kompetenz im Verwaltungsrat: sieben Fragen, die zählen» · Eyebrow «Welche KI-Kompetenz braucht ein Verwaltungsrat?»; EN: «AI literacy in the boardroom: seven questions that matter». Slug unverändert. llms.txt «## Wissen» nachgeführt (Feed, llms-full, Sitemap automatisch).
  - Folgemessung mit P9.6 (GEO-Digest ab 2026-10-01): Position und Klicks für «verwaltungsrat ki kompetenz».
- [x] P9.4 Startseite: Begriffe aus Title und H1 im Fliesstext aufgreifen (Seobility-Warnungen) (PR #125, 2026-09-16, Variante «4 Stellen» freigegeben)
  - Gemessen gegen den neuen Title (P9.1) + H1 «Strategie im KI-Zeitalter mit Wirkung», Fliesstext in `<main>` ohne Überschriften, DE: «KI-Strategie» 0 → 3, «Schweizer» 0 → 1, «Schweiz» → 4, «Verwaltungsr…» → 3, «KI-Zeitalter» 0 → 1 (347 Wörter; kein Begriff > 4×). EN analog («AI strategy» 3, «AI era» 1, «Swiss» 1).
  - Geänderte Stellen (de + en, `src/content/{de,en}/home.ts`): Hero-Intro, Problem-Abschnitt, «Zuhause, wo Wirkung zählt», Schluss-CTA. Layout unverändert; mobil (390 px) ohne horizontales Scrollen geprüft.
  - Folgeprüfung mit P11.2: Seobility-Check der Startseite wiederholen.
- [x] P9.5 Neuer Wissen-Artikel «KI-Tools und Datenschutz (nDSG) in Vereinen und Stiftungen» de + en; llms.txt «## Wissen» und Chatbot-Prompt nachführen — 2026-09-16: Artikel de + en und llms.txt (PR #126), Chatbot-Prompt nachgeführt.
  - Umfang freigegeben: Praxisleitfaden (8 Abschnitte, Checkliste mit 7 Punkten), Slug `ki-tools-datenschutz-vereine-stiftungen`. Quellenreport: `docs/research/ki-datenschutz-ndsg-quellen.md` (DSG/DSV-Wortlaut, EDÖB, DPF-Register, Anbieterseiten; Stand 16.09.2026).
  - Befristete Angaben (vor Aktualisierung neu prüfen): DPF-Register (Microsoft/Google gelistet, OpenAI nicht), Anbieterbedingungen ChatGPT/Copilot/Gemini, Status Vernehmlassung KI-Konvention (am 16.09.2026 nicht eröffnet, angekündigt bis Ende 2026 → Artikel dann aktualisieren).
  - ✓ Chatbot-Prompt (Workflow `lIPMcSi2yljEbfPJ`, publiziert 2026-09-16): Artikel 5 mit Kernaussagen, dazu R8-Befunde behoben (VR-Artikeltitel, «fünf Fachartikel», Zielgruppe ohne KMU); live DE/EN getestet. Anschliessend Link-Fix und Prompt-Präzisierung → R8.
- [x] P9.6 Monatlich GSC-Queries auf neue Nicht-Marken-Anfragen prüfen und der Tabelle oben zuordnen (erste Prüfung 2026-10-16) — Stand 2026-09-16: automatisiert im GEO-Digest (PR #128); abhaken nach der ersten Übernahme in die Tabelle (Kalendertermin 2026-10-16 09:00, zusammen mit P11.2).
  - Umsetzung: n8n-Workflow «Rautaki GEO-Probe (monatlich)» (`9VGsWbFuKGQYU4uV`) holt über die Search Console API (Credential «Google Search Console (readonly)», OAuth, Scope `webmasters.readonly`, Google-Cloud-Projekt `rautaki-n8n`) die Anfragen der letzten 28 Tage (Tag −30 bis −3) und der 28 Tage davor. Digest-Abschnitt «5. Nicht-Marken-Suchanfragen»: Marke (rautaki, witzthum) vs. Nicht-Marke, Top 15 mit Impressionen/Klicks/Position, «NEU» ggü. Vorperiode, automatische Zuordnung zu den Zielanfragen oben inkl. Hinweis, wenn eine andere Seite rankt. Fällt Google aus, zeigt der Digest einen Hinweis statt abzubrechen.
  - Rhythmus: mit dem Digest am 1. des Monats, 07:00 (statt 16.). Erster Lauf 2026-10-01 (deckt ca. 3.–28.09. ab, P9.1–P9.5 nur teilweise enthalten); erster voll aussagekräftiger Lauf 2026-11-01.
  - Pflege: Zielanfragen-Regeln stehen im Code von «Digest bauen» (`GSC_TARGETS`) — bei neuer Zeile in der Tabelle oben mitziehen.
  - Erste Abfrage 2026-09-16: 14/14 Klicks aus Markensuchen; Nicht-Marke «verwaltungsrat ki kompetenz» (21 Impr., Pos. 22.6, rankt mit Zielseite) und «ki-mentoring für führungsteams» (rankt mit Startseite statt `/services`) → Tabelle ergänzt.
  - **✓ Erste Übernahme 2026-10-19** (Digest-Abschnitt 5 vom 2026-10-01, Zeitraum 01.–28.09.): Marke / Nicht-Marke 12 / 0 Klicks, 56 / 88 Impressionen; alle 10 Nicht-Marken-Anfragen «NEU».
    - 7 waren bereits zugeordnet und stehen jetzt als Beleg in ihren Zeilen: VR (3), nDSG (2), Beratung (2× Lugano, EN, rankt mit `/en` statt `/services`). Dazu «ki wissen geschäftsleitung» (bisher nicht zugeordnet) → VR. Keine neue Zeile.
    - `GSC_TARGETS`: VR-Regel um `geschäftsleitung` ergänzt («ki wissen geschäftsleitung» war nicht zugeordnet, rankt mit dem VR-Artikel). Veröffentlicht 2026-10-19 (aktive Version `6a38ac59`).
    - Nicht übernommen: «ai tool für rechtsabteilung schweiz» und «ki schulung rechtsabteilung schweiz» (je 1 Impr., ranken mit nDSG- bzw. EU-AI-Act-Artikel) — ausserhalb der Positionierung, beobachten; erscheinen im Digest weiter als «nicht zugeordnet».
    - Ausblick für den Lauf vom 2026-11-01 (GSC 14.09.–18.10.): Lugano-Cluster wächst (6 EN-Varianten, zusammen 71 Impr., Pos. 15–94), neue VR-Varianten «verantwortlichkeiten des vr im bereich ki» (50), «verwaltungsrat ki beratung» (49), «verwaltungsrat ai act audit» (18) — alle von den bestehenden Regeln erfasst.

## P10 — Performance & Technik

- [x] P10.1 Mobile LCP 5.3 s → < 2.5 s: LCP-Element bestimmen, render-blockierende Ressourcen und ungenutztes/Legacy-JavaScript reduzieren; Ergebnis mit PageSpeed Insights gegenprüfen (lokales Lighthouse ≠ PSI) — 2026-09-16, zwei Schritte: Chat-Widget als Facade (PR #129) und Client-Sentry nachgeladen (PR #130).
  - Befund: LCP-Element ist der Hero-Intro-Absatz (`<p class="font-ui text-body …">`, `src/components/HeroDark.tsx`), also Text — kein Bild, keine Schrift-Wartezeit. Beobachtet wird er im ersten Frame gemalt (LCP = FCP, 255–446 ms). Die hohen Werte sind Lantern-**Simulation**: sie rechnet alles vor dem beobachteten LCP gestartete JavaScript ein. Die 5.3 s der Baseline waren ein Ausreisser dieser Simulation (Streuung 1.8–5.9 s auf derselben Seite) — Vergleiche nur mit PSI oder `--throttling-method=devtools`, je ≥ 3 Läufe.
  - Schritt 1, Chat-Facade (PR #129, live): `@n8n/chat` + CSS erst bei Hover/Fokus/Klick (`src/components/chat/load-chat.ts`). Lighthouse devtools-Drosselung mobil: Score 91 → 98, LCP 2135 → 1827 ms, TBT 284 → 47 ms.
  - PSI 2026-09-16 danach (Referenz vor Schritt 2): mobil Score 97, FCP 0.9 s, **LCP 2.5 s** (orange, knapp über Ziel), TBT 50 ms, CLS 0, SI 2.8 s; Desktop 100 / LCP 0.4 s. Render-blockierend nur noch das Seiten-CSS (11.9 KiB, 220 ms); Legacy-JS 14 KiB; CrUX-Felddaten: keine (→ P10.6).
  - Schritt 2, Client-Sentry nachladen (PR #130): das SDK (~70 KiB gz) war statisch im initialen Bundle. Neu: `src/instrumentation-client.ts` lädt es nach `load` + `requestIdleCallback` über `src/lib/sentry-client.ts` (dynamischer Import von `src/lib/sentry-sdk.ts` — ein Re-Export nur der genutzten Funktionen; ein dynamischer Import des ganzen `@sentry/nextjs` liesse sich nicht tree-shaken, 180 statt 71 KiB). Fehler vor der Initialisierung fangen temporäre `error`/`unhandledrejection`-Listener und reichen sie nach; `error.tsx`/`global-error.tsx` melden über den Wrapper. Initiales JS 262 → 192 KiB (Transfer), Sentry-Chunk 71 KiB separat. Lokal (`next start`, Lighthouse 12 Simulation, 6 Läufe je Variante): LCP-Median 3.26 → 2.77 s — gleich wie die Kontrollvariante ganz ohne Client-Sentry (2.9 s), TBT ~50 → ~3 ms, Score 93 → 96. Verifiziert im Browser: `window.__SENTRY__` nach Load gesetzt, Test-Fehler erzeugt Envelope-Request an Sentry.
  - Bewusst nicht gemacht: Server-/Edge-Sentry unverändert; restliche ~190 KiB sind React/Next-Runtime + Seitenkomponenten — weitere Einsparung nur mit grösseren Umbauten.
  - Nachmessung PSI (Produktion, mobil, 2026-09-16 19:04–19:11, drei Läufe): Score 92 / 99 / 99, LCP **1.8 / 2.1 / 1.7 s**, TBT 330 / 40 / 110 ms, CLS 0, SI 1.8 / 2.4 / 1.1 s → Median Score 99, LCP 1.8 s. **Ziel < 2.5 s erreicht.** Vorher (gleicher Tag, zwei Läufe): 97, LCP 2.5–2.6 s. TBT streut jetzt stärker, weil die Sentry-Initialisierung (~200 ms + ~120 ms Chunk-Auswertung auf simulierter Mobil-CPU) je nach Lauf ins TBT-Fenster fällt oder nicht — Ausreisser 330 ms in Lauf 1; kein Handlungsbedarf, solange der Median unter 200 ms bleibt. Desktop-Score unverändert 100. Restliche PSI-Hinweise: Render-blocking CSS (~100–200 ms, akzeptiert), Legacy JS 14 KiB (im nachgeladenen Sentry-Chunk), «non-composited animation» (clip-reveal der Gold-Karte, nicht scoring-relevant).
- [x] P10.2 Schema-Warnung beheben: `availableLanguage` am Organization-Node (2×) ist dort nicht erlaubt — auf `ContactPoint` verschieben oder entfernen (2026-09-16) — am Organization-Node entfernt; der `ContactPoint` trug die Sprachen bereits (`src/app/layout.tsx`). Lokal geprüft: nur noch ein Vorkommen im @graph.
- [x] P10.3 CSP ohne `'unsafe-inline'` (Nonces) evaluieren — Observatory B+ → A; nur ohne Funktionsverlust (cal.com, Salesflare, Sentry, Chat-Widget) (2026-09-16, Evaluation; Umsetzung → P10.7)
  - Observatory zieht nur für `script-src 'unsafe-inline'` ab (−20); `style-src 'unsafe-inline'` kostet 0. Ohne den Abzug: 100 + Boni (COOP, CORP, Referrer, frame-ancestors) → **A+**. Live-Scan 2026-09-16: B+ (80), einziger Fehler `csp-implemented-with-unsafe-inline`.
  - Hashes/SRI scheiden aus: die Inline-RSC-Skripte von Next ändern sich pro Request; `experimental.sri` deckt nur externe Chunks ab. Allowlist ohne `'unsafe-inline'` bricht die Hydration.
  - Hauptkosten von Nonces (dynamisches Rendering, kein CDN-Cache, kein PPR) fallen hier nicht an: alle Seiten sind bereits dynamisch (Root-Layout liest `headers()`, live `cache-control: private, no-store`). Nonces verbauen aber einen späteren Wechsel auf statisch/PPR.
  - Empfehlung Option A: Nonce + `'strict-dynamic'` in `script-src`, erzeugt in `src/proxy.ts` (inkl. Maintenance-Rewrite), CSP für HTML-Routen aus `next.config.ts` dorthin verschieben; `style-src 'unsafe-inline'` bleiben lassen (ein Nonce in `style-src` würde alle `style`-Attribute und Cal-/n8n-Styles brechen). Rollout erst als `Content-Security-Policy-Report-Only`, dann erzwingen.
- [x] P10.4 Accessibility (Lighthouse Desktop 96): Farbkontrast und «sichtbares Label ≠ accessible name» beheben — 2026-09-16: Struktur (PR #132) + Kontrast (Variante «Nav + Grau, Gold bleibt» freigegeben).
  - Lighthouse 12 Desktop lokal (`next start`), 7 Seiten: 0.90–0.96. Neben den bekannten zwei Befunden auch `definition-list`/`dlitem` (FAQ auf `/services`: `ScrollReveal`-div zwischen `<dl>` und `<dt>/<dd>`) und `heading-order` (`/booking`: `h3` ohne `h2`).
  - ✓ Label: `aria-label="Rautaki — home"` am Logo-Link entfernt — der sichtbare Text (Wortmarke, in der Hero-Variante mit Tagline) ist jetzt der Name. ✓ FAQ: `ScrollReveal` trägt das Grid selbst, `<dt>/<dd>` direkt darunter. ✓ Booking: Karten-Titel `h3` → `h2` (gleiche Klassen, optisch unverändert). Danach: `/services` 0.90 → 0.97, `/booking` 0.95 → 0.97, Startseite 0.96 nur noch Kontrast.
  - ✓ Kontrast: neuer Token `mid-grey-deep` #6B6661 (Tailwind `text-mid-grey-deep`) für Sekundärtext auf hellen Flächen (5.4:1 auf Weiss, 4.5:1 auf Warm Grey); `mid-grey` #9A9590 bleibt nur auf Dunkel. Text auf Dunkel mindestens `white/50` (Nav/LocaleSwitch vorher `white/[0.28]`, Body/Labels `white/40–45`, Section-Label dunkel `white/20`, Services-Label `white/30`). `ink/45` → `mid-grey-deep`, `ink/60` → `ink/65`, Text auf Gold `obsidian/55` → `/70`. `docs/design/tokens.css`, `tokens.json`, `style-guide.md` nachgeführt.
  - Messung (Lighthouse 12, `--force-prefers-reduced-motion`, damit `ScrollReveal`-Inhalte mitgeprüft werden; ohne das übersieht axe alles mit `opacity: 0`): keine Kontrastbefunde mehr ausser den bewusst akzeptierten — Gold-Kursiv/Gold-Eyebrows auf Hell (Markenregel) und dekorative Ziffern/Wasserzeichen (`ink/15`, `ink/25`, `white/[0.03]`). Score bleibt deshalb 0.96–0.97; Artikelseite 1.0.
- [x] P10.5 Apple-Touch-Icon ergänzen (Seobility-Warnung, geringe Priorität) (2026-09-16) — `src/app/apple-icon.png` (180×180, Next-Dateikonvention → `<link rel="apple-touch-icon" sizes="180x180">`): weisses Dreieck des Favicons auf vollflächigem Schwarz, da iOS die Ecken selbst rundet und Transparenz schwarz füllt. Proxy-Matcher schliesst `.png` aus.
- [ ] P10.6 Core Web Vitals in GSC beobachten — derzeit «keine Daten» (zu wenig Traffic); bei ersten Felddaten hier eintragen — Stand 2026-09-16 (abends): GSC «Not enough usage data in the last 90 days» für Mobil und Desktop; PSI-Laborwerte siehe P10.1. Nächste Prüfung mit P11.2 (2026-10-16).
  - Stand 2026-10-19: unverändert «Not enough usage data in the last 90 days» (Mobil und Desktop) → offen, nächste Prüfung mit dem Digest 2026-11-01.
- [x] P10.7 CSP-Nonce gemäss P10.3 Option A umsetzen (Report-Only → erzwingen); Durchklicktest: Startseite, `/booking` + Cal-Modal, Chat, Consent → Salesflare, Sentry-Testfehler — 2026-09-16, erzwungen seit PR #135 (Vorarbeit PR #134). **Mozilla Observatory: B+ (80) → A+ (130/100), 12/12 Tests bestanden.**
  - Umsetzung: CSP-Builder in `src/lib/csp.ts`; `src/proxy.ts` erzeugt pro Seiten-Request einen Nonce und setzt die Policy (`'nonce-…' 'strict-dynamic'`, `style-src` weiterhin `'unsafe-inline'`) als erzwungenen Header auf Request und Response; `next.config.ts` behält die statische Policy nur für `/api/(.*)`, `/lab/` bleibt bei der Policy aus `vercel.json` (eigene Inline-Skripte). Maintenance-Rewrite ebenfalls mit Nonce.
  - Befund Vercel (kostete zwei Anläufe, Report-Only lokal sauber, in Produktion ohne Wirkung): Vercel mischt die **Response-Header des Proxys** in die Request-Header der Seitenfunktion, und sie gewinnen über die Request-Header-Überschreibung; ebenso landen `headers()`-Einträge aus `next.config.ts` im Request. Next liest den Nonce aus dem Request-Header `content-security-policy` (Fallback `…-report-only`) — solange dort eine Policy ohne Nonce steht, bekommt kein Skript einen Nonce. Folge: Ein Report-Only-Rollout neben der alten erzwungenen Policy ist auf Vercel nicht möglich; der erzwungene Header selbst muss den Nonce tragen. Verifikation deshalb auf dem Preview-Deployment mit erzwungener Policy statt Report-Only in Produktion.
  - Nebenbefund: lokale `node_modules` hatten Next 16.3.2, Lockfile 16.3.4 (Vercel) — vor lokalen Vergleichsmessungen `npm ci`.
  - Durchklicktest (Playwright, Preview und Produktion): 14/14 ausführbare Skripte mit Header-Nonce, React hydriert, Sentry nach Load + Testfehler (Envelope 200), Consent → Salesflare (`flare.js` + `actual_flare.js`, Beacon 200), Chat-Widget, Cal-Modal und `/booking` inline (Iframe 570 px), EN-Artikel: **0 CSP-Verstösse**. Einziger Preview-Fehler: Vercel-Live-Toolbar (`vercel.live`) durch `frame-src` blockiert — nur auf Previews, unverändert zur alten Policy.

## P11 — Externe Sichtbarkeitsmessung (ergänzt P7)

- [ ] P11.1 Peekaboo: deutsche Prompts zu NPO/Verwaltungsrat/Schweiz und echte Mitbewerber (transformind.ch, sollbergeraiconsulting.ch, kimpact.ch, spekt.ch) statt Big Four hinterlegen, falls im Gratisplan möglich
- [ ] P11.2 Audit wiederholen mit identischen Eingaben (frühestens 2026-10-16) und Baseline-Spalte «Folgemessung» füllen (Kalendertermin 2026-10-16 09:00; dabei auch P10.6 CWV-Felddaten prüfen)
  - Stand 2026-10-19: Spalte «Folgemessung» gefüllt für alle Messarten ausser **Peekaboo** (Gratis-Check endet ohne Anmeldung im Konto-Onboarding → Owner misst im bestehenden Konto; danach abhaken). P10.6 mitgeprüft: weiterhin keine CWV-Felddaten.
    - Eingaben wie 2026-09-16: Startseite `https://www.rautaki.ch/` (Semrush, Seobility, Lighthouse, Rich Results Test, validator.schema.org), Domain `rautaki.ch` (Semrush AI), HubSpot «Rautaki / Switzerland / KI-Strategieberatung / Management Consulting», Suche «Rautaki» (local.ch, search.ch, Zefix). GSC-Zeitraum bewusst ab Baseline-Ende (14.09.–18.10., 35 Tage) statt gleicher Fensterlänge, damit nur die Wirkung von P8/P9 drin ist → Vergleich über Tageswerte.
    - Lesart: Google zeigt die Seite deutlich häufiger für Nicht-Marken-Anfragen (Impressionen/Tag ×4, KI-Impressionen/Tag ×6, fast nur VR-Themen), Klicks bleiben aus (Ø Pos. 22.7). On-Page-Werte leicht besser (Semrush +1, Seobility +3 Pp.), Off-Page unverändert 0 → Hebel bleibt P3. HubSpot ist als Messinstrument für Folgemessungen wertlos, solange es Ergebnisse zwischenspeichert.
- [x] P11.3 GEO-Probe-Resultate August + September 2026 aus `geo_probes` in die Baseline übernehmen (2026-09-16) — Baseline-Zeile ergänzt. Zählweise unverändert: «erwähnt» = `/rautaki/i` im Antworttext, «zitiert» = Zitations-URL enthält `rautaki.ch`. OpenAI stabil 2/10; alle anderen 0 — ausser Perplexity Sep 1/1 aus nur einer Antwort. Sep für Perplexity/Claude nicht vergleichbar (→ P11.5).
- [x] P11.5 GEO-Probe: leere Antworten beheben (Folge-Item aus R10). Befund: jeder Such-Node hat `neverError: true` + `onError: continueRegularOutput`, die «Auswertung …»-Nodes speichern jeden Fehler als `snippet: ""` — Fehler sind von «keine Erwähnung» nicht zu unterscheiden. Alle leeren Zeilen haben `citation_count: 0`. Lauf 01.09. endete nach ~2¼ Min (Aug ~3¾ Min) → Claude- und Perplexity-Aufrufe scheiterten schnell; Modelle/Bodies seit August unverändert. Wahrscheinlich Guthaben/Key (Anthropic, Perplexity) oder 429 durch 10 parallele Anfragen; OpenAI-Aussetzer wahrscheinlich 90-s-Timeout. Nicht verifiziert: Test-Workflow konnte ohne Aktivierung nicht laufen (Execution-Logs gelöscht).
  - ✓ Workflow umgesetzt (2026-09-16, Rollback-Snapshot n8n-mcp #496): Timeout 300 s + Batching 2/3 s an allen vier Such-Nodes; «Auswertung …» speichert Fehler als `FEHLER: …` (keine neuen Spalten); Digest zeigt ab 3 Fehlern «Messung fehlgeschlagen (N/10 Fehler)», sonst «(N Fehler)»; Claude `max_tokens` 16000, `max_uses: 5`, `pause_turn`/`max_tokens` → «[unvollständig]». Validiert, aktiv.
  - ✓ Ursache bestätigt (Test-Workflow, eine Frage, danach gelöscht): **Claude — «Your credit balance is too low to access the Anthropic API»**. OpenAI, Perplexity, Gemini antworten (OpenAI und Perplexity nennen und zitieren Rautaki). Perplexity-Ausfälle vom 01.09. waren vorübergehend (Guthaben oder Rate-Limit).
  - Offen (Owner): Anthropic-Guthaben aufladen. Abhaken nach dem Lauf vom 2026-10-01, wenn alle vier Engines ohne `FEHLER` antworten.
  - Stand 2026-10-01: **✗ Lauf 07:00 (Execution 36237, 3:05 Min) nicht fehlerfrei.** Digest angekommen. OpenAI 3/10 erwähnt + zitiert (+1), Gemini 0/10, **Claude 10/10 `FEHLER`**, **Perplexity 5/10 `FEHLER`**. Die neue Fehlerkennzeichnung hat funktioniert, der Digest zeigt «Messung fehlgeschlagen».
    - Claude: weiterhin «Your credit balance is too low to access the Anthropic API», auch im Test um 09:09 → Guthaben noch nicht aufgeladen.
    - Perplexity: `request_rate_limit_exceeded` (429) bei den Fragen 1, 4, 6, 8, 10, also genau eine Anfrage pro 2er-Batch. Das `sonar`-Limit lässt keine zwei gleichzeitigen Anfragen zu. ✓ Behoben: Batching 2 → **1 Anfrage / 3 s** am Node «Perplexity Web-Suche» (veröffentlicht 2026-10-01 07:09). Verifiziert mit einem Test-Workflow (alle 10 Fragen, gleiche Konfiguration, danach gelöscht): 10/10 Antworten, je 18–40 Quellen.
    - Nebenbefund behoben: Digest-Abschnitt 3 «Website-Signale» verglich den eben begonnenen Monat (1.10., 00–07 Uhr: 2 Crawler-Hits) mit dem ganzen Vormonat (368). Jetzt wird der abgeschlossene Vormonat mit dem Monat davor verglichen (z. B. Sep vs. Aug); `Website-Signale` ruft `/api/geo-stats?months=3` ab.
    - Neulauf 2026-10-01 09:27 (manuell, Execution 36275, 3:24 Min; die 40 Zeilen vom 07:00-Lauf wurden vorher gelöscht): **Perplexity 10/10 Antworten, 0 `FEHLER`** (2/10 erwähnt + zitiert, +1); OpenAI 4/10 (+2); Gemini 0/10. Digest-Abschnitt 3 zeigt korrekt 2026-09 vs. 2026-08 (Referrer 5 / 15, Crawler-Hits 368 / 668). **Claude weiterhin 10/10 «credit balance is too low»** — obwohl laut Owner aufgeladen.
    - Ursache Claude: Der API-Key der n8n-Credential «Anthropic Account» (angelegt 2026-07-11) gehört nicht zur Console-Organisation «Harry's Individual Org» (harrywitzthum@gmail.com). Dort lagen US$19.71 Guthaben, inkl. Aufladung vom 01.10., aber nur zwei Keys vom 13.09. Der alte Key lief also über eine andere Organisation ohne Guthaben. ✓ Behoben: neuer Key aus «Harry's Individual Org» (Workspace Default) in der Credential hinterlegt; Test-Request um 09:43 → Antwort «OK».
    - **✓ Abgeschlossen 2026-10-01** — Neulauf 09:44 (manuell, Execution 36280, 5:09 Min; die vorherigen 40 Zeilen wurden gelöscht): **alle vier Engines 10/10 Antworten, 0 `FEHLER`**, 40 Zeilen in `geo_probes`. Erwähnt + zitiert: OpenAI 3/10, Perplexity 2/10, Gemini 0/10, Claude 0/10. Digest angekommen.
    - Beobachtung Claude: Die Antworttexte beginnen mit Zwischenschritten der Web-Suche («Let me fix the parsing…»), mehrfach steht «Suchlimit erreicht» (`max_uses: 5`). Keine Antwort ist als `[unvollständig]` markiert, 27–47 Quellen je Antwort. Die Zählung bleibt korrekt, weil «erwähnt» den ganzen Text prüft — kein Handlungsbedarf.
  - Workflow (Freigabe nötig, Speichern publiziert sofort): Timeout 90 s → 300 s und Batching (2 Anfragen / 3 s) an allen Such-Nodes; Fehler als `FEHLER: …` speichern und im Digest als «Messung fehlgeschlagen» statt ✗ zählen; Claude `max_tokens` 1024 → 16000 (August-Snippets enthalten nur Einleitungstext) und `pause_turn`/`max_tokens` als unvollständig werten.
- [ ] P11.4 Spam-Backlinks (PBN-/Statistikseiten laut Semrush) beobachten; Disavow nur bei manueller Massnahme in der GSC

## R — Re-Verifikation Zyklus 1

Die erledigten Massnahmen aus P1–P7 und «Erledigt» erneut prüfen, damit Zyklus 2 auf einer funktionierenden Basis aufbaut (Apps-Umbau, Next.js-Updates und Content-Änderungen seit Juli können sie gebrochen haben). Ergebnis pro Item gemäss Konventionen notieren; Regressionen werden zu Folge-Items im passenden Paket.

- [x] R1 (P1) `/en`-Routen, LocaleSwitch, hreflang inkl. `x-default` und `og:locale` für alle Seitenpaare live prüfen — 2026-09-16: ✓ unverändert. 13 Seitenpaare (8 Seiten + 5 Artikel): alle 200 ohne Redirect, `de-CH`/`en`/`x-default` (→ DE) korrekt verknüpft, selbstreferenzierender Canonical und `og:url`, `og:locale` `de_CH`/`en_GB`, LocaleSwitch (Header + Mobile) zeigt aufs Gegenstück. `og:locale:alternate` wird nie erzeugt (war nie Teil von P1).
- [x] R2 (P1) Sitemap: Alternates vollständig (inkl. aller Artikel), `lastModified`-Konstanten in `src/app/sitemap.ts` entsprechen den letzten inhaltlichen Änderungen — 2026-09-16: ✗ Regression → behoben. 27 Einträge, alle 200, Alternates vollständig; einziger Eintrag ohne Alternates ist `/lab/eu-ai-act-check.html` (gewollt, nur DE). Veraltet waren `imprint` (Inhaltsänderung UWG-Rechtsgrundlage, 738eef6 vom 13.09.) und `about` (CTA «Ihre Organisation», P9.2) → auf 2026-09-13 bzw. 2026-09-16 gesetzt.
- [x] R3 (P1/P2) `llms.txt` («## Wissen», «## English») und `llms-full.txt` enthalten alle Artikel und Apps-Links, keine `/lab`-Reste — 2026-09-16: ✓ unverändert. Alle 5 Artikel mit aktuellen Titeln (llms-full.txt: DE und EN), Apps-Links vollständig, kein Wikidata. Einziger `/lab`-Link ist der bewusst erhaltene EU-AI-Act-Check. Alle URLs 200 (LinkedIn/ResearchGate/share.google blocken curl). «## English» verlinkt nur `/en/wissen`, nicht die einzelnen EN-Artikel — war nie anders.
- [x] R4 (P2) `/wissen` + `/en/wissen`: BlogPosting-Schema im Rich Results Test valide, `/feed.xml` gültig, `dateModified` korrekt — 2026-09-16: ✓ unverändert (strukturelle Prüfung, nicht im Rich Results Test). 10 Artikelseiten mit genau einem `BlogPosting`, headline/Daten/`inLanguage`/`mainEntityOfPage` korrekt, `author` löst auf. `/feed.xml` wohlgeformt, RSS 2.0, 5 Items (nur DE, gewollt). Lücke ergänzt: `BlogPosting.image` fehlte (von Google empfohlen) → `og-image.png` (`ArticlePage.tsx`).
- [x] R5 (P3) Offene P3-Items mit Audit-Befund neu priorisieren und Reihenfolge hier festhalten — 2026-09-16: ✓ Reihenfolge P3.1–P3.8 in P3 festgehalten (Selbstbedienung → bestehende Partner → Medien → Wikidata zuletzt).
- [x] R6 (P4) Wikidata Q140457396 + Q140500710: Claims und Referenzen unverändert vorhanden; Beschreibung mit P9.2 abgleichen — 2026-09-16: ✗ Regression — beide Items am 2026-07-11 gelöscht (Notability); toter Link entfernt (P9.2, PR #123) → Folge-Item in P3
- [x] R7 (P5) GBP: prüfen, ob Google inzwischen eine öffentliche Place-Seite anbietet; `share.google`-Link in `src/lib/authority.ts` funktioniert — 2026-09-16: ✓ unverändert. `share.google/T7mqIG90h8HLrLNrW` löst auf die Google-Suche mit Knowledge Panel (`kgmid=/g/11zcsjwpcl`, 119 Aufrufe) auf; `maps.google.com/?cid=824068227341883080` rendert weiterhin ohne Place-Karte (Service-Area-Profil). Link bleibt.
- [x] R8 (P6) Chatbot (Workflow `lIPMcSi2yljEbfPJ`): DE/EN-Antworten, `/en`-Links, Wissen-Artikel und Apps statt Lab im System-Prompt — E2E-Test auf beiden Sprachen — 2026-09-16: ✗ Regression → behoben (PR #127 + Prompt, abgehakt in PR #128); Live-Nachtest grün: 16 Fragen DE/EN, alle zurückgegebenen Links 200, englische Titel, keine eigenen Rechtsurteile, keine E-Mail-Angebote. Dabei eigenen Folgefehler behoben: englische Titel ohne URL führten zu erfundenem Slug (`/en/wissen/ai-literacy-board` → 404) → Prompt nennt jetzt Titel mit exakter URL. Restrisiko: vereinzelt Anbieter-Aussagen über den Prompt hinaus (Copilot-Training).
  - Befund (9 Live-Fragen über `/api/chat`): Inhalte und Apps korrekt; **englische Antworten verlinken deutsche Seiten** (`/wissen/…`, `/booking` statt `/en/…`) — auch beim unveränderten EU-AI-Act-Artikel, also vorbestehend (P6 war im Juli so verifiziert). Zudem vereinzelt eigene Rechtsurteile («meist nicht zulässig», «not compliant»), ein Link als `[/wissen/…]` ohne URL, Angebot «per E-Mail senden».
  - Fix: Proxy schreibt interne Links für `locale=en` deterministisch auf `/en/…` um und repariert `[/pfad]` (`src/lib/chat-output-filter.ts`, Tests in `security/test-libs.mjs`); Prompt präzisiert (englische Artikeltitel, keine eigenen Zulässigkeitsurteile, keine E-Mail-/Buchungsangebote, Links immer als Markdown).
- [x] R9 (P7) `/api/geo-stats` liefert Counter für 2026-08 und 2026-09; Proxy-Tracking aktiv — 2026-09-16: ✓ unverändert. Aug: 677 Crawler-Hits (googleother 215, amazonbot 113, chatgpt-user 110, gptbot 81, claudebot 34, …), Referrer duckassist 15. Sep (bis 16.): 167 Crawler-Hits, Referrer chatgpt 2 + duckassist 2. Jul zum Vergleich: 317 Crawler-Hits.
- [x] R10 (P7) GEO-Probe-Läufe vom 1.8. und 1.9.2026 in `geo_probes` vorhanden, Digest angekommen, alle vier Engines antworten — 2026-09-16: ✗ Regression → Folge-Item P11.5. Beide Läufe vorhanden (je 40 Zeilen, 01.08. 07:03 / 01.09. 07:02), beide Digests angekommen. Leere Antworten: Aug OpenAI 5/10; Sep Claude 10/10, Perplexity 9/10, OpenAI 2/10. Execution-Logs sind gelöscht.
- [x] R11 (Erledigt 2026-07-18) robots.txt sperrt nur `/api/` und `/maintenance`; GSC «Blocked by robots.txt» zeigt genau diese Pfade — Stand 2026-09-16: Live-Teil ✓ (robots.txt: `Allow: /`, `Disallow: /api/`, `Disallow: /maintenance`, Sitemap-Verweis); GSC-Teil 2026-09-16 (abends): ✓ kein echter Block. Der Bericht «Blocked by robots.txt» (Stand 04.09.2026) führt noch 2 URLs — beide `/_next/static/chunks/*.js?dpl=…` (zuletzt gecrawlt 27.05. und 23.06.2026, also vor dem Fix vom 18.07.), Validierung «Started 18/07/2026» ohne Abschluss, Kurve seit 08.07. flach bei 2. Live: beide Chunk-URLs 404 (alte Deployments), robots.txt sperrt sie nicht. `/api/` und `/maintenance` erscheinen nicht (nie gecrawlt). Keine Aktion — Einträge verschwinden, sobald Google die alten Chunks neu abruft.
- [x] R12 (Erledigt 2026-07-10) Authority-Links, Booklet als `DigitalDocument` und CAS-Lehrgänge als `Course` im Live-Schema vorhanden — 2026-09-16: ✓ unverändert. `sameAs` gemäss `authority.ts` (UID-Register 200, share.google löst auf; LinkedIn/ResearchGate blocken curl), Booklet auf `/vorgehen` + EN als `DigitalDocument` mit `datePublished` (PDF 200), `/about` + EN je 5 `Course`-Entities mit Provider und `hasCourseInstance`.

---

## Erledigt

- [x] 2026-07-18 — robots.txt: `Disallow: /_next/` entfernt (PR #88). Search Console meldete «Blocked by robots.txt» für die JS-Chunks unter `/_next/static/chunks/*.js` — Google fand sie im gerenderten HTML, konnte sie aber nicht crawlen und damit die Seiten nicht vollständig rendern. `/api/` und `/maintenance` bleiben gesperrt. Live verifiziert; «Fehler beheben» in Search Console angestoßen.
- [x] 2026-07-10 — Code-Level-Fixes aus dem Benchmark (PR #64): Authority-Links zentralisiert (`src/lib/authority.ts`), Lab-HTML-Schemas an /lab-Entities angeglichen, Booklet als `DigitalDocument` mit `datePublished`, CAS-Lehrgänge als `Course`-Entities
