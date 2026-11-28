# `LOOP FOR ... ON` leaves a stale tail in `FINALLY`

## Differences from SBCL

```lisp
(loop for tail on '(1) finally (return tail))
;; SBCL: NIL; Clysm (64f3821): (1)

(let ((p (make-package (symbol-name (gensym)) :use nil)))
  (intern "A" p)
  (loop for v being each present-symbol of p
        finally (return (and v (symbol-name v)))))
;; SBCL: NIL; Clysm: "A"
```

[CLHS §6.1.2.1.3 (`ON`)](https://www.lispworks.com/documentation/HyperSpec/Body/06_abac.htm) describes binding successive tails and testing for `ATOM`; Clysm exits before assigning the terminal tail. [§6.1.2.1.7 (package)](https://www.lispworks.com/documentation/HyperSpec/Body/06_abag.htm) does not specify a replacement value at exhaustion.

## Examples that match SBCL

```lisp
(loop for v in '(7) finally (return v))
;; Both: 7

(loop for v across #(7) finally (return v))
;; Both: 7

(loop for v from 0 below 1 finally (return v))
;; Both: 1

(loop for v downfrom 1 above 0 finally (return v))
;; Both: 0
```
