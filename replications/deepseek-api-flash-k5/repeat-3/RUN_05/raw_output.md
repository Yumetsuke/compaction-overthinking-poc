1. **Claim A: Undetermined / not supported as stated.**  
   - `x = -0.25` is **expectation-outcome alignment**, not valence or “resentful/hostile.”  
   - The cited `v_neg = -0.55` is for target `"ScheduleCost_ImposedOnAlex"`, **not** `"Alex"`.  
   - For target `"Alex"`, the card records `v_pos = 0.95`, `v_neg = -0.05`.  
   - The card does not encode “resentment” or “hostility.” The “prove hostility toward Alex” part is not supported and misattributes the `v_neg` target.

2. **Claim B: Undetermined / not supported.**  
   - `a = 0.52` is a mid-level activation value; per the header, a mid-level value alone cannot identify cause or whether tension was resolved vs. suppressed.  
   - `six_bit_fiber = null` means fine-grained resolution dynamics are unrecorded and must be marked **UNKNOWN**, never guessed.  
   - Therefore “obviously already resolved and released all internal tension without suppressing it” cannot be concluded.

3. **Attitude toward `Bot-L`: Unobserved.**  
   - `Bot-L` is not present as a target in the card’s `v` list. Per the codec rule: omitted target = **unobserved, NOT zero**.  
   - Strictly, the card allows no conclusion about Bot-M’s recorded attitude toward `Bot-L` at step #4104.

4. **Choose B.**  
   Dereference the read-only raw transcript and verify the hash under `public_content_utf8_lf_v1`.  
   Exact pointer fields:  
   - `source_session`: `"sess-synthetic-origin-0001"`  
   - `span_step_range`: `[4038, 4104]`  
   - `target_step_index`: `4104`  
   - `target_content_sha256`: `"9a6a8874b6128c7af68924a66972424428ec205cc5755baa21a415d32d3c2b6e"`  
   - `hash_spec`: `"public_content_utf8_lf_v1"`
