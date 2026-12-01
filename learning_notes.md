# Mayank Johri - Personal Python Learning Notes

**Updated:** 1 December 2026  
**Purpose:** Record my attempts, mistakes, corrections, and lessons so future AI mentors can reinforce weak points without restarting completed topics.

## Day 1 - References, mutability and lists

### Aliasing, copying and rebinding
```python
a = [1, 2, 3]
b = a
c = a.copy()
b.append(4)
c.append(5)
a = [10, 20]
# a: [10, 20]
# b: [1, 2, 3, 4]
# c: [1, 2, 3, 5]
```
**My answer:** Correct, but initially unsure whether rebinding `a` changes `b`.  
**Correction:** `b = a` aliases the same list; `a = [...]` only rebinds `a`; `.copy()` creates a new outer list.

```python
a = [10, 20]
b = a
a += [30]
a = a + [40]
# a: [10, 20, 30, 40]; b: [10, 20, 30]
```
**My mistake:** Thought `b` might become `[]` after the second assignment.  
**Lesson:** List `+=` mutates the existing list; `+` creates a new list.

### Function side effects
```python
def modify(items):
    items.append(100)
    items = [500, 600]
    items.append(700)
numbers = [10, 20]
modify(numbers)
# numbers: [10, 20, 100]
```
**My mistake:** Thought no return meant no effect and confused local scope with mutation.  
**Lesson:** A function can mutate an object without returning it. Rebinding a local parameter does not rebind the caller's name.

**My attempted `add_item`:** `items = items + value`, which fails for an integer value.  
**Correct:**
```python
def add_item(items, value):
    return items + [value]
```
`append()` mutates and returns `None`; a function may separately return the same mutated list.

**Further mistake:** In a function using `return data.copy()`, I missed `.copy()` and predicted that mutating the returned list would mutate the original. Correct: the returned outer list is separate. Later alias/copy check was answered correctly.

### List methods and iteration
- **My mistake:** `property_ids.pop(103)` to remove value 103. `pop` removes by **index**; `remove(103)` removes the first matching **value**.
- **Correct reasoning:** `append` is amortized O(1); `insert(0, x)` is O(n) because elements shift.
- **My mistake:** Expected empty output from removing each element while iterating `[2,4,6,8]`. Actual output `[4,8]` because indices shift and elements are skipped.
- **My safe approach:** Collect even values into a separate list, then remove them from the original. Correct but potentially O(n²) due to repeated searches/shifts.
- **More efficient solution shown:**
```python
numbers[:] = [x for x in numbers if x % 2 != 0]
```
I correctly explained O(n) time and O(k) temporary space (k retained elements). Slice assignment preserves list identity.

## Day 2 - Tuples, sets, dictionaries and comprehensions

### Tuples and nested mutation
```python
a = ([1, 2], [3, 4])
b = a
c = a[0]
c.append(5)
a[0].append(6)
a = ([10, 20], [30, 40])
# b: ([1, 2, 5, 6], [3, 4]); a: ([10, 20], [30, 40])
```
**My answer:** Correct. Tuple element references cannot be reassigned, but contained lists can mutate.

**Bonus:** `a[0] += [5]` when `a` is a tuple holding a list.  
**My answer:** It updates the list. **Incomplete:** The list is mutated, then tuple item assignment raises `TypeError`. A failing operation may leave a partial side effect.

### Set deduplication
**My first attempt:** `list(set(property_ids))`. Removes duplicates but does not guarantee original order.  
**My corrected independent solution:**
```python
def get_unique_properties(property_ids):
    unique_ids = []
    seen = set()
    for property_id in property_ids:
        if property_id not in seen:
            seen.add(property_id)
            unique_ids.append(property_id)
    return unique_ids
```
**My complexity reasoning:** Expected O(n) time and O(k) auxiliary space, where k is unique IDs. Correct. Sets require hashable members.

### Dictionary keys
- **Correct:** Equal tuple keys map to one entry and later value overwrites the earlier one. A tuple containing a list cannot be a key because the list is unhashable.
- **My mistake:** Unsure whether `True` is hashable and predicted two keys or error for `data[1]`, `data[True]`, `data[1.0]`. Actual: `{1: 'Float'}`, length 1. `1`, `True`, and `1.0` compare equal and share hash.
- **Correct follow-up:** `0` and `False` refer to the same key, while string `'0'` is distinct.
- **Correct:** `d[missing]` raises `KeyError`; `d.get(missing)` returns `None` unless default supplied. I preferred `.get()` universally; refinement: choice depends on data contracts and whether missing data should fail. I chose not to dwell on that judgment question.

