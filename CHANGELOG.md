# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [2.6.0] - 2026-12-29

### Removed
- Support for Python 3.9, which reached end of life in October 2025. `requires-python` is now `>=3.10`, the 3.9 trove classifier is gone, and CI's test matrix runs 3.10–3.14. The floor was an active constraint rather than a courtesy: it barred `match` and any PEP 604 `X | Y` union evaluated at runtime, and forced `[tool.mypy]` to target a version ahead of the package's own minimum. Installing on 3.9 now resolves to 2.5.0, the last release that supports it

  `from __future__ import annotations` is kept in every module. At a 3.10 floor it is no longer required, but it still defers annotation evaluation, and removing it would turn annotations from strings back into objects — visible to anything that introspects them, and worth nothing in return

## [2.5.0] - 2026-10-19

### Added
- `list_defaults` now works on a `dict` attribute that declares no `attributes`, where it governs the list-valued entries of that dict's `default`. Previously it reached only the `list` attribute it was declared on, and a list inside a dict default had no way to express replace-on-present at all — not a declaration that was silently ignored, but one that could not be written. `append` remains the default at both positions, so no existing base config changes behavior
- The two merges differ under `append`, which the documentation now states: a `list` attribute's default is concatenated and can duplicate, while a dict entry's is merged by `special_update`, which deduplicates but keeps the **default's** ordering. A user writing `steps: [nvt, custom]` against a default of `[min, nvt, npt]` gets `[min, nvt, npt, custom]` — for an ordered construct such as a relaxation protocol, their sequence is rewritten rather than extended. Raised by pestifer, which has that shape
- `speccheck` accordingly accepts `list_defaults` on such a `dict`, and reports it on a `dict` that declares `attributes`, where the dict is walked attribute by attribute and its own `default` never merges. Generated docs and interactive help both state which mode is in force wherever a dict default containing a list is shown

  The mode governs lists at the top level of that `default` only. A list nested in a deeper mapping is still overwritten by `dict.update` under either mode — longstanding behavior that downstream base configs are written against, so it is documented rather than quietly corrected

## [2.4.4] - 2026-10-01

### Fixed
- The structural check added in 2.4.3 now applies to the **top-level** `attributes:` list as well as nested ones. A non-attribute there — a stray string, or an entry with no `name:` — was skipped silently, since the root loop tested each element for being a mapping and said nothing when it was not. Every walker skips such an entry too, so whatever it was meant to declare did not exist, which is the same defect 2.4.3 closed one level down. A top-level `attributes:` that is not a list at all is reported too
- The negative control recommended in the `check-spec` documentation could never fire, because it appended a non-attribute to the top-level list — exactly the case that went unchecked. A tip recommending a negative control shipped one that could not fail; it is now tested against the shipped example so it cannot silently stop firing again

## [2.4.3] - 2026-10-01

### Added
- `check-spec` and the load-time spec check now look at a base config's *shape*, not only its vocabulary. A base config can use nothing but recognized keys and type names and still describe the wrong thing, and nothing said so until now
  - an attribute indented one level too deep is swallowed into the previous attribute's `default:` list, where it declares nothing at all. This is valid YAML using only recognized keys, so it passed; meanwhile the attribute ceases to exist, a user config setting it is silently ignored, its defaults are never applied, and its neighbor gains a mapping among its values. Reported by pestifer, which lost a force-field conflict-resolution file this way with nothing in any log to say so. The test is narrow — a mapping carrying a `name` and a `type` naming one of ycleptic's own types — so ordinary data in a `default:` is left alone
  - a `default:` that contradicts its own `type:`, such as `type: list` with a string default. `default:` with nothing after it is YAML null, the ordinary way to write "declared, but with no value", and is not reported
  - an `attributes:` or `value_attributes:` entry that is not an attribute, or that has no `name:`, or an `attributes:` that is not a list at all. Every walker skips such an entry, so whatever it was meant to declare does not exist

