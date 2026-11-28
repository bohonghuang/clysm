# Loading a FASL containing a package literal fails

Clysm can load source containing a read-time package literal, and `compile-file` produces a FASL without reporting failure. Loading that FASL fails. No ASDF or third-party libraries are needed to reproduce this.

## Reproduce

From the repository root:

```sh
dir=$(mktemp -d)
printf '%s\n' '(defun literal-package () #.(find-package :cl))' > "$dir/repro.lisp"

bin/clysm eval --no-userinit \
  "(load \"$dir/repro.lisp\")" \
  '(eq (literal-package) (find-package :cl))' \
  "(compile-file \"$dir/repro.lisp\")"

bin/clysm eval --no-userinit \
  "(load \"$dir/repro.fasl\")" \
  '(eq (literal-package) (find-package :cl))'
```

**Expected:** Both loads succeed and both `eq` checks return `T`.

**Actual:** The source load and its `eq` check succeed. `compile-file` returns a FASL pathname with both `warnings-p` and `failure-p` `NIL`. Loading the FASL signals `LispError: #< cannot be read` in `%FASL-READ`, before the second `eq` check runs. The generated FASL contains the unreadable text `#<PACKAGE "COMMON-LISP">`.

This blocks `asdf:test-system :binstruct` while loading its dependency `parsonic`, whose `src/expand.lisp` uses the same `#.(find-package ...)` pattern.
