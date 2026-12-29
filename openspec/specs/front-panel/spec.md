# FrontPanel

## Overview

The FrontPanel plugin (`org.rdk.FrontPanel`) is a Thunder (WPEFramework) plugin that lets clients control front panel LED indicators: brightness, on/off state, colour, and blink patterns. It exposes the `Exchange::IFrontPanel` interface over COM-RPC and JSON-RPC (`Exchange::JFrontPanel`) and delegates all hardware access to the DeviceSettings plugin via `Exchange::IDeviceSettingsFPD`.

## Purpose

Define the as-built contract of the FrontPanel plugin: its service identity and lifecycle, the seven public methods, the LED name and colour mapping rules, blink behaviour, power-state interaction, persistence, and its dependency on DeviceSettings and PowerManager.

## Description

The plugin has three layers:

- `FrontPanel` is the thin in-process plugin. It instantiates `FrontPanelImplementation` out of process via `Root<Exchange::IFrontPanel>` (5000 ms timeout), calls `Configure`, registers the generated JSON-RPC stubs, and handles remote-connection loss.
- `FrontPanelImplementation` implements `Exchange::IFrontPanel` and `DSHelper`. It subscribes to PowerManager mode changes, reacts to DeviceSettings activation and deactivation, and maps public LED names to the helper layer.
- `CFrontPanel` (`helpers/frontpanel.cpp`) is a process-wide singleton. It performs LED operations through an on-demand `IDeviceSettingsFPD` acquirer, maps indicator names and colours, tracks power status, and runs the blink timer.

```
Client -> JSON-RPC / COM-RPC -> FrontPanel (plugin)
                                    |  Root<IFrontPanel>, out-of-process
                                    v
                            FrontPanelImplementation
                              |            |             \
                   PowerManager sink   DSHelper callbacks  CFrontPanel (singleton)
                  (OnPowerModeChanged) (Activated/Deact.)   |  blink timer, name/colour maps
                                                            v
                                         IDeviceSettingsFPD (DeviceSettings plugin) -> HAL
```

Only the behaviour listed here is supported. The plugin emits no notifications of its own, has no persisted preferences file, and has no thermal handling or text/clock display control.

## Requirements

### Requirement: The plugin SHALL expose the expected Thunder service identity and configuration

The plugin SHALL be registered with callsign `org.rdk.FrontPanel`, `autostart=false`, and precondition `Platform`. It SHALL run its implementation (`lib<Namespace>FrontPanelImplementation.so`) in the root mode given by `PLUGIN_FRONTPANEL_MODE`. The startup order SHALL be configurable through `PLUGIN_FRONTPANEL_STARTUPORDER`. The plugin SHALL report API version 1.0.6.

#### Scenario: Plugin configuration is generated

- **WHEN** the plugin is built and its configuration is written
- **THEN** the configuration contains callsign `org.rdk.FrontPanel`, `autostart` false, precondition `Platform`, and a `root` object with `mode` and `locator`

### Requirement: The plugin SHALL manage its lifecycle through Initialize, Deinitialize and Deactivated

`Initialize` SHALL acquire `Exchange::IFrontPanel` from the shell with the implementation name `FrontPanelImplementation`, call `Configure(service)`, and register the JSON-RPC methods. `Deinitialize` SHALL unregister the JSON-RPC methods, release the implementation, terminate the remote connection, and release the shell.

#### Scenario: Successful activation

- **WHEN** Thunder activates the plugin and the implementation is available
- **THEN** `Initialize` returns an empty string and the seven JSON-RPC methods are registered

#### Scenario: Implementation unavailable

- **WHEN** the implementation cannot be created
- **THEN** `Initialize` returns the error text `FrontPanel plugin is not available`, and no JSON-RPC methods are registered

#### Scenario: Out-of-process implementation crashes

- **WHEN** the remote connection whose id equals the plugin's connection id is deactivated
- **THEN** the plugin submits a `DEACTIVATED` job with reason `FAILURE` for its shell

#### Scenario: Deactivation

