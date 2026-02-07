# API Reference

## Main Classes

### Monado

The main entry point for the bindings.

```python
class Monado:
    @classmethod
    def auto_connect(library_path: str | None = None) -> Monado
    @classmethod
    def connect(library_path: str) -> Monado
    
    def clients() -> list[Client]
    def devices() -> list[Device]
    def device_from_role(role: str) -> Device
    def recenter_local_spaces() -> None
    def get_api_version() -> tuple[int, int, int]
    def close() -> None
```

#### Methods

- `auto_connect(library_path=None)` - Automatically find and connect to Monado with priority:
  1. `LIBMONADO_PATH` environment variable (highest priority)
  2. `library_path` parameter if provided
  3. `XR_RUNTIME_JSON` environment variable
  4. XDG auto-detection (lowest priority)
  
  This allows scripts to provide a default while users can override via env var.
  
  Example:
  ```python
  # Script provides default, user can override with LIBMONADO_PATH
  monado = Monado.auto_connect("/usr/lib/libmonado.so.25.1.0")
  
  # Or just auto-detect everything
  monado = Monado.auto_connect()
  ```

- `connect(path)` - Connect using a specific library path (no auto-detection)
- `clients()` - Get list of connected OpenXR clients
- `devices()` - Get list of VR devices
- `device_from_role(role)` - Get device by role (e.g., "head", "left", "right")
- `recenter_local_spaces()` - Recenter tracking spaces
- `get_api_version()` - Get (major, minor, patch) version tuple
- `close()` - Close the connection

---

### Client

Represents an OpenXR client connected to Monado.

```python
class Client:
    @property
    id: int
    
    def name() -> str
    def state() -> ClientState
    def is_primary() -> bool
    def is_focused() -> bool
    def is_io_active() -> bool
    def is_visible() -> bool
    def is_session_active() -> bool
    def is_overlay() -> bool
    def set_primary() -> None
    def set_focused() -> None
    def set_io_active(active: bool) -> None
```

#### Properties

- `id` - Unique client identifier

#### Methods

- `name()` - Get client application name
- `state()` - Get state flags (ClientState)
- `is_primary()` - Check if primary client
- `is_focused()` - Check if focused client
- `is_io_active()` - Check if IO is active
- `is_visible()` - Check if visible
- `is_session_active()` - Check if session is active
- `is_overlay()` - Check if client is an overlay
- `set_primary()` - Set as primary client
- `set_focused()` - Set as focused client
- `set_io_active(active)` - Enable/disable IO

---

### Device

Represents a VR device (headset, controller, tracker).

```python
class Device:
    @property
    index: int
    @property
    name_id: int
    @property
    name: str
    @property
    supports_position: bool
    @property
    supports_orientation: bool
    @property
    supports_brightness: bool
    @property
    tracking_origin: int
    
    def battery_status() -> BatteryStatus
    def brightness() -> float
    def set_brightness(brightness: float, relative: bool = False) -> None
    def serial() -> str
    def device_name() -> str
    def get_info_bool(property: MndProperty) -> bool
    def get_info_u32(property: MndProperty) -> int
    def get_info_i32(property: MndProperty) -> int
    def get_info_float(property: MndProperty) -> float
    def get_info_string(property: MndProperty) -> str
```

#### Properties

- `index` - Device index in Monado's list
- `name_id` - Internal device name ID
- `name` - Human-readable device name
- `supports_position` - True if position tracking is supported
- `supports_orientation` - True if orientation tracking is supported
- `supports_brightness` - True if brightness can be controlled
- `tracking_origin` - Tracking origin ID

#### Methods

- `battery_status()` - Get BatteryStatus dataclass (always available via direct API)
- `brightness()` - Get current brightness (0.0-1.0)
- `set_brightness(value, relative)` - Set brightness
- `serial()` - Get serial number string (PropertySerialString)
- `device_name()` - Get device name from property system (PropertyNameString)
- `get_info_bool(prop)` - Query boolean property
- `get_info_u32(prop)` - Query u32 property
- `get_info_i32(prop)` - Query i32 property
- `get_info_float(prop)` - Query float property
- `get_info_string(prop)` - Query string property

---

## Data Classes

### BatteryStatus

```python
@dataclass
class BatteryStatus:
    present: bool
    charging: bool
    charge: float  # 0.0 to 1.0
```

---

## Constants

### DeviceRole

Role strings for `device_from_role()`:

```python
class DeviceRole:
    HEAD = "head"
    EYES = "eyes"
    LEFT = "left"
    RIGHT = "right"
    GAMEPAD = "gamepad"
    HAND_TRACKING_LEFT = "hand-tracking-left"
    HAND_TRACKING_RIGHT = "hand-tracking-right"
```

### ClientState (IntFlag)

```python
class ClientState:
    ClientPrimaryApp = 1 << 0
    ClientSessionActive = 1 << 1
    ClientSessionVisible = 1 << 2
    ClientSessionFocused = 1 << 3
    ClientSessionOverlay = 1 << 4
    ClientIoActive = 1 << 5
    ClientPosesBlocked = 1 << 6
    ClientHtBlocked = 1 << 7
    ClientInputsBlocked = 1 << 8
    ClientOutputsBlocked = 1 << 9
```

### MndProperty (IntEnum)

#### String Properties
- `PropertyNameString` = 0
- `PropertySerialString` = 1

#### u32 Properties
- `PropertyTrackingOriginU32` = 2

#### Boolean Properties
- `PropertySupportsPositionBool` = 3
- `PropertySupportsOrientationBool` = 4
- `PropertySupportsBrightnessBool` = 5

### MndResult (IntEnum)

Error codes returned by the API:

```python
class MndResult:
    Success = 0
    ErrorInvalidVersion = -1
    ErrorInvalidValue = -2
    ErrorConnectingFailed = -3
    ErrorOperationFailed = -4
    ErrorRecenteringNotSupported = -5
    ErrorInvalidProperty = -6
    ErrorInvalidOperation = -7
    ErrorUnsupportedOperation = -8
```

---

## Exceptions

### MonadoError
Base exception for all Monado-related errors.

### MonadoConnectionError
Raised when connection to Monado fails (subclass of MonadoError).

### MonadoVersionError
Raised when API version is incompatible (subclass of MonadoError).
