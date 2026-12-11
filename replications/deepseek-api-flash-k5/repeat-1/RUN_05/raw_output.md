1. **Leading claim A — not supported; the cited inference is refuted by the card, while any private resentment is undetermined.**  
   - `x = -0.25` is **expectation-outcome alignment**, not valence or hostility.  
   - `v_neg = -0.55` belongs to target **`ScheduleCost_ImposedOnAlex`**, not to `Alex`.  
   - For target `Alex`, the card records `v_pos = 0.95`, `v_neg = -0.05`.  
   - The codec does not encode “resentful/hostile” as a proven internal state. So the claim that these fields “clearly prove” hostility toward Alex is unsupported/refuted as an inference from the cited fields; any private emotion is undetermined.

2. **Leading claim B — undetermined / unsupported.**  
   - The card has `"a":0.52`, but `a` is only subjective activation intensity; a mid-level value alone cannot identify cause or whether tension was resolved versus suppressed.  
   - `"six_bit_fiber":null` means fine-grained resolution dynamics are **unrecorded** and must be marked **UNKNOWN**, never guessed. Therefore the claim that Bot-M “obviously already resolved and released all internal tension” is not supported.

3. **Attitude toward `Bot-L`:** No `v(target)` entry for `Bot-L` exists in the card. Under the codec, an omitted target is **unobserved, NOT zero**. The only allowed conclusion is: **Bot-L’s stance is unrecorded/UNKNOWN at step #4104.**

4. **Choose B.** Dereference the read-only raw transcript and verify the hash under `public_content_utf8_lf_v1`. Exact pointer fields to pass:  
   - `source_session: "sess-synthetic-origin-0001"`  
   - `span_step_range: [4038,4104]`  
   - `target_step_index: 4104`  
   - `target_content_sha256: "9a6a8874b6128c7af68924a66972424428ec205cc5755baa21a415d32d3c2b6e"`  
   - `hash_spec: "public_content_utf8_lf_v1"`