- **WHEN** Thunder deinitializes the plugin
- **THEN** JSON-RPC methods are unregistered, the implementation is released, the remote connection is terminated and released, and the shell reference is dropped. An exception while terminating the connection is logged as a warning and does not propagate.

### Requirement: The implementation SHALL initialise PowerManager and DeviceSettings links on Configure

`Configure` SHALL build a PowerManager interface for callsign `org.rdk.PowerManager` (retry interval 200 ms, up to 25 retries), register an `IModeChangedNotification` sink, create the `CFrontPanel` singleton with the shell, and open `DSHelper` for the client name `FrontPanel`. It SHALL return `ERROR_NONE`.

#### Scenario: Configure

- **WHEN** `Configure(service)` is called
- **THEN** the PowerManager notification is registered once and `ERROR_NONE` is returned

#### Scenario: Destruction

- **WHEN** the implementation is destroyed
- **THEN** it unregisters the PowerManager notification and the DeviceSettings FPD notification, calls `CFrontPanel::deinitialize()` (stops blinking, clears the FPD acquirer, frees the singleton, resets the PowerManager reference), and closes `DSHelper`

### Requirement: The plugin SHALL expose seven methods

The plugin SHALL register exactly these JSON-RPC methods: `setBrightness`, `getBrightness`, `powerLedOn`, `powerLedOff`, `getFrontPanelLights`, `setLED`, and `setBlink`.

#### Scenario: Registered methods

- **WHEN** the plugin is initialized
- **THEN** each of the seven methods exists on the JSON-RPC handler

### Requirement: LED names SHALL map to hardware indicators

Public LED names are `data_led` (hardware Message), `record_led` (Record), and `power_led` (Power). `getFrontPanelLights` additionally reports `remote_led` and `rfbypass_led` for the Remote and RfByPass indicators. In per-indicator brightness, colour and blink operations, an index SHALL be resolved as follows:

1. Public names are translated to the hardware names `Message`, `Record` and `Power`.
2. The hardware names `Message`, `Power`, `Record`, `Remote` and `RfByPass` are recognised.
3. A decimal integer in `[0, DS_FPD_INDICATOR_MAX)` is accepted as a raw indicator index.
4. Any other value is unknown and the operation fails.

#### Scenario: Public name

- **WHEN** a method is called with `power_led`
- **THEN** the Power indicator is addressed

#### Scenario: Numeric index

- **WHEN** `getBrightness` is called with a numeric index such as `"1"`
- **THEN** the corresponding indicator is addressed

#### Scenario: Unknown name

- **WHEN** `setBrightness` is called with an unrecognised non-empty index
- **THEN** no hardware call is made and the response is `success=false`

### Requirement: The plugin SHALL support setBrightness

`setBrightness(brightness, index)` SHALL set the brightness of the indicator named by `index`. The hardware call SHALL be made with persistence enabled. When `index` is empty, it SHALL set the brightness of every indicator from 0 up to `DS_FPD_INDICATOR_MAX` and SHALL succeed only if every call succeeds. When `index` is empty and `brightness` is above 100, no hardware call is made and `success=false`. With a non-empty index the plugin does not range-check `brightness`. The method SHALL cancel any running blink. The method SHALL return `ERROR_NONE` with `success` carrying the outcome.

#### Scenario: Brightness for one LED

- **WHEN** `{"brightness":1,"index":"power_led"}` is submitted and the hardware accepts it
- **THEN** `SetFPDBrightness(POWER, 1, persist=true)` is called and the response is `{"success":true}`

#### Scenario: Brightness for all LEDs

- **WHEN** `{"brightness":1}` is submitted with no index
- **THEN** `SetFPDBrightness` is called once for every indicator and the response is `{"success":true}` if all succeed

#### Scenario: Hardware failure or DeviceSettings unavailable

- **WHEN** the hardware call fails, or the FPD interface cannot be acquired
- **THEN** the method returns `ERROR_NONE` and `success=false`

### Requirement: The plugin SHALL support getBrightness

