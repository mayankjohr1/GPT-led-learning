# Technical Learning Progress Handover

**Learner:** Mayank Johri  
**Updated:** 1 December 2026 (Day 4, session ended)  
**Phase:** 1 - Python Fundamentals  
**Weekly target:** 6-7 hours  
**Goal:** Senior backend/data platform engineering, long-term target ₹45 LPA+

## Resume here tomorrow

**Current topic: Context managers and exception suppression (`__exit__`)**  
**Status: In progress, needs revisit.** Mayank explicitly requested to stop today and revisit tomorrow. Do **not** mark context managers complete or jump to `contextlib`.

### Pending exercise (not attempted)

```python
class Manager:
    def __enter__(self):
        print("Opening")
        return self

    def __exit__(self, exc_type, exc_value, traceback):
        print("Closing")
        return True

try:
    with Manager():
        print("Processing")
        raise ValueError("Failed")
    print("After with")
except ValueError:
    print("Exception caught")

print("Program completed")
```

Ask:
1. What is printed, in order?
2. If `return True` changes to `return False`, which message appears and which disappears?

**Mentor guidance:** Begin with a short reminder: a truthy `__exit__` return suppresses an exception raised inside `with`; falsey return propagates it. Let Mayank reason through the outputs. If unclear, use one simpler example, not a lecture. Then move to `contextlib` only after understanding is demonstrated.

## Topic status

| Topic | Status | Assessment |
|---|---|---|
| Variables, references and mutability | Completed | Good |
| Lists, iteration and complexity | Completed | Good |
| Tuples and nested mutability | Completed | Good |
| Sets and order-preserving deduplication | Completed | Good |
| Dictionaries, equality and hashability | Completed | Good |
| Dictionary comprehensions | Completed | Good; occasional syntax revision |
| Mutable default arguments | Completed | Good |
| Local/global scope | Basics covered; advanced deferred | Basic example correct; revisit with closures |
| `*args`, `**kwargs`, unpacking | Completed | Good |
| Closures and `nonlocal` | Deferred at user's request | Not assessed |
| `finally` return precedence | Completed | Good after correction |
| Exception propagation and translation | Completed | Good |
| Custom exceptions | Skipped by user's choice (professional experience) | Not assessed in this roadmap |
| Context managers and `__exit__` | **In progress** | Needs revisit tomorrow |

## Day 4: What happened

### `*args` and `**kwargs`
- Mayank implemented `calculate_metrics(property_id, *args, **kwargs)` using a loop to sum positional numbers and a loop to copy keyword attributes. Logic was correct; mentor suggested simpler `sum(args)` and direct use of `kwargs`.
- Mayank correctly explained `*values` unpacks positional arguments and `**attributes` unpacks keyword arguments.
- Mayank correctly predicted that passing a list without `*` yields a tuple containing one list and `sum(args)` raises `TypeError`. Mentor initially overcorrected his wording; user clarified he already meant a list inside a tuple. Do not record that as a conceptual failure.

### Closures
- Basic introduction and counter question presented; Mayank opted to move on. **Not completed.**

### Exceptions
- Initially predicted `200` instead of `300` when `except` returned 200 and `finally` returned 300. Learned that a return in `finally` overrides pending returns and can suppress exceptions.
- Correctly predicted follow-up cases: `try: return 100; finally: return 200` returns 200; cleanup-only `finally` prints before 100 is returned.
- In propagation exercise, initially included `Invalid data` as printed output even though it was only the exception message, and was unsure whether `finally` runs before the caller's handler. Corrected: raising does not itself print; `finally` executes during propagation before outer handler.
- Correctly solved exception translation: `Transform error: Invalid data`, `Pipeline error: Transformation failed`; `RuntimeError` reaches outer handler. Explained bare `raise` vs raising a new exception. Explicit `raise ... from e` discussed.
- Custom exceptions skipped because already familiar from professional experience.

### Context managers
- Introduced `with`, `__enter__`, `__exit__`, and exception suppression.
- Mayank explicitly said he did not understand why the return value from `__exit__` matters.
- Mentor explained: `True` suppresses exceptions from the block, `False`/`None` allows propagation; `__exit__` still runs for cleanup. A second prediction exercise was assigned but **not attempted**.
- Mayank requested to end for today and revisit tomorrow.

## Revision flags

1. Distinguish an exception's message from something explicitly printed.
2. `finally` can override a pending return; avoid returning from `finally`.
3. `__exit__` truthy/falsey return controls exception suppression, not whether cleanup runs.
4. Earlier syntax pitfalls: filtering `if` in comprehensions comes after `for`; conditional values need `else`.
5. Do not repeat basic reference or scope lessons unless needed for a new topic.

## Master tracking record

**Date:** 1 December 2026  
**Phase:** 1 - Python Fundamentals  
**Topic:** Context Managers and Exception Suppression  
**Concepts covered:** `*args`/`**kwargs` unpacking; `finally` return precedence; exception propagation, re-raising and translation; introduction to `__enter__`, `__exit__` and exception suppression  
**Problem assigned:** Predict context manager output with `__exit__` returning `True` vs `False`  
**Problem status:** Not started  
**My understanding:** Good on function argument unpacking and exception propagation; needs revision on `__exit__` return significance  
**Next topic:** Resume context manager exercise, then `contextlib`
