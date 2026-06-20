# Changelog - RanongTextureChanger

## 1.0.0
- Initial release of **RanongTextureChanger** by **RanongPatama**.
- Fullscreen character creator interface layout.
- High-fidelity native Canvas-based composite portrait preview (renders hairs, outfits, faces, and expressions at a scaled-up 2.5x size).
- Double-buffered unsaved changes buffering and rollback undo system.
- Corrected gender mapping:
  - `"0"` -> Female (`[F]`)
  - `"1"` -> Male (`[M]`)
- Safe asset ID checks using the game's `Resources.Load` to block invalid values and prevent save file corruption.
- Instant ES3 save serialization and visual scene refresh.
