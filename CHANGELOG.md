# Changelog

All notable changes to the Ultimate Basic extension are listed here. The compiler versions in brackets
(e.g. *UB 1.6.3*) are the Ultimate Basic releases whose language elements the extension follows.

## [0.5.0] — 2026-12-23

*UB 1.7.1 – 1.8.0*: BASIC spellings, string functions, keywords as names, local variables, struct variables.

### Added
- Highlighting: `restore`, `swap`, `locate`, `?`, `true` / `false`, `bool` / `boolean`, `name$` variables,
  `0xFF` / `&HFF` / `&B101` numbers, `endif` / `endselect` / `endwhile` / `endsub` / `endfn` / `endfunction`,
  `instr`, `ucase$`, `lcase$`, `hex$`, `inkey$`, `option explicit`, `option recursion`.
- Highlighting: `option integer`, `global.name`, `dim shared` / `shared`.
- A keyword that is declared as a name (`var line = 10`) is coloured as a variable in its declaration.
- Snippets `restore`, `swap`, `locate`, `ongoto`, `ongosub`, `varb`, `fort`, `selectr`, `fns`, `instr`, `ucase`,
  `lcase`, `hexs`, `inkeys`, `optexp`, `optrec`, `optint`, `global`, `structvar`, `dimstruct`, `strlen`.

### Changed
- The `bye` snippet's description: the screen is kept since UB 1.8.0.

### Fixed
- Auto-indent after `for …`, `while …`, `sub …`, `fn …`, `select …`, `loop n`, `sprdef n` (only the bare words matched).
- Formatter: one-line `for … : … : next` and `sub … : … : end sub` no longer indent the following lines,
  `next j, i` closes both loops, the joined endings (`endif` …) close their block, `else: statement` in a `select`.

## [0.4.7] — 2026-12-19

*UB 1.7.0*: checked against the released 1.7.0 compiler (tag `1.7.0`); every keyword and built-in function it
knows is highlighted. No language changes since 0.4.6.

## [0.4.6] — 2026-12-19

*UB 1.6.9 – 1.7.0*: `let` and UPIC pictures.

### Added
- `upic load` / `upic on` / `upic show` / `upic off` and `upic()` are highlighted; a variable named `upic` is not.
- Snippets `upic` (a whole viewer program), `upicload`, `upicon`, `upicshow`, `upicoff`.
- `let` is highlighted like `var`, with a snippet.

## [0.4.5] — 2026-11-13

*UB 1.6.7*.

### Added
- `sprhit()` and `sprbghit()`, the short forms of `sprite_hit()` / `sprite_bg_hit()`, are highlighted as built-in
  functions.
- README: status badges (Marketplace, GitHub, the Ultimate Basic compiler).

## [0.4.4] — 2026-11-09

*UB 1.6.7*: the Ultimate 64 palette.

### Added
- `palette` is highlighted with `speed` / `badlines` (Ultimate 64 statements).
- Snippets `palette` (`palette "file.vpl"`), `palettec` (`palette i, $RRGGBB`), `palettergb`
  (`palette i, r, g, b`) and `palettereset` (`palette reset`).

## [0.4.3] — 2026-11-09

### Changed
- The icon fills its frame: 256×256 with the artwork edge to edge instead of a small picture in a 128×128 frame.

## [0.4.2] — 2026-11-09

### Changed
- README: a *Getting started* section for the Marketplace install replaces the local `.vsix` instructions,
  which moved to *Building from source*; the compiler link points to the
  [Ultimate Basic releases](https://github.com/zstarczali/UltimateBasic/releases).
- `package.json`: the repository link points to this repository; `"license": "MIT"`.
- This changelog.

## [0.4.1] — 2026-10-31

### Changed
- `ultimateBasic.defaultOutputDir` and the `ultimateBasic.d64AddFiles` entries are resolved to absolute paths:
  relative values are taken against the source's workspace folder (or the source's folder without a workspace),
  and `${workspaceFolder}` works.

### Fixed
- The output directory is created before a build when it does not exist (the compiler does not create folders).
- `.claude/**` is no longer packed into the `.vsix`.