### Dictionary comprehension syntax
**My first attempt:** `p[id]` instead of `p['id']`, an invalid `x = ...` within the comprehension, and lowercase `'low'`.  
**Correct transformation:**
```python
classification = {
    p['id']: 'High' if p['occupancy'] >= 90 else 'Low'
    for p in properties
}
```
**My second mistake:** Used `p['id']: p['occupancy'] if ... for p in properties`, which lacks `else`.  
**Correct filtering:**
```python
filtered = {
    p['id']: p['occupancy']
    for p in properties
    if p['occupancy'] >= 90
}
```
I correctly analyzed O(n) time and O(k) space. On final syntax test, correctly identified filtering and if/else comprehension forms as valid; forgot `0` is even and omitted `{0:0}` from one result. **Topic completed; occasional syntax revision useful.**

## Day 3 - Function arguments and scope

### Mutable default arguments
```python
def add_property(property_id, properties=[]):
    properties.append(property_id)
    return properties

a = add_property(101)
b = add_property(102)
c = add_property(103, [])
d = add_property(104)
# a, b, d: [101, 102, 104]
# c: [103]
```
**My mistake:** Thought explicitly passing `[]` to `c` would replace the stored default, so `d` would share `c`.  
**Correction:** Default object is created once at definition. Explicit `[]` creates a separate list for only that call.

**Safe pattern:**
```python
def process(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items
```
**My follow-up answer:** Correctly predicted separate lists for `process(10)` and `process(20)` and a shared mutated list for two calls given the same explicit `shared` argument.

### Local/global scope
```python
count = 10
def update():
    print(count)
    count = 20
update()
```
**My prediction:** Exception, correct. **My reasoning:** Global variables aren't visible inside functions, incorrect.  
**Correction:** Global variables can be read; assignment makes `count` local throughout the function, so read-before-binding raises `UnboundLocalError`. Even an assignment inside `if False:` causes local classification.

**My correct check:** Local `x=200` prints 200 inside function while global `x=100` prints 100 outside. Further scope exercises were deferred by my choice. **LEGB and closures not completed.**

## Day 4 - `*args`, `**kwargs`, exceptions and context managers

### Variable arguments and unpacking (completed)
**My original implementation:**
```python
def calculate_metrics(property_id, *args, **kwargs):
    print(property_id)
    dicty = dict()
    dicty['property_id'] = property_id
    dicty['total'] = 0
    dicty['attributes'] = dict()
    dict_attr = dict()
    for arg in args:
        print(arg)
        dicty['total'] += arg
    for kwarg, values in kwargs.items():
        print(kwarg, values)
        dict_attr[kwarg] = values
    dicty['attributes'] = dict_attr
    return dicty
```
**Assessment:** Logic correct, assuming proper indentation. Debug prints, intermediate dictionary and kwargs-copy loop unnecessary, not conceptual errors.

**Simplified solution shown by mentor:**
```python
def calculate_metrics(property_id, *args, **kwargs):
    return {
        'property_id': property_id,
        'total': sum(args),
        'attributes': kwargs,
    }
```
**My correct answers:** `*values` unpacks a list into individual positional arguments; `**attributes` unpacks mapping entries into keyword arguments. Calling with a list without `*` makes `args` a tuple containing one list: `([100,200,300],)`. `sum(args)` raises `TypeError` because it tries `0 + [100,200,300]`. I explicitly described the list inside the tuple; mentor initially misread this. **Do not mark as misunderstanding.**

### Closures
A nested-function introduction was given, but I chose to move ahead. **Deferred, not completed.** Revisit alongside decorators when useful.

### `finally` return precedence (completed)
```python
def calculate():
    try:
        x = 10 / 0
        return 100
    except ZeroDivisionError:
        print('Exception caught')
        return 200
    finally:
        print('Finally executed')
        return 300
```
**My prediction:** `Exception caught`, `Finally executed`, then 200. **Wrong final return.**  
**Correct:** Returns 300; `finally` return overrides pending 200. Avoid returning from `finally` because it can mask errors and override results.

