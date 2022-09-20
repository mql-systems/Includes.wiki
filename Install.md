## MT4

```bash
cd YourMT4Terminal/MQL4/Include
git clone https://github.com/mql-systems/Includes.git DS
```

## MT5

```bash
cd YourMT5Terminal/MQL5/Include
git clone https://github.com/mql-systems/Includes.git DS
```

## Multi install (MT4/5)

```bash
# Download MQL includes
# ----------
mkdir MqlIncludes
cd MqlIncludes
git clone https://github.com/mql-systems/Includes.git DS
cd ..

# For MT4
# ----------
cd YourMT4Terminal/MQL4/Include
ln -s ./../../../MqlIncludes/DS ./DS

# For MT5
# ----------
cd YourMT5Terminal/MQL5/Include
ln -s ./../../../MqlIncludes/DS ./DS
```