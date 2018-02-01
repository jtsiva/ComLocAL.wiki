Using a Raspberry Pi 3 model B.

Software for development:
* Raspbian Jessie
* libpython-dev (apt)
* git (apt)
* pip (apt)
* libbluetooth-dev (pip)
* pybluez (pip)
* python-twisted (apt) //older version of twisted to work with pyopenssl on raspberry pi
* crochet (pip)
* networkx (pip)

For multithreaded profiling:
* yappi (pip) (usage example: https://gist.github.com/krivonogov/dfe5f164c2aa2796fa212ef4258c2ff1)
* valgrind (apt)
* kcachegrind (apt)

From the root directory the ComLocAL package can be installed to be editable with
`pip install -e .`
This will allow you to pull changes from the repo and not have to reinstall

