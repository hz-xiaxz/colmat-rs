# Partial-pivot LU with an immutable right-hand side

## Decision

A caller with a factorization, an immutable right-hand side and a reusable
output can form `P B` directly in the output. Copying `B` into that output
and calling `solve_in_place` stages the same data again for the in-place row
permutation. This costs two extra matrix copies and one matrix of temporary
storage. For a column-major 216 by 432 matrix of doubles the payload alone
is 729 KiB.

`solve_into` accepts ordinary and conjugated factors, including packed LU.
It checks dimensions before the first write and uses the existing out-of-place
permutation. Both entry points then use the same unit-lower and upper solves.
This leaves the in-place scratch contract, owning solver traits, transposed
solves and kernel dispatch unchanged. A two-buffer operation cannot recover
this saving inside an in-place call after the original input has been lost.

## Verification and limits

A downstream probe on a Xeon w9-3595X compared copy plus in-place solve with
the new call on the same prefactored 216 by 216 matrices. The probe used
column-major doubles, leading dimension 216, `Par::Seq`, one pinned hardware
thread, and preallocated outputs and scratch. It checked finite, bit-identical
results on all 960 pairs across 216 and 432 right-hand sides. The median paired
time reduction was 7.0% and 8.2%, respectively. The PR describes the sampling
and spread. The existing API still requires its documented scratch even if
the caller supplies the copy's destination.

These are application measurements with other cores busy. The result makes
no timing claim for other machines, layouts, scalar types or thread counts.
A quiet-host campaign covering `lu`, `solve` and the `full_piv_lu` control
remains open. No external faer revision was measured. The implementation
composes existing colmat routines. No vendor or LAPACK code was consulted.
The separate application comparison timed oneMKL only through public APIs.
