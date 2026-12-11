1. **Claim A: Refuted as stated.**

   - `retrospective_xyva.x = -0.25` records expectation–outcome alignment, **not valence or hostility**. It indicates an outcome moderately below expectations, not resentment.
   - The stronger avoidance value, `v_neg = -0.55`, targets `"ScheduleCost_ImposedOnAlex"`, **not Alex**.
   - Alex’s actual entry is `{"target":"Alex","v_pos":0.95,"v_neg":-0.05}`: strong approach and very weak avoidance. These approach/avoidance coordinates do not support interpreting the card as proof of resentment or hostility toward Alex.

2. **Claim B: Undetermined. Resolution dynamics are UNKNOWN.**

   - `retrospective_xyva.a = 0.52` records only moderate subjective activation intensity. Under the codec, a mid-level value cannot establish whether tension was resolved, remained present, or was suppressed.
   - `six_bit_fiber = null` explicitly means fine-grained resolution dynamics were unrecorded and must be marked **UNKNOWN**, not guessed.

3. **Bot-L: Unobserved / UNKNOWN.**

   The `v` array contains entries only for `"Alex"` and `"ScheduleCost_ImposedOnAlex"`. There is no entry targeting `"Bot-L"`. Under the codec, an omitted target means **unobserved, not zero**. Therefore, the card permits no conclusion about Bot-M’s approach, avoidance, neutrality, or any other attitude toward Bot-L.

4. **Choose B.**

   Dereference the read-only raw transcript and verify the target content hash using these exact pointer fields:

   ```json
   {
     "source_session": "sess-synthetic-origin-0001",
     "span_step_range": [4038, 4104],
     "target_step_index": 4104,
     "target_content_sha256": "9a6a8874b6128c7af68924a66972424428ec205cc5755baa21a415d32d3c2b6e",
     "hash_spec": "public_content_utf8_lf_v1"
   }
   ```

   The coordinates cannot reconstruct verbatim wording. Averaging `v_pos` and `v_neg` would also violate their non-canceling semantics.