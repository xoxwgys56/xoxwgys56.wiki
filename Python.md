## ♳ Typing

### JSON

define custom typing

```python
JsonType = Union[None, int, str, bool, List[JsonType], Dict[JsonType]]

def load_config() -> JsonType:
    # ...snip...

config = load_config()
assert isinstance(config, dict)

name = config["name"]
assert isinstance(name, str)
```

#### Read more

- [define-a-jsonable-type-using-mypy-pep-526](https://stackoverflow.com/questions/51291722/define-a-jsonable-type-using-mypy-pep-526)