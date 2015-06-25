
Checkout the tag and fix ``setup.py``. Then:

meta.yaml

```bash
package:
  name: lancet
  version: 0.9.0

source:
  path: .

requirements:
  build:
    - python
    - param
  run:
    - python
    - param

about:
  home: http://ioam.github.io/lancet/
  summary: Launch jobs, organize the output, and dissect the results
  license: BSD
```

build.sh

```bash
#!/bin/bash

$PYTHON setup.py install
```

