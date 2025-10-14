# Python Code Manifesto

## Prefer using keyword-only arguments

Counter-example

```python
# Definition:
def update_object(instance, attribute, in_batch=False): ...


# Call site:
update_object(pipe, "diameter")
update_object(pipe, "diameter", True)
```

In addition to be hard to read, breakage can happen if a new positional argument is added
to the `update_object` function.


We suggest doing this instead:

```
# Definition
def update_object(*, name, attribute, in_batch): ...


# Calls:
update_object(instance=pipe, attribute="diameter")
update_object(instance=pipe, attribute="diameter", in_batch=False)
```