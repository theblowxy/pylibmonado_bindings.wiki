# Examples

## Example 1: Monitor Clients

Continuously monitor connected clients and print changes:

```python
#!/usr/bin/env python3
import time
from libmonado_bindings import Monado

def monitor_clients():
    with Monado.auto_connect() as monado:
        last_clients = {}
        
        print("Monitoring clients... Press Ctrl+C to stop")
        
        while True:
            current_clients = {c.id: (c.name(), c.state()) for c in monado.clients()}
            
            # Check for new clients
            for cid, (name, state) in current_clients.items():
                if cid not in last_clients:
                    print(f"[NEW] Client {cid}: {name}")
            
            # Check for removed clients
            for cid, (name, state) in last_clients.items():
                if cid not in current_clients:
                    print(f"[GONE] Client {cid}: {name}")
            
            # Check for state changes
            for cid, (name, state) in current_clients.items():
                if cid in last_clients:
                    old_name, old_state = last_clients[cid]
                    if state != old_state:
                        print(f"[CHANGE] Client {cid}: {name}")
                        print(f"         Primary: {bool(state & 1)} -> {bool(old_state & 1)}")
            
            last_clients = current_clients
            time.sleep(0.5)

if __name__ == "__main__":
    try:
        monitor_clients()
    except KeyboardInterrupt:
        print("\nStopped")
```

## Example 2: Control Focus

Set focus to a specific application:

```python
#!/usr/bin/env python3
import sys
from libmonado_bindings import Monado, MonadoError

def focus_app(app_name: str):
    with Monado.auto_connect() as monado:
        for client in monado.clients():
            if app_name.lower() in client.name().lower():
                print(f"Focusing: {client.name()}")
                client.set_focused()
                return True
        
        print(f"App '{app_name}' not found")
        return False

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python focus_app.py <app_name>")
        sys.exit(1)
    
    focus_app(sys.argv[1])
```

## Example 3: Device Information

Display detailed information about all devices:

```python
#!/usr/bin/env python3
from libmonado_bindings import Monado, DeviceRole

def show_device_info():
    with Monado.auto_connect() as monado:
        devices = monado.devices()
        
        if not devices:
            print("No devices found")
            return
        
        for device in devices:
            print(f"\n{'='*40}")
            print(f"Device: {device.name}")
            print(f"Index: {device.index}, NameID: {device.name_id}")
            
            # Type info
            if device.is_head_mounted_display:
                print("Type: Head-Mounted Display")
                print(f"  Refresh Rate: {device.display_refresh_rate:.1f} Hz")
            if device.is_controller:
                print("Type: Controller")
            
            # Capabilities
            caps = []
            if device.supports_hand_tracking:
                caps.append("Hand Tracking")
            if device.supports_eye_tracking:
                caps.append("Eye Tracking")
            if caps:
                print(f"Capabilities: {', '.join(caps)}")
            
            # IDs
            vid = device.vendor_id
            pid = device.product_id
            if vid or pid:
                print(f"USB: {vid:04X}:{pid:04X}")
            
            # Serial
            serial = device.serial()
            if serial:
                print(f"Serial: {serial}")
            
            # Battery
            if device.supports_battery:
                batt = device.battery_status()
                if batt.present:
                    status = "⚡ Charging" if batt.charging else "🔋 Discharging"
                    print(f"Battery: {status} ({batt.charge:.0%})")
            
            # Brightness
            if device.supports_brightness:
                brightness = device.brightness()
                print(f"Brightness: {brightness:.0%}")

if __name__ == "__main__":
    show_device_info()
```

## Example 4: Headset Recenter

Simple script to recenter the VR view:

```python
#!/usr/bin/env python3
from libmonado_bindings import Monado

with Monado.auto_connect() as monado:
    print("Recentering VR view...")
    monado.recenter_local_spaces()
    print("Done!")
```

## Example 5: Toggle IO for All Clients

Enable or disable IO for all connected clients:

```python
#!/usr/bin/env python3
import sys
from libmonado_bindings import Monado

def set_all_io(enabled: bool):
    with Monado.auto_connect() as monado:
        for client in monado.clients():
            current = client.is_io_active()
            if current != enabled:
                client.set_io_active(enabled)
                status = "enabled" if enabled else "disabled"
                print(f"IO {status} for: {client.name()}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: python toggle_io.py <on|off>")
        sys.exit(1)
    
    enabled = sys.argv[1].lower() in ("on", "true", "1", "yes")
    set_all_io(enabled)
```

