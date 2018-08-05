# Bubble Sort in Python

Bubble larger values to the right, stopping after a pass with no swaps.

## Worked test case

```python
import unittest
from solution import sort_values

class Example(unittest.TestCase):
    def test_example(self):
        values = [5, -2, 4, 4, 0]
        sort_values(values)
        self.assertEqual(values, [-2, 0, 4, 4, 5])
```

## Big O complexity

Best O(n), average and worst O(n²) time. O(1) auxiliary space.

## Run the tests

```sh
python3 -m unittest -v
```
