## ch341 driver

```
unzip ch341par_linux_V1.4_20230524.zip
cd ch341par_linux/driver
make
sudo make install
sudo chmod 777 /dev/ch34x_pis0
```

## python version

`python3`

## virtual environment

```
python -m venv hdzeroprogrammer
```

## pyinstaller

```
pip install pyinstaller
```

## generate

```
pyinstaller ./hdzero_programmer.py --onefile
```

## execute
```
dist/hdzero_programmer
[PYI-24153:ERROR] Failed to load Python shared library '/tmp/_MEIRu0oef/libpython3.10.so': dlopen: /tmp/_MEIRu0oef/libpython3.10.so: cannot open shared object file: No such file or directory
```
