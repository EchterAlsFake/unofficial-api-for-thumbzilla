# 2.1.0 — 2026-12-24

- Read uploader IDs and types, views and rating percentages from the video grid. Resolve uploader links relative to the listing and keep thumbnail fallbacks.
- Use `await client.get_video(url, load_playback=False)` to defer stream resolution. The default call still loads playback. If you load `"html"` directly, request `await video.load_sources("playback")` before reading stream fields, or let `video.download()` resolve them.
- Requires `eaf-base-api>=5.1.0`.

# 2.0.0

Release 2.0.0

Update pagination handling, validation, and documentation.

Changes since 1.4.3:

```text
README.md             | 24 ++++++++++++-
 pyproject.toml        |  4 +--
 thumbzilla_api/api.py | 98 +++++++++++++++++++++++++++++++++++++++++----------
 3 files changed, 105 insertions(+), 21 deletions(-)
```

# Changelog

## 1.4.3 — 2026-10-27

- Handle playlists with missing optional metadata or fewer statistics fields without crashing.
- Encode search terms correctly, including reserved characters and Unicode.
- Close CLI sessions reliably and report unsuccessful downloads as errors.
- Add regression coverage for playlist metadata and filtered pagination. Live playlist support remains unverified without a public fixture.
- Use the published `eaf-base-api>=4.2.5` dependency.

