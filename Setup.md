# Setup Guide

## Installation

The libmonado Python bindings are a pure Python package with no external dependencies beyond Python 3.7+ and the Monado runtime library.

### Prerequisites

1. **Python 3.7 or newer**
2. **Monado runtime installed** with libmonado.so available
3. **Monado running** (the compositor must be active)

### Locating libmonado.so

The bindings need to find `libmonado.so` (or `libmonado.so.X.Y.Z`).

### Connection Priority

The bindings use a priority system for finding the library:

1. **Environment Variable** (`LIBMONADO_PATH`) - Highest priority, user override
2. **Script-Provided Path** - Script's default, used if env var not set
3. **XR_RUNTIME_JSON** environment variable
4. **XDG Auto-Detection** - Searches standard locations

This allows scripts to provide a default path while still allowing users to override via environment variable.

### Configuration Methods

#### Method 1: Environment Variable (User Override)

Set `LIBMONADO_PATH` to override any script defaults:

```bash
export LIBMONADO_PATH=/usr/lib/libmonado.so.25.1.0
python3 my_script.py  # Will use the env var, ignoring script's default
```

#### Method 2: Script-Provided Default

Scripts can provide a default path that users can override:

```python
from libmonado_bindings import Monado

# Script provides default, but user can override with LIBMONADO_PATH
monado = Monado.auto_connect("/usr/lib/libmonado.so.25.1.0")
```

#### Method 3: XR_RUNTIME_JSON

Set the path to your OpenXR runtime JSON:

```bash
export XR_RUNTIME_JSON=$HOME/.config/openxr/1/active_runtime.json
```

The bindings will parse this file to find the libmonado path.

#### Method 4: Direct Connection (Explicit)

Bypass all auto-detection and use a specific path:

```python
from libmonado_bindings import Monado

monado = Monado.connect("/path/to/libmonado.so.25.1.0")
```

#### Method 5: Full Auto-Detection

Let the bindings find everything automatically:

```python
monado = Monado.auto_connect()  # Searches standard locations
```

### Verifying Installation

Run the included test script:

```bash
cd /path/to/libmonado_bindings
python3 test_bindings.py
```

You should see output like:
```
==================================================
libmonado Python Bindings Test
==================================================

✓ Imports successful
✓ Connected to Monado API 1.5.1
✓ Found X client(s)
✓ Found Y device(s)
...
```

### Troubleshooting Connection Issues

If you see "Failed to connect to Monado":

1. **Is Monado running?** Check with `ps aux | grep monado`
2. **Is the library path correct?** Verify the file exists: `ls -la $LIBMONADO_PATH`
3. **Are permissions correct?** The user needs read access to the library

If you see "Incompatible API version":

- The bindings require libmonado API >= 1.5.0
- Check your Monado version and update if necessary