### Changed
- `yclept check-spec` now says `no declarations ycleptic ignores` on a clean spec, rather than `no unrecognized keys or types`, since it no longer checks only keys and types

## [2.4.2] - 2026-09-13

### Fixed
- The `yclept` command no longer crashes on Python 3.14. `config-help` declared its `--i` and `--exit-at-end` flags with `type=bool` alongside `action=BooleanOptionalAction`; that keyword was deprecated in Python 3.12 and removed in 3.14, and because the whole argument parser is built before any subcommand runs, every `yclept` subcommand — `make-doc` and `check-spec` included — failed at startup with a `TypeError`. The flags parse exactly as before. The library API was unaffected, which is why the test suite passed on 3.14 all along: it called functions directly and never ran the CLI. A test now builds the parser in a subprocess, and CI covers Python 3.14

## [2.4.1] - 2026-09-08

### Fixed
- `required: True` now binds on a `list` and on a `dict` with no subattributes. It previously had no effect on either: an omitted attribute was quietly filled with an empty list or mapping and no error was raised, so only scalar attributes enforced it. A schema declaring `required` on such an attribute was left with a declaration that did nothing, which is the failure `check-spec` exists to surface — the fix is to honor the declaration rather than to warn that it is inert

  `required` binds only where nothing else supplies the value: a declared `default` satisfies it, as it already did for scalars, and a `dict` declaring `attributes` is synthesized from its children, whose own `required` flags then apply. A `list` has no such route — `attributes` there names the kinds of item that may appear, and an empty list contains none of them — nor does a mapping declared with `value_attributes` or `value_type`, whose keys are the user's to invent

  **This can reject a user config that was previously accepted**, which is the point, but check schemas that declare `required` on a list or a childless dict without a default. Reported by htpolynet, whose negative test for exactly this passed when it should have failed

## [2.4.0] - 2026-09-08

### Added
- A `dict` attribute may declare `value_attributes` instead of `attributes`, describing the schema every *value* of a mapping must satisfy while leaving the keys for the user to invent. Sections keyed by names only the user knows — molecules in a formulation, named reactions — previously had to be declared as bare `type: dict` and passed through with no validation, no defaults and no generated documentation; they can now be specified as fully as any other attribute. Errors inside a value name the entry they came from, e.g. `under 'constituents[STY]'`
- `key_text`, a one-line description of what a free-form key means, rendered by `yclept make-doc` and interactive help. A free-key mapping has no list of legal keys for a user to read, so this is the only thing telling them what a key is
- `list_defaults: append | replace` on a `list` attribute, controlling what happens to a declared `default` when the user supplies a list of their own. `append` is the default and is the historical behavior. Under `replace` the user's list is used verbatim, the default applying only when the attribute is omitted entirely
- Generated documentation and interactive help now state, wherever a non-empty list default is shown, whether a user-supplied list is added to it or replaces it
- `value_type`, the scalar counterpart to `value_attributes`: a `dict` or `list` whose elements are plain scalars rather than attribute blocks can now declare `value_type: str | int | float | bool` and have every element type-checked. Note that `value_type: str` is genuinely enforced, unlike a declared `type: str` attribute, which is validated through `choices`
- `value_attributes` now also applies to a `list`, where it means every *item* satisfies the schema. This covers a list of flat, multi-key records that all look alike (`- ensemble: npt` with `temperature` and `ps` beside it), which the existing tagged-task idiom — where each item is a single-key mapping naming which attribute it is — cannot express. Per-item defaults are filled in and errors name the item, e.g. `under 'stages[1]'`. Tagged-task lists, declared with `attributes`, are unchanged