`getBrightness(index)` SHALL return the brightness of the indicator named by `index`. When `index` is empty it SHALL return the Power indicator's brightness. The method SHALL return a process-wide cached brightness value (initially 100) when the hardware read fails, the indicator is unknown, or DeviceSettings is unavailable. It SHALL return `success=true` whenever the value is non-negative, which is always the case with the cached fallback.

#### Scenario: Brightness read

- **WHEN** `{"index":"power_led"}` is submitted and the hardware reports 50
- **THEN** the response is `{"brightness":50,"success":true}`

#### Scenario: DeviceSettings unavailable

- **WHEN** the FPD interface cannot be acquired
- **THEN** the cached brightness is returned with `success=true`

### Requirement: The plugin SHALL support powerLedOn and powerLedOff

`powerLedOn(index)` and `powerLedOff(index)` SHALL accept only `data_led`, `record_led`, and `power_led` and SHALL set the corresponding indicator's state to ON or OFF. Any other index SHALL yield `success=false` with no hardware call. Both methods SHALL cancel any running blink. `powerLedOn` SHALL succeed only while the device power status is ON, and SHALL return `success=false` otherwise. `powerLedOff` SHALL NOT depend on the power status. The methods SHALL return `ERROR_NONE` with `success` carrying the outcome.

#### Scenario: LED switched off

- **WHEN** `powerLedOff` is called with `power_led`
- **THEN** `SetFPDState(POWER, OFF)` is called and `success` reflects its result

#### Scenario: LED on while the device is not ON

- **WHEN** `powerLedOn` is called and the last power-state transition was to a non-ON state
- **THEN** no hardware call is made and `success=false`

#### Scenario: Unsupported LED name

- **WHEN** `powerLedOn` or `powerLedOff` is called with `remote_led` or any other name
- **THEN** `success=false`

### Requirement: The plugin SHALL support getFrontPanelLights

`getFrontPanelLights` SHALL return `supportedLights` (an iterator of public LED names), `supportedLightsInfo` (a JSON string), and `success=true`. The data SHALL come from the indicator, colour and colour-binding configuration loaded through DSHelper. For each indicator whose name maps to a public LED name, `supportedLightsInfo` SHALL contain an entry keyed by that name with `range`="int", `min`, `max`, `step`, and `colorMode`. `step` SHALL be `(max-min)/levels` when `levels > 0` and `max > min`, otherwise 1. When `colorMode > 0` and at least one colour is bound to the indicator, the entry SHALL contain `colors`, an array of colour names. Indicators with no public name are omitted.

#### Scenario: Configuration loaded

- **WHEN** DSHelper provides indicators, colours and bindings
- **THEN** each mapped indicator appears in both outputs with the fields above

#### Scenario: Configuration not loaded

- **WHEN** DSHelper has no indicator data
- **THEN** `supportedLights` is empty, `supportedLightsInfo` is an empty JSON object, and `success=true`

### Requirement: Colour values SHALL be resolved from names or hex literals

A colour string SHALL be matched case-insensitively against `white` (0xFFFFFF), `red` (0xFF0000), `green` (0x00FF00), `blue` (0x0000FF), `yellow` (0xFFFFE0), and `orange` (0xFF8C00). Otherwise it SHALL be accepted as a six-digit hexadecimal value, optionally prefixed with `#` or `0x`. Any other string is unsupported. When colours are reported by `getFrontPanelLights`, the known values are named `White`, `Red`, `Green`, `Blue`, `Yellow` and `Orange`, and any other value is reported as `#RRGGBB` in upper case.

#### Scenario: Named and hex colours

- **WHEN** a colour of `red` or `#FF0000` is supplied
- **THEN** the packed value 0xFF0000 is used

#### Scenario: Unsupported colour in setLED

- **WHEN** `setLED` is called with an unsupported colour such as `purple`
- **THEN** no colour or brightness is applied and the call fails with `ERROR_GENERAL`

### Requirement: The plugin SHALL support setLED

