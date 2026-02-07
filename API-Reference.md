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
    is_head_mounted_display: bool
    @property
    is_controller: bool
    @property
    supports_hand_tracking: bool
    @property
    supports_eye_tracking: bool
    @property
    supports_battery: bool
    @property
    supports_brightness: bool
    @property
    vendor_id: int
    @property
    product_id: int
    @property
    display_refresh_rate: float
    
    def battery_status() -> BatteryStatus
    def brightness() -> float
    def set_brightness(brightness: float, relative: bool = False) -> None
    def serial() -> str
    def model() -> str
    def manufacturer() -> str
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
- `is_head_mounted_display` - True if HMD
- `is_controller` - True if controller
- `supports_hand_tracking` - True if hand tracking supported
- `supports_eye_tracking` - True if eye tracking supported
- `supports_battery` - True if battery info available
- `supports_brightness` - True if brightness can be controlled
- `vendor_id` - USB vendor ID
- `product_id` - USB product ID
- `display_refresh_rate` - Refresh rate in Hz (for HMDs)

#### Methods

- `battery_status()` - Get BatteryStatus dataclass
- `brightness()` - Get current brightness (0.0-1.0)
- `set_brightness(value, relative)` - Set brightness
- `serial()` - Get serial number string
- `model()` - Get model name
- `manufacturer()` - Get manufacturer name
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
    ClientPrimary = 1 << 0
    ClientFocused = 1 << 1
    ClientIoActive = 1 << 2
    ClientVisible = 1 << 3
```

### MndProperty (IntEnum)

#### Boolean Properties (0-99)
- `PropertyHeadMountedDisplayBool` = 0
- `PropertyControllerBool` = 1
- `PropertyHandTrackingBool` = 2
- `PropertyEyeTrackingBool` = 3
- `PropertyFaceTrackingBool` = 4
- `PropertyBodyTrackingBool` = 5
- `PropertyForceFeedbackBool` = 6
- `PropertyVibrationBool` = 7
- `PropertyBatterySupportedBool` = 8
- `PropertyBrightnessSupportedBool` = 9
- `PropertyCanOrientBool` = 10
- `PropertyCanPositionBool` = 11
- `PropertyCanPoseBool` = 12
- `PropertyCanDetectHandBool` = 13

#### u32 Properties (100-199)
- `PropertyVendorIdU32` = 100
- `PropertyProductIdU32` = 101
- `PropertyDeviceTypeU32` = 102

#### i32 Properties (200-299)
- `PropertyControllerRoleI32` = 200

#### Float Properties (300-399)
- `PropertyDisplayRefreshRateFloat` = 300
- `PropertyRecommendedRenderWidthFloat` = 301
- `PropertyRecommendedRenderHeightFloat` = 302
- `PropertyFieldOfViewLeftFloat` = 303
- `PropertyFieldOfViewRightFloat` = 304
- `PropertyFieldOfViewUpFloat` = 305
- `PropertyFieldOfViewDownFloat` = 306
- `PropertyInterpupillaryDistanceFloat` = 307

#### String Properties (400-499)
- `PropertySerialString` = 400
- `PropertyModelString` = 401
- `PropertyManufacturerString` = 402

### MndResult (IntEnum)

Error codes returned by the API:

```python
class MndResult:
    Success = 0
    ErrorConnectingFailed = -1
    ErrorInvalidVersion = -2
    ErrorInvalidValue = -3
    ErrorInvalidClientId = -4
    ErrorInvalidDeviceId = -5
    # ... and more
```

---

## Exceptions

### MonadoError
Base exception for all Monado-related errors.

### MonadoConnectionError
Raised when connection to Monado fails (subclass of MonadoError).

### MonadoVersionError
Raised when API version is incompatible (subclass of MonadoError).

### MonadoInvalidValueError
Raised when an invalid value is provided (subclass of MonadoError).

### MonadoUnsupportedOperationError
Raised when an unsupported operation is attempted (subclass of MonadoError).
