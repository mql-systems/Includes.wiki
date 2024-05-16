## MT4

```bash
cd "YourMT4TerminalPath\MQL4\Include"
git clone https://github.com/mql-systems/Includes.git MqlSystems
```

## MT5

```bash
cd "YourMT5TerminalPath\MQL5\Include"
git clone https://github.com/mql-systems/Includes.git MqlSystems
```

## Multi install (MT4/5)

```bash
# Download MQL includes (for example, in the "D" disk)
# ----------
D:&cd \
git clone https://github.com/mql-systems/Includes.git MqlIncludes/MqlSystems

# For MT4
# ----------
mklink /D "YourMT4TerminalPath\MQL4\Include\MqlSystems" "D:\MqlIncludes\MqlSystems"

# For MT5
# ----------
mklink /D "YourMT5TerminalPath\MQL5\Include\MqlSystems" "D:\MqlIncludes\MqlSystems"
```