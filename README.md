# ScopeKeyLedger 1.0

[配布ZIPをダウンロード](./ScopeKeyLedger-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


日本語（配布ZIP内: `README.ja.md`） · MIT · Local XML identity review

A warehouse, customer account or other repeated XML scope can have an independent XSD key table. A reference moved to a new scope may resolve to a different row **even if its typed key value is unchanged and both documents are schema-valid**. A global match in another scope also does not satisfy a local keyref. ScopeKeyLedger reviews these routes, shows the actual typed tuple and candidate evidence, and compares two XML revisions using explicit stable identifiers. It cross-checks its restricted explanation against actual native XML Schema 1.0 validity. It never repairs a document by guessing which row the reference was meant to target.

## Quick start

Python 3.10+ and the free lxml package; verified on Python 3.12/lxml 6.1.1/libxml2 2.14.6 and Python 3.13/lxml 5.4.0/libxml2 2.9.14. Use an existing trusted installation or the declared package from the official Python package index if needed. No API, account or paid service.

```sh
python scope_key_ledger.py audit examples/ledger.xsd examples/before.xml
python scope_key_ledger.py compare examples/ledger.xsd examples/before.xml examples/after.xml
```

For a retarget-only scenario with **both snapshots schema-valid**, run:

```sh
python scope_key_ledger.py compare examples/ledger.xsd examples/before.xml examples/retarget-only.xml
```

The exact lexical and typed tuple of R-move is unchanged; the native-valid target switches I-A to I-B.

The example before audit is valid (exit 0); the example after is deliberately identity-invalid (exit 3), with a complete comparison receipt. Exit 0 = audited snapshot/after snapshot schema-valid; **not** proof the business route is desired. Exit 3 = native identity-invalid document with full explanation. Exit 2 = unsupported schema/document, non-identity schema error, inconsistent identifiers, native/model disagreement or other refusal. JSON to stdout; diagnostics to stderr. Source XSD and XML files are only read.

The tool accepts the **same** restricted XSD for both snapshots. It aligns scopes by a required string/token attribute, default `id`, and rows by a required string/token attribute, default `rid`, unique within each row type across the document. Set explicit alternatives using `--scope-id scopeCode --row-id recordCode` when the schema declares them. These identifiers are the user's comparison identity contract; they need not be XSD key fields. They are not inferred from order or line numbers.

## Supported document shape

One global root, inline complex type with one repeated direct scope element declaration; inline scope type with a direct sequence of row type declarations and attributes. Each row is attribute-only, inline type. Identity declarations are on the scope element only. For example:

```xml
<xs:key name="ProductKey">
  <xs:selector xpath="o:item"/>
  <xs:field xpath="@code"/>
  <xs:field xpath="@zone"/>
</xs:key>
<xs:keyref name="RequestRef" refer="o:ProductKey">
  <xs:selector xpath="o:request"/>
  <xs:field xpath="@code"/>
  <xs:field xpath="@zone"/>
</xs:keyref>
```

See `examples/ledger.xsd` for the full XSD and actual instance XML. Namespaced schema requires qualified elements and unqualified attributes; no-namespace schema also works. Selector is exactly one direct row QName; fields are declared unqualified attributes. Keyref refers to same-scope key or unique with identical ordered field type declarations.

## Receipt interpretation

Each constrained row records constraint, category, scope ID, row ID, line, field names/types, parsed lexical attribute values, typed tuple, missing fields and status. Full candidate count and digest are recorded, with up to 12 concrete candidate examples. Candidate digest hashes sorted scope/row identities (outside candidates grouped by scope). A change beyond the 12 displayed examples is still detectable.

- `key_member`: complete key/unique tuple unique in its current scope.
- `duplicate_in_scope`: duplicate complete tuple in its current scope. All members of that duplicate group are labeled; native validators may report only later duplicates.
- `missing_key_field`: an xs:key member is missing one or more fields.
- `incomplete_ignored`: incomplete xs:unique or xs:keyref tuple does not participate.
- `matched`: exactly one local candidate.
- `ambiguous_local_duplicate`: multiple local matches; target key/unique itself invalid because duplicated, not necessarily a separate native keyref diagnostic.
- `unresolved_elsewhere`: no local match, but typed matches in other scopes. Other candidates are diagnostic only, never an automatic repair.
- `unresolved_nowhere`: no matching typed key even in other scopes of the constrained document.

Within admitted types, string preserves whitespace, token collapses XML whitespace only, integer/decimal compare values rather than lexical spelling, and boolean maps 1/true and 0/false. A parsed lexical value is after XML attribute normalization, not literal source bytes. No generic Unicode normalization, case folding or numeric coercion of string attributes. Both native and restricted-model validity must agree.

Compare reports `scope_moved`, `typed_tuple_changed`, `lexical_changed_same_typed_tuple`, status and candidate count/identity changes, gained/lost unique target, changed target row, same typed tuple retargeted, and record additions/removals. `no_semantic_delta_detected` refers only to these constrained identity observations, not general XML equivalence. Report includes native validator diagnostics, schema/XML hashes and engine versions.

### Invented supply ledger example

| Record | What happens |
|---|---|
| R-move | key (1, north dock) remains equal; move site A → B; target switches I-A → I-B |
| R-stays | key unchanged; I-X moved away; match exists elsewhere but local reference becomes unresolved |
| R-lex | 0001 / spacing → 1 / normalized token; same typed tuple and target |
| RP-lex | decimal 1.20 → +1.200; boolean true → 1; same typed tuple |
| RP-string | xs:string X␠␠Y → X␠Y; distinct values, reference becomes unresolved |
| R-miss | incomplete ignored → complete nonmatching tuple |
| R-ambiguous | points at invalid duplicate local key |

The sample also demonstrates repeated equal values in separate scopes, incomplete unique members, invalid missing mandatory key fields, and duplicate unique keys. Native schema validity alone cannot tell whether a valid retarget is desired.

## Primary references / difference

- [W3C XML Schema 1.0 Part 1 Structures, §3.11](https://www.w3.org/TR/xmlschema-1/#cIdentity-constraint_Definitions): identity constraints on elements, identity-constraint tables, qualified node sets and equality of typed key sequences. This app deliberately limits the grammar to a repeated scope with sibling row types; it does not implement arbitrary nested identity-constraint propagation.
- [W3C XML Schema 1.0 Part 2 Datatypes](https://www.w3.org/TR/xmlschema-2/) distinguishes value spaces, lexical spaces and whiteSpace behavior. Same spelling is neither necessary nor sufficient evidence of value equality without type/normalization context.
- [lxml validation](https://lxml.de/validation.html) provides the native XMLSchema validator and error log. Native validation remains the source of schema-valid/invalid assessment; the app adds scoped candidate evidence and a stable-ID revision delta that flags valid-but-retargeted links and missing-local/matches-elsewhere distinctions.
- Local README search for xs:keyref, XSD identity constraints, XML Schema keyrefs; read-only Masanori-Spec queries for XSD/keyref and XML Schema/identity found no direct overlap. Earlier XML base-URI, foreign-key or JSON Schema tools address different structures. Limited keyword screening, not an exhaustive novelty/patent claim.

## Deliberate limits

- Closed XSD 1.0 subset only: one global root; direct repeated scopes; direct rows with simple attributes; no include/import, named/derived/custom simple types, annotations, XSD 1.1 features, mixed content, complex child values, descendant/wildcard/union selectors, nested scopes, outside-scope refer, form overrides, default/fixed values, nil, xsi:type, namespaced instance attributes or external schema access. Schema declaration and selector local names are ASCII NCName subset. Five admitted built-in atomic types: xs:string, xs:token, xs:integer, xs:decimal, xs:boolean. Ordered field types must match exactly (does not generalize XSD equality between compatible different types).
- Input XSD ≤2 MiB and XML ≤16 MiB; up to 1,000 scopes, 15,000 rows, 100,000 constraint observations, 100 row types/constraints, 1–8 distinct fields, value length ≤2,048 characters, nonempty comparison IDs ≤256 characters. Integer/decimal literals at most 18 digits including leading/trailing zeros; no exponent or arbitrary-precision generalization. Parser refuses DTD, comments, PI/entity nodes. Native validation runs before the row/record limits, so the tool is not a hardened adversarial-document sandbox.
- Ordinary validation failures outside identity constraints are refused, not explained here. If identifiers are reused or renamed, comparisons may look like removal/addition by design. Native diagnostic order/message text differs by library version. Counts of modeled duplicate group members are not counts of native diagnostics. Candidate digest identifies known row IDs, not a cryptographic proof of real-world object identity.
- Tool is read-only, no network and no automatic correction. Sensitive source XML and report (includes field values) should remain private. All supplied files synthetic; no real user business schema or Windows/macOS physical test, GUI/accessibility, adversarial load or production data validation.

## Verification

```sh
python tests/oracle.py
python tests/cli_guards.py
python tests/native_c.py
```

The optional last test uses the already-installed libxml2 shared library via its C API on synthetic fixtures, independently of lxml's wrapper. Each Python/lxml environment: 122 pairs/244 documents, 140 native-valid and 104 native-invalid, 13,974 modeled identity records, 13,089 local and 4,386 outside candidate digest receipts, 7,126 deltas, including 133 same-tuple retargets and 20 pairs with both documents valid and a same-tuple retarget. 60 no-namespace pairs. A 20-outside-candidate case proves that the identity digest flags a replacement outside the displayed 12 examples even when counts and displayed examples are identical. Separate native C API verified all 244 outcomes. Actual CLI on namespace-prefix variant, 32 refusal cases, valid/invalid exit and source bytes unchanged. Evidence in `verification/`.

Regenerate with the same lxml/libxml2 version:

```sh
python tests/fixtures.py rebuilt
python scope_key_ledger.py audit rebuilt/ledger.xsd rebuilt/before.xml > rebuilt/before-audit.json
python scope_key_ledger.py compare rebuilt/ledger.xsd rebuilt/before.xml rebuilt/retarget-only.xml > rebuilt/retarget-only-compare.json
python scope_key_ledger.py compare rebuilt/ledger.xsd rebuilt/before.xml rebuilt/after.xml > rebuilt/compare.json
```

Last command intentionally exits 3. All example artifacts and verification reports reproduced from the packaged source.
