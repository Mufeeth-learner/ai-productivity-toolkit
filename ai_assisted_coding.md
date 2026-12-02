# AI-Assisted Coding & Debugging: Worked Example

## 1. The bug
```python
def moving_avg(xs, k):
    return [sum(xs[i:i+k]) / k for i in range(len(xs))]
```
`moving_avg([1, 2, 3, 4], 2)` returns `[1.5, 2.5, 3.5, 2.0]`. The last value is wrong.

## 2. Weak prompt
> "fix my code"

No code, no symptom, no constraints. The model has to guess.

## 3. Strong prompt (template: `code_debugger`)
Role (senior Python engineer) + code + observed behaviour + constraints
(short reasoning, full fixed code, one-line test, don't touch unrelated code).

## 4. Result
Root cause: the range runs to `len(xs)`, so the final windows are shorter than `k`
(sum of fewer items divided by `k`).

```python
def moving_avg(xs, k):
    return [sum(xs[i:i+k]) / k for i in range(len(xs) - k + 1)]
```
Test: `assert moving_avg([1, 2, 3, 4], 2) == [1.5, 2.5, 3.5]`

## 5. Lessons
1. Always give the model the code **and** the symptom.
2. Ask for a test, not just a fix.
3. Constrain scope ("do not rewrite unrelated code") to keep diffs small.
4. Run the code yourself; never trust a fix you haven't executed.
