A **recovery strategy** is a heuristic to extract partitioning information from a test suite. 2 such strategies were explored:

1. **Boundary Value Recovery Strategy** assumes that the test suite under analysis was written using boundary value analysis testing technique. The strategy looks for consecutive values passed to the same methods, uses them to infer boundaries that split their domain into different equivalence classes.

1. **Test Suite Invariants Strategy** assumes that if the same line of test code is called multiple times but with different input values, then these values should be part of the same equivalence class.
