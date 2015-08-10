**Partitioning recovery effectiveness** is used to measure and compare the effectiveness different [recovery strategies](Recovery-Strategies). It is calculated by comparing generated partitioning files against manually-created reference partitioning, for the average of best-matched distance of each domain. The result is a value ranging from −1 (complete mismatch) to 1 (exact match).

## Result for full-coverage test suites

![](https://github.com/arkorwan/yacon/blob/master/results/pareff-1.1.png)

| Program | Boundary Value | Test Suite Invariants | Combined |
| ------- | :------------: | :-------------------: | :------: |
| Earthquake | 1.00 | 0.00 | 1.00 |
| ComputeTax | 0.31 | 0.44 | 0.37 |
| Insurance | 0.38 | 0.65 | 0.84 |
| StackAr | 0.11 | 0.08 | 0.19 |
| QueueAr | 0.08 | 0.06 | 0.15 |
| BinaryHeap | 0.00  | 0.14 | 0.14 |
| BinarySearchTree | 0.0 | 0.05 | 0.05 |

## Result for textbook test suites

| Program | Boundary Value | Test Suite Invariants | Combined |
| ------- | :------------: | :-------------------: | :------: |
| StackAr | 0.00 | 0.00 | 0.00 |
| QueueAr | 0.00 | 0.00 | 0.00 |
| BinaryHeap | 0.00  | 0.00 | 0.00 |
| BinarySearchTree | 0.00 | 0.00 | 0.00 |