# Pyforge

Pyforge normalizes CSV input using a declarative JSON field schema.

```sh
python3 pyforge.py examples/schema.json examples/input.csv
python3 -m unittest discover -s tests -v
```

A field names its output column and optionally its source column. Supported
kinds are text, integer, decimal, and boolean. Required fields can specify a
default. Numeric fields can constrain the minimum and maximum. The CLI
validates the whole file before writing output, so it is suited to inputs that
fit in memory. It does not execute expressions from configuration.

`fixtures/cases.jsonl` holds 422 synthetic cases. They are many variations on a few
scenarios, such as an out-of-range integer or a Unicode default, and contain no real data. One
test loops over all of them, so the runner counts them as a single test.
Only the Python standard library is required.
