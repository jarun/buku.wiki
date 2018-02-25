1. register to pypi and test.pypi
2. create ~/.pypirc and fill it with your config (example below)
3. remove readme.rst if exist
4. generate readme.rst
5. applied following fix:
    1. check any text that maybe recognized as enumerated list
    2. newline between example section
6. upload first to test.pypi. command: python3 setup.py sdist upload -r pypitest
7. if upload success but result is not as intended, change the version with postn-suffix format. fix the program and go to number 6.
8. if upload sucsess and result is as intended:
    1. check the program version. maybe rolled it back to original if possible
    2. upload it to pypi. command: python3 setup.py sdist upload -r pypi

code to generate readme.rst, require pypandoc from pip and pandoc e.g. from ubuntu repo
(note that everytime setup.py executed it will generate readme.rst if not exist)

```python
import pypandoc
long_description = pypandoc.convert_file('README.md', 'rst')
with open("README.rst", "w") as f:
    f.write(long_description)
```
example pypirc
```ini
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository=https://pypi.python.org/pypi
username=RachmadaniHaryono
password=<password>

[pypitest]
repository=https://test.pypi.org/legacy/
username=rachmadaniHaryono
password=<password>
```