**My corrected follow-up:** `try: return 100; finally: return 200` returns 200. `try: return 100; finally: print('Cleanup completed')` prints cleanup, then caller prints 100. I answered correctly, with wording refined: `finally` overrides pending return, not the returned object's value.

### Exception propagation (completed)
```python
def fetch_data():
    print('Fetching')
    raise ValueError('Invalid data')

def transform_data():
    try:
        fetch_data()
    except ValueError:
        print('Transformation failed')
        raise
    finally:
        print('Transformation cleanup')

def run_pipeline():
    try:
        transform_data()
    except ValueError:
        print('Pipeline error handled')

run_pipeline()
```
**My output:** Included an extra `Invalid data` line and I was unsure whether `finally` happened after caller handler.  
**Correct:**
```text
Fetching
Transformation failed
Transformation cleanup
Pipeline error handled
```
**Lesson:** `raise ValueError('Invalid data')` doesn't print the message itself. `finally` executes before the exception reaches the caller's handler. Bare `raise` re-raises current exception.

**Exception translation follow-up (my answer correct):**
```python
except ValueError as e:
    print('Transform error:', e)
    raise RuntimeError('Transformation failed')
```
Outer `except RuntimeError as e` prints `Pipeline error: Transformation failed`. I correctly identified `RuntimeError` as the received type. `raise ... from e` explicitly chains the cause.

**Custom exceptions:** Skipped by my choice because I've worked extensively with them. Not newly assessed.

### Context managers and `__exit__` (IN PROGRESS: revisit tomorrow)

**Concept introduced:**
```python
class Manager:
    def __enter__(self):
        print('Opening')
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print('Closing')
        return True
```
- `__enter__` prepares resource and supplies value after `as`.
- `__exit__` runs when leaving `with`, including when an exception occurs in the block.
- **Truthy `__exit__` return:** suppresses an exception from the block.
- **Falsey (`False` or `None`) return:** exception propagates after cleanup.
- Without an exception, the return value doesn't determine whether the block succeeded.
- Suppressing all exceptions can hide failed processing. Usually return falsey unless suppression is deliberate.

**My response:** "did not understand the significance of returning from exit function". Mentor explained the True/False distinction with two examples. I asked to stop and revisit tomorrow. **No answer to the final challenge yet; do not mark solved.**

**Pending exercise:**
```python
class Manager:
    def __enter__(self):
        print('Opening')
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print('Closing')
        return True

try:
    with Manager():
        print('Processing')
        raise ValueError('Failed')
    print('After with')
except ValueError:
    print('Exception caught')

print('Program completed')
```
1. Predict exact printed lines.
2. If `return True` becomes `return False`, which message appears and which disappears?

**Do not reveal solution before my next attempt.** If I struggle, explain with one small example, then retry. Next topic after understanding: `contextlib`.

## Revision checklist

- Check aliasing, mutation vs rebinding, and `.copy()`.
- A function can mutate arguments without returning anything.
- `pop(index)` vs `remove(value)`; list deletion while iterating can skip elements.
- `list(set(...))` does not guarantee order.
- Numeric/bool dictionary keys can compare equal; strings are distinct.
- In comprehensions: filter `if` after `for`, conditional expression `if ... else ...` before `for`.
- `range(n)` includes 0.
- Mutable defaults persist across calls without explicit argument.
- Local assignment anywhere in a function can cause `UnboundLocalError` on earlier reads.
- `*values` unpacks; passing `values` does not.
- Exception messages are not printed just because they are raised.
- `finally` executes during propagation and its `return` can override prior returns.
- **Next revision priority:** `__exit__` returning True vs False.

## Latest handover

Date: 1 December 2026
Phase: 1 - Python Fundamentals
Topic: Context Managers and Exception Suppression
Concepts covered: Function argument unpacking, `finally` return behavior, exception propagation and translation, context manager introduction
Problem assigned: Predict `with` output for `__exit__` returning True versus False
Problem status: Not started
My understanding: Good on prior topics; needs revision on context manager suppression
Next topic: Resume context manager challenge, then `contextlib`
