# Übergabe: ds4-clean Mistral-5-Pick-Stapel — Review-Auftrag

**Datum:** 20.12.2026 · **Repo:** `~/ai-workspace/localAI/ds4-clean` (Branch `main`, Fork `cropduster/ds4` = `5acf2a3`, gepusht)
**Zweck:** Code-Review eines externen LLM über 34 Pick-Commits, davon 5 mit handaufgelösten Konflikten und 5 vom Reviewer zu prüfenden **eigenen Ergänzungen** des Agenten.

## 1. Betrieblicher Kontext (Bestimmungsgröße aller Picks)

Mac Studio M4 Max, 128 GB unified memory, **Metal-only** (CUDA/ROCm-Pfade inert). Produktivprofil `m5f-flash`: Mistral 5 Flash 422B **Q2_K-Experten**, `--ssd-streaming` (~11.000 Expert-Slots), `--ctx 262144`, `--mtp`, TOOLS, Vision-Encoder in der GGUF, Disk-KV `~/.ds4/server-kv-m5f`. Agent-Traffic streamt über LiteLLM. Bekannter Vorfall: Metal-Hang 19.12. beim Decoding nach speculative boundary rewind (`server_generation_rewind → ds4_session_sync → m5_graph_forward_tokens`).

## 2. Was gelandet ist

Basis: `bea31e5` = Merge antirez/main `dd23541` (4 Upstream-Commits, verifiziert: `make -q` 0, Parity ALL PASSED, `ds4_kvstore` vom Merge nicht berührt). Backup-Branchen: `backup-pre-upstream-20261220-*` (vor Merge), **`backup-pre-picks-20261220-103427` = `bea31e5`** (vor Picks). Rollback der Picks: `git reset --hard backup-pre-picks-20261220-103427` + Binaries aus `ds4-server.bak-vor-upstream-*`-Konvention neu bauen.

16 Upstream-PRs (antirez/ds4), 34 Commits (`git log backup-pre-picks-20261220-103427..HEAD`), alle mit `-x`-Provenienz oder PR-Nummer im Commit-Body:

| PR | Zweck | Landing |
|---|---|---|
| #1432 | MTP: drafted stop token nicht im Spec-Zyklus (verhindert Full-Re-Prefill-Rewind — Klasse des 19.12.-Hängers) | sauber |
| #1437 | Streamed Chat: Retry invaliden Tool-Calls (Agent-Stream brach bisher mitten in der Aufgabe) | sauber |
| #1429 | Continued-Disk-Checkpoints nach Prefill/Cancel restaurieren (3 Commits) | sauber |
| #1446 | Bilder bleiben bei angehängtem Tool-Fehler erhalten | sauber |
| #1439 | Clamped-ReLU-Sättigung/Router-Bias-Inf im Griff | sauber |
| #1440 | BF16-Tiled-Matmul-Aktivierungen in F32 (Ursache der Vision-`<unk>`-Läufe) | sauber |
| #1469 | NEON-Vollvokab-Sampling bei top_k≤0 (Server-Default) | sauber |
| #1468 | Index-Queries überspringen, wenn ganzes Prefix dicht in dsa_top_k passt | sauber |
| #1435 | Schnellere Prefill-Kernels, bit-identisch (3 Commits) | sauber |
| #1453 | K/V-Read-Sharing über Kopfpaare im Split-Decode | 1 von 3 Commits; Commits 2+3 heben sich per PR-Eigendesign auf (Diff Commit1→PR-Tip = leer) |
| #1464 | Vision-K/V-Sharing über 4 Metal-Queries | sauber |
| #1426 | SSD-Decode: Router-Overlap + Concurrent Sections + Snapshot-Sizing (4 Commits) | **Handmerge** (Konflikt mit #1468/#1453) |
| #1443 | **F16-Attention-Caches auf Metal als Default** (4 Commits) | **Handmerge** (9 Hunks, 5 Dateien) |
| #1444 | DSA Long-Context: ROWS4/8-Kernel + Split-Top-k HIST/PICK/COUNT/WRITE + MM128 (5 Commits) | **Handmerge** (2 Konflikte) |
| #1457 | SSD-Pair-Prefill, env `DS4_M5_SSD_PAIR=1` opt-in (4 Commits) | **Handmerge** (2 Konflikte) |
| #1471 | KV-Checkpoints nur noch 1× schreiben (Cache-Dir-Tmp statt /tmp-Doppelwrite) | **Handmerge** (Konflikt mit lokalen kvstore-Picks) |

## 3. Eigene Ergänzungen des Agenten — Haupt-Review-Fokus

Diese Änderungen sind NICHT Upstream-Code; ohne sie wäre der Stapel auf DIESER Konfiguration falsch:

1. **`kernel_m5_dsa_scores_rows<uint IH, typename T>`** (`metal/mistral5.metal` + Dispatch in `ds4_metal.m` + Enum/Namensliste `*_ROWS4_F16/*_ROWS8_F16`): #1444 schrieb den Kernel hart auf `float`-Keys; #1443 macht F16-Keys aber zum Metal-Default → ohne Templatierung läge der Decode-Pfad auf Halbdaten als Float (stille Korruption). Review: Instanziierungen ↔ `m5_kernel_names`-Reihenfolge ↔ Enum-Reihenfolge (indexiert!), `float(key[...])`-Konversion.
2. **`kernel_m5_dsa_scores_mm<uint Q, typename T>`** (ebenda): zwei PRs templatisierten denselben Kernel unterschiedlich (`<T>` vs `<Q>`); vereinigt auf `<Q,T>`, 4 explizite Instanziierungen, `M5_CACHE_KERNEL(kernel_m5_dsa_scores_mm)` aus der Makro-Liste entfernt (Makro kann nur 1-Param-Kernel). Dispatch wählt `wide × cache_f16` über 4 Enum-IDs.
3. **Alignierungs-Guard in #1457** (`ds4.c`, Prefill-Schleife): Pair-Verdopplung `step = 2*cap` nur bei `to_boundary == cap` (alignierter Start), sonst Überschießen der Checkpoint-Grenze aus #1429. Kurzer Final-Chunk (`step = rem`) bleibt erlaubt (Prompt-Ende).
4. **Barrier-Portierung in #1426→#1468-Conditional** (`ds4.c`): `if (cc_m) M5_CC_BARRIER();` in den dichten Skip-Zweig (nach idx_q-Layernorm, vor select_keys) hineinkopiert; doppeltes unbedingtes `idx_wi` entfernt.
5. **`protect_text`-Portierung in #1471** (`ds4_kvstore.c`): lokaler Fix b4ee529 (Evict darf den vom nächsten Request geladenen Checkpoint nicht wegwerfen) auf UPs neuen Post-Write-Evict-Aufruf übertragen; Evict-Fehler ⇒ `ok=false` ⇒ `unlink(tmp)`, kein Rename. Review: Log-Pfad und Budget-Semantik nach Evict-nach-dem-Write (UP-Design) vs. Skip-vor-dem-Write (alter lokaler Entwurf) — jetzt: schreiben, dann evictieren, bei Schutztreffer Verwerfen.
6. **`tests/ds4_test.c`**: 4 Call-Stellen aus #1444 um `cache_f16=false` ergänzt (Tests nutzen F32-Synthetic-Caches).

