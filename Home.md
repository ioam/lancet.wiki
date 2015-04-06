
The ``ViewFile`` class has been removed. Here are some notes in case anyone
needs to use it again (i.e us!)

```python
from holoviews.core.io import UnPickler
CustomFile(metadata_fn=lambda f: Unpickler.key(f),
           data_fn = lambda f: {e: Unpickler.load(f, [e])
                               for e in Unpickler.entries(f)})
```

Note this will only work if all the hvz files have matching entries.
Otherwise, you may use this simple data_fn:

```python
data_fn = lambda f: {'data': Unpickler.load(f)}
```

The original``ViewFile`` definition made be found [here](https://github.com/ioam/lancet/blob/e2ed6abd996e428f233f86155717f685c7fc8f82/lancet/filetypes.py#L268-L328)
