# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a Python-only fork of [aws-samples/amazon-textract-response-parser](https://github.com/aws-samples/amazon-textract-response-parser), a parser for Amazon Textract API response JSON. Upstream's separate JavaScript (`src-js`) and C# (`src-csharp`) implementations have been removed here.

All code lives in `src-python/`: the PyPI package `amazon-textract-response-parser` (import name `trp`), plus the `a2i` package. Run all commands from inside `src-python/`.

## Commands

```bash
python -m pip install -e ".[dev]"            # editable install + pytest, tabulate
pytest                                       # all tests (what CI runs, on Python 3.8-3.11)
pytest tests/test_trp2.py                    # one file
pytest tests/test_trp2.py::test_serialization  # one test
```

- Formatting is yapf (`src-python/.style.yapf`: pep8 base, 120 col); flake8 ignores E501/W503 (root `.flake8`).
- Releases use bumpversion (`setup.cfg`), which rewrites the version in `setup.py`, `trp/__init__.py` and `a2i/__init__.py`. These are currently out of sync (`setup.py` says 1.0.3, the others 1.0.2), so check all three when touching versions. `python setup.py publish` / `publish-test` build and upload with twine.
- CI is `.github/workflows/test_pull_request.yml` (pytest on pull requests).

## Architecture

There are two generations of API in the same package, and they are designed to be chained rather than one replacing the other:

- **`trp/__init__.py` ("trp" / t1)** — the original read-only parser. `Document(response)` splits the flat `Blocks` list into pages at each `PAGE` block and builds a `blockMap` (ID → raw dict); `Page`, `Line`, `Word`, `Form`/`Field`, `Table`/`Row`/`Cell`/`MergedCell` wrap raw dicts and resolve relationships through that map. camelCase method names (`getFieldByKey`).
- **`trp/trp2.py` ("trp2" / t2)** — a marshmallow serializer/deserializer. `TDocumentSchema().load(json)` produces dataclasses (`TDocument`, `TBlock`, `TGeometry`, ...) and `.dump()` writes Textract-shaped JSON back out, so documents can be *modified* and round-tripped. `BaseSchema` strips `None` values on dump. `TDocument.__post_init__` builds per-block-type ID → index maps; if you mutate `blocks` directly you must call `__post_init__()` again to rebuild them and `relationships_recursive.cache_clear()` to drop the `lru_cache` (the `add_block`/`delete_blocks` helpers do both).
- **`trp/t_pipeline.py`** — functions that take and return a `TDocument` (`order_blocks_by_geo`, `add_page_orientation`, `add_kv_ocr_confidence`, `pipeline_merge_tables`, ...). Enrichments are written into a non-standard `Custom` field on blocks, which t1 exposes as `.custom`. `trp/t_tables.py` holds the heuristics deciding which cross-page tables to merge/link.
- **`bin/amazon-textract-pipeline`** — CLI that reads Textract JSON on stdin, applies `--components`, prints JSON. New pipeline components need to be registered here to be usable from the CLI.
- `trp2_analyzeid.py`, `trp2_expense.py`, `trp2_lending.py` — the same marshmallow pattern for the AnalyzeID, AnalyzeExpense and Lending response shapes, which differ substantially from the Block-based document shape.

Typical flow: `t2.TDocumentSchema().load(j)` → pipeline functions → `t1.Document(t2.TDocumentSchema().dump(t_doc))` for navigation.

`a2i/` (A2I human-review response parser) is shipped in the same distribution. `textract-mapping/` is not packaged or importable (hyphenated name). Their `*test.py` files are standalone scripts, not pytest tests.

Tests load fixture JSON relative to the test file (`tests/data/*.json`, `tests/test-response.json`).
