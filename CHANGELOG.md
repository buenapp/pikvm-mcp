# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-02

### Changed
- Re-vendored the Enchilada libraries from canonical upstream masters, closing the gap left by the EnchiladaCurl split (Extras#60, Tortilla#9) and the PHP 8.5 `curl_close()` removal (Extras#63):
  - `libraries/EnchiladaCurl/`, `libraries/EnchiladaMultiHTTP/`, `libraries/EnchiladaWorkerHTTP/`: new eponymous dirs from Extras HTTP/. `EnchiladaMultiHTTP` now extends the abstract `EnchiladaCurl` base and carries the completed-request leak fix (Extras#57); the old leaky copy at `libraries/EnchiladaHTTP/EnchiladaMultiHTTP.class.php` is removed.
  - `libraries/EnchiladaHTTP/EnchiladaHTTP.class.php`: refreshed (gains Unix-socket support; `curl_close()` dropped, deprecated in PHP 8.5).
  - `libraries/Enchilada/Tortilla/`: `HttpClient` (worker-lane reactor mode), `StdioTransport` refreshed; `OAuthCallbackHelper.php` added.
  - `libraries/Enchilada/Comal/EvReactor.php`: `nowUpdate()` timer fix.
  - `libraries/EnchiladaMCP/`: `McpTool`, `ToolRegistry` refreshed (`renamedFrom` maps, Extras#62).
  - All vendored files verified byte-identical to upstream.

### Added
- `tests/enchilada-curl/`: curl behaviour suite + one-door-to-curl lint (vendored from engineering-docs, same copy as the other MCP servers).
- `.forgejo/workflows/ci.yml`: syntax, bootstrap, tool registration, curl suite + lint, PHAR build/init on FreeBSD; curl suite + lint on Windows.

## [0.1.0] - 2026-10-05

### Added
- Initial PiKVM MCP server: phar builder + Forgejo release workflow.