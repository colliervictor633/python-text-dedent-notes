# Remove common indentation: implementation

## What the example does

dedent removes indentation shared by nonblank lines. Tabs and spaces are not interchangeable, so normalize your source indentation first.

The public function is `solve(value)`. The JSON input contract can be seen in this concrete example:

```json
"    first\n    second"
```

Expected result:

```json
"first\nsecond"
```

Run `python3 example.py` for the Python representation of the result. `solution.py` contains the full implementation and can also be imported by another script.

## Scope

The function implements exactly the behavior described above. It does not perform network or filesystem access. Python exceptions indicate unsupported input; the next lesson turns them into a command-line error response. Review the limitations before reusing it in an application.
