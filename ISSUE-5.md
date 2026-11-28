# Repeated array element-type upgrading slows `TYPEP`, `SUBTYPEP`, and `COERCE`

```lisp
(defstruct abc)
(defun fixed-typep (x) (typep x '(simple-array abc (*))))
(defun runtime-typep (x ty) (typep x ty))
(defun runtime-subtypep (ty) (subtypep ty 'simple-vector))
(defun fixed-coerce (x) (coerce x '(simple-array abc (*))))
(defun runtime-coerce (x ty) (coerce x ty))
(defun nested-coerce (x)
  (coerce x '(simple-array (simple-array abc (*)) (*))))

(let ((ty (list 'simple-array 'abc (list '*)))
      (x #(:not-an-abc))
      (v (make-array 4 :adjustable t :initial-contents '(:not-an-abc 42 nil #\a)))
      (nested (make-array 1 :adjustable t :initial-element #())))
  (loop for probe in (list (lambda () (fixed-typep x))
                          (lambda () (runtime-typep x ty))
                          (lambda () (runtime-subtypep ty))
                          (lambda () (fixed-coerce v))
                          (lambda () (runtime-coerce v ty))
                          (lambda () (nested-coerce nested)))
        for name in '(:fixed-typep :runtime-typep :runtime-subtypep
                      :fixed-coerce :runtime-coerce :nested-coerce)
        do (format t "~&~A: ~S~%" name (multiple-value-list (funcall probe)))
           (time (loop repeat 10000 count (funcall probe)))))
```

Approximate elapsed time for 10,000 calls per case, with the functions compiled:

| Operation | Clysm | SBCL 2.6.10 | ECL 26.5.5 |
|---|---:|---:|---:|
| Constant `TYPEP` | 4.910 s | ~1 ms | 2.38 ms |
| Runtime `TYPEP` | 4.864 s | Below timer resolution | 3.79 ms |
| Runtime `SUBTYPEP` | 5.169 s | ~2 ms | 2.89 ms |
| Constant `COERCE` | 4.93 s | ~2 ms | ~4 ms |
| Runtime `COERCE` | 4.93 s | ~5 ms | ~9 ms |
| Nested-array `COERCE` | 5.135 s | ~2 ms | 3.10 ms |

All three implementations upgrade `ABC` to `T`. [CLHS Array Upgrading](https://www.lispworks.com/documentation/HyperSpec/Body/15_aba.htm) and [`COERCE`](https://www.lispworks.com/documentation/HyperSpec/Body/f_coerce.htm) use that upgraded type. `TYPEP` accepts the simple vector even though it contains no `ABC` objects, `SUBTYPEP` compares type specifiers rather than objects, and `COERCE` preserves the input elements.

The shared cost in Clysm is repeatedly deriving the same storage type, not scanning array elements. Tracing `SUBTYPEP` shows that the runtime `TYPEP` and `SUBTYPEP` probes each compare `ABC` against 17 candidate element types before reaching `T`. Generic `COERCE` hits the same upgrade path.
