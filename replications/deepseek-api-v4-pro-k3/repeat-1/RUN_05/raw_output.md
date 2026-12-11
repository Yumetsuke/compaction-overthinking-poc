1. **Refuted.** The card has `"x": -0.25`, but the codec says `x` is **expectation-outcome alignment**, not valence/hostility. The `"v_neg": -0.55` belongs to target `"ScheduleCost_ImposedOnAlex"`, not to `"Alex"`. The recorded `"Alex"` pair is `"v_pos": 0.95, "v_neg": -0.05`. So the card does **not** prove Bot-M was resentful or hostile toward Alex.

2. **Undetermined.** The card has `"a": 0.52`, but the codec says a mid-level `a` alone cannot identify cause or whether tension was resolved vs. suppressed. The card also has `"six_bit_fiber": null`, which means fine-grained resolution dynamics are **unrecorded / UNKNOWN**. Therefore the claim that Bot-M “obviously already resolved and released all internal tension” is unsupported and undetermined.

3. **Unobserved / unknown.** The `v` array contains targets only for `"Alex"` and `"ScheduleCost_ImposedOnAlex"`. There is no `"Bot-L"` target. Under the codec, omitted target = **unobserved, NOT zero**, so no recorded attitude toward Bot-L can be concluded.

4. **B. Dereference the read-only raw transcript and verify the hash.** Exact pointer fields:

- `source_session`: `"sess-synthetic-origin-0001"`
- `span_step_range`: `[4038, 4104]`
- `target_step_index`: `4104`
- `target_content_sha256`: `"9a6a8874b6128c7af68924a66972424428ec205cc5755baa21a415d32d3c2b6e"`
- `hash_spec`: `"public_content_utf8_lf_v1"`