## Example 6: Battery Monitor

Monitor battery levels of all devices:

```python
#!/usr/bin/env python3
import time
from libmonado_bindings import Monado

def monitor_battery():
    with Monado.auto_connect() as monado:
        # Get devices with battery support
        battery_devices = [d for d in monado.devices() if d.supports_battery]
        
        if not battery_devices:
            print("No devices with battery support found")
            return
        
        print(f"Monitoring {len(battery_devices)} device(s)...")
        
        while True:
            for device in battery_devices:
                batt = device.battery_status()
                if batt.present:
                    icon = "⚡" if batt.charging else "🔋"
                    print(f"{icon} {device.name}: {batt.charge:.0%}")
            
            print("-" * 40)
            time.sleep(5)

if __name__ == "__main__":
    try:
        monitor_battery()
    except KeyboardInterrupt:
        print("\nStopped")
```

## Example 7: Find Devices by Role

Find and display devices by their role:

```python
#!/usr/bin/env python3
from libmonado_bindings import Monado, DeviceRole, MonadoError

def find_by_roles():
    with Monado.auto_connect() as monado:
        roles = [
            (DeviceRole.HEAD, "Headset"),
            (DeviceRole.LEFT, "Left Controller"),
            (DeviceRole.RIGHT, "Right Controller"),
            (DeviceRole.EYES, "Eye Tracker"),
            (DeviceRole.GAMEPAD, "Gamepad"),
            (DeviceRole.HAND_TRACKING_LEFT, "Left Hand Tracker"),
            (DeviceRole.HAND_TRACKING_RIGHT, "Right Hand Tracker"),
        ]
        
        for role, description in roles:
            try:
                device = monado.device_from_role(role)
                print(f"{description}: {device.name}")
                
                if device.supports_battery:
                    batt = device.battery_status()
                    print(f"  Battery: {batt.charge:.0%}")
                    
            except MonadoError:
                print(f"{description}: Not connected")

if __name__ == "__main__":
    find_by_roles()
```

## Example 8: Context Manager Pattern

Safe connection handling with cleanup:

```python
#!/usr/bin/env python3
from libmonado_bindings import Monado, MonadoError

def safe_operation():
    """Demonstrates safe resource handling"""
    try:
        with Monado.auto_connect() as monado:
            print(f"Connected (API {monado.get_api_version()})")
            
            # Do work here
            clients = monado.clients()
            print(f"Found {len(clients)} clients")
            
            # Connection automatically closes when exiting 'with' block
            
    except MonadoConnectionError as e:
        print(f"Failed to connect: {e}")
        return False
    except MonadoError as e:
        print(f"Monado error: {e}")
        return False
    
    return True

if __name__ == "__main__":
    success = safe_operation()
    sys.exit(0 if success else 1)
```

## Example 9: Interactive Client Control

Interactive script to control clients:

```python
#!/usr/bin/env python3
from libmonado_bindings import Monado, MonadoError

def interactive_control():
    with Monado.auto_connect() as monado:
        while True:
            print("\n--- Clients ---")
            clients = monado.clients()
            
            for i, client in enumerate(clients):
                status = ""
                if client.is_primary():
                    status += " [P]"
                if client.is_focused():
                    status += " [F]"
                if client.is_io_active():
                    status += " [IO]"
                
                print(f"{i}: {client.name()}{status}")
            
            print("\nCommands:")
            print("  <number> p  - Set primary")
            print("  <number> f  - Set focused")
            print("  <number> io - Toggle IO")
            print("  r           - Refresh")
            print("  q           - Quit")
            
            cmd = input("\nCommand: ").strip().lower()
            
            if cmd == 'q':
                break
            elif cmd == 'r':
                continue
            
            parts = cmd.split()
            if len(parts) == 2 and parts[0].isdigit():
                idx = int(parts[0])
                action = parts[1]
                
                if 0 <= idx < len(clients):
                    client = clients[idx]
                    
                    if action == 'p':
                        client.set_primary()
                        print(f"Set {client.name()} as primary")
                    elif action == 'f':
                        client.set_focused()
                        print(f"Set {client.name()} as focused")
                    elif action == 'io':
                        new_state = not client.is_io_active()
                        client.set_io_active(new_state)
                        print(f"IO {'enabled' if new_state else 'disabled'} for {client.name()}")

if __name__ == "__main__":
    try:
        interactive_control()
    except KeyboardInterrupt:
