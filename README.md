# DecimalParseReceipt

[配布ZIPをダウンロード](./DecimalParseReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline compatibility and minimum-edit receipt workbench for Java DecimalFormat over fixed synthetic number strings. Parsing can return Long, Double or BigDecimal; a successful prefix is not necessarily a full parse. Reusing ParsePosition may retain a stale errorIndex after success. Grouping rollback and exponent handling can even yield a numeric value that is not the value obtained from parsing the consumed prefix independently. This tool compares result representation, source consumption and retry state.

## Start

Linux, Python 3.12 standard library, OpenJDK **21.0.13.1**. The fixed bundled Java probe runs in source-file mode. No external dependencies, network, application data, arbitrary format patterns, currency/financial input, or accounts. Untested JVM/platform returns HOLD.

    python3 -B decimal_parse.py plan examples/01-integer-only-prefix-versus-full.json --out receipt.json --export replay
    python3 -B decimal_parse.py check examples/01-integer-only-prefix-versus-full.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir replay-check

Use new paths only. Successful plans export the fixed Java probe, standalone replay, recipe, trace, observations and canonical final-state bytes/evidence. Check recomputes canonical equality, not a signature. Exit 0 match/repair (replay: all modeled observations agree, including null parse failures/guards), 2 input/output/receipt invalid, 3 HOLD. A matched parse failure is not successful parsing; constrain status/result/full explicitly according to your policy.

## Bounded data

64 complete synthetic examples. Version 1 contract: 1–12 steps, each old policy plus 1–5 choices (first candidate baseline), 1–4 fixtures and 1–60 hard/soft views (at least one hard old/candidate). Fixture {"text":"12.34x","symbols":"us","big_decimal":false,"integer_only":false,"grouping":true,"position":0,"error_index":-1}. Source ≤48 BMP code units; allowed ASCII digits, Arabic-Indic digits, fullwidth digits, minus/plus, dot/comma, E, x, N/a, infinity, whitespace (space/HT/LF/CR), semicolon, underscore. Every potential E digit run with optional sign is ≤4 digits and numeric magnitude ≤350. This bounds synthetic values/exponents while including overflow/underflow. No arbitrary Unicode, localized currency or patterns. 
- A fixed "#,##0.###" DecimalFormat and Locale.ROOT DecimalFormatSymbols with explicitly set decimal/grouping (us dot/comma, de comma/dot), minus "-", zero digit "0", NaN "NaN", infinity "∞", exponent separator "E". The us/de switches change these symbols, not full locale behavior.
- Policy {"op":"parse","index":0}. parse calls actual DecimalFormat.parse(text, current ParsePosition). big_on/off, int_on/off, group_on/off call real setters; us/de updates fixed symbols. seek(i) calls setIndex on existing ParsePosition (retains errorIndex); new_position(i) creates a new ParsePosition (error index -1); clear_error sets -1; reset re-creates initial formatter and position; noop retains. index 0..48, but only seek/new_position accept nonzero. Positions beyond text length produce explicit outside_source workbench guard without API call. Fixture starts in range and seed error index -1..48.

## Observations

Native exact position, error index, current configuration, unconsumed suffix, parse return type/value captured. Long uses canonical decimal string, BigDecimal uses exact unscaled decimal string and signed scale, Double uses raw 64-bit hexadecimal representation, null means parse failed. Non-finite Double represented by raw bits, not JSON float. Each parse records consumed text/span and full flag. Derived from the independently verified lexical grammar (not private native parser internals): effective exact decimal coefficient/scale or special value, negative-zero lexical sign, committed-prefix exact value, and flag for uncommitted exponent when rollback leaves an exponent beyond the returned position. Double rounding verified by exact rational oracle. A finite lexical input may return infinity or zero, and integer_only can return Double for a parsed negative exponent. BigDecimal mode still returns Double for NaN/infinity.

Important pinned observation: us grouping enabled, text "1,E2" parses to Long(100) with index 1, leaving ",E2"; parsing committed prefix "1" alone gives Long(1). The matrix and direct CLI boundary test distinguish the two, with modeled effective exponent evidence. Similar patterns may retain a grouping rollback index after exponent interpretation. This is a compatibility observation, not universal promise or recommended numeric validation rule. Checking only end index or parsed value is insufficient.

Production scans code units and models decimal values; independent oracle uses a regular-language prefix and exact Fraction with separate float rounding. All allowed optimizer vectors compared independently; actual JVM agreement required for each evaluated profile. Planner minimizes changed candidate sites, then changed listed observations (including soft), then lexicographically lowest index vector. Same-depth proof required; max 10,000 candidate vectors. Unsupported runtime, model/native discrepancy, infeasibility or cap → HOLD without selected export. No direct editing of application code.

## Primary sources and scope

[Java SE 21 DecimalFormat](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/DecimalFormat.html), [ParsePosition](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/ParsePosition.html), [NumberFormat](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/NumberFormat.html). These document prefix parse, failure null and index/error state, Long/Double/BigDecimal types, Unicode decimal digit recognition, negative zero modes, special values. The exact grouping rollback and exponent behavior, error-index retention and observed numeric rounding/classification are pinned-native results. No general locale/pattern parser, percent/currency, formatting, financial calculations/decisions, arbitrary user data, arbitrary exponents, concurrent parsing or validation/security guarantee.

Different from DecimalScaleReceipt (BigDecimal arithmetic/scale), DateResolveReceipt (date parser resolution), NumfmtScaleReceipt/PrintfNumberReceipt (numeric display): this is DecimalFormat prefix and result representation migration. No universal novelty or market-demand claim.

## Reproduce

    python3 -B tests/oracle.py
    mkdir verification-local
    for s in 0 1 2 3; do python3 -B tests/matrix.py --shard "$s" > verification-local/matrix-"$s".json; done
    python3 -B tests/matrix_merge.py verification-local
    python3 -B tests/release.py

Compare with verification and VALIDATION.md. MIT, inherited framework notices retained.
