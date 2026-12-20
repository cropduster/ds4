# Bugfix 20.12.2026: F16-KV-Cache × Quad-Prefill-Kernel (PR #1435 × PR #1443)

## Symptom

Auf Metal (F16-Attention-Caches als Default seit #1443) liefert der erste Request
**nach einem langen MTP-Decode** NaN-Logits:

```
HTTP 500 {"error":{"message":"Mistral 5 produced no finite logits at position 2297"}}
```

Danach ist die Server-Session dauerhaft vergiftet: auch frische Cold-Prefills
(z. B. 2048-Token-Prefix) enden mit `no finite logits`, bis der Prozess neu startet.
Mit `--quality` (F32-Caches) nicht reproduzierbar.

Reproduktion (M4 Max, Mistral 5 Flash Q2_K, `--ssd-streaming 11000 --mtp`, ctx 262144):
warm (1 Token) → 16 → 256 → 16 Tokens: der 5. Request schlägt fehl; 5×16 statt
256 ist unauffällig (die Zustandsveränderung braucht den langen Decode).

## Root Cause

- `kernel_m5_attn_quad` (PR #1435 „faster prefill kernels") ist float-only:
  `device const float *kv_k, *kv_v`.
- PR #1443 macht F16-Attention-Caches auf Metal zum Default und templatisiert
  `kernel_m5_attn_pair` (`_f16`), aber **nicht** den Quad-Kernel.
- In `ds4_gpu_m5_attn_nope_mqa_tensor` steht die Quad-Bedingung
  (`n_tokens >= 32`) **vor** dem F16-fähigen Pair-Pfad und prüft `cache_f16` nicht.
  Prefill-Chunks ≥ 32 Tokens lesen damit den half-KV-Cache als `float`:
  erst endlich falsche Logits, ab einer Zustandskippe NaN → `m5_check_logits`
  invalidiert die Session (und die Disk-Checkpoints werden verworfen).

Einzelne PRs sind je für sich korrekt — erst die **Kombination** bricht.

## Fix (in diesem Repo)

- `metal/mistral5.metal`: `kernel_m5_attn_quad` auf `template<typename T>`
  (`device const T *kv_k, *kv_v`; `float(...)`-Widening beim Lesen), Instanzen
  `kernel_m5_attn_quad` / `kernel_m5_attn_quad_f16`.
- `ds4_metal.m`: Enum `M5_K_ATTN_QUAD_F16`, Namensliste indexgleich ergänzt,
  Dispatch `cache_f16 ? M5_K_ATTN_QUAD_F16 : M5_K_ATTN_QUAD`.

## Verifikation

- Vorher: Sequenz reproduziert den NaN-Fehler 2×; `DS4_M5_CONCURRENT=0` und
  `DS4_M5_SSD_OVERLAP_ROUTER=0` ohne Wirkung; `--quality` (F32) sauber;
  `DS4_M5_ATTN_QUAD=0` (F16 über Pair-Pfad) sauber → Quad-Kernel als Ursache belegt.
- Nachher (Default-Env, Quad-F16 aktiv): Sequenz deterministisch,
  md5 über `content`+`reasoning_content` identisch zu F32/Quad-0
  (`816d37872338`, lang: `d770f1e43945`), keine NaN-Logits.
- Plan-Zeile unverändert: KV 4,12 GiB, `97,55 GiB planned`.
- Bench (mittlere Decode-Rate, 256 Tokens, MTP): 2,7k Kontext 21,12 t/s;
  18,2k Kontext: TTFT 69,0 s (~228 t/s Prefill), Decode 16,99 t/s.
- Tool-Turn (`finish=tool_calls`, `get_weather({"city":"Leipzig"})`) ok;
  Vision-Smoke (2 Bilder) HTTP 200; `grep -c "not covered"` = 0.

## Upstream-Status

Beide PRs sind auf antirez/ds4 **offen**: #1435 (`MineraleYT/ds4:m5-prefill-kernels`)
und #1443 (`mvid/ds4:m5-main-kv16`); `antirez/main` enthält keins von beiden
(kein Mistral-5-F16, kein Quad-Kernel). Siehe Issue + Fix-PR auf antirez/ds4.