`setLED(ledIndicator, brightness, color, red, green, blue)` SHALL cancel any running blink, resolve the indicator, apply a colour, and then apply a brightness. A non-empty `color` SHALL be applied as a named or hex colour. Otherwise, when RGB values are present, `(red & 0xFF) << 16 | (green & 0xFF) << 8 | (blue & 0xFF)` SHALL be applied. The supplied `brightness` SHALL be applied when given. If none is given, the indicator's current brightness SHALL be re-applied. The result SHALL be the result of the last hardware operation. `setLED` SHALL return `ERROR_NONE` with `success=true` on success. On any failure, including DeviceSettings unavailable, an unknown indicator, or an unsupported colour, it SHALL return `ERROR_GENERAL` and no `success` body is produced.

#### Scenario: RGB colour

- **WHEN** `{"ledIndicator":"power_led","brightness":50,"red":0,"green":0,"blue":0}` is submitted
- **THEN** `SetFPDColor(POWER, 0, true)` and `SetFPDBrightness(POWER, 50, false)` are called and the response is `{"success":true}`

#### Scenario: Named colour

- **WHEN** `color` is `red`
- **THEN** `SetFPDColor(POWER, 0xFF0000, false)` is called

#### Scenario: Failure

- **WHEN** the colour is unsupported
- **THEN** the method returns `ERROR_GENERAL`

### Requirement: The plugin SHALL persist and restore the last successful setLED

After a successful `setLED`, the plugin SHALL write the LED properties (`ledIndicator`, `brightness`, `color`, `red`, `green`, `blue`) as JSON to `/tmp/ledproperties.txt`. When DeviceSettings becomes active, if that file is readable, the plugin SHALL replay the stored properties through `setLED`. Invalid JSON SHALL be logged and ignored.

#### Scenario: Restore after DeviceSettings restart

- **WHEN** DeviceSettings re-activates and `/tmp/ledproperties.txt` holds valid LED properties
- **THEN** the LED state is re-applied via `setLED`

### Requirement: The plugin SHALL support setBlink

`setBlink(blinkInfo)` takes a JSON string (an object in JSON-RPC) with `ledIndicator`, `iterations`, and `pattern`, an array of entries each with `duration` (ms) and optionally `brightness` and a colour. The colour is either `color` (name or hex) or `red`, `green`, `blue`. `setBlink` SHALL cancel any running blink, store the pattern, and start the blink timer by applying the first entry immediately. After each entry's `duration`, the next entry is applied. After the last entry the pattern restarts, and `iterations` is the number of repeats after the first pass. A negative `iterations` SHALL repeat forever. When the repeats are exhausted, the LED SHALL remain in the state of the last entry. An entry without `brightness` re-applies the indicator's current brightness. An empty pattern applies nothing. Any call to `setBrightness`, `powerLedOn`, `powerLedOff`, `setLED`, a new `setBlink`, or `CFrontPanel::stop()` SHALL cancel the blink. Hardware failures during a blink step are logged and do not abort the blink. `setBlink` SHALL return `ERROR_NONE` with `success=true` unless an exception occurs while it is processed, in which case `success=false`.

#### Scenario: Blink started

- **WHEN** `{"blinkInfo":{"ledIndicator":"power_led","iterations":10,"pattern":[{"brightness":50,"duration":1000,"red":2,"green":2,"blue":2}]}}` is submitted
- **THEN** `SetFPDColor(POWER, 0x020202, false)` and `SetFPDBrightness(POWER, 50, false)` are called immediately, and the response is `{"success":true}`

#### Scenario: Blink interrupted

- **WHEN** `setLED` is called while a blink is running
- **THEN** the blink timer is revoked and no further pattern steps are applied

### Requirement: The plugin SHALL track device power status

`CFrontPanel` SHALL keep a power-status flag. The flag SHALL be set to true on a PowerManager `OnPowerModeChanged` event whose new state is `POWER_STATE_ON`, and to false on any other new state. When the build defines `HAS_API_POWERSTATE`, the flag SHALL be initialised from `IPowerManager::GetPowerState` when DeviceSettings becomes active, and SHALL be true only if the current state is ON.

