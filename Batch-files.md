<center>
<img align="left" src="https://cdn.discordapp.com/app-assets/529016610137309184/529052463643230211.png">
<h1>SCS Discord Rich Presence</h1>
Unofficial Open-source Discord Rich Presence for ETS2 and ATS
</center>
</br>

---

## Table of contents

- [Batch file format](#Batch-file-format)
- [Examples](#Examples)

## Batch file format

Batch files (.bat) included in the root directory of your installation are used for launching game of your choice together with SCS_RPC. If for whatever reason have those files not been generated (you have filled out your game paths in the installer incorrectly, or not at all) here is a format that can be used for creating one manually.

```bat
@echo off
<Game path drive letter>:
cd "<Path to the game of your choice, pointing to the /bin/win_x??/ directory>
start <eurotrucks2.exe or amtrucks.exe>
<SCS_RPC drive letter>:
cd "<SCS_RPC installation path>"
start SCS_RPC.exe
```

## Examples

Here are two examples of two batch files for running `ETS2 with SCS_RPC` and `ATS with SCS_RPC` respectively.

```bat
@echo off
X:
cd "X:\Steam\steamapps\common\Euro Truck Simulator 2/bin/win_x64/"
start eurotrucks2.exe
C:
cd "C:\Users\Tarasa24\AppData\Local\Programs\SCS_RPC\0.2"
start SCS_RPC.exe
```

```bat
@echo off
X:
cd "X:\Steam\steamapps\common\American Truck Simulator/bin/win_x64/"
start amtrucks.exe
C:
cd "C:\Users\Tarasa24\AppData\Local\Programs\SCS_RPC\0.2"
start SCS_RPC.exe
```