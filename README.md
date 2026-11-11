# vcard-nv

A vCard is a contact: a name, telephone numbers, addresses, an
organisation, a photograph. It is the format an address book exports,
a phone shares over a radio and a web service hands out. It is specified
in [RFC 6350](https://www.rfc-editor.org/rfc/rfc6350) (version 4.0), and
[RFC 2426](https://www.rfc-editor.org/rfc/rfc2426) (version 3.0) is the
version most files still are. [RFC 6868](https://www.rfc-editor.org/rfc/rfc6868)
defines how a parameter value holds a quote or a line feed, and
[RFC 7095](https://www.rfc-editor.org/rfc/rfc7095) defines a form of the
same data in JSON, called jCard. This package reads and writes all four on
a host, and reads and writes the content line of the first two on a
microcontroller.

## What a vCard is

A vCard is text in lines. Each line is a **property**.

```text
BEGIN:VCARD
VERSION:4.0
FN:Simon Perreault
N:Perreault;Simon;;;ing. jr,M.Sc.
item1.TEL;VALUE=uri;TYPE="work,voice";PREF=1:tel:+1-418-656-9254;ext=102
END:VCARD
```

A property has an optional **group** before a dot (`item1.`), a **name**,
any number of **parameters** after semicolons, a colon, and a **value**.
A line over 75 octets is **folded**: a line break and one space or tab
are inserted, and a reader removes them. A value that holds a backslash,
a semicolon, a comma or a line feed escapes it with a backslash. Some
values are **structured**: `N` is five components separated by
semicolons, `ADR` seven, and a component may itself be a comma-separated
list.

| Version | What differs on the page |
| --- | --- |
| 4.0 | A parameter is always `NAME=value`. A parameter value holds a quote or a line feed with the RFC 6868 escapes `^'` and `^n`. A telephone number is usually a `tel:` URI. |
| 3.0 | A parameter may have no name: `TEL;WORK;VOICE:` means `TYPE=WORK,VOICE`. A caret is a caret. Inline binary is base64 with an `ENCODING=b` parameter. `AGENT` and `LABEL` exist. |

This package performs no input or output. A card arrives as text or as
bytes the caller read and leaves as text or as bytes the caller writes.

## Install

```
novo pkg add vcard-nv
```

## Example

```novo
use vcard
use vcjcard
use vcvalue

fn main() [io]
    let text = "BEGIN:VCARD\r\nVERSION:4.0\r\nFN:Simon Perreault\r\nN:Perreault;Simon;;;ing. jr,M.Sc.\r\nBDAY:--0203\r\nEND:VCARD\r\n"
    match vcard.parse(text)
        Err(e) => println(e.message())
        Ok(card) =>
            match vcard.find(card, "N")
                Some(p) =>
                    let n = vcvalue.parse_n(p.value)
                    println(n.given[0])                  // Simon
                    println(n.suffixes[1])               // M.Sc.
                None => println("no N")
            println(vcjcard.to_jcard(card))
            // ["vcard",[["version",{},"text","4.0"],["fn",{},"text","Simon Perreault"],
            //  ["n",{},"text",["Perreault","Simon","","",["ing. jr","M.Sc."]]],
            //  ["bday",{},"date-and-or-time","--02-03"]]]
```

Build and test with `novo pkg build` and `novo test`.

## What the package contains

| Module | Contents | Runs on a device |
| --- | --- | --- |
| `vcscan` | Finds content lines in a byte buffer and copies their parts out: group, name, parameters with RFC 6868 decoding, the value as written or as text, the parts of a structured value. | yes |
| `vcwrite` | Writes a content line into a buffer a piece at a time, folding at 75 octets between characters, escaping text and parameter values. | yes |
| `vcard` | A whole card as a version and a list of properties, read from text and written to text, in both versions; lookup by name; building properties. | no |
| `vcvalue` | The table of properties and their value types; structured values (`N`, `ADR`, `ORG`, `GENDER`); `geo:` and `tel:` values; booleans and numbers; dates and times in vCard's basic form and jCard's extended form. | no |
| `vcjson` | The JSON of RFC 7095, read into a table of nodes and quoted for writing. | no |
| `vcjcard` | A card written as a jCard and a jCard read as cards. | no |
| `vcerror` | The faults the readers answer. | no |

## How to choose an entry point

**`vcard.parse_all` and `vcard.write_all` are the whole-card pair.** Use
them when the text is in memory and a heap that grows is fine. A property
keeps its value as it was written; `vcard.text_of` unescapes it, and
`vcvalue` interprets it once the property is known.

**`vcscan` and `vcwrite` are the content line, for a device.** The caller
owns two buffers, one it reads from and one it writes to, and the package
copies out of the first and into the second. A `[u8]` that is the
destination is made once with `list.with_capacity`, and a copy that does
not fit answers `false`.

**`vcjcard.to_jcard` and `vcjcard.from_jcard` change the form.** A jCard
read back is a card, and a card written from it is a vCard.

## The rules a user needs

1. **A value is kept as it was written.** `FN:Mr. John Q. Public\, Esq.`
   has the value `Mr. John Q. Public\, Esq.`. Escapes and the structure of
   the value are the business of the property, and the same line written
   again comes out as it came in, apart from its folds and the case of its
   names.
2. **Lines end in CRLF when written and in either when read.** A fold is a
   line break followed by one space or tab, and removing it joins the
   lines with nothing between. The package folds at 75 octets, counted
   from the start of the physical line, and never inside a UTF-8
   character; the space of a continuation counts toward its 75.
3. **Text escapes are `\\`, `\;`, `\,` and `\n`.** A reader also takes
   `\N` for a line feed. A writer drops a carriage return.
4. **A structured value is cut twice.** First at the unescaped semicolons,
   then each component at the unescaped commas. An escaped separator is
   text. Components that are absent are written, because the position
   carries the meaning.
5. **A group is part of the property.** `item1.TEL` and `TEL` are the
   same property in different groups. In a jCard the group is the `group`
   parameter, and it keeps the case it was written in.
6. **A parameter value is quoted when it holds a colon, a semicolon or a
   comma.** The quotes are not part of the value. A version 4.0 value is
   encoded with the escapes of RFC 6868, `^^` for a caret, `^n` for a line
   feed and `^'` for a quote. A version 3.0 card has no such escapes: a
   caret is a caret, and a quote or a line feed in a value is written as an
   apostrophe or a space.
7. **`TYPE`, `PID` and `SORT-AS` are lists, and are cut at every comma.**
   `TYPE="work,voice"` and `TYPE=work,voice` both have two values, which
   is what RFC 6350's own examples and RFC 7095's `SORT-AS` example mean.
   A value that has a comma of its own therefore cannot be a member of one
   of those lists.
8. **A parameter written without a name is a `TYPE`.** That is version
   3.0's `TEL;WORK;VOICE:`. It is read as `TYPE=WORK,VOICE` and written
   back that way.
9. **The version is the first line after `BEGIN`.** A card without one is
   written as 4.0. A card whose version is `3.0` is read and written
   with the 3.0 rules above.
10. **Dates keep their shape.** A birthday may be `19960415`, `--0415` for
    the day with no year, `1996-04`, or `---15`. `vcvalue.to_extended` and
    `to_basic` change the punctuation between vCard's basic form and
    jCard's extended form and refuse a value that is not one of the
    shapes. They do not invent the missing parts.
11. **A jCard value type that cannot be honoured is `unknown`.** A
    property the table has no type for, and a date or number that does not
    read as the type it declares, are written with their text unchanged.
    RFC 7095 section 5 asks for this so that nothing is lost. When the
    property declared a `VALUE`, it is kept in the parameter object as
    `value`, and written back.
12. **On a device, check the writer.** `VcW.ok` is false when anything did
    not fit, and the buffer holds what did. A reader's copy answers
    `false` when it did not fit, and holds what did.
13. **The offsets a scanner answers include the folds.** A length is not
    `end - start` unless the line was never folded. Copy and count what
    was copied.

## Running on a microcontroller

`vcscan` and `vcwrite` build for a microcontroller. `tests/embedded_probe.nv`
is a firmware program compiled for a Cortex-M as part of this package's
checks, so the claim is built rather than asserted. It plays a badge that
holds one contact: it writes a card with a group, a quoted parameter, a
comma, a line feed, a multi-byte name and a folded note, reads it back
field by field, and reads a version 3.0 card it was sent with a fold in
the middle of a number. It prints `PASS: vcard-embedded` under QEMU.

| What | Size |
| --- | --- |
| Flash for the whole probe, runtime included | 24,836 bytes |
| Static RAM of the probe | 600 bytes |
| Worst-case stack of the probe | 1,048 bytes |

The probe's own code is 13,574 of the flash bytes; the runtime and the
compiler's support library are the rest. The buffers are the caller's: the
probe makes ten, of 8 to 600 bytes each, with `list.with_capacity`. Two functions
take scratch space from the arena for the length of one call, sized by the
line they read: `vcscan.copy_text` and `vcscan.param_has`. Every other
function allocates nothing.

The other modules, `vcard`, `vcvalue`, `vcjson`, `vcjcard` and `vcerror`,
hold a whole card as strings and lists, which needs a heap that grows.
The manifest names them in `host_modules`, which leaves them out of a
device build. They perform nothing, so their effect budget is the core
layer's.

## What is not included

- **vCard 2.1.** Its quoted-printable encoding, its bare `CHARSET` rules
  and its line folding are not read. A 2.1 card is read as the 3.0 line
  it mostly is and is not transcoded.
- **Character sets other than UTF-8.** A `CHARSET` parameter is kept and
  not acted on, and the bytes of a value are never changed.
- **Decoding binary.** `PHOTO`, `LOGO`, `SOUND` and `KEY` hold their
  `data:` URI or their base64 as text. Decoding is
  `bytes.from_base64` in the standard library.
- **A nested card.** The 3.0 `AGENT` property holds a card as escaped
  text, and it is kept as text.
- **Validation of the whole card.** That `FN` is present, that `VERSION`
  is first, that a property appears the number of times its definition
  allows: not checked. A card that reads is a card that has content lines.
- **xCard (RFC 6351) and CardDAV.** Other formats and a protocol.
- **Time zone databases.** A `TZ` value is text, a URI or an offset.

## Related packages

- [ical-nv](https://novo-lang.org/packages/ical-nv) is the calendar
  sibling. Its content line is the same as this one's, and it is read for
  its shape.
- [mail-nv](https://novo-lang.org/packages/mail-nv) builds the message a
  card travels in.
- [ipaddr-nv](https://novo-lang.org/packages/ipaddr-nv), like this
  package, builds for a microcontroller.

## Tests

```bash
novo test tests/vcscan_tests.nv          # the scanner and the writer
novo test tests/vcard_tests.nv           # whole cards, both versions, the faults
novo test tests/vcvalue_tests.nv         # structured values, dates and times (RFC 7095's tables)
novo test tests/vcjson_tests.nv          # the JSON reader and quoter
novo test tests/vcjcard_tests.nv         # RFC 7095's examples, both directions
novo test tests/rfc_vectors_tests.nv     # every example of RFC 6350 and RFC 2426
bash tests/coverage.sh                   # merged line coverage of src/
```

`tests/gen_vectors.py` extracts the examples from the RFC Editor's text of
the RFCs: 14 complete cards and 105 property lines from RFC 6350, and 2
complete cards and 58 property lines from RFC 2426. Each is read, written,
read again, converted to a jCard and back, and the result is compared with
the first. The examples of RFC 7095 are written out by hand in
`vcjcard_tests.nv` and `vcvalue_tests.nv`, each beside the vCard line it
converts.

The suite also pins the writer's one hard rule, which is that no physical
line passes 75 octets and no fold falls inside a character, with strings
of two-, three- and four-octet characters long enough to fold many times.

Line coverage of `src/` is 100%.

## Licence

Apache-2.0. See `LICENSE`.
