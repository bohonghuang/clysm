# Fixed-length simple-array `TYPEP` takes the generic path

```lisp
(defun byte-vector-p (x)
  (typep x '(simple-array (unsigned-byte 8) (*))))

(defun four-byte-vector-p (x)
  (typep x '(simple-array (unsigned-byte 8) (4))))

(defun bench (predicate x)
  (let* ((start (get-internal-real-time))
         (count (loop repeat 1000000 count (funcall predicate x))))
    (format t "~D matches, ~,3F ms~%" count
            (/ (* 1000.0 (- (get-internal-real-time) start))
               internal-time-units-per-second))))

(let ((x (make-array 4 :element-type '(unsigned-byte 8) :initial-element 0)))
  (dolist (predicate (list #'byte-vector-p #'four-byte-vector-p))
    (bench predicate x) ; warm-up
    (bench predicate x)))
```

Elapsed time for 1,000,000 calls after warm-up, with the functions compiled:

| Predicate | Clysm | SBCL |
|---|---:|---:|
| `byte-vector-p` (`(*)`) | 14 ms | 4 ms |
| `four-byte-vector-p` (`(4)`) | 136 ms | 4 ms |

Both predicates match all 1,000,000 calls on both implementations. On Clysm, the fixed-length check takes about 9.7× as long as the wildcard check.

In `runtime/types.lisp`, `%typep-expansion` only emits the direct storage-kind test for `(*)`. Changing `(*)` to `(4)` sends every call through `%array-type-match`, which normalizes the constant element type again and uses the generic dimension matcher.

The length check is required; reinterpreting the constant type is not. For a simple byte vector, the fixed-length predicate only needs to check the storage kind and length. This is a performance issue, not a wrong result.