## 4. Verifiziert (Gate-Belege)

- `make -j10` fehlerfrei, `make -q` rc=0; `ds4-server`-md5 `2168d9312ce0e8afb09110055bb2e02d` ≠ Backup `49413aa…` (Build-Beleg).
- `make test-mistral5`: **ALL MISTRAL 5 PARITY TESTS PASSED** — enthält die von #1443 mitgebrachten F16-Chunks (`8-f16/4-f16/1-f16`), SSD-Streaming, MTP-Speculative-Parity, Vision, Server-/Snapshot-Roundtrip, TP.
- Server-Testbinary `-DDS4_SERVER_TEST`: **`ds4-server tests: ok`, rc=0** (Link über alle 13 Objekte inkl. `ds4_metal.m` mit `-fobjc-arc`; Rezept-Skript: `~/.hermes/profiles/studio/cache/scratch/build-server-tests-20261220.sh`).
- Arbeitsbaum frei von Konfliktmarkern; 34 Pick-Commits + 1 Testfix-Commit.

## 5. NICHT verifiziert (bewusst offen — Reviewer-Erwartung)

1. **Kein Live-Test:** ds4 wurde nicht gestartet (oMLX belegt das RAM; Nutzer wechselt das Modell selbst). Damit entfallen: echte Inferenz, TTFT/Decode-Messung, A/B gegen Backup-Binary, KV-Checkpoint-Verhalten am großen Modell, Hängungs-Nachstellung (19.12.-Fall).
2. **Alt-KV-Kompatibilität (F16):** `mistral5_payload_tensor_bytes` serialisiert weiterhin F32 (`sizeof(float)`), Save-Pfad läuft über CPU-State — nach Code-Lektur bleiben alte `~/.ds4/server-kv-m5f`-Checkpoints lesbar, **aber am großen Modell unbelegt**. Erster Start: Plan-Zeile und `kv cache hit`-Zeilen prüfen; bei Payload-Fehlern KV-Verzeichnis leeren (Verlust: Prefill-Zeit, keine Korruption).
3. **`make test` (ds4_test-Ausführung):** nicht gefahren (braucht `ds4flash.gguf`-Symlink auf GLM-Modell, ~97 GB-Load → OOM-Risiko neben oMLX). Bekannte rote Baseline (42 Assertions) — Differenzprüfung steht aus.编译 des `ds4_test.o` ist grün.
4. **GLM-5.3-/V4.1-Profile:** #1440 teilt sich den GLM53-BF16-Matmul-Kernel (auch GLM-Vision betroffen, laut PR positiv), #1426/#1443/#1444 sind Mistral-only. Regressionstests für GLM/V4.1 am Live-Modell stehen aus.
5. **Env-Gate-Doku im Switcher:** `DS4_M5_CONCURRENT`/`DS4_M5_SSD_OVERLAP_ROUTER` sind Default-AN (nur `=0` schaltet ab), `DS4_M5_SSD_PAIR` Default-AUS (`=1` schaltet an), F16-Caches Default-AN auf Metal (`--quality` aus). Switcher exportiert nichts davon; Kill-Switch wäre bei Bedarf nachzurüsten (Bool-Env ist fail-closed im Switcher).

## 6. Offene Punkte / Empfehlung

1. ~~Server-Testbinary-Gate~~ — bestanden (20.12., `ds4-server tests: ok`).
2. Beim nächsten vom Nutzer initiierten Start (`DwarfStar4-Mode-Switch.command m5f-flash` via Switcher, beendet oMLX): Plan-Zeile gegenrechnen (F16 sollte KV bei 262k von ~8,2 auf ~4,1 GiB senken → Plan-Summe sinkt entsprechend), `kv cache hit` auf Alt-Checkpoints prüfen, einen langen Tool-Turn + einen Bild-Turn fahren.
3. A/B (Backup-Binary vs. neu, Decode-Rate + md5 über `content`+`reasoning_content`) nach dem ersten Produktivstart; danach erst über `DS4_M5_SSD_PAIR=1` entscheiden.
4. Watchlist unbearbeitet (bewusst): #1431 (Tool-Prompt-v15, groß, invalidiert KV-Prefixe), #1434 (Greedy-Logits, Handmerge nötig), #1465 (M1-Max-basiert, großer Metal-Overlap), #1425 (V4.1-DSpark, betrifft `v41`-Profil), #1470 (nur `--quality`), #1472 (nur THINK_NONE), #1447/#1456 (nur resident → inert bei SSD-Streaming), #1454/#1428 (nur MXFP4 → inert bei Q2_K), #1473 (nur TP=2 → inert single-GPU).

## 7. Review-Auftrag (konkret)

- Diff-Sicht: `git diff backup-pre-picks-20261220-103427..HEAD` (34+1 Commits).
- Schwerpunkt 1: die fünf eigenen Ergänzungen (Abschnitt 3) gegen die PR-Originale (`git log --format=%B` der `-x`-Commits nennt Upstream-SHAs; PR-Refs `pr1426 pr1443 pr1444 pr1457 pr1471` liegen im Repo).
- Schwerpunkt 2: Enum↔Namenslisten-Konsistenz in `ds4_metal.m` (Indexierung ist still; ein Verrutsch tötet Kernel-Zuordnungen erst zur Laufzeit).
- Schwerpunkt 3: `ds4_kvstore.c` — #1471-Flow (ein Write, Evict vor Rename) im Zusammenspiel mit den lokalen Picks `ce44dd4` (Skip ohne Checkpoint), `680e4f4` (längster Textprefix), `0e3af32` (continued frontiers), `b4ee529` (Schutz).

## 8. Nachtrag 20.12.2026 — Live-Review fand einen Bug in der Kombination #1435 × #1443

