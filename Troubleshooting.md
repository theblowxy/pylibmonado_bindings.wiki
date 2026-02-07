# Troubleshooting

## Connection Issues

### "Failed to connect to Monado"

This means the library loaded but couldn't establish a connection to the Monado compositor.

**Check:**
1. Is Monado actually running?
   ```bash
   ps aux | grep monado
   ```
   
2. Check if the Monado service is active:
   ```bash
   systemctl --user status monado  # If using systemd
   # or
   monado-ctl status  # If available
   ```

3. Try running a VR app first - Monado may need an active session

### "Could not find Monado runtime"

The auto-discovery failed to find libmonado.so.

**Solutions:**

1. Set `LIBMONADO_PATH` explicitly:
   ```bash
   export LIBMONADO_PATH=/usr/lib/libmonado.so.25.1.0
   ```

2. Check if the file exists:
   ```bash
   ls -la $LIBMONADO_PATH
   ```

3. Verify you have permission to read the library:
   ```bash
   file $LIBMONADO_PATH
   ```

**Solutions:**
- Update Monado to a newer version
- Check your Monado version with:
  ```bash
  strings /path/to/libmonado.so | grep -E "^1\.[0-9]+\.[0-9]+"
  ```

## Import Errors

### "ModuleNotFoundError: No module named 'libmonado_bindings'"

Python can't find the bindings.

**Solutions:**

1. Add the parent directory to Python path:
   ```python
   import sys
   sys.path.insert(0, '/path/to/parent/of/libmonado_bindings')
   ```

2. Or run from the correct directory:
   ```bash
   cd /path/to/parent/of/libmonado_bindings
   python3 -c "from libmonado_bindings import Monado"
   ```

3. Or set PYTHONPATH:
   ```bash
   export PYTHONPATH=/path/to/parent/of/libmonado_bindings:$PYTHONPATH
   ```

## Function Errors

### "Unknown error (code -6)"

Error code -6 is `ErrorInvalidDeviceId` or similar. This usually means:
- The device was disconnected
- The device index changed
- The device doesn't support the requested operation

**Solutions:**
- Refresh the device list and try again
- Check if the device is still connected

### "No device found for role: head"

The requested device role is not available.

**Check:**
- Is your headset connected?
- Are controllers paired?
- Try listing all devices first:
  ```python
  for device in monado.devices():
      print(f"{device.index}: {device.name}")
  ```

### Property errors ("Is not a valid boolean property")

Not all devices support all properties.

**Solutions:**
- Check `supports_battery`, `supports_brightness`, etc. before querying
- Handle exceptions gracefully:
  ```python
  try:
      battery = device.battery_status()
  except MonadoError:
      battery = None
  ```

## Permission Issues

### "Permission denied" when loading library

**Fix:**
```bash
chmod +r /path/to/libmonado.so
```

Or run with appropriate permissions.

### Can't connect to Monado socket

Monado uses IPC that may have permission restrictions.

**Check:**
- Are you in the right user group?
- Is the Monado socket accessible?
- Try running as the same user that started Monado

## Debugging Tips

### Enable Debug Output

Add logging to see what's happening:

```python
import logging
logging.basicConfig(level=logging.DEBUG)

from libmonado_bindings import Monado
monado = Monado.auto_connect()
```

### Test Library Loading

Verify the library can be loaded:

```python
import ctypes
try:
    lib = ctypes.CDLL("/path/to/libmonado.so")
    print("Library loaded successfully")
except OSError as e:
    print(f"Failed to load: {e}")
```

### Check Available Functions

List available functions in the library:

```bash
nm -D /path/to/libmonado.so | grep " T "
```

### Verify Monado is Working

Test Monado independently:

```bash
# Check if Monado is running
monado-ctl list-clients  # If available

# Or try the original test script
python3 libmonado_test.py
```

## Common Error Codes

| Code | Error | Meaning |
|------|-------|---------|
| 0 | Success | Operation succeeded |
| -1 | ErrorConnectingFailed | Could not connect to Monado |
| -2 | ErrorInvalidVersion | API version mismatch |
| -3 | ErrorInvalidValue | Invalid parameter |
| -4 | ErrorInvalidClientId | Client ID not found |
| -5 | ErrorInvalidDeviceId | Device ID not found |
| -6 | ErrorInvalidTrackingOriginId | Tracking origin not found |
| -19 | ErrorUnsupportedOperation | Feature not supported |

## Still Having Issues?

1. Check the test script output:
   ```bash
   python3 libmonado_bindings/test_bindings.py
   ```

2. Verify your Monado installation works with other tools

3. Check Monado logs for errors:
   ```bash
   journalctl --user -u monado  # If using systemd
   ```

4. Ensure your Python version is 3.7 or newer:
   ```bash
   python3 --version
   ```
