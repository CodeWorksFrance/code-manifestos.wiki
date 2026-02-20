# Python Code Manifesto

## Prefer using keyword-only arguments

**Counter example**:

```python
# Definition:
def update_object(instance, attribute, in_batch=False): ...


# Call site:
update_object(pipe, "diameter")
update_object(pipe, "diameter", True)
```

In addition to be hard to read, breakage can happen if a new positional argument is added
to the `update_object` function.


**Suggested alternative**

Use a bare `*` to signify "keyword-only" arguments:

```python
# Definition
def update_object(instance, *, name, attribute, in_batch): ...


# Calls:
update_object(pipe, attribute="diameter")
update_object(pipe, attribute="diameter", in_batch=False)
```