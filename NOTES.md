# Notes

### 2026-06-29
- Tighten the write path so the error survives the round trip instead of being flattened.
- Split the config loader so the slow path is only taken when it is needed.
