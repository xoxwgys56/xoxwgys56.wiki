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

- stackoverflow [define-a-jsonable-type-using-mypy-pep-526](https://stackoverflow.com/questions/51291722/define-a-jsonable-type-using-mypy-pep-526)

## 🕵🏻 Exception

### multiple exception

```python
try:
   pass
except (IDontLikeYouException, YouAreBeingMeanException) as e:
   pass
```

#### Read more

- stackoverflow [catch-multiple-exceptions-in-one-line-except-block](https://stackoverflow.com/questions/6470428/catch-multiple-exceptions-in-one-line-except-block)
