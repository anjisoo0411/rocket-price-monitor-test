# 0.7.9

- Exclude common accessory/category terms (camera, lens, glass, case, MagSafe, etc.) from name identity matching; require at least two distinctive title words.
- Normalize `빛번짐 방지` spelling variants and `메탈 링` spacing so the distinguishing product description can match consistently.
- Keep explicit model and package conflict checks; exact barcode matching remains available only after those checks.
- Configure the application logger to emit INFO messages to Render logs.
- Add per-500-row parse, insert, and commit timings to seller import progress logs to identify upload bottlenecks.
- Retain previous seller import batches, the 9,583-product master, discounted price preference, and product URLs.
