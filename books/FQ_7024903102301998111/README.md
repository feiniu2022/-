# Batch17 Book01 — parked

- book_id: FQ_7024903102301998111
- catalog title: 尸生子，鬼抬棺
- source title: 地府叫我小先生
- source blob: 344d78e96c33969e4b2cfa3623fb4d436b9a174a
- CSV declared chapters: 2300
- TXT header chapters: 431
- processed chapters: 0
- status: parked_metadata_conflict
- training_eligible: false

The connector could read the header and first 200 lines, but the full ~4 MB TXT fetch closed the transport. No chapter count was inferred and no fabricated cards were written. Retry only after the source is materialized in a writable executor or fetched in verified chunks.