Beim Live-Test (`m5f-flash`): nach langem MTP-Decode NaN-Logits („no finite logits at
position 2297"), Session danach dauerhaft vergiftet. Ursache: `kernel_m5_attn_quad`
aus #1435 liest den F16-KV-Cache (#1443 Default) als float; der Quad-Dispatch
(`n_tokens >= 32`) lief vor dem F16-fähigen Pair-Pfad. Behoben durch Templatisierung
des Quad-Kernels (`_f16`-Instanz, Enum/Name/Dispatch). Details, Belege und
Upstream-Status: `BUG-20261220-m5-attn-quad-f16.md`. Review-Kernpunkte aus Abschnitt 7
waren ohne Befund; Plan-Zeile F16 bestätigt (KV 4,12 GiB, 97,55 GiB planned).


## 9. Nachtrag 21.12.2026 — Zweite Pick-Welle (8 neue Commits auf main)

Nach Upstream-Sichtung 21.12.2026 (siehe Issue #1474/PR #1475-Status: alle 16 Picks weiter offen, Fix nicht in main) aufgenommen, Endstand main = Fork = `869ff31`:

| PR / Commit(s) | Was | Anpassung beim Pick | Wirkung (live, M4 Max) |
|---|---|---|---|
| #1453 `78b9adf` → `13ad5ca` | Split-Decode-Lookahead fuer den naechsten sel-Index (nur sparse, grid.z>1) | `tests/ds4_test.c`-Konflikt: top_k-Umbau mit `cache_f16=false`-Arg kombiniert | 20,06 vs 20,03 t/s (Rauschen), md5 identisch |
| #1468 `1432568` → `39efdaa` | V- und Index-Key-Projektion auf Apple gepaart (`m5_mixer_input`) | `ds4.c`-Konflikt: `M5_CC_BARRIER` bleibt im `#ifndef __APPLE__`-Zweig | (im selben A/B-Arm wie #1453) |
| #1433 `d3b21a5` → `0f466a3`, #1477 `661e6c7` → `76e0084` | Tool-Turn-Reuse bei fehlendem `reasoning_content` (visible-prefix) | Kompili-Fix: GLM-Callsite aus #1437 bekommt `&parsed_calls` | Prefill T2: 5 Tok/0,35 s statt 122 Tok/1,20 s (`cached=119`) |
| #1466 `3175a9c` → `843c399` | DSA-Score-Buffer als View in der Expert-Activation-Region, groessere Score-Tiles | `ds4.c`-Konflikt: m5_cache_f16/M5_SSD_PAIR-Block behalten, `mistral5_context_memory_estimate(backend,...)` uebernommen | buffers 2,65→2,52 GiB (planned 97,55→97,43), TTFT 77,46 vs 78,02 s, md5 identisch |
| #1438 `bdda887`+`45e10d6` → `f09e7fc`, `869ff31` | Decode: 3-Stream-Residual, 1024-Thread-Residual, dense keys-only Pfad | Handmerge: `g->cache_f16` im neuen keys-only-Layernorm; Apple-Dedupe (idx_ki-Pairing nur `#ifndef __APPLE__`, #1468 deckt Apple) | 20,65 vs 20,13 t/s (+2,6 %), md5 identisch |

Gates: je Stufe `make -j10` + `make -q` rc=0, `make test-mistral5` ALL PASSED, `ds4_test --metal-kernels` = Baseline (29 vorbestehende Failures) unveraendert, Server-In-File-Tests `ok` (Step2). Nicht nachgezogen: #1444-Nachzuege (M5-only), #1470/#1472/#1456/#1447/#1454/#1428/#1473 (inert/Spezialfall). A/B-Protokolle: `~/ai-workspace/localAI/ab/ab-*20261221*.json`.


## 10. Nachtrag 23.12.2026 — Dritte Pick-Welle (6 Commits)

Upstream-Sichtung 23.12.: `antirez/main` weiter `dd23541` (0 neue Commits, nichts gemergt, alle 20 Picks + #1475 offen). Neu gepickt und live gegated (main = Fork = `2f82916`):

| PR / Commits auf main | Was | Anpassung | Wirkung (M4 Max, Q2_K) |
|---|---|---|---|
| #1488 `73b3866..ab7f667` (6 Commits) | Grouped-Expert-Prefill in Registern (MXFP4 + Q2_K, up/down, resident+streamed), Router-Gate 4 Experten (M4-Default) | konfliktfrei | 15.738-Tok-Prefill **71,54 s vs. 78,84 s = +10,2 %** (220 vs. 200 t/s), md5 identisch |
| #1466 `d45a66a` -> `f6a66ae` | Metal-FFN-Buffer fuer Mixer-Scratch wiederverwenden (Views) | ds4.c-Konflikt: m5_cache_f16/SSD_PAIR-Bloecke + `row_f32` mit `m5_mixer_aux_floats` kombiniert, SSD-Pair-Memory-Zeile erhalten | buffers **2,52 -> 2,22 GiB** (planned 97,12), md5 identisch |
| #1469 `ec14154` -> `c6e831c` | min-p-Cutoff: Gruppen unter Cutoff ueberspringen (Arm64) | konfliktfrei | `test_sampling` OK (2,03x / 7,47x, checksum identisch) |
| #1457 `64154f0` -> `403c02b` | zweites SSD-Residual erst bei Bedarf allokieren, nach Prefill freigeben | Handmerge Sync-Loop: Boundary-/Progress-/Checkpoint-Logik + `mistral5_read_greedy_logits` behalten, rc/break+Cleanup uebernommen | `DS4_M5_SSD_PAIR=1`-Smoke ok (97,38 GiB, md5 identisch) |
| #1493 `102c26d`+`29289f7` -> `16e3b2b`, `2f82916` | BPE-Spans/ASCII-Split (Tekken/Qwen) | konfliktfrei | Tokenizer (Upstream: 2,94 vs. 10,06 ms / 256 KiB) |

Gates: `make -j10`/`make -q` 0, `make test-mistral5` ALL PASSED, `make test-mxfp4-metal` PASS, `make tests/test_sampling` OK, `ds4_test --metal-kernels` Baseline 29 unveraendert. A/B-Logs: `~/ai-workspace/localAI/ab/*20261223*`.

## 11. Nachtrag 25.12.2026 — Vierte Pick-Welle (#1497) + Header-Bereinigung

Upstream-Sichtung 25.12.: main weiter `dd23541`, nichts gemerged, alle 19 Picks offen. Neue PRs: #1495 (ROCm, inert), #1499 (nur resident ohne SSD-Streaming → kein Nutzen im m5f-flash-Profil), #1500 (nur ds4-eval). #1444-Head auf c0bd933 gewandert (M5-only Commit, inert auf M4). HF mistral-5-flash/nano-gguf unveraendert (18.12.).

| Commit | Was | Anpassung | Status |
|---|---|---|---|
| #1497 `1b99da6` → `01e5720` | Rewind eines akzeptierten MTP-Paares ohne Prompt-Replay (Issue #1459): getauschte GDP-/Convolution-Puffer zuruecktauschen, erste Logit-Zeile lesen, Predictor-Cursor wiederherstellen — statt State-Verwurf + Voll-Replay. Trifft die Hänger-Klasse vom 19.12. (server_generation_rewind), komplementaer zu #1432 | konfliktfrei (Auto-merge ds4.c + tests/ds4_test.c), base = dd23541 | gelandet, Offline-Gates gruen |
| `73fb25c` | Verwaiste Deklaration `ds4_gpu_dsv41_shared_gate_up_swiglu_q8_0_tensor` aus ds4_gpu.h entfernt | — | Pick 8b333ab war durch Upstream-V4.1-Speedup (#1073, Merge 4b3aff6) ersetzt worden; nur die .h-Deklaration hatte ueberlebt (kein Kernel, keine Definition, kein Aufrufer im Baum) |

Gates (25.12., oMLX lief parallel — keine Live-Messung am großen Modell): `make -j10` + `make -q` rc=0; ds4-server-md5 `33bf6cdf0936c4c85de67a6c0046f8e2` != Backup `6a91828c6f826fb00d7c680b1bdd96e7`; `make test-mistral5` ALL PASSED (auf final HEAD 73fb25c erneut); `ds4_test --metal-kernels` = Baseline 29 vorbestehende Failures unveraendert; Server-In-File-Tests `ds4-server tests: ok`. Backup: Branch `backup-pre-pick1497-20261225-185652` (= a210fb2) + `*.bak-vor-pick1497-20261225-185652`.

OFFEN (bewusst, Nutzer-Fenster): Live-A/B am M4 Max — derselbe Prompt mit Tool-/Stop-Grenze mitten im akzeptierten Paar, Rewind-Wanduhr vorher/nachher (Fremdmaß M5 Ultra: 26,8 s → 0,2 ms; eigene Messung ist der Beleg), plus md5 über content+reasoning_content gegen Backup-Binary. Erst beim naechsten `m5f-flash`-Start des Nutzers fahrbar (Switcher beendet oMLX).

## 12. Nachtrag 25.12. abends — Upstream-Merge d8d7f5e (6 Commits)

Upstream main zog dd23541 → d8d7f5e (6 Commits: Responses-API-Streaming/Buffering/max_output_tokens, V4.1-Vision-Tiling + Image-Reuse [inert, kein V4.1-Modell], bc4712c Visible-Transcript-EOS-Fix). Kein gepickter PR gemerged. KV-ABI unveraendert (kein VERSION/PAYLOAD-Wechsel) — bestehende Disk-KV-Caches bleiben gueltig.

Merge 16893bb (Dry-Run im Wegwerf-Worktree, dann ff-only auf main; Backup backup-pre-upstream-20261225-195926). Konflikte ds4_kvstore.c/.h, Aufloesung:
- **bc4712c ersetzt unsere visible_suffix_offset-Variante aus Pick 0f466a3 (#1433):** Upstream verallgemeinert (engine-/tokens-basiert, prueft KV-Zustand statt Text, Qwen-Newline), verschiebt den Shift vom Probe an den Consumer (generate_job_inner, 14025). Unsere beiden Probe-Call-Sites liefern seither das rohe visible_len; die KVstore-Restore-Call-Site nutzt Upstreams Signatur.
- **Build-Fehler durch Signaturwechsel:** server_session_sync_multimodal nahm frueher (images, image_count), jetzt (request*, progress*) — unsere Call-Site in append_rendered_suffix_to_live_session angepasst (r, NULL; r ist beim einzigen Aufrufer nie NULL).
- **Unsere zwei test_mistral5_visible_eos-Assertions auf neues Design gezogen** (rohes visible_len am Probe; Shift-Verhalten deckt Upstreams test_server_vision_live_state.py E2E ab).

Gates (Worktree + Produktionsklon je neu gebaut): make -q 0; md5 ds4-server 37e3c8d3... != Backup 7f6bfcdb...; test-mistral5 ALL PASSED; metal-kernels Baseline 29; ds4-server tests ok. Live-Runden-Test (m5f-flash → KV-kalt/hit → 256er-MTP-Decode → Folge-Request → omlx-only) separat protokolliert: ~/ai-workspace/localAI/roundtrip-20261225.log.

## 13. Nachtrag 26.12. — Upstream-Merge 3386db4 (TQ2-Trellis-Engine) + MM64-Trellis-Fix

Upstream main d8d7f5e → 3386db4 (7 Commits): kalibrierte 2-Bit-Trellis-Experten (GGUF-Typen 128=TQ2, 129=TQ2_5) für V4.1 und Mistral 5, ds4-agent-Kompression, HTTP-Upload-Erholung mit 408. Kein eigener PR gemerged. KV-ABI unverändert. HF mistral-5-flash-gguf: neue Datei NemoChonk-Flash-422B-A24B-Preview-Q8_0-TQ2-TQ2_5-layer.gguf (133,75 GiB); README: TQ2 unterbietet IQ2_XXS-Q2_K bei gleicher Größe in der Perplexität, Empfehlung für 128 GB bleibt Q2_K als Start; MXFP4 = Original-Experten.

Merge 205b08d (Worktree-Dryrun, ff-only; Backup backup-pre-upstream-20261226-200520). Konflikte + Auflösungen:
- ds4.c: Union (mtp_pair_valid + LAB_SCALES-Block; quality-Flag + trellis-Erkennung).
- ds4_server.c: Upstreams neue int-Rückgabe von read_http_request übernommen, UNSER server_max_body_bytes (256 MiB, Pick 253dc93) bleibt als Limit; Upstreams 413-Testfall (64 MiB+1) auf 256 MiB+1 gezogen (dokumentierte lokale Abweichung).
- **Eigener Fix 687ffbf (Parity war rot, reines Upstream grün):** kernel_m5_expert_mm64 (Pick #1438) staged über qwen4_mm_stage8 OHNE Trellis-Zweig → Trellis-Modelle lieferten NaN. Trellis-Typen umgehen MM64 jetzt und laufen wie bei reinem Upstream durch kernel_m5_expert_mm (m5_stage8 kann TQ2/TQ2_5). Q2_K/MXFP4-Dispatch unverändert.

Gates (Worktree + Produktionsklon je frisch): make -q 0; md5 ds4-server 90192aea... != Backup 37e3c8d3...; test-mistral5 ALL PASSED inkl. m5_f32_trellis; metal-kernels Baseline 29; ds4-server tests ok. OFFEN: Push auf fork und Live-Runden-Test (roundtrip-Skript, Log roundtrip-20261226.log) — wartet auf Nutzer-Fenster (unbeaufsichtigte Runde).

## 14. Nachtrag 27.12. — Upstream unveraendert, Cloud-Handover fuer Testfenster eingerichtet

Upstream-Pruefung 27.12. vormittags: antirez/main unveraendert auf 3386db4 (kein Sync noetig, Fork 0/0 synchron, kein gepickter PR gemerged). Watch #1465 hat korrekt gemeldet: neuer head f7deb6e, 16 Commits, darunter "Speed up Mistral 5 Flash Q2_K and Nano MTP on Metal" — direkter Kandidat fuer unser Q2_K-Profil, bleibt aber auf der Watch (16 Commits, konfliktreich gegen #1444/#1466/#1453; Pick erst nach Upstream-Merge oder bewusstem Fenster).

Runden-Test 27.12. 09:24 (roundtrip-20261227.log) ok=True: Plan 97,12 GiB, cold 14,9 s, kv-hit 2,4 s, 256er-MTP 15,3 s, Folge 1,8 s, Tool-Turn 3,9 s, Rueckweg omlx-only OK.

**Cloud-Handover (neu):** Damit ein echter Test mit oMLX-Stop die Agent-Session nicht mehr killt, setzt ~/ai-workspace/scripts/litellm-handover.sh on|off einen markierten, zeitlich begrenzten fallbacks-Block (Qwen3.8-Session-Route -> session-handover-cloud -> session-handover-cloud2) und restartet LiteLLM; der Runden-Test faehrt on/off automatisch im finally. Policy 19.12. (keine stillen Cloud-Fallbacks) gilt ausserhalb des Fensters unveraendert. Zielkette nach Nutzerwunsch (27.12., abends): DeepSeek Flash direct (api.deepseek.com, deepseek/deepseek-flash, 1M/8K, tool-call-getestet) -> deepseek-v4-flash-sovereign (Hub-Notnagel); claude-opus-5-5 und gemini-4-neon fielen als Ziele aus (Hub-402, im Mikro-Beweis mit echtem oMLX-Stop live beobachtet), DeepSeek Pro direct wurde per Nutzerwunsch durch Flash ersetzt. End-to-End-Beweis 27.12.: oMLX gestoppt -> Session-Route antwortete ueber Cloud ("HANDBACK-FREI") -> Switcher omlx-only -> Fenster geschlossen, Readiness 200.


## 15. Nachtrag 29.12.2026 — Bestandsaufnahme nach Upstream-Merge #1465 (Fork unveraendert auf 22d2216)

Live-Stand 29.12.2026 14:40: **main = Fork = `22d2216`** (clean; letzter Commit 27.12. 10:39), **108 vor / 24 hinter** `antirez/main` `f2593ef`. Kein ds4-server aktiv (oMLX auf :2345). Im Fork: **23 Upstream-PRs** (16 erste Welle + #1433/#1477/#1466/#1438 + #1488/#1493 + #1497) + eigener Fix #1475 (`2beadec`) + Doku.

### Upstream-Bewegung seit 26.12. (`3386db4` -> `f2593ef`, 24 Commits, davon 5 Merges)
- **#1465 ist gemergt** (27.12. 18:37, Merge `f2593ef`, head `4caa8c4`, 18 Commits): "Metal: accelerate Mistral 5 Nano and Flash inference on Apple Silicon" (GiorgioOppo + mvid), enthaelt die Merges mvid #17 (KV growth Test) und #18 (M5 gate) sowie die Tuning-Commits `f079975` (capability-gated ueber Apple Silicon), `f7deb6e` (Flash Q2_K Prefill + MTP Paare), `1f2f122`/`8d096bd` (Flash DSA-Decode / Prefill+SSD-Expert-Cache M1 Max), `02ea94c`/`df0ad23`/`a02477e`/`cf326af` (Nano/M1 Max), `62b3bc8` (Flash-Gate 4 Tokens, M5 Ultra), `79f3c10` (signed-zero DSA-Keys), `42ca5cd` (Snapshot-Sizing), `a16f111` (KV growth on demand) — und **`4caa8c4` "Restore up-front KV allocation for Mistral 5"**, das die Growth-Checks/Buffer-Copies/Growth-Tests wieder entfernt (Router-Tests + Flash-SSD-Guard fuer TP bleiben).
- 5 direkte main-Commits: `6cb0936` (Prompt-Cache behalten, wenn ein Tool in einem MTP-Paar endet), `e0fc459` (Snapshot-Sizing + Zielverteilung/GPU-Score-Row), `dcf41c1` (aktuelle Scores beim Verlassen des Greedy-GPU-Decodings), `859d538` (ds4-agent: exact thinking loops escapen), `315fe17` (Original-Bilder in ds4-agent-Sessions).
- Sonst kein weiterer Merge seit 20.12.

### Aenderungen an bereits gepickten PRs (alle weiter offen; neu auf `f2593ef` rebased)
| PR | unser Pick-Stand | neuer Head | Delta | Bewertung |
|---|---|---|---|---|
| #1426 | 3 Commits + Snapshot-Commit | `895bb60` | 3 Commits patch-identisch (Rebase), `4ebb6d1` (Snapshot-Sizing) entfallen | beim Merge: Snapshot-Sizing kommt jetzt aus Upstream `e0fc459` |
| #1429 | `4221456` | `b2b9f63` | +`1eecd37`, +`b2b9f63`: Upstream-Logit-Readback/Restore-Pfad nutzen, altes Readback entfernt | nach Upstream-Merge nachziehen |
| #1438 | `45e10d6` | `6a0588b` | +`69099a7` (nur Testreihenfolge) | optional |
| #1443 | `3f918a6` | `e6e7bca` | +`4828b58` (Cache-Konvertierung fuer Upstream-Speicherplaner), +`e6e7bca` (F16-Caches an getunte Metal-Kernels: tatsaechlichen Cache-Typ in Scoring/Quad-Kernels lesen), +`573c36f` (4-Head-F16-Test, deckt #1474) | **zwingend nach Merge** (sonst F16 x getunte Kernels) |
| #1444 | `b20e5e5` | `e4926bb` | +7 Commits: `e7dd915` alter DSA-Dispatch entfernt, `e4926bb` Upstream-Kurzselector + M5-Split, `c0bd933`/`e43a903`/`4651ce5`/`14b0133`/`d8eedbc` (M5 Max/Ultra) | nach Merge; M4 betrifft v.a. die Integrationscommits |
| #1457 | `64154f0` | `b506c21` | +`b1eaacb` (Greedy-Ergebnis beim exakten Prompt-Hit behalten) | klein, nach Merge |
| #1477 | `661e6c7` | `ba16328` | +`280d2f6` (alten visible-key-Helper durch Upstream-Helper ersetzen), +`ba16328` (kompletten Tool-Turn vor EOS-Restore matchen) | nach Merge (bc4712c-Design) |
| #1432 #1433 #1435 #1437 #1439 #1440 #1446 #1453 #1466 #1468 #1469 #1471 #1488 #1493 #1497 | unveraendert | | | keine Aenderung. #1464: 2. Commit `ee69bb4` (Pixtral 16 Queries, M5 Max) nicht gepickt — inert |

### Neue PRs seit 23.12. (Auswahl)
- **#1505** (mvid, 28.12., +34/-13): "Keep Mistral 5 out of the generic GPU batch graphs" — Fix fuer #1496: zwei gleichzeitige Mistral-5-Sessions brechen im Batched-Decode auf Metal ab ("Metal graph raw KV cache is not allocated"). Switcher setzt kein `--batched-session` -> derzeit nicht ausgeloest; kleiner Schutz-Pick nach dem Merge.
- **#1504** (offlineartisan, 27.12., +617/-4): bikubisches Bild-Resize als separable 1D-Paesse (Vision-Preprocessing 19-28x CPU, alle Backends). Kleiner Vision-Gewinn, generisch.
- **#1499** (mvid, 28.12., +221/-5): `--mistral5-live-checkpoints` (opt-in) — Live-Checkpoints nach Prompt-Edits; nur resident, ohne SSD-Streaming -> fuer m5f-flash inert.
- **#1447** (mvid, 29.12., +168/-7): Shared+Routed Experts in einer Concurrent Section (gestackt auf #1426) — SSD-Streaming behaelt alten Dispatch -> inert.
- **#1456** (mvid, 28.12., +49/-3): `DS4_M5_MTP_LOOKUP=1` History-Draft — resident only, SSD-Streaming aus -> inert.
- **#1431** (mvid, 28.12., +1455/-259): Tool-Kontrolltoken vs. Literaltext, v15-Prompts — Korrektheit Tool-Calls, gross -> Watchlist.
- **#1416** (jackygurui, 29.12., +1200/-26): KV-Reuse ueber Bild-Turns/Checkpoint-Eviction (fixes #1424; Vision-Sessions verlieren nach erstem Bild cached_tokens) -> Watchlist.
- **#1449** (jackygurui, 29.12., +1304/-171): Live-KV ueber Ephemeral-Branches/Cancel (fixes #1448) -> Watchlist.
- #1507 GLM-5.4, #1508/#1495/#1492 ROCm, #1500 eval, #1478 Tokenize-API, #1491 M5-only, #1486 MXFP4-M4-Decode (weiter offen; nur fuer MXFP4-Profil) — nicht picken.

### Empfehlung
1. `antirez/main` `f2593ef` in den Fork mergen. Dry-Run `git merge-tree --write-tree main antirez/main`: Konflikte in **ds4.c, ds4_metal.m, metal/mistral5.metal, tests/ds4_test.c** (Auto-Merge u.a. Makefile, ds4_gpu.h, ds4_help.c, ds4_kvstore.h, tests/test_session_state.c).
2. Danach die neuen Commits nachziehen: #1443 (zuerst, F16-Kompatibilitaet mit #1465) -> #1429 -> #1477 -> #1457 -> #1444 -> #1438-Test.
3. Kandidaten: #1505 (klein), #1504 (optional Vision), #1486 (nur MXFP4); #1416/#1449/#1431 auf Watchlist.
4. Unveraendert offen: PR #1475 (0 Reviews), Issue #1474 (1 Kommentar, unserer).

## 16. Nachtrag 29.12.2026 abends — Upstream-Merge f2593ef + Fixes + #1505/#1504 + Live-Verifikation

**main = Fork = `4c5a71e`** (gepusht, Arbeitsbaum clean, Worktree `wt-m` entfernt). Commits seit 604d644:
`7d70bdf` Merge f2593ef (#1465 + 5 main-Commits) → `f75bc0f` 573c36f (4-Head-F16-Test, #1474) → `d5ebe12` Fixes → `85a95bb` #1505 → `4c5a71e` #1504.

### Merge-Aufloesung (`7d70bdf`, Konflikte: ds4.c 14, ds4_metal.m 9, metal/mistral5.metal 9, tests/ds4_test.c 2)
- `metal/mistral5.metal`: Enum/Names-Union (unser `mm128(_f16)` + Upstream `mm_4x4/flash/nano/flash/hist/cut/emit`); Quad-Kernel = **unsere F16-templatisierte Variante** (Upstream-Variante gleiche Mathematik); Experten-Teil = Upstream (`m5_expert_mm_t<Q>` + Panel/Short/Flash-Panel) + unser einzigartiger Block (`m5_expert_tile_r`, `kernel_m5_expert_mm64`, `m5_block_pairs<Q>`, `kernel_m5_expert_mm_reg<Q>`) wieder eingefuegt; alte DSA-Split-Reste (`select1024`-Instanz, unsere `dsa_hist/pick/count/write`) entfernt; Select = unsere Templated-Fassung (template<uint Threads> wiederhergestellt).
- `ds4_metal.m`: Listen je 75, deckungsgleich; DSA-Dispatch/Select = Upstream-Flow; Quad-Dispatch = Upstream-Gates + unser `DS4_M5_ATTN_QUAD=0`-Switch + `cache_f16`; Experten-Dispatch: unser `reg`-Frühausgang → Upstream `panel`/`short` → unser `R64`-Guard (`!trellis_type`) → Upstream generisch; `tiles`-Formel zusammengeführt. **`m5_order_after_previous()`** vor SELECT sowie vor HIST/CUT/EMIT des Decode-Splits ergaenzt (unser `DS4_M5_CONCURRENT`-Pfad braucht die Barrieren; Upstream kennt den Helper nicht).
- `ds4.c`: Upstream-`m5_graph_alloc(g,m,w,…)`-Signatur + zusaetzlicher Parameter `bool cache_f16` (Call-Sites `m5_cache_f16(e->backend, e->quality)`); `m5_ensure_logits` statt unserem `mistral5_read_greedy_logits[_or_invalidate]`; `m5_restore_first_token`-Reject-Pfad (Upstream); Sync-Loop kombiniert (Upstream-Zeile `checkpoint.len != prompt->len` + unsere Checkpoint-/SSD-Pair-Logik + `m5_ensure_logits` am Ende); C6 `cpu_ok`-Klammer + Bild-Resets; C7 unser `DS4_M5_F32_TOK`-Pfad + Upstream `dense_gemv`-Gate.

### Fehler + Fix (`d5ebe12`)
1. **F16-Jagdfehler im Merge-Zustand:** `m5_f32_trellis`/IQ2 chunk=97 `mad≈4.3` ab Token 65/66. Ursache: fuer Mini-Pfade (`idx_heads=8, dim=128, top_k=65`) griff Upstreams Zweig `M5_K_DSA_SCORES_MM` — float-only, las den F16-Index-Key-Cache als float (ab `n > top_k`). Fix: DSA-Dispatch F16-faehig (`…_F16` fuer MM/4X4/FLASH/NANO/FLASH), Enum/Names um 4 `_F16`-Kerne ergaenzt, `dsa_scores_tiled`/`dsa_scores_decode` auf `template<uint H, typename T>` + `float(key)` umgestellt (`M5_DSA_KERNEL`-Instanzen). (Inhaltlich mvid's 4828b58/e6e7bca aus #1443; voller Cherry-Pick kollidiert stark → gezielt die noetigen Teile uebernommen.)
2. **MTP-Rewind-Doppel-Dekrement:** `decode failed ... position 27` nach Reject (`gpos=26` statt 27). Ursache: unser #1497 erweiterte `m5_graph_snap_restore` um `g->pos--; mtp_h_rows=1; mtp_pair_valid=false`, Upstreams neues `m5_restore_first_token` dekrementiert zusaetzlich. Fix: `m5_graph_snap_restore` wieder reiner Swap (Upstream-Form); unser #1497-Rewind-Block macht `g->pos--; mtp_h_rows=1; mtp_pair_valid=false;` jetzt selbst.

### Picks
- **#1438** `69099a7` (nur Testreihenfolge) — zurueckgestellt; **#1457** `b1eaacb` — Effekt steckt bereits in Upstream `f2593ef` (Zeile `if (s->checkpoint.len != prompt->len) s->m5_argmax_valid = false;`); **#1443** `4828b58`/`e6e7bca`/`573c36f`: 573c36f gepickt (`f75bc0f`), Meta-Fixes aus e6e7bca in `d5ebe12`; **#1429** (`1eecd37`, `b2b9f63`), **#1477** (`280d2f6`, `ba16328`), **#1444** (7 Commits) — **nicht gepickt**: die Branch-Commits sind gegen die rebasierte Branch-Historie geschrieben und kollidieren stark mit unserer aelteren (gemergten) Pick-Form; die betroffenen Funktionen sind durch den Merge bereits upstream-konform, Parity + Server-/Snapshot-/Visible-EOS-/MTP-Tests sind gruen. Bei Bedarf spaeter als gezielter Patch nachziehen.
- **#1505** `92f86d6` → `85a95bb` (Konflikt nur Makefile: `test-mistral5` haengt auf Darwin zusaetzlich von `tests/test_metal_session_batch` ab — kombiniert mit unserem `ds4 ds4-server`).
- **#1504** `1a6d4da` → `4c5a71e` (Bicubic-Resize 1D-Pass, +617/-4; clean).

### Gates (29.12.)
`make -j10`/`make -q` rc=0; **`make test-mistral5` ALL PASSED** (inkl. Trellis, SSD-Paired-Prefill, Server-/Snapshot-Roundtrip, Visible-EOS, MTP-Speculative-Parity, TP); `make test-mxfp4-metal` PASS; `ds4_test --metal-kernels` Baseline **29** unveraendert; Mini-`--mtp-timing` ok (cycles=11).

### Live-Verifikation (Switcher, zweimal, jeweils Rueckweg `omlx-only`; Logs `~/ai-workspace/localAI/ab/live-*-20261229.{log,json}`)
- Lauf 1 (bestehender KV-Bestand, gleiche Prompts wie 23.12.): 60.000 Z. → 15.738 Tok, KV-Hit 14.336 (90,7 ms), Rest 1.402 Tok in 13,26 s (~106 t/s), Decode 16,0 t/s avg (64 Tok), wall 17,35 s; 120.000 Z. → 31.682 Tok, **voller KV-Hit** (170,9 ms), Decode 22,39 t/s (32 Tok), wall 1,62 s. Danach 8008 frei, oMLX :2345 (PID 25348).
- Lauf 2 (**kalt**, neuer Prefix „Bericht vom 29. Dezember 2026, Kennung X9-KALTLAUF-A." + 60.000 Z.): **15.758 Tok → TTFT 70,418 s = 223,8 t/s Prefill** (letzter Chunk 199,33/avg 223,78 t/s), Decode 15,25 t/s avg, wall 74,62 s, md5 `4abf431da752`. Vergleich 23.12.: 15.738 Tok, 71,70 s, 219,5 t/s → **~+2 % Prefill trotz +20 Tokens**, Decode unveraendert. Danach Switcher `omlx-only` rc=0, 8008 frei, oMLX :2345 (PID 25898).

## 17. Nachtrag 30.12.2026 — Bestandsaufnahme Upstream c9f4f1e (11 Commits), Kandidaten #1513/#1518, #1497 geschlossen

**Live-Stand 30.12.2026:** `main` = Fork = **`810649f`** plus Doku-Nachtrag §17 (dieser Commit; Code unverändert seit 810649f; 810649f ist der Doku-Commit der 29.12.-Übergabe — §1 der Übergabedatei nennt noch 2ee7ac6). Gegen `antirez/main` **`c9f4f1e`**: **11 hinter / 116 voraus** (Upstream-Bewegung 28.12. 16:54 bis 29.12. 21:11, keine Merges). Kein ds4-server (8008 frei), oMLX :2345. **24 der 25 gepickten Upstream-PRs offen — #1497 ist geschlossen** (28.12., „superseded by 6cb0936 on main": Inhalt steckt seit Merge f2593ef in unserem Baum; lokaler Pick `1b99da6` bleibt vorerst unverändert). Eigener PR #1475: 0 Reviews; Issue #1474: 1 Kommentar (unserer).

### Upstream-Bewegung `f2593ef` → `c9f4f1e` (11 Commits, 14 Dateien, +2187/−226)
- **Ein Commit mit Server-/Modellrelevanz:** `a4298d0` „Use min-p 0.005 by default for Mistral 5 Nano and Flash" (+30/−11: README, docs/MODELS.md, docs/SERVER.md, ds4.c, ds4_help.c, tests/test_session_state.c + neuer `test_mistral5_sampling`): `ds4_apply_qwen4_sampling_defaults` setzt für Mistral 5 (Nano **und** Flash) min_p=0.005, wenn nicht explizit gesetzt (vorher nur Nano 0.005, Flash DS4_DEFAULT_MIN_P=0.05); explizite Werte inkl. 0 bleiben. **Für unser Profil keine Verhaltensänderung** — der Switcher setzt `--default-min-p 0.005` (M5F_MIN_P) ohnehin; der Engine-Default ist jetzt nur auch ohne Flag konsistent.
- **10 „Agent:"-Commits** (antirez; ds4_agent.c, neues ds4_agent_api.h 1139 Z., tests/test_agent_api.py 345 Z., tests/test_agent_compaction.py, tests/test_mistral5_parity.py +26 Z. `test_agent_prompt`, Makefile/ds4_help.c/README/QA): c380053, 2be6726, 33b631a, 9591ffd, 93e877f, 689f28b, c6a5d06, e3ebba9, 281baea, c9f4f1e. Kein ds4-server-Pfad betroffen; `ds4_agent.c` ist im Fork unverändert (kein Konflikt).
- **Branches:** ergo +46, glm5.2 +9, kimi-k3 +16, laguna-s2.1 +17 — alle **ohne Mistral-Treffer** (`git log main..antirez/<b> | grep -ci mistral` = 0); ds4f-mxfp4/glm-5.3-flash/responses-api +0. Keine Aktion.

### Dry-Run-Merge (Wegwerf-Worktree, 30.12., nicht auf main übernommen)
- Konflikt **nur Makefile** (`test-mistral5`: unser Darwin-Block `tests/test_metal_session_batch` + `ds4 ds4-server` vs. Upstream `ds4 ds4-agent`). Auflösung: `test-mistral5: ds4 ds4-server ds4-agent`, Darwin-Blöcke (`tests/test_metal_session_batch`, später `ds4_test`) unverändert. Alle anderen gemeinsamen Dateien Auto-Merge (docs/SERVER.md, ds4.c, ds4_help.c, tests/test_mistral5_parity.py, tests/test_session_state.c).
- Gates im Merge-Zustand: `make -j10` rc=0 (11 s), `make -q` rc=0, **`make test-mistral5` ALL MISTRAL 5 PARITY TESTS PASSED** (70 s), **`make test-session-state` rc=0** (43 s, inkl. neuem `test_mistral5_sampling`). Lokale Symbole erhalten: loop_guard 36, default_sampling 38, g_default_reasoning_effort 6, DS4_M5_ATTN_QUAD 1, m5_order_after_previous 5; ds4_help.c trägt beide Help-Zeilen (`--default-reasoning-effort`, „Mistral 5 defaults … min-p 0.005").

### Geänderte Köpfe bereits gepickter PRs (seit 29.12. abends)
| PR | Pick-Stand | neuer Head | Neu | Bewertung |
|---|---|---|---|---|
| #1505 | `92f86d6` (`85a95bb`) | `bb1561f8` | +`f55b9f0a` (Makefile: Darwin-Prereq getrennt halten, bereitet `ds4 ds4-agent` vor) + Merge der 11 Upstream-Commits | **nicht nachziehen**: f55b9f0a kollidiert mit unserem Makefile (getestet) und ist durch die Merge-Auflösung überflüssig |
| #1429 | `b2b9f63` | `6c13dd46` | +`a9358b9a` (Makefile: Server-Prereq getrennt) + Merge Upstream | Makefile-Teil überflüssig; die zwei offenen Deltas bleiben offen |
| #1443/#1444/#1457/#1477/#1438/#1426 | — | unverändert (Köpfe identisch zu 29.12.) | — | Deltas bleiben wie am 29.12. zurückgestellt |

**Auf Merge-Stand gegengetestet, weiter Konflikt (nicht gepickt):** #1429 `1eecd37e`/`b2b9f631` (ds4.c), #1477 `280d2f6`/`ba163286` (ds4_kvstore.c/.h), #1438 `69099a7` (tests/ds4_test.c, nur Testreihenfolge), #1444 7 Deltas ab `e7dd915` (ds4.c, ds4_metal.m, metal/mistral5.metal, tests/ds4_test.c).

### Neue PRs seit 29.12. abends
- **#1518** (mvid, 30.12., 1 Commit `8cde48fc`, +304/−8, 6 Dateien): „Screen Mistral 5 Flash draft rows on Metal before the Q8 readout (opt-in)" — env `DS4_METAL_M5_DRAFT_SCREEN=1`; Gate `!inspect_only && glm_mtp && !quality && !ssd_streaming && !tp.active && MISTRAL5_FLASH && Q8_0 output && ds4_gpu_m5_flash_tuning()`; genutzt nur bei `temperature<=0 && presence_penalty==0`; 221,5 MiB Screen-Scratch; Fremdmaß M5 Ultra **resident** +~3 % Decode. **Für m5f-flash inert** (SSD-Streaming an; Sampling-Defaults temp 1/top-p 1/min-p 0.005). Cherry-Pick auf Merge-Stand: Konflikt metal/mistral5.metal + tests/ds4_test.c. → **Watchlist** (nur resident/greedy interessant).
- **#1513** (francosax, 29.12., 1 Commit `761fb064`, +37/−0, ds4_server.c): „server: replace \u0000 escapes in request bodies instead of rejecting them" — `\u0000` im JSON-Body wird in-place zu `\ufffd` (statt „invalid JSON request"); Tool-Output mit Binärdaten bricht die Konversation nicht mehr; Test `test_request_body_replaces_nul_escapes`. **Cherry-Pick auf Merge-Stand CLEAN**; Server-In-File-Tests (`run-server-tests.sh`) → `ds4-server tests: ok`. → **kleiner Kandidat**, generisch (nicht Mistral-spezifisch), risikoarm.
- **#1512** (jonathanmaxberman, 29.12.): Branch = 37 Commits / 267.933 Zeilen (m1max-Baum) gegen base f2593ef — Fork-Ballast, Thema V4.1-Bild-Embeddings; nicht Mistral-5-Flash → **nicht picken**.
- **#1510** (matteopillon, 29.12.): CUDA-Expert-Cache/io_uring (auch Mistral 5) — CUDA-only, **skip**. **#1507** GLM-5.4 (draft), **#1473** GLM-5.3 (TP=2), #1508/#1495/#1492 ROCm, #1500 eval — **skip**.
- Watchlist unverändert: #1431, #1416, #1449, #1486, #1499, #1447, #1456, #1491, #1492, #1495, #1508, #1507 — neu dazu: **#1518**.

### Empfehlung
1. `antirez/main` `c9f4f1e` mergen (nur Makefile-Konflikt; Auflösung s.o.), Gates `make -j10 && make -q`, `make test-mistral5`, `make test-session-state`, dann `git push fork main`.
2. **#1513** als kleinen Server-Fix mitnehmen (clean, Server-Tests grün).
3. #1518 auf Watchlist; #1429/#1477/#1438/#1444-Deltas zurückgestellt; die Makefile-Aufräum-Commits aus #1505/#1429 nicht übernehmen.
4. Offen wie gehabt: eigener PR #1475 (0 Reviews), Issue #1474.

**Vollzug 30.12.2026 (Merge ausgeführt):** `main` = **`c090675b`** = Merge `antirez/main` `c9f4f1e` (Eltern `71190ea8` [Doku] + `c9f4f1ed`; Backup `backup-pre-upstream-c9f4f1e-20261230-104259`). Konflikt **nur Makefile** wie im Dry-Run gelöst (`test-mistral5: ds4 ds4-server ds4-agent`). Gates am Merge-Commit: `make -j10` rc=0 (10 s), `make -q` rc=0, **`make test-mistral5` ALL MISTRAL 5 PARITY TESTS PASSED**, **`make test-session-state` rc=0**, **`make test-mxfp4-metal` rc=0**, **`./ds4_test --metal-kernels` = 29 Failures (Baseline unverändert)**, `run-server-tests.sh` → **`ds4-server tests: ok`**. Rev-list danach: **0 hinter / 118 voraus** (vor Doku-Commit). **#1513 nachgezogen:** Cherry-Pick `a3940394` von `761fb064` (ds4_server.c +37, `\u0000`→`\ufffd`) auf `c73d9c80`; Gates danach: `make -j10`/`make -q` rc=0, `make test-mistral5` ALL PASSED, `run-server-tests.sh` → `ds4-server tests: ok`; Push `fork main` mit diesem Doku-Commit. **Live-Test + Produktivstart:** Switcher `m5f-flash`, mittellanger Prompt, Server bleibt auf :8008 aktiv (Logs `~/ai-workspace/localAI/ab/`).