### Fixed
- A base config's declared `default` is no longer handed to the user's config by reference, so loading a config can no longer rewrite the schema it was validated against. `special_update` writes into its first argument, which was the spec's own default object, so a user's values were merged into the base config; a `dict` or `list` default for an omitted attribute was likewise handed out as the schema's own object, and ordinary consumer code mutating its config grew the schema's default. `make_default_specs` was affected both ways: it reported the user's values as defaults after any load, and the dict it returned aliased the spec. Every default is now copied before it is handed out

  **This changes observable behavior in one narrow case.** `update_user` does a top-level `dict.update`, so passing a `dict` attribute replaces that attribute's value entirely. Sub-keys set by an earlier `update_user` used to survive that replacement, but only because they had been merged into the schema's default; now they do not. Top-level attributes the new data does not mention are untouched either way. Generated documentation built from a `Yclept` that carries a user config also no longer renders that user's values as documented defaults
- A `choices` violation now names the enclosing block rather than repeating the attribute's own name, so the message reads `Attribute 'ensemble' of 'stages[0]'` instead of `Attribute 'ensemble' of 'ensemble'`
- `yclept check-spec` and the load-time spec check learned the new vocabulary, and report several further declarations that do nothing:
  - more than one of `attributes`, `value_attributes` and `value_type` on a single node — a node describes what is under it exactly one way
  - `value_attributes` or `value_type` on an attribute that is neither a `dict` nor a `list`
  - an unrecognized `value_type`
  - `key_text` on a node that declares neither `value_attributes` nor `value_type`, and `key_text` on a `list`, whose elements are positional and have no keys
  - `list_defaults` on a non-`list` attribute, on a `list` that declares `attributes` (a tagged-task list never merges a default), and an unrecognized `list_defaults` value

  Attribute specs nested under `value_attributes` are checked too, with `[*]` in the reported path marking the step through a free-form key

## [2.3.0] - 2026-08-13

### Added
- Base config specifications are now checked when they are loaded, and any declaration ycleptic ignores is reported: a key outside the recognized set (`options:` where `choices:` was meant), an unrecognized `type:` name (`string` instead of `str`), an attribute with no declared type, and `choices` on a non-`str` attribute, which is not enforced. Such a declaration silently does nothing, so an attribute its author believes is constrained may in fact accept any value. Findings are issued as a `YclepticSpecWarning` and the config still loads; `Yclept(..., strict_spec=True)` raises `YclepticError` instead
- `yclept check-spec <base.yaml>` reports the same findings from the command line and exits nonzero when any are found, so it can gate a CI run
- `ycleptic.speccheck.check_base_spec`, which returns the findings as a list of strings

### Fixed
- `yclept make-doc` now renders an attribute's `choices` as "Allowed values" in the generated documentation. Interactive help has always shown them, so generated docs and interactive help disagreed about what the schema allowed
- An attribute with no declared `type` now reports a clean error naming the attribute, instead of raising `KeyError: 'type'`

## [2.2.2] - 2026-08-13

### Added
- Status badges (PyPI version, supported Python versions, CI, documentation, license) on the README and the documentation landing page

### Fixed
- Interactive `config-help` no longer ends with an uncaught traceback when stdin reaches EOF (piped or redirected input) or when the user presses Ctrl-C; either case now quits the session cleanly, exactly as if the user had typed `!`

## [2.2.1] - 2026-07-21

### Changed
- Repositioned the README and documentation landing page to lead with Ycleptic's distinctive workflow — one YAML schema as a single source of truth for validation, generated documentation, and interactive help — with an honest "when to use it" comparison to pydantic, jsonschema, and Hydra

### Fixed
- `example_base.yaml` used `options:` for two attributes, but only `choices:` is actually validated; those keys are now `choices:` so the shipped example enforces its allowed values as documented
- Documentation audit: corrected the allowed-values key from `options` to `choices` throughout; documented the previously-undocumented `case_sensitive` key and the `tuple` type; fixed the non-runnable `MyConfig` example snippets (`super().__init__(basefile, userfile=...)` and a missing `import os`); replaced stale "Directive" terminology left from the 2.0.3 rename; added a Quickstart page and a worked `docs:` example; fleshed out the `config-help` page with sample output; and fixed assorted typos

