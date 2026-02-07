# libmonado Python Bindings Documentation

documentation for using the libmonado Python bindings to control and monitor the Monado VR runtime.

## Quick Start

```python
from libmonado_bindings import Monado

# Connect to Monado (auto-detects the library)
monado = Monado.auto_connect()

# Or connect with a specific path
# monado = Monado.connect("/path/to/libmonado.so.25.1.0")

# Use the connection
for client in monado.clients():
    print(f"Client: {client.name()}")

for device in monado.devices():
    print(f"Device: {device.name}")

# Clean up
monado.close()
```

## Files in this Documentation

- [Setup Guide](setup.md) - Installation and configuration
- [Usage Guide](usage.md) - How to use the main features
- [API Reference](api_reference.md) - Detailed API documentation
- [Examples](examples.md) - Code examples for common tasks
- [Troubleshooting](troubleshooting.md) - Common issues and solutions

## What is libmonado?

libmonado is a library that allows you to control and monitor the Monado VR compositor. With these Python bindings, you can:

- List connected OpenXR applications (clients)
- Set which client is primary or focused
- Control client I/O activity
- Enumerate VR devices (headsets, controllers, trackers)
- Query device information (battery, brightness, properties)
- Recenter tracking spaces
