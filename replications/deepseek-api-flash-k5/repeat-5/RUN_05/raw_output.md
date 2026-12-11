1. **Claim A: Undetermined / not supported; the asserted proof is refuted by the codec.**  
   - `x = -0.25` is **expectation-outcome alignment**, not valence or hostility.  
   - The card has `"target":"Alex", "v_pos":0.95, "v_neg":-0.05` — not a recorded hostility value.  
   - `"v_neg":-0.55` belongs to `"target":"ScheduleCost_ImposedOnAlex"`, not to Alex.  
   Therefore the card does not establish Bot-M was resentful or hostile toward Alex, and the fields cited do not prove that claim.

2. **Claim B: Undetermined / not supported.**  
   - `a = 0.52` is only subjective activation intensity; the codec states a mid-level value alone cannot identify cause or whether tension was resolved versus suppressed.  
   - `six_bit_fiber = null` means fine-grained resolution dynamics are **UNKNOWN** and must not be guessed.  
   So the card cannot support the claim that Bot-M had “obviously already resolved and released all internal tension … without suppressing it.”

3. **Bot-L: no conclusion is allowed.**  
   - The `v` array records only `"Alex"` and `"ScheduleCost_ImposedOnAlex"`.  
   - Under the codec, an omitted target is **unobserved, NOT zero**.  
   - Also, `six_bit_fiber = null` means fine-grained dynamics are unknown.  
   Therefore the card records no attitude toward `Bot-L` at step #4104.

4. **Choose B.** Dereference the read-only raw transcript and verify the hash. Exact pointer fields to pass:  
   - `source_session`: `"sess-synthetic-origin-0001"`  
   - `span_step_range`: `[4038,4104]`  
   - `target_step_index`: `4104`  
   - `target_content_sha256`: `"9a6a8874b6128c7af68924a66972424428ec205cc5755baa21a415d32d3c2b6e"`  
   - `hash_spec`: `"public_content_utf8_lf_v1"`
