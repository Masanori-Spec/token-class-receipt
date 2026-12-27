# TokenClassReceipt

[配布ZIPをダウンロード](./TokenClassReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility and minimum-edit receipt for Java java.io.StreamTokenizer token-class settings, physical Reader lookahead and the one-slot pushBack operation. Changing classification can change a token type or word composition even after the reader fetched a character. Ordinary LF and EOL can share the numeric ttype code; use line and other observations. A non-number's nval may retain an earlier number. Review the whole synthetic sequence rather than one displayed token.

The native Java API supplies tokenization. This tool compares explicit finite old/candidate operations, independently verifies public fields/reader transfer, and finds minimum permitted changes preserving selected observations. Distinct from TokenizerDelimiterReceipt (StringTokenizer delimiter/cache) and ScannerCursorReceipt (Scanner token/line/integer cursor). No parser generation or production edits.

## Run

Python 3 standard library and trusted OpenJDK **21.0.13.1** source-file launcher (verified Linux and Python 3.12.16). No dependencies, network, credentials, real data, arbitrary grammar or input, comment or escape grammar, source evaluation, security or detection/evasion testing. Fixed in-memory ASCII fixtures only. Other runtime or model/native discrepancy HOLD.

    python3 -B token_class.py plan examples/01-number-versus-raw-character.json --out receipt.json --export replay
    python3 -B token_class.py check examples/01-number-versus-raw-character.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Exit 0 certified/checked, 3 HOLD, 2 invalid input/I/O. Choose fresh output paths. Export includes separate replay.py and fixed self-authored TokenClassProbe.java, recipe, trace, observations and .final/.evidence.json files. .final is canonical ASCII JSON of core state with LF. Check recomputes full receipt.

## Contract v1 and fixed API calls

1..12 sequential steps, each with old and 1..5 unique permitted choices (choice 0 initial candidate). 1..4 fixture objects with only text_hex (lowercase ASCII byte hex, <=12 bytes): letters A-Z/a-z, digits, - + . , : ! _, space, HT, CR, LF and single/double quotes. Slash, backslash, other controls and all non-ASCII excluded. 1..60 views with id, fixture, stage (0 initial), metric, target old/candidate (hard), soft (secondary objective); at least one hard. Unique JSON keys, max 6 MB. Each operation object has exactly op, a fixed identifier:

- noop; restart (new memory Reader and default StreamTokenizer); next (nextToken); push (pushBack).
- reset_syntax (all entries ordinary); letters (A–Z/a–z wordChars); digits_word (0–9 wordChars); digits_ordinary (0–9 ordinaryChars); parse_numbers (parseNumbers); underscore_word; comma_word; word_space (wordChars on one fixed character); comma_space; ws_basic (whitespaceChars 0..32); comma_ordinary; space_ordinary; dot_ordinary; minus_ordinary; double_quote/single_quote; double_ordinary/single_ordinary; eol_ordinary/eol_space (CR and LF); eol_on/eol_off (eolIsSignificant); lower_on/lower_off (lowerCaseMode). No arbitrary range, char, comments or escapes.
- Lowercase applies to word tokens only. Quote ends at matching quote, CR/LF or EOF within this no-backslash domain; missing closing quote can return body. Word/number/space attributes interact: wordChars and parseNumbers add attributes; whitespaceChars, ordinaryChars and quoteChar replace relevant classification in tested runtime. Whitespace wins at leading token position, numeric classification wins over word, and a word can continue through characters carrying either word or numeric attributes. E.g. configure comma as whitespace then add word: leading comma skipped, interior comma can join word. Numeric scanning after entry recognizes digit/dot directly even if subsequent char classification changed. Scope only pinned runtime and fixed test literals.
- Numeric recognition includes a single decimal point, optional minus; bare dot can yield zero and minus-dot negative zero. A lone minus followed by nonnumeric text is a character and can prefetch the next char. No arbitrary number format, exponent, plus-sign numeric parsing or general float parsing claim. <=12 ASCII chars ensures decimal integer numerator/divisor exact; actual raw IEEE binary64 bits including negative zero retained.
- nextToken reads physical characters from a fixed counting Reader. A lookahead may have been read physically but remain logically unprocessed; config changes may affect it. read_position/physical_remaining describe Reader transfer frontier, NOT a logical token cursor or full remaining tokenizer input. No reflection. Repeated push calls keep one pending token; push before first does nothing; pushing EOF can replay EOF; replay keeps ttype/sval/nval, line and reader position even after config changes. push_pending, eol and lower are harness bookkeeping of public calls, not native getters. resetSyntax changes classification, not saved fields, Reader, flags or pending token. Restart resets all.
- CRLF in whitespace classification counts as one line; EOL-significant CR can return before LF physically fetched, then next fresh call skips LF. Reclassifying CRLF between calls does not undo pending skip in tested version. Ordinary LF ttype 10 can occur without counting a new line: token_kind=line_code is the code, not universal EOL certainty. Native ttype values -4 initial, -3 word, -2 number, -1 EOF, nonnegative character. Quote vs ordinary character distinguished by present sval; empty quoted body is empty hex, not null. sval cleared for fresh non-word/non-quote; nval raw bits remain stale on non-number. Do not interpret stale fields as successful tokens.

Metrics: state, status, ready, ttype, sval_hex, nval_bits, line, read_position, physical_remaining, eol, lower, push_pending, result, token_kind, sval_length, number_bits, stale_number_bits, negative_zero, read_delta, transferred_hex, line_delta, replayed, field_changed, suffix_length, size, output_hex, diagnostic. transferred_hex is bytes physically read this stage (empty if none; null initially or restart). read_delta or line_delta can be negative only for restart. result is token code on next, void otherwise; other current fields may remain stale. replayed identifies next call served by the pending push. .final binds raw core fields including result, not only current token.

Objective minimum edited steps vs candidate 0, then minimum changed views including soft, then lexicographic choice indices. Entire first feasible depth must complete, limit 10,000 vectors; any encountered native/model mismatch or incomplete proof HOLD. No claim outside declared finite operations and fixtures.

## Verification

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Production is a read/lookahead and bit-attribute model; independent oracle uses logical span enumeration, distinct membership sets, Fraction decimal conversion and physical transfer frontier. Exhausts every permitted vector for oracle contracts; both compare to native StreamTokenizer fields and public Reader calls. See VALIDATION.md and verification JSON.

Primary source: [Java SE21 StreamTokenizer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/StreamTokenizer.html). Observed code/line/field lookahead details scoped to tested version. MIT and inherited notices; JDK external, not bundled.
