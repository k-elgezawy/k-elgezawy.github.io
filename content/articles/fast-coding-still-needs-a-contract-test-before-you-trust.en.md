A helper that looks sensible can still accept the wrong inputs, round a value unexpectedly, or work only for the example in its prompt. Faster implementation makes a small, explicit contract more valuable: it gives the developer something concrete to inspect and challenge.

In my [original LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7521647144043462656/), I argued that being able to produce code quickly does not replace understanding what it does and how it affects the system. This article turns that principle into a small review exercise. The implementation and tests below use synthetic inputs; they do not access an application or database.

## Start with decisions, before the function

Suppose an API accepts an amount as text and needs an integer count of minor units. This example deliberately supports a fixed scale of two decimal places. `"12.30"` becomes `1230`; `"0.1"` becomes `10`.

Define the behavior before reading any implementation:

- Input must be a string containing ASCII digits, with an optional dot and one or two fractional digits.
- Zero is allowed. Negative values, signs, leading zeros such as `"01"`, whitespace, separators, currency labels and exponent notation are rejected.
- Reject missing whole digits (`".5"`) and an empty fraction (`"1."`). These are product decisions, not universal number rules.
- Reject input longer than 32 characters before numeric conversion.
- Return a nonnegative JavaScript safe integer, or throw. Do not silently round an amount or repair its format.

There are two different questions here: is the representation allowed, and is the resulting value in range? A valid decimal string can still exceed the output type's capacity.

## Why a plausible one-liner is insufficient

`Math.round(parseFloat(value) * 100)` does not implement that contract. `parseFloat("12USD")` accepts a numeric prefix. It also accepts exponent notation and ignores leading whitespace. That is documented parsing behavior, but our API needs a stricter grammar. [MDN documents these parsing rules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat).

Checking only `Number.isFinite` would still allow fractions and values outside the safe integer range. A safe integer has a precise representability constraint, with a maximum of `9007199254740991`. [MDN explains the safe integer range](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isSafeInteger).

For this narrow parser, keep the whole and fractional parts as text until the exact integer calculation. Convert to `Number` only after checking the range.

## A complete implementation to review

```javascript
function parseAmountToMinorUnits(value) {
  if (typeof value !== "string") {
    throw new TypeError("Amount must be a string");
  }
  if (value.length === 0 || value.length > 32) {
    throw new RangeError("Amount length is out of range");
  }
  const parts = /^(0|[1-9][0-9]*)(?:\.([0-9]{1,2}))?$/.exec(value);
  if (!parts || parts[0] !== value) {
    throw new SyntaxError("Invalid amount format");
  }
  const fraction = (parts[2] || "").padEnd(2, "0");
  const minor = BigInt(parts[1]) * 100n + BigInt(fraction);
  if (minor > BigInt(Number.MAX_SAFE_INTEGER)) {
    throw new RangeError("Amount exceeds the safe integer range");
  }
  return Number(minor);
}
```

`padEnd` converts an absent fraction to `"00"` and `"3"` to `"30"`. The calculation uses integer `BigInt` arithmetic; no decimal floating-point multiplication is needed. The final conversion is bounded by `Number.MAX_SAFE_INTEGER`. MDN documents both BigInt arithmetic and the need to consider precision when converting between numeric types. [BigInt reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt).

The full-match check is intentional: the accepted representation must be the entire original input. There is no `trim`, locale conversion or fallback to zero hidden in this function. If a user interface should accept localized input, make normalization a separate, specified step and validate its output with the same server-side rules.

## Make the contract executable

Save the function and the following block in one file named `amount-contract.cjs`, then run `node amount-contract.cjs`. The assertion API is built into Node.js; no package installation is needed. [Node.js strict assertion documentation](https://nodejs.org/api/assert.html).

```javascript
const assert = require("node:assert/strict");
const accepted = [
  ["0", 0], ["0.1", 10], ["12", 1200], ["12.30", 1230],
  ["90071992547409.91", Number.MAX_SAFE_INTEGER]
];
for (const [input, expected] of accepted) {
  assert.equal(parseAmountToMinorUnits(input), expected);
}
const rejected = [
  "", " 12", "12 ", "12\n", "01", ".5", "1.", "1.234",
  "-1", "+1", "1e2", "12USD", "1,000.00", "١٢.٣٠",
  "Infinity", "90071992547409.92", "9".repeat(33), 12, null
];
for (const input of rejected) {
  assert.throws(() => parseAmountToMinorUnits(input));
}
for (let minor = 0; minor <= 10000; minor++) {
  const text = `${Math.floor(minor / 100)}.${String(minor % 100).padStart(2, "0")}`;
  assert.equal(parseAmountToMinorUnits(text), minor);
}
assert.equal(parseAmountToMinorUnits("0.10") + parseAmountToMinorUnits("0.20"), 30);
console.log("5 accepted, 19 rejected, 10001 round trips, 1 sum: passed");
```

The expected output is `5 accepted, 19 rejected, 10001 round trips, 1 sum: passed`. These assertions were run locally for this article. That verifies this isolated example, not its integration into a payment system or an Oracle APEX application.

The round-trip loop creates decimal representations from known integer values, then asks the parser to recover those values. It covers every minor-unit value from zero through 10,000. This is a useful additional invariant, not an exhaustive proof over all possible strings.

Notice the adjacent upper-bound pair: `"90071992547409.91"` succeeds and `"90071992547409.92"` fails. Testing a boundary and its immediate neighbor is more informative than testing only a very large, obviously invalid value. The rejection list also includes a trailing newline, non-ASCII digits and a numeric input, so the declared grammar and type cannot quietly broaden.

## Challenge the tests as well as the code

A passing suite is weak evidence if its expectations simply copy the implementation. Here, the outputs come from the contract: two decimal places, exact integer units, explicit rejected representations and an independently specified upper bound.

During review, temporarily replace the parser with `Math.round(parseFloat(value) * 100)`: the rejection cases should fail. Then restore the parser and remove its range check: the upper-bound neighbor should stop throwing. If a deliberate defect passes, strengthen the relevant assertion. Do this in an isolated exercise, never against production data.

Error classes are part of the example, but the rejection tests above check only that an exception occurs. If callers depend on a particular error class, add assertions for that class and define how errors become API responses. Do not return raw internal exception messages to end users by accident.

## Where this approach stops

The fixed two-decimal scale is not suitable for every currency, quantity, tax or exchange-rate calculation. Rounding, negative adjustments, currency identity and permitted business limits need separate contracts. A technical safe-integer limit is not a sensible invoice limit by itself.

Even two individually valid values can overflow when added together. Validate later arithmetic too, or retain BigInt throughout a suitable domain model. A decimal arithmetic library or a database decimal type may be a better choice for variable scale and rounding requirements. This helper is not a complete accounting model.

Browser-side validation helps feedback; the trusted server must enforce the rules again. Input-size limits also belong at request boundaries, since this function's length check occurs only after a string has already been received.

The practical review question is simple: can you explain each accepted form, each rejected form, the numeric range and the evidence that supports them? If you can, speed has improved the workflow without removing your control over it.

## References

- [MDN: parseFloat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat)
- [MDN: Number.isSafeInteger](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isSafeInteger)
- [MDN: BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
- [Node.js: strict assertions](https://nodejs.org/api/assert.html)
