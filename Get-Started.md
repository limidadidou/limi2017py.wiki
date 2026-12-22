# Initial setup
You can download limi2017 in the realease tab or with the python code:
```python
import urllib.request
with urllib.request.urlopen("https://limidadidou.github.io/limi2017py/limi2017.py") as resp:
    exec(resp.read().decode("utf-8"))
```
> **Warning**: If you use the python code, you need to run this all time for using limi2017, and the commands dont start with `limi2017.`
# Test
To test if the limi2017 lib works, type:
```python
limi2017.dizer("Installed")
```