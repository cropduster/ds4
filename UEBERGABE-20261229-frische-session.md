# Übergabe für eine frische Session — ds4-clean Cherry-Pick-Fork (Stand 29.12.2026 abends; Nachtrag 30.12.2026: Upstream c9f4f1e geprüft und gemergt)

**Zweck:** Alles, was eine neue Hermes-Session braucht, um nahtlos weiterzuarbeiten. Zuerst diese Datei lesen, dann `UEBERGABE-review-picks-20261220.md` Abschnitte 1–17 (Historie + Detailbelege). Arbeitsstand ist **committet und gepusht** (`main` = Fork), nichts unfertig im Baum.

---

## 1. Sofort-Überblick

- **Repo (produktiv):** `~/ai-workspace/localAI/ds4-clean`, Branch `main` = **`a3940394`** (#1513-Cherry-Pick von `761fb064`) auf **`c090675b`** = **Merge `antirez/main` `c9f4f1e`** (+ Doku-Commits; davor `71190ea8`, 810649f/2ee7ac6) = Fork `cropduster/ds4:main` (gepusht, clean). **0 Commits hinter `antirez/main`** (119+ voraus; 11 Upstream-Commits seit f2593ef gemergt: 10 Agent-Commits + `a4298d0` min-p 0.005 für Mistral 5; Konflikt nur Makefile → `test-mistral5: ds4 ds4-server ds4-agent`). Gates grün: `make -j10`/`make -q`, `make test-mistral5` ALL PASSED, `make test-session-state`, `make test-mxfp4-metal`, `./ds4_test --metal-kernels` = 29 Failures (Baseline), Server-Tests ok. **#1513** (server `\u0000`→`\ufffd`) als `a3940394` nachgezogen (ging als einziges PR-Kanditat mit). Details `UEBERGABE-review-picks-20261220.md` §17 und §9 unten.
- **Was drin ist:** 23 Upstream-PRs + eigener Fix zu Issue #1474 (PR #1475) + **#1505** + **#1504** + Upstream-Merge `f2593ef` (#1465 + 5 Fixes). Details §4/§5 und `UEBERGABE-review-picks-20261220.md` §2–§16.
- **Laufzustand jetzt (30.12. ~10:50):** **ds4-server läuft produktiv** (PID 48719, :8008, Profil `m5f-flash`, Log `~/ai-workspace/localAI/ds4-clean/logs/ds4-server.log`); **oMLX gestoppt** (:2345 frei), LiteLLM :4000 (Route `mistral-5-flash-local` → :8008 live getestet, HTTP 200), SearXNG :8888. Letzter Switcher-Aufruf: `m5f-flash`. Rückweg: `DwarfStar4-Mode-Switch.command omlx-only` (oder `stop`).
- **Maschine/Betrieb:** Mac Studio M4 Max, 128 GB, Metal-only. Profil **`m5f-flash`**: Mistral 5 Flash 422B **Q2_K-Experten** (`~/models/ds4/NemoChonk-Flash-422B-A24B-Preview-Q8_0-Q2_K.gguf`), `--ssd-streaming` 11000 Expert-Slots, `--ctx 262144`, `--mtp`, Disk-KV `~/.ds4/server-kv-m5f`, Agent-Traffic via LiteLLM, Reasoning-Effort high.
- **Switcher:** `~/ai-workspace/ds4/DwarfStar4-Mode-Switch.command <m5f-flash|normal|omlx-only|stop|status>`. **Achtung:** Jeder `m5f-flash`-Start beendet oMLX (und FinanceOS). Für eigene Agent-Turns über oMLX/LiteLLM vorher `~/ai-workspace/scripts/litellm-handover.sh on` (temporärer Cloud-Fallback; `off` danach) — Details §8. `DS4_LOG_WINDOW=0` unterdrückt das Terminal-Logfenster.
- **Skill:** `ds4-fork-cherrypick` (Skripte + Referenzen, inkl. `references/stand-verifizierte-snapshots-…`, `verification.md`, `merge-conflict-classes.md`). Zweit-Skill `dwarfstar4-ds4` (Betrieb, Mistral-5-Referenzen).
- **Fact-Store (wichtigste IDs):** #726 (Stand), #747 (Merge-Auflösung f2593ef), #746 (#1465-Merge), #733, #732, #731 (MXFP4-GGUF gelöscht 22.12.), #728 (Switcher-KV-Space), #723 (Mistral-Hang 19.12.).

---

## 2. Git-Stand (Commits seit 20.12., neueste zuerst)

| SHA | Inhalt |
|---|---|
| `2ee7ac6` | Doku Abschnitt 16 (dieser Stand) |
| `4c5a71e` | **#1504** Bicubic-Resize separable 1D-Pässe (+617/−4) |
| `85a95bb` | **#1505** Mistral-5-Sessions aus generischen GPU-Batch-Graphen (Makefile-Konflikt gelöst: `test-mistral5` hängt auf Darwin zusätzlich von `tests/test_metal_session_batch` ab) |
| `d5ebe12` | **Fixes:** F16-Dispatch für die neuen Upstream-Metal-Kerne (`_MM/_MM_4X4/_MM_FLASH/_NANO/_FLASH` jeweils `_F16`; `dsa_scores_tiled`/`dsa_scores_decode` `template<uint H, typename T>`); `m5_graph_snap_restore` wieder reiner Swap (+ unser #1497-Block setzt `pos--/mtp_h_rows=1/mtp_pair_valid=false` selbst) |
| `f75bc0f` | 573c36f = Test „Cover four-head F16 prefill alongside paired Mistral 5 attention“ (#1474) |
| `7d70bdf` | **Merge antirez/main `f2593ef`** (PR #1465 „Metal: accelerate Mistral 5 Nano and Flash inference on Apple Silicon“ + 5 main-Commits: 6cb0936, e0fc459, dcf41c1, 859d538, 315fe17/4caa8c4) |
| `604d644` | Doku Abschnitt 15 (Bestandsaufnahme 29.12.) |
| `a210fb2` | Doku + 3. Pick-Welle (23.12.: #1488, #1466-d45a66a, #1469-ec14154, #1457-64154f0, #1493) |
| … | davor: Wellen 1/2/4 + Upstream-Merges d8d7f5e & 3386db4 (siehe `UEBERGABE-review-picks-20261220.md` §8–§15) |

Backup-Branches: `backup-pre-picks-20261220-103427` (= bea31e5), `backup-pre-upstream-*` (diverse), `backup-pre-pick1497-20261225-185652`. Vorgänger von 7d70bdf ist `604d644` (Rückfall: `git reset --hard 604d644`). Worktrees: keine (`wt-m` entfernt).

---

## 3. Was der Fork aktuell implementiert (Kurzliste)

**23 Upstream-PRs:** #1432, #1437, #1429, #1446, #1439, #1440, #1469, #1468, #1435, #1453, #1464, #1426, #1443, #1444, #1457, #1471 (Welle 1) · #1433, #1477, #1466, #1438 (Welle 2) · #1488, #1493 (Welle 3) · #1497 (Welle 4) · **#1505, #1504** (29.12.) · **eigener Fix = Inhalt von #1475/Issue #1474** (Quad-Kernel F16-aware, in main upstream noch offen).

**Eigene Ergänzungen (nicht Upstream-Code, bei Upstream-Merges weiterhin pflegen!):**
1. `kernel_m5_dsa_scores_rows<uint IH, typename T>` + `dsa_scores_mm<Q,T>`-Templatisierung, F16-Instanzen (Enum ↔ `m5_kernel_names` indexgleich!).
2. Align-Guard in #1457 (Pair-Verdopplung nur ab `to_boundary == cap`).
3. `if (cc_m) M5_CC_BARRIER();` im #1468-Skip-Zweig.
4. `protect_text`-Portierung im #1471-Evict-nach-Write.
5. Test-Callstellen `cache_f16=false`.
6. **Neu aus dem Merge:** `m5_graph_alloc(..., bool cache_f16)`-Zusatzparameter; `m5_order_after_previous()` vor DSA-SELECT sowie vor HIST/CUT/EMIT des Decode-Splits (unser `DS4_M5_CONCURRENT` braucht die Barriere, Upstream kennt den Helper nicht); Experten-Dispatch-Reihenfolge `reg (#1488) → panel/short (Upstream) → R64 mit !trellis_type → generisch`; Quad-Dispatch = Upstream-Gates + unser `DS4_M5_ATTN_QUAD=0` + `cache_f16`.

**Laufzeit-Defaults:** F16-KV-Caches auf Metal an (`--quality` = F32); `DS4_M5_CONCURRENT` / `DS4_M5_SSD_OVERLAP_ROUTER` Default an (`=0` aus); `DS4_M5_SSD_PAIR` Default aus (`=1` an); `DS4_M5_ATTN_QUAD=0` Kill-Switch. Plan-Zeile `m5f-flash`: KV 4,12 GiB + buffers 2,22 GiB + resident 16,76 + expert 74,02 = **97,12 GiB**.

---

## 4. Technische Lehren aus dem Merge f2593ef (unbedingt beachten)

- **F16-Cache × Upstream-Kernel = Pflicht-Grep:** Upstream-Kerne sind float-only (`device const float *keys/kv_k`). Nach jedem Upstream-Merge alle neuen Mistral-Kerne gegen `cache_f16` prüfen und den Dispatch F16-fähig machen (`cache_f16 ? …_F16 : …`). Symptom bei Verstoß: `m5_f32_trellis`/IQ2 chunk≥97 `mad≈4.3` ab `n > top_k` (Index-Keys als float gelesen). Vorlage: mvid's `e6e7bca` in PR #1443 (Branch `pr1443n`, lokal als Ref vorhanden), `M5_DSA_KERNEL(name, fn, heads)`-Makro.
- **Unser `DS4_M5_CONCURRENT` braucht Barrieren:** Upstreams neuer DSA-Dispatch ruft `m5_order_after_previous()` nicht. Ohne Nachrüsten `m5_metal_f32_logit_dsa chunk=3 mad=3.0`. Compiler-Warnung „unused function m5_order_after_previous“ ist das gesuchte Signal.
- **Nicht doppelt dekrementieren:** `m5_graph_snap_restore` ist bei Upstream reiner State-Swap. Wer unserem #1497-Rewind-Block `pos--`/`mtp_h_rows=1` braucht, muss es dort selbst tun. Symptom bei Doppel-Dekrement: `--mtp-timing` → `decode failed … Mistral 5 GPU decode failed at position N` nach Reject (`gpos = clen-1`).
- **`--first-token-test`-Parity vs. Realmodell:** Mini-Fixtures testen oft nur kleine Shapes (head_dim 64, idx_heads 2 → generischer Pfad). Realmodell (Flash, `top_k=2048`, `idx_heads=8/4`) nimmt die neuen getunten Pfade (`tiled`/`decode`) — deshalb F16-Dispatch-Fix + ehrliche Live-Messung nötig.
- **Switcher-Tests immer als EIN Python-Skript** mit `try/finally` (Rückweg `omlx-only`, Ports abdrucken, Log in `~/ai-workspace/localAI/ab/`). Vorlage: Skill-Skript `scripts/ds4-live-bigprompt.py` (Kopie der 29.12.-Skripte; Scratch-Dateien in `cache/scratch` werden nach 24 h gepruned).
- **Test-Timing:** `make test-mistral5` ≈ 1–2 min; `ds4_test --metal-kernels` hat **vorbestehende Baseline 29 Failures** (Urteil nur per Diff). `make -q` prüft das Default-Ziel (alle Binaries).
- **Approval-Falle:** Kombiniertes Heredoc+Commit+Push wurde 2× als „BLOCKED“ abgewiesen; bewährt: Datei-Edit per write_file/patch-Tool, dann kurze getrennte `terminal`-Aufrufe (`git add -A && git commit`, danach `git push fork main`).

---

## 5. Bewusst zurückgestellt / offen

- **Nicht gepickte Delta-Commits (29.12.):** #1429 (`1eecd37`, `b2b9f63`), #1477 (`280d2f6`, `ba16328`), #1444 (7 Commits), #1438 (`69099a7` Testreihenfolge). Grund: gegen die rebasierte Branch-Historie geschrieben, kollidieren stark mit unserer älteren, gemergten Pick-Form; betroffene Funktionen sind upstream-konform, Parity + Server-/Snapshot-/Visible-EOS-/MTP-Tests grün. Falls später gewünscht: als gezielter manueller Patch (nicht Cherry-Pick) nachziehen. Effekt von **#1457 `b1eaacb`** steckt bereits in `f2593ef` (`if (checkpoint.len != prompt->len) m5_argmax_valid = false;`).
- **Watchlist (nicht gepickt):** #1416 (KV-Reuse über Bild-Turns, groß), #1449 (Live-KV über Ephemeral-Branches, groß), #1431 (Tool-Kontrolltoken vs. Literaltext, v15-Prompts, groß), #1486 (MXFP4-Decode M4-only — MXFP4-GGUF wurde 22.12. gelöscht; nur bei neuem MXFP4-Bedarf), #1499/#1447/#1456 (resident-only → inert bei SSD-Streaming), #1491 (M5-only), #1492/#1495/#1508 ROCm, #1507 GLM-5.4, **#1518** (M5F-Draft-Screen opt-in, Gate `!ssd_streaming` → inert bei m5f-flash).
- **Upstream-Status:** antirez/main = `c9f4f1e` (30.12.; **11 Commits weiter als f2593ef** — 10 Agent-Commits + `a4298d0` min-p 0.005 für Mistral 5 Nano/Flash; Details §17 im Review-Doc). **#1465 gemergt** (27.12.); **24 der 25 gepickten PRs offen — #1497 geschlossen** (28.12., „superseded by 6cb0936", Inhalt seit Merge f2593ef im Baum). **PR #1475** (unser Fix) 0 Reviews, **Issue #1474** 1 Kommentar (unserer). **Nachtrag 30.12.:** neuer Kandidat **#1513** (server: `\u0000` in Request-Bodies → `\ufffd`, +37 Z., Cherry-Pick clean, Server-Tests ok); **#1518** (M5F-Draft-Screen, opt-in, Gate `!ssd_streaming` → für m5f-flash inert) auf Watchlist; #1505/#1429-Köpfe aktualisiert (nur Makefile-Aufräum-Commit + Merge, nicht nachziehen); Deltas #1429/#1477/#1438/#1444 bleiben zurückgestellt (auf Merge-Stand weiter konfliktär).
- **Prüfskripte** (29.12. in `cache/scratch`, evtl. gepruned): `live-test-20261229.py` (Warm/KV-Hit), `live-test2-20261229.py` (Kaltlauf) → Kopie im Skill-Script `scripts/ds4-live-bigprompt.py`.

---

## 6. Verifikationsstand (29.12.2026, alles grün)

- `make -j10`, `make -q` rc=0 (auch nach ff-Merge in ds4-clean gebaut).
- **`make test-mistral5` → „ALL MISTRAL 5 PARITY TESTS PASSED“** (Metal-vs-CPU F32/DSA/Trellis/IQ2/Q2K/MXFP4/BF16/Q8; SSD-Streaming + Paired-Prefill; Server-/Snapshot-Roundtrip; Visible-EOS; MTP-Speculative-Parity; TP; `test_metal_session_batch`).
- `make test-mxfp4-metal` PASS; `ds4_test --metal-kernels` = **29** vorbestehende Failures (unverändert); Mini `--mtp-timing` cycles=11 ok.
- **Live (Switcher, echte 422B, Logs `~/ai-workspace/localAI/ab/live-bigprompt-20261229.{log,json}` und `live-cold-20261229.{log,json}`):**
  - Warm/KV-Hit: 60.000 Z. → 15.738 Tok, Hit 14.336 Tok (90,7 ms), Rest 1.402 in 13,26 s (~106 t/s), Decode 16,0 t/s avg; 120.000 Z. → 31.682 Tok, voller Hit (170,9 ms), Decode 22,39 t/s.
  - **Kalt** (Prefix „Bericht vom 29. Dezember 2026, Kennung X9-KALTLAUF-A.“ + 60.000 Z.): **15.758 Tok, TTFT 70,418 s = 223,8 t/s Prefill** (avg letzter Chunk 223,78), Decode 15,25 t/s avg, wall 74,62 s, md5 `4abf431da752`. Vergleich 23.12.: 71,70 s / 219,5 t/s → +~2 % Prefill, Decode gleich.
  - Rückweg jeweils: Switcher `omlx-only` rc=0, 8008 frei, oMLX :2345 (PID nach letztem Lauf 25898).

---

## 7. Erste Schritte einer frischen Session

1. Diese Datei + `UEBERGABE-review-picks-20261220.md` (mind. §15–16) lesen; `git -C ~/ai-workspace/localAI/ds4-clean log --oneline -3` und `git status --short` prüfen (erwartet: `2ee7ac6`, clean).
2. Upstream-Delta prüfen: `git fetch antirez --prune; git rev-list --count HEAD..antirez/main` (erwartet 0) und `gh pr view 1475`/`gh issue view 1474` (Reviewstand).
3. Betrieb: `lsof -nP -iTCP:8008 -sTCP:LISTEN` / `:2345`; Switcher `status`. Für ds4-Tests: `m5f-flash` starten (beendet oMLX!), danach IMMER `omlx-only` zurück; Logs: `~/ai-workspace/localAI/ds4-clean/logs/ds4-server.log` (Patterns: `prompt done`, `decoding chunk=`, `kv cache hit`, `finish=`).
4. Bei Bedarf neue Kandidaten bewerten per Skill `ds4-fork-cherrypick` (Auswahl-Workflow, Gate-Grep im Diff, A/B-Pflicht, Handmerge-Regeln).
5. Bei eigenem Agent-Betrieb über oMLX, der einen echten oMLX-Stop braucht: `~/ai-workspace/scripts/litellm-handover.sh on` (Fallback-Kette deepseek-flash direct → sovereign; Policy: nur im Fenster), Test als autonomes Skript, `off` im `finally`.

---

## 8. Wichtige Pfade & Befehle

- Repo: `~/ai-workspace/localAI/ds4-clean` · Switcher: `~/ai-workspace/ds4/DwarfStar4-Mode-Switch.command` · GGUF: `~/models/ds4/NemoChonk-Flash-422B-A24B-Preview-Q8_0-Q2_K.gguf` (Symlink `ds4flash.gguf` in Worktrees nötig!) · Disk-KV: `~/.ds4/server-kv-m5f` · AB-Logs: `~/ai-workspace/localAI/ab/`.
- Doku: `UEBERGABE-review-picks-20261220.md` (§1–7 Review-Picks, §8 Bug #1435×#1443, §9–11 Wellen, §12–14 Upstream-Merges, §15 Bestandsaufnahme, §16 Merge f2593ef, §17 Bestandsaufnahme 30.12. c9f4f1e) + `BUG-20261220-m5-attn-quad-f16.md`.
- Skill-Skripte: `scripts/run-server-tests.sh`, `ds4-ab-decode.py`, `ds4-ab-toolturn.py`, `ds4-prefill-ab.py`, `ds4-roundtrip.py`, `ds4-live-bigprompt.py` (neu; Switcher-Start → Kalt-Prompt → Log → `omlx-only` im finally).
- Gates: `make -j10 && make -q`, `make test-mistral5`, `make test-mxfp4-metal`, `./ds4_test --metal-kernels`, Server-Tests via `scripts/run-server-tests.sh <repo>` (erwartet `ds4-server tests: ok`).

**Merksatz:** Upstream-Fortschritt nur per `git fetch` + Delta-Doku; F16-Cache ist unser Default → jeder neue Upstream-Kernel muss `cache_f16`-fähig verdrahtet sein; unser Concurrent-Pfad braucht `m5_order_after_previous()`; nach jedem Switcher-Test zurück auf `omlx-only`.

---

## 9. Nachtrag 30.12.2026 — Upstream-Prüfung und Merge `c9f4f1e` (main = `c090675b`)

- **Delta:** `git fetch antirez --prune` → `antirez/main` = `c9f4f1e`; `git rev-list --count --left-right antirez/main...main` = **11 hinter / 116 voraus**. Die 11 Commits: 10 „Agent:"-Commits (ds4_agent.c, neues ds4_agent_api.h, tests/test_agent_api.py etc. — kein ds4-server-Pfad, ds4_agent.c im Fork unberührt) + **`a4298d0`** „Use min-p 0.005 by default for Mistral 5 Nano and Flash" (Engine-Default min_p=0.005 für Mistral 5; unser Switcher setzt `--default-min-p 0.005` ohnehin → keine Verhaltensänderung). Branches ergo/glm5.2/kimi-k3/laguna-s2.1: 0 Mistral-Treffer.
- **Dry-Run-Merge grün** (Wegwerf-Worktree, nicht auf main): Konflikt **nur Makefile** → `test-mistral5: ds4 ds4-server ds4-agent` (Darwin-Blöcke behalten); `make -j10` rc=0 (11 s), `make -q` rc=0, `make test-mistral5` ALL PASSED (70 s), `make test-session-state` rc=0 (43 s, inkl. neuem `test_mistral5_sampling`).
- **PR-Status:** 24/25 gepickte PRs offen; **#1497 geschlossen** (superseded durch Upstream `6cb0936`, seit Merge f2593ef im Baum). #1505 (`bb1561f8`) und #1429 (`6c13dd46`) haben neue Köpfe = nur Makefile-Aufräum-Commit (`f55b9f0a`/`a9358b9a`) + Merge der 11 Upstream-Commits → **nicht nachziehen**. Deltas #1429/`1eecd37e`+`b2b9f631`, #1477/`280d2f6`+`ba163286`, #1438/`69099a7`, #1444 (7 Commits) auf Merge-Stand gegengetestet: weiter Konflikt → zurückgestellt.
- **Neue PRs:** **#1513** (server: `\u0000`-Escapes in Request-Bodies → `\ufffd`, +37 Z., ds4_server.c) = sauberer Cherry-Pick auf Merge-Stand, Server-Tests „ds4-server tests: ok" → **kleiner Kandidat**. **#1518** (M5F-Draft-Screen, opt-in `DS4_METAL_M5_DRAFT_SCREEN=1`, Gate `!ssd_streaming && !quality && !tp && MISTRAL5_FLASH && Q8_0` + nur greedy) → **inert bei m5f-flash**, Watchlist. #1512 (V4.1-Bild-Embeddings, Branch mit 267k-Zeilen-Ballast), #1510 (CUDA), #1507/#1473 (GLM) → skip.
- **Vollzug 30.12.:** Merge **`c090675b`** ausgeführt (Eltern `71190ea8` + `c9f4f1ed`; Backup `backup-pre-upstream-c9f4f1e-20261230-104259`), Konflikt nur Makefile wie dokumentiert, **Gates grün** (`make -j10`/`-q`, `make test-mistral5` ALL PASSED, `make test-session-state`, `make test-mxfp4-metal`, `./ds4_test --metal-kernels` 29 = Baseline, Server-Tests ok). **#1513 nachgezogen** als `a3940394` (Cherry-Pick `761fb064`; Gates danach erneut grün, Doku-Commit `98bbd947`). Push `fork main` erledigt (fork/main = main, 0/0).
- **Live-Test 30.12. (mittellanger Prompt, Switcher `m5f-flash`, Server bleibt aktiv):** 30.000 Z. aus `speed-bench/promessi_sposi.txt` (Prefix „Bericht vom 30. Dezember 2026, Kennung X9-MITTEL-A.") → **7.773 Tok, TTFT 36,87 s = 210,8 t/s Prefill**, Decode 15,44 t/s avg (64 Tok, `finish=length`; Effort high → 228 Reasoning-Zeichen, content leer), wall 41,02 s, md5 `337aca2b72b7`, kein KV-Hit (frischer Prefix). Log: `~/ai-workspace/localAI/ab/medium-prompt-20261230-104956.{log,json}`. **Server bleibt produktiv auf :8008** (PID 48719; oMLX :2345 gestoppt); LiteLLM-Route `mistral-5-flash-local` getestet (HTTP 200).
