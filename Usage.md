# Usage Guide

## Basic Usage Pattern

Always use context managers for clean resource handling:

```python
from libmonado_bindings import Monado

with Monado.auto_connect() as monado:
    # Do things here
    print(f"API Version: {monado.get_api_version()}")
```

Or manually close when done:

```python
monado = Monado.auto_connect()
try:
    # Do things here
    pass
finally:
    monado.close()
```

## Working with Clients

Clients represent OpenXR applications connected to Monado.

### Listing Clients

```python
for client in monado.clients():
    print(f"Client {client.id}: {client.name()}")
    print(f"  Primary: {client.is_primary()}")
    print(f"  Focused: {client.is_focused()}")
    print(f"  IO Active: {client.is_io_active()}")
    print(f"  Visible: {client.is_visible()}")
    print(f"  Session Active: {client.is_session_active()}")
```

### Setting Primary Client

The primary client receives special treatment from the compositor:

```python
for client in monado.clients():
    if client.name() == "MyVRApp":
        client.set_primary()
        print(f"Set {client.name()} as primary")
```

### Setting Focused Client

The focused client receives input events:

```python
# Focus the first client
clients = monado.clients()
if clients:
    clients[0].set_focused()
```

### Controlling IO Activity

Toggle whether a client receives input:

```python
client.set_io_active(True)   # Enable input
client.set_io_active(False)  # Disable input
```

## Working with Devices

Devices represent VR hardware like headsets and controllers.

### Listing Devices

```python
for device in monado.devices():
    print(f"Device {device.index}: {device.name}")
    print(f"  Position tracking: {device.supports_position}")
    print(f"  Orientation tracking: {device.supports_orientation}")
```

### Getting Devices by Role

```python
from libmonado_bindings import DeviceRole

# Get the headset
try:
    hmd = monado.device_from_role(DeviceRole.HEAD)
    print(f"HMD: {hmd.name}")
except MonadoError:
    print("No HMD found")

# Get left controller
try:
    left = monado.device_from_role(DeviceRole.LEFT)
    print(f"Left controller: {left.name}")
except MonadoError:
    print("No left controller found")
```

### Device Properties

Query various device properties:

```python
# Check capabilities
if device.supports_position:
    print("Device supports position tracking")

if device.supports_orientation:
    print("Device supports orientation tracking")

# Battery (always available via direct API)
batt = device.battery_status()
if batt.present:
    print(f"Battery: {batt.charge:.0%}")

# Brightness
if device.supports_brightness:
    brightness = device.brightness()
    print(f"Brightness: {brightness:.0%}")
    device.set_brightness(0.8)  # Set to 80%

# Get device info
print(f"Serial: {device.serial()}")
print(f"Tracking Origin: {device.tracking_origin}")
```

### Raw Property Access

For advanced use, access properties directly:

```python
from libmonado_bindings import MndProperty

# Boolean properties
supports_position = device.get_info_bool(MndProperty.PropertySupportsPositionBool)
supports_orientation = device.get_info_bool(MndProperty.PropertySupportsOrientationBool)
supports_brightness = device.get_info_bool(MndProperty.PropertySupportsBrightnessBool)

# u32 properties
tracking_origin = device.get_info_u32(MndProperty.PropertyTrackingOriginU32)

# String properties
serial = device.get_info_string(MndProperty.PropertySerialString)
name = device.get_info_string(MndProperty.PropertyNameString)
```

## Space Management

### Recentering

Recenter the local tracking spaces (like pressing the recenter button):

```python
monado.recenter_local_spaces()
```

## Error Handling

All operations can raise `MonadoError` exceptions:

```python
from libmonado_bindings import Monado, MonadoError, DeviceRole

with Monado.auto_connect() as monado:
    try:
        device = monado.device_from_role(DeviceRole.RIGHT)
    except MonadoError as e:
        print(f"No right controller: {e}")
```

## State Flags

### Client States

```python
from libmonado_bindings import ClientState

state = client.state()
if state & ClientState.ClientPrimaryApp:
    print("Client is primary")
if state & ClientState.ClientSessionFocused:
    print("Client has focus")
if state & ClientState.ClientIoActive:
    print("Client IO is active")
if state & ClientState.ClientSessionVisible:
    print("Client is visible")
if state & ClientState.ClientSessionActive:
    print("Client session is active")
if state & ClientState.ClientSessionOverlay:
    print("Client is an overlay")
```

## Complete Example

```python
#!/usr/bin/env python3
from libmonado_bindings import Monado, DeviceRole

def main():
    with Monado.auto_connect() as monado:
        print(f"Connected to Monado {monado.get_api_version()}")
        
        # Show all clients
        print("\n--- Clients ---")
        for client in monado.clients():
            print(f"  {client.name()}: primary={client.is_primary()}, focused={client.is_focused()}")
        
        # Show all devices
        print("\n--- Devices ---")
        for device in monado.devices():
            print(f"  {device.name}")
            print(f"    Position: {device.supports_position}")
            print(f"    Orientation: {device.supports_orientation}")
            
            batt = device.battery_status()
            if batt.present:
                print(f"    Battery: {batt.charge:.0%}")
        
        # Get HMD specifically
        print("\n--- HMD ---")
        try:
            hmd = monado.device_from_role(DeviceRole.HEAD)
            print(f"  Found: {hmd.name}")
        except Exception as e:
            print(f"  Error: {e}")

if __name__ == "__main__":
    main()
```