## [0.4.0] — 2026-10-25

*UB 1.6.4 – 1.6.6*: floating point, `PRINT USING`, source options, richer struct types.

### Added
- Grammar: float literals (`2.5`, `.5`, `1E6`, `2.5e-3`), the `^` operator, `SQR` / `TAN` / `ATN` / `EXP` / `LOG` /
  `FIX` / `CINT` / `CSNG` / `CDBL`, bare `rnd`, `PRINT USING`, `option basic print` / `option strings`,
  `TYPE name … END TYPE`, `STRING * n` fields, `AS TypeName` struct parameters.
- Formatter and auto-indent for `type … endtype` and `TYPE … END TYPE` blocks.
- Setting `ultimateBasic.basicPrint` (passes `--basic-print`).
- Snippets: `dimd`, `floatfn`, `pow`, `forf`, `rndf`, `printusing`, `optbp`, `optstr`, `typeq`, `typefield`,
  `substruct`, …

## [0.3.0] — 2026-10-08

*UB 1.6.3*: QBasic-style syntax and runtime strings.

### Added
- Grammar: `DIM`, `FUNCTION`, `ELSEIF`, `DO`, `WEND`; `AS` with `BYTE` / `INTEGER` / `WORD` / `SINGLE` / `DOUBLE` /
  `STRING`; `CASE IS`; `LEFT$` / `RIGHT$` / `MID$`; `'` comments; the `<>` operator.
- Formatter and auto-indent for `ELSEIF`, `DO … LOOP [UNTIL|WHILE]`, `WHILE … WEND`, `FUNCTION` blocks and
  one-line `DO` / `WHILE` loops.
- 22 snippets: `dim`, `dima`, `function`, `subq`, `ifelseif`, `dow`, `dou`, `wend`, `selectcase`, `exitq`,
  `left` / `right` / `mid`, `concat`, `prints`, `inputq`, …

### Fixed
- An uppercase `IF … THEN` did not indent its block.

## [0.2.0] — 2026-05-23 … 2026-10-04

The first releases, developed under one version number.

### Added
- Language `ultimate-basic` for `.ub` files: syntax highlighting, auto-closing pairs, folding, indentation rules.
- **Build commands**: `.prg`, verbose build, `.d64` disk image (with `ultimateBasic.d64AddFiles` → `--add`),
  Magic Desk `.crt` cartridge, debug symbols (`--debug` → `.sym` / `.dbg` / `.vs`), asm listing (`--asm`),
  Exomizer — with *Run in VICE* variants, a task provider and a problem matcher.
- **Formatter** (*Format Document* and *Ultimate Basic: Format Document*) with `select` / `case` handling.
- Settings for the compiler, VICE, the output folder, Exomizer and `--explicit` mode.
- Snippets following the language from the first release to *UB 1.6.2*: graphics and block graphics
  (80×50), charsets, sprites, sound and the `tune` tracker (with `imod` / `ifilt` / `igate` / `itab`), `sfx`,
  maps (`map view`, `map load`, scrolling), I/O and disk (`load`, `save`, `open`, `chain`), REU, U64 turbo,
  IRQ / NMI / CIA timers, `fn` functions, `select` / `case`, `times` loops, 16-bit memory and more.

### Fixed
- Quoted compiler / VICE paths run in PowerShell (the `&` call operator is added on Windows).
- The `tune` grammar and snippet use the real `speed` / `inst` / `order` / `pat` syntax.

[0.4.3]: https://github.com/zstarczali/UltimateBasicExtension/compare/cacb801...dev
[0.4.2]: https://github.com/zstarczali/UltimateBasicExtension/compare/916fa1d...cacb801
[0.4.1]: https://github.com/zstarczali/UltimateBasicExtension/compare/12776b0...916fa1d
[0.4.0]: https://github.com/zstarczali/UltimateBasicExtension/compare/24663e1...12776b0
[0.3.0]: https://github.com/zstarczali/UltimateBasicExtension/compare/f04a658...24663e1
[0.2.0]: https://github.com/zstarczali/UltimateBasicExtension/compare/a07e7b5...f04a658