## [2.2.0] - 2026-07-21

### Added
- Continuous-integration workflow (`.github/workflows/ci.yaml`) that runs the test suite on Python 3.9–3.13 and a lint/type-check job (`ruff check`, `ruff format --check`, `mypy`) on every push to `main` and every pull request
- `ruff` and `mypy` configuration in `pyproject.toml`, plus a `lint` optional-dependency group (`pip install -e ".[lint]"`)
- Scalar type validation: `int`, `float`, `bool`, and `tuple` attributes now reject wrong-typed user values with a `YclepticError`; `bool` is kept distinct from the numeric types, and an `int` is still accepted where a `float` is declared
- Documentation for `YclepticError`: a "Handling configuration errors" section in the usage guide showing the `try/except YclepticError` pattern, plus an `errors` module page in the API reference

### Changed
- Applied `ruff format` (single-quote style) across the package
- `make_doc`'s `docexample` and `generate_footer`'s `app_name` no longer use mutable / `__package__`-derived argument defaults; `Yclept.__init__` and `update_user` type hints now use explicit `dict | None`
- A `tuple` attribute now honors the user-provided YAML sequence, storing it as a tuple, instead of discarding it in favor of the default
- `make_def` now routes unrecognized-attribute errors through `raise_clean` in both branches, so they raise `YclepticError` consistently
- Flattened the package layout: the modules moved from `ycleptic/src/` up to the package root, so internal imports are now `ycleptic.yclept`, `ycleptic.walkers`, etc. The old `ycleptic.src.*` import paths keep working through a deprecation shim (`ycleptic/src/__init__.py`) that re-exports the moved modules and emits a `DeprecationWarning`
- Documentation roadmap updated: all open items (Tooling & CI, Correctness & validation, Structure, and Documentation) are now checked off

### Fixed
- Lint cleanups flagged by ruff: `not x in y` → `x not in y`, `== None` → `is None`, and removed an unused import

## [2.1.0] - 2026-07-21

### Added
- `YclepticError` exception type, raised for all invalid user configurations and re-exported from the top-level package (`from ycleptic import YclepticError`) so applications embedding `Yclept` can catch configuration errors instead of having the interpreter terminated
- Regression tests covering the `config-help --exit-at-end` wiring and `special_update` merge-into-empty-container behavior

### Changed
- `raise_clean` now raises `YclepticError` instead of printing to stderr and calling `sys.exit(1)`; the CLI catches it and prints a clean, traceback-free error before exiting, so library callers are no longer killed on an invalid config
- Dropped the `"Warning: "` prefix from two debug-level log messages in `walkers.lwalk` (they are debug reports, not warnings)

### Fixed
- `config-help --exit-at-end` was silently ignored: `cli.py` passed the `exit=` keyword but `console_help` reads `exit_at_end`, so the flag never took effect
- `config_help` had a dead `if/else` that assigned `write_func = print` in both branches, and the `--write-func` help text was copy-pasted from the `arglist` argument
- `special_update` used a falsy check (`if not ov`) that conflated an absent key with a present-but-falsy value (`[]`, `{}`, `0`); replaced with an explicit `key not in dict` test so existing empty containers are merged into rather than blindly replaced

## [2.0.6] - 2026-05-11

- bugfix: `Yclept` was not re-exported from `ycleptic/__init__.py` after the `src/` restructure in 2.0.4; external packages importing `from ycleptic.yclept import Yclept` (the pre-restructure path) received `ModuleNotFoundError`; `Yclept` is now re-exported from the top-level `__init__.py` so `from ycleptic import Yclept` works as the stable public API

## [2.0.5] - 2026-05-06

### Changed
- restructured package

## [2.0.4] - 2026-05-01

