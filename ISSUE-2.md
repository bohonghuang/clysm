# LOOP can skip earlier `FOR` steps when a later `FOR` terminates

```lisp
(loop for tail on '(1 2)
      for x in '(1)
      finally (return tail))
```

- **SBCL:** `(2)`
- **Clysm:** `(1 2)`

The second `FOR` runs out of elements on the second iteration. By that point, the earlier `FOR ... ON` should already have advanced `tail` to `(2)`, which is what `FINALLY` should see. Clysm instead leaves `tail` at its first-iteration value.

In this reproducer, Clysm's two separate `FOR` clauses behave as if their stepping were grouped with `AND`: the later clause terminates before the earlier variable receives its new value. This is an analogy for the observed result, not a general equivalence; the cases below show where it breaks down.

[CLHS §6.1.2.1, Iteration Control](https://www.lispworks.com/documentation/HyperSpec/Body/06_aba.htm) specifies sequential initialization and stepping for separate iteration clauses, and parallel stepping for clauses joined by `AND`. [CLHS §6.1.1.4, Expanding Loop Forms](https://www.lispworks.com/documentation/HyperSpec/Body/06_aad.htm) places both stepping and termination tests in the loop body and specifies source order for clauses that contribute body code. Thus the earlier `FOR` must update `tail` before the later `FOR` checks for exhaustion.


## Scope

The following matrix uses two separate `FOR` clauses. The earlier clause can advance to a second value; the later clause allows one iteration. “Differs” means `FINALLY` sees the first value on Clysm and the second on SBCL.

| Earlier `FOR` | Later `IN` | Later `ON` | Later `BELOW` | Later `ACROSS` |
| --- | --- | --- | --- | --- |
| `ON`, `IN`, `ACROSS` | Differs | Differs | Differs | Differs |
| `= ... THEN ...` | Matches | Matches | Differs | Matches |
| `FROM ... BELOW ...`, `DOWNFROM ... ABOVE ...` | Matches | Matches | Matches | Matches |

An earlier hash-key iterator or package present-symbol iterator followed by `IN` also differs: capturing the first visited item in the loop body and comparing it with the value in `FINALLY` shows advancement on SBCL but not on Clysm, independent of iteration order.

For `= ... THEN ...`, changing only the later clause can expose the bug:

```lisp
(loop for v = 10 then (1+ v) for x below 1 finally (return v))
;; SBCL: 11; Clysm: 10

(loop for v = 10 then (1+ v) for x in '(1) finally (return v))
;; SBCL and Clysm: 11
```

`AND` is a separate case (parallel stepping, not two sequential `FOR` clauses). Replacing the second `FOR` in the last example with `AND` gives `10` on SBCL and `11` on Clysm.