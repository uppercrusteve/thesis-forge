# Changelog

## 0.1.1 — 2026-12-22

文档、样例附件与 CI 权限修正；`build` / `check` 判定逻辑未改。

### Fixed

- CI workflow 增加 `permissions: contents: read` 最小 token 权限（审查项 #2）。
- 删除 `examples/seed_errors.md` 空标题行尾的多余空格（内部 PR #1；`check` 命中行号不变）。
- README 安装小标题统一为半角冒号，避免无汉字行出现全角标点（内部 PR #4）；后续首屏重写一并保持。

### Added

- 提交真实生成的合成样例 `examples/sample_thesis.docx`（由当前 CLI 对 `examples/sample_thesis.md` 构建，图 2、表 1、警告 0），并在 v0.1.1 Release 附件提供 DOCX 与 LibreOffice 转换的 PDF 预览。
- README 首屏补充目标用户、输入 → 输出、可下载样例与 PDF 预览、合成数据/Word 重排/公式纯文本/`check` 不理解语义等边界、安装与 CI 用法、英文 TL;DR。
- 版本号在 `pyproject.toml`、`src/thesis_forge/__init__.py`、`CITATION.cff` 与 README 引用中统一为 `0.1.1`。
- `tests/test_cli.py::test_version` 的版本断言同步为 `0.1.1`。

## 0.1.0 — 2026-11-18

Initial release.

### Fixed

- Non-UTF-8 sources and templates exit with a readable hint instead of a
  traceback.
- Table rows with more cells than the header no longer lose the extra cells
  (they are joined into the last column); short rows are padded.

- `build`: Markdown + YAML front matter → A4 .docx with header, PAGE field, TOC field, Heading 1–3 outline levels, Song/Heiti typography, 2-character first-line indent, 1.5 line spacing, three-line tables, automatic figure/table captions, figure placeholders, hanging reference indent, and document properties.
- `check`: heading numbering and level jumps, figure reference range, caption duplicates/gaps, reference duplicates and citation range, mixed punctuation, long paragraphs, empty headings and tables; table and `--json` output, exit code 1 on errors.
- `init` and `template` scaffolding commands.
- YAML template overrides for fonts, sizes, spacing, and margins.
- Test suite that inspects the zipped OOXML; CI workflow.
