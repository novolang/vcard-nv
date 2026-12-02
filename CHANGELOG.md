# Changelog

All notable changes to vcard-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2 — 2026-12-02

### Changed

- `vcjson` reads the four digits of a `\u` escape with `ascii.hex_value` and writes the `\u00XX` escape of a control byte with `ascii.hex_digit`, in place of an if chain and two slices of a digit string, 6 lines.  The text read and written is the same.  The device probe is 24,076 B before and after.
- The `novo` floor is `>= 0.26.10`.

## 0.1.1 — 2026-11-29

### Changed

- The private `is_digit` of `vcjson` is `ascii.is_digit`, 3 lines.  No signature or answer of the package changed.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.0 — 2026-11-11

First release.

### Added

- `vcscan` and `vcwrite`: the vCard content line for a microcontroller.
  The reader finds lines, groups, names, parameters and values in a byte
  buffer in place, skipping folds as it copies, and decodes RFC 6868
  parameter escapes. The writer folds at 75 octets between characters and
  escapes text and parameter values. Both are `@tier(embedded)`, and
  `tests/embedded_probe.nv` builds them for a Cortex-M as part of the
  package's checks.
- `vcard`: a whole card in vCard 4.0 (RFC 6350) and 3.0 (RFC 2426),
  read from text and written to text. A 3.0 parameter without a name is a
  `TYPE`, and a 3.0 card has no RFC 6868 escapes.
- `vcvalue`: the table of properties and their value types, structured
  values (`N`, `ADR`, `ORG`, `GENDER`), `geo:` and `tel:` values,
  booleans, integers and floats, and dates and times in the basic and the
  extended form.
- `vcjson` and `vcjcard`: the JSON form of RFC 7095, read and written.
- Tests: every example in RFC 6350 and RFC 2426 (16 cards and 163
  property lines), each as a round trip through text and through a jCard;
  RFC 7095's examples and its date and time tables. Line coverage of
  `src/` is 100%.

### Known

- The parameters `TYPE`, `PID` and `SORT-AS` are cut at every comma, quoted
  or not, so a value of one of them cannot hold a comma.
- `vcscan.copy_text` and `vcscan.param_has` take scratch space from the
  arena for the length of one call.
- vCard 2.1, character sets other than UTF-8 and xCard are not read.
- `vcard`, `vcvalue`, `vcjson`, `vcjcard` and `vcerror` are named in
  `host_modules` and are left out of a device build.
