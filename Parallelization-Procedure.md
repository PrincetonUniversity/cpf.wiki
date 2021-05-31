## Parallelization Procedure

- Functionality: Generate analysis of the parallelization plan of the hot loops, and generate the parallelized binary
- Driver: `tests/scripts/collaborative-pipeline`
- Main passes: `-remed-selector   -spec-priv- -spec-priv-apply-separation- -spec-priv-apply-control-spec -spec-priv-apply-value-pred-spec -specpriv-mtcg`