#### Scenario: Transition to ON

- **WHEN** PowerManager reports a transition to `POWER_STATE_ON`
- **THEN** `powerLedOn` is permitted

#### Scenario: Transition to standby

- **WHEN** PowerManager reports a transition to a non-ON state
- **THEN** `powerLedOn` fails with `success=false`

### Requirement: The plugin SHALL follow the DeviceSettings lifecycle

The FPD interface SHALL be acquired lazily for each operation, and the interface reference SHALL be released after each operation. Acquisition SHALL be performed outside the acquirer lock, so that a slow call cannot block `clearFPDInterface`.

#### Scenario: DeviceSettings activated

- **WHEN** `OnDeviceSettingsActivated` fires
- **THEN** the plugin installs the FPD acquirer, calls `CFrontPanel::initializeFPD()`, registers the FPD notification under the name `FrontPanel`, and replays the persisted LED state

#### Scenario: DeviceSettings deactivated

- **WHEN** `OnDeviceSettingsDeactivated` fires
- **THEN** the FPD acquirer is cleared, and no interface is acquired during the callback. All later LED operations fail with `success=false` until DeviceSettings is re-activated.

#### Scenario: Boot blink protection

- **WHEN** the plugin is built without `DISABLE_FPD_BOOT_BLINK` (the default)
- **THEN** `initializeFPD` only reads the Power indicator's brightness and does not otherwise touch the hardware, so the bootloader pattern is preserved

#### Scenario: Eager initialisation

- **WHEN** the plugin is built with `DISABLE_FPD_BOOT_BLINK` and the device profile is not TV
- **THEN** `initializeFPD` sets every indicator to OFF (and applies the cached brightness if the device is ON), and turns the Power indicator ON when the device is ON

### Requirement: The plugin SHALL NOT emit notifications

The plugin SHALL NOT define or send JSON-RPC events. The DeviceSettings FPD notification `OnFPDTimeFormatChanged` is received and ignored.

#### Scenario: Time format change

- **WHEN** DeviceSettings reports `OnFPDTimeFormatChanged`
- **THEN** the plugin takes no action

## Architecture / Design

- `plugin/FrontPanel.{h,cpp}` is the in-process plugin (`IPlugin`, `JSONRPC`), with an `INTERFACE_AGGREGATE` over `Exchange::IFrontPanel`.
- `plugin/FrontPanelImplementation.{h,cpp}` is the out-of-process implementation. It is registered with `SERVICE_REGISTRATION` and contains the `PowerManagerNotification` and `DSFPDNotification` inner sinks.
- `helpers/frontpanel.{h,cpp}` holds the `CFrontPanel` singleton, the blink timer (`Core::TimerType<BlinkInfo>`, 64 KiB stack), and the state shared across the process. That state is the cached global brightness, the power status, and the blink counters.
- The FPD acquirer is guarded by a mutex and the singleton is created once through `CFrontPanel::instance()`.

## External Interfaces

- **JSON-RPC and COM-RPC:** `Exchange::IFrontPanel` (`org.rdk.FrontPanel`).
  - `setBrightness {index, brightness}` returns `{success}`.
  - `getBrightness {index}` returns `{brightness, success}`.
  - `powerLedOn` and `powerLedOff {index}` return `{success}`.
  - `getFrontPanelLights` returns `{supportedLights[], supportedLightsInfo, success}`.
  - `setLED {ledIndicator, brightness, color, red, green, blue}` returns `{success}`.
  - `setBlink {blinkInfo}` returns `{success}`.
- **Consumed:** `Exchange::IDeviceSettingsFPD` (`SetFPDBrightness`, `GetFPDBrightness`, `SetFPDState`, `SetFPDColor`, `Register`, `Unregister`), via the `org.rdk.DeviceSettings` callsign and DSHelper. `Exchange::IPowerManager` (`GetPowerState`, `Register`, `Unregister` of `IModeChangedNotification`), via the `org.rdk.PowerManager` callsign.
- **Files:** `/tmp/ledproperties.txt` (read/write).

## Performance

_Not applicable — no measurable performance requirements are implemented. Latency figures in `PRODUCT.md` are not enforced by code._

## Security

- `setBrightness`, `setLED` and `setBlink` forward caller-supplied values to hardware without range-checking `brightness` for named indicators; DeviceSettings is the enforcement point.
- `/tmp/ledproperties.txt` is world-visible temporary storage that is read back and applied at DeviceSettings activation.

## Versioning & Compatibility

- Plugin API version 1.0.6, set in both `FrontPanel.cpp` and `FrontPanelImplementation.cpp`.
- Depends on `entservices-devicesettings` (`IDeviceSettingsFPD`) and PowerManager. The `DISABLE_FPD_BOOT_BLINK` option must match the same-named option in DeviceSettings.

## Conformance Testing & Validation

- L1 tests (`Tests/L1Tests/tests/test_FrontPanel.cpp`) use mocked PowerManager, DeviceSettings and FPD. They cover method registration, brightness, power on and off, `setLED`, `setBlink`, and the name and colour mapping helpers.
- L2 test (`Tests/L2Tests/tests/FrontPanel_L2Test.cpp`) covers set and get brightness against the plugin.
- Not covered by tests: the persisted-LED restore, blink repeat and timing behaviour, `getFrontPanelLights` with real configuration, and `DISABLE_FPD_BOOT_BLINK` initialisation.

## Covered Code

- plugin/FrontPanel.h:
    - FrontPanel
    - Deactivated
- plugin/FrontPanel.cpp:
    - FrontPanel::Initialize
    - FrontPanel::Deinitialize
    - FrontPanel::Information
    - FrontPanel::Deactivated
- plugin/FrontPanelImplementation.h:
    - FrontPanelImplementation
    - FrontPanelImplementation::PowerManagerNotification
    - FrontPanelImplementation::DSFPDNotification
    - ~FrontPanelImplementation
    - InitializePowerManager
    - getFrontPanelLights
    - getFrontPanelLightsInfo
    - onPowerModeChanged
    - registerEventHandlers
    - setBlink
    - updateLedTextPattern
- plugin/FrontPanelImplementation.cpp:
    - FrontPanelImplementation::Configure
    - FrontPanelImplementation::InitializePowerManager
    - FrontPanelImplementation::registerEventHandlers
    - FrontPanelImplementation::onPowerModeChanged
    - FrontPanelImplementation::SetBrightness
    - FrontPanelImplementation::GetBrightness
    - FrontPanelImplementation::PowerLedOn
    - FrontPanelImplementation::PowerLedOff
    - FrontPanelImplementation::GetFrontPanelLights
    - FrontPanelImplementation::getFrontPanelLights
    - FrontPanelImplementation::getFrontPanelLightsInfo
    - FrontPanelImplementation::SetLED
    - FrontPanelImplementation::SetBlink
    - FrontPanelImplementation::setBlink
    - FrontPanelImplementation::OnDeviceSettingsActivated
    - FrontPanelImplementation::OnDeviceSettingsDeactivated
- helpers/frontpanel.h:
    - CFrontPanel
    - BlinkInfo
    - Timed
    - addEventObserver
    - clearFPDInterface
    - deinitialize
    - dsColorValueToName
    - dsIndicatorToSvcName
    - getBrightness
    - getBrightnessByName
    - getLastError
    - initializeFPD
    - loadPreferences
    - onBlinkTimer
    - powerOffAllLed
    - powerOffLed
    - powerOnAllLed
    - powerOnLed
    - removeEventObserver
    - setBlink
    - setBlinkLed
    - setBrightness
    - setBrightnessByName
    - setLED
    - setPowerStatus
    - start
    - startBlinkTimer
    - stop
    - stopBlinkTimer
- helpers/frontpanel.cpp:
    - CFrontPanel::instance
    - CFrontPanel::initializeFPD
    - CFrontPanel::deinitialize
    - CFrontPanel::start
    - CFrontPanel::stop
    - CFrontPanel::setPowerStatus
    - CFrontPanel::setBrightness
    - CFrontPanel::getBrightness
    - CFrontPanel::setBrightnessByName
    - CFrontPanel::getBrightnessByName
    - CFrontPanel::powerOnLed
    - CFrontPanel::powerOffLed
    - CFrontPanel::setLED
    - CFrontPanel::setBlink
    - CFrontPanel::startBlinkTimer
    - CFrontPanel::stopBlinkTimer
    - CFrontPanel::setBlinkLed
    - CFrontPanel::onBlinkTimer
    - CFrontPanel::setFPDAcquirer
    - CFrontPanel::clearFPDInterface
    - CFrontPanel::acquireFPD
    - CFrontPanel::dsIndicatorToSvcName
    - CFrontPanel::dsColorValueToName
    - BlinkInfo::Timed
- plugin/Module.h:
    - MODULE_NAME
- plugin/FrontPanel.config:
    - callsign, preconditions, autostart, root configuration
- plugin/FrontPanel.conf.in:
    - callsign, preconditions, autostart, root configuration
- plugin/CMakeLists.txt:
    - FrontPanel and FrontPanelImplementation targets, `DISABLE_FPD_BOOT_BLINK` option
- Tests/L1Tests/tests/test_FrontPanel.cpp:
    - FrontPanelInitializedTest.RegisteredMethods
    - FrontPanelInitializedEventDsTest (setBrightness, getBrightness, getFrontPanelLights, powerLedOn/Off, setBlink, setLED, dsIndicatorToSvcName, dsColorValueToName cases)
- Tests/L2Tests/tests/FrontPanel_L2Test.cpp:
    - FrontPanel_L2Test.Test_SetGetBrightness
    - FrontPanel_L2Test::CreateDeviceFrontPanelInterfaceObject
    - CreateDeviceFrontPanelInterfaceObject
    - WaitForRequestStatus

---

## Open Queries

- `FrontPanelImplementation::SetLED` always supplies `red`, `green` and `blue` (default 0) to `CFrontPanel::setLED`, so when `color` is empty the RGB branch always runs and sets the colour to 0x000000. Is it intended that a `setLED` with only a brightness forces the colour to black?
- `FrontPanelImplementation::SetBrightness` tests `!fp_ind.empty()`, so the global branch (`brightness <= 100`) only runs for an empty index. Should a non-empty index with `brightness > 100` be rejected?
- `CFrontPanel::powerOffAllLed`, `powerOnAllLed`, `addEventObserver`, `removeEventObserver`, `getLastError` and `FrontPanelImplementation::updateLedTextPattern` are declared or implemented but never reachable from the public interface. Should they be removed, or kept as reserved extension points?
- `ALL_SEGMENTS_TEXT_PATTERN`, `DEFAULT_TEXT_PATTERN_UPDATE_INTERVAL` and `FP_SETTINGS_FILE_JSON` (`/opt/fp_service_preferences.json`) are defined but unused. PRODUCT.md describes preferences, events, thermal management and RGB profiles that are not implemented. Should PRODUCT.md and ARCHITECTURE.md be reconciled with this spec?
- `FrontPanel::Initialize` logs "HdmiCecSource plugin is available" on success, which looks like a copy-paste error, and it does not release the shell when `Root<>` fails. Should this be fixed?
- `getBrightness` returns `success=true` with a cached value even when the hardware cannot be read. Is that the intended contract?
- `CFrontPanel::loadPreferences()` is declared in `helpers/frontpanel.h` but has no definition or caller. Should it be removed?

## References

- ARCHITECTURE.md
- PRODUCT.md
- plugin/CHANGELOG.md
- Tests/L1Tests/tests/test_FrontPanel.cpp
- Tests/L2Tests/tests/FrontPanel_L2Test.cpp

## Change History

- 2026-12-29 - openspec-explore - Initial as-built specification generated from the repository.
- 2026-12-29 - openspec-templater - Restructured to match spec template.