### Fixed
- RTD workflow was triggering docs builds on wrong project (`pidibble` instead of `ycleptic`)
- README Contributing section linked to a different repository's fork page
- `test_makedoc` expected string was stale (`"Single-valued parameters:"` → `"Single-valued attributes:"`)
- Bare `except:` clauses in `walkers.py` narrowed to `except ValueError:`
- Mutable default arguments `userdict={}` and `new_data={}` in `Yclept` replaced with `None`-defaulted parameters
- `exit(0)` in `_endhelp` replaced with `sys.exit(0)`
- `D["name"]` in `walkers.dwalk` raised `KeyError` at the root config level; replaced with `D.get("name", "root")`
- `type(x) == list/dict` identity comparisons replaced with `isinstance()` throughout

### Changed
- `make-doc` subcommand and `make_doctree` now accept a path for `--root` (e.g. `docs/source/config_ref`), so the command can be run from the project root without a prior `cd docs/source`; `makedoc.py` refactored from `os.chdir()` traversal to `pathlib.Path` throughout
- Debug `print()` calls in `makedoc.py` and `conf.py` converted to `logging.debug()` and removed respectively
- `docs/requirements.txt` de-duplicated and dead dependencies (`recommonmark`, `commonmark`, `alabaster`, `sphinx-rtd-theme`, `pillow`, `mock`) removed
- `cli.py` `config_help` now has a safe fallback for `write_func` when an unrecognized value is passed

### Added
- `from __future__ import annotations` added to all source modules for Python 3.7/3.8 annotation compatibility
- `logging.NullHandler()` registered in package `__init__` per library logging best practices
- `pytest` step added to release workflow before PyPI publish
- Test suite expanded from 9 to 29 tests; `tearDown` added for automatic cleanup of generated files
- Test-generated output files added to `.gitignore`
- This changelog

---

## [2.0.3] - 2025-09-04

- Renamed `directive` to `attribute` throughout codebase and documentation

## [2.0.2] - 2025-09-04

- Refactored `make_doc` internal path-handling logic

## [2.0.1] - 2025-08-22

- Documentation updates

## [1.9.0] - 2025-08-18

- Added `update_user` method to `Yclept`

## [1.8.1] - 2025-08-04

- Fixed faulty special update of dict-like values with defaults

## [1.8.0] - 2025-07-29

- More informative error messages via `raise_clean`

## [1.7.0] - 2025-07-16

- Restructured code-base and expanded documentation

## [1.6.2] - 2025-06-18

- Added `--footer-style` argument to `make-doc` CLI command

## [1.6.1] - 2025-06-18

- Version and configuration housekeeping

## [1.6.0] - 2025-06-18

- Internal release

## [1.5.0] - 2025-06-15

- Added `example` subfield to `docs` attribute specification

## [1.4.1] - 2025-05-21

- Enabled `case_sensitive` boolean for all `str`-type attributes

## [1.4.0] - 2025-05-21

- Initial implementation of `case_sensitive` attribute

## [1.3.0] - 2025-04-01

- `Yclept.__init__` now accepts a `userdict` dict in addition to a file path

## [1.2.0] - 2025-02-10

- `make-doc` subcommand now emits RST cross-reference links at the top of every generated RST file

## [1.1.0]

- Fixed: default values now shown for dict-type attributes in `console_help`
- Fixed: `choices` validation now works with integer choices

## [1.0.7]

- Fixed bad string in doc builder

## [1.0.6]

- Implemented interactive help mode
- Added `config-help` CLI subcommand
- Added `make-doc` CLI subcommand

## [1.0.5]

- Added support for a user dotfile/rcfile

## [1.0.4]

- Added `**kwargs` to `console_help` to allow `write_func` override

## [1.0.3.3]

- Fixed spurious output

## [1.0.3.2]

- Fixed version detection bug

## [1.0.2]

- Updated documentation; added version detection

## [1.0.1]

- Added example base config resource

## [1.0.0]

- Initial release
