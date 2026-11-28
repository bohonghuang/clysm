# Array `TYPEP` and `COERCE` repeat `SUBTYPEP` checks to upgrade element types

```lisp
(defstruct abc)
```

On Clysm, run these forms in the REPL to trace runtime type upgrading:

```lisp
(trace subtypep)
(let ((type (list 'simple-array 'abc (list '*))))
  (print (funcall (symbol-function 'typep) #(:not-an-abc) type))
  (print (multiple-value-list
          (funcall (symbol-function 'subtypep) type 'simple-vector))))
(untrace subtypep)
```

`TYPEP` returns `T` and `SUBTYPEP` returns `T, T`. Each call triggers 17 comparisons of `ABC` against candidate element types, starting with `NIL`, `CHARACTER`, and `BIT`. These are comparisons of type specifiers, not of array contents.

The same upgrade work shows up in `COERCE`:

```lisp
(defun fixed (x) (coerce x '(simple-array abc (*))))
(defun dynamic (x type) (coerce x type))
(let ((x (make-array 4 :adjustable t :initial-contents '(:not-an-abc 42 nil #\a)))
      (type (list 'simple-array 'abc (list '*))))
  (time (dotimes (i 10000) (fixed x)))
  (time (dotimes (i 10000) (dynamic x type))))
```

Approximate elapsed time for 10,000 conversions with the functions compiled:

| Implementation | Constant target | Runtime target |
|---|---:|---:|
| Clysm | 4.93 s | 4.93 s |
| SBCL 2.6.10 | 2 ms | 5 ms |
| ECL 26.5.5 | 4 ms | 9 ms |

All three upgrade `ABC` to `T` and return `#(:NOT-AN-ABC 42 NIL #\a)` from either conversion. [CLHS Array Upgrading](https://www.lispworks.com/documentation/HyperSpec/Body/15_aba.htm) and [`COERCE`](https://www.lispworks.com/documentation/HyperSpec/Body/f_coerce.htm) use the upgraded element type. Neither `TYPEP` nor `SUBTYPEP` needs to inspect individual array elements: `TYPEP` checks the array's type, and `SUBTYPEP` compares type specifiers.

SBCL and ECL also return `T` for the `TYPEP` example with either a constant or a runtime-supplied type specifier; the array contents do not enter into the test.

Clysm does not scan elements here. Its generic `COERCE` path repeatedly invokes `SUBTYPEP` to compare the element **type specifier** against candidate storage types, even for the same target. Avoid repeating that upgrade; a known rank-one simple array upgraded to element type `T` can use the `SIMPLE-VECTOR` path.
