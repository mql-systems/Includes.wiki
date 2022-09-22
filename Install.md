## MT4

```bash
cd YourMT4Terminal/MQL4/Include
git clone https://github.com/mql-systems/Includes.git DS/Include
```

## MT5

```bash
cd YourMT5Terminal/MQL5/Include
git clone https://github.com/mql-systems/Includes.git DS/Include
```

## Multi install (MT4/5)

```bash
# Download MQL includes
# ----------
git clone https://github.com/mql-systems/Includes.git MqlIncludes/DS/Include

# For MT4
# ----------
cd YourMT4Terminal/MQL4/Include
mkdir DS
ln -s MqlIncludes/DS/Include ./DS/Include

# For MT5
# ----------
cd YourMT5Terminal/MQL5/Include
mkdir DS
ln -s MqlIncludes/DS/Include ./DS/Include
```