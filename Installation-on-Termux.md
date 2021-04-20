To install Buku on [Termux](https://termux.com/), you need to have a working Python environment, the package manager `pip`, and several build dependencies installed.

Run the following commands to install Python and `pip`:

```shell
pkg install python
pkg install pip
```

Build dependencies (you may receive [various build errors](https://github.com/jarun/Buku/issues/395) if you don't install these manually):

```shell
pkg install libcrypt
pkg install libffi
pkg install clang
pkg install python
pkg install openssl
pkg install rust
```

Finally, run the following, which should install any remaining dependencies together with Buku itself:

```shell
pip install buku
```
