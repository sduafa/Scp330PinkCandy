# Scp330PinkCandy

An [SCP: Secret Laboratory](https://store.steampowered.com/app/700330/) [LabAPI](https://github.com/northwood-studios/LabAPI) plugin that replaces candy taken from SCP-330 with **Pink Candy** based on a configurable probability.

> Targets SCP: Secret Laboratory 15.0 and LabAPI 1.2.0.

## Features

- Listens to the `PlayerEvents.InteractingScp330` event.
- Sets the retrieved candy to `CandyKindID.Pink` based on `PinkCandyChance` (0–100).
- The probability is clamped between 0 and 100; invalid values (such as `NaN`) are ignored.
- Preserves denied interactions and skips replacement when another plugin has set the candy to `CandyKindID.None`.
- Includes optional debug logging.

## Requirements

- SCP: Secret Laboratory 15.0 dedicated server with its bundled LabAPI 1.2.0.
- No separate LabAPI installation is required.

## Installation

1. Place `Scp330PinkCandy.dll` in `%APPDATA%\SCP Secret Laboratory\LabAPI\plugins\global\` to load it on all ports, or in `plugins\<port>\` under the same LabAPI directory for a single port. With `gamedir_for_configs: true` in `hoster_policy.txt`, use the corresponding folder under the server's `AppData\SCP Secret Laboratory\LabAPI\` directory.
2. Restart the server.

## Configuration

The plugin configuration is generated at:

```
%APPDATA%\SCP Secret Laboratory\LabAPI\configs\<port>\Scp330PinkCandy\config.yml
```

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `debug` | bool | `false` | Whether to output detailed logs |
| `pink_candy_chance` | float | `15` | Probability (0–100) of obtaining Pink Candy per interaction |

Enabling/disabling the plugin is controlled by `properties.yml` in the same directory:

```yaml
is_enabled: true
unsupported_loading: Default
```

## Build

Requires the .NET SDK and the .NET Framework 4.8 targeting pack:

```powershell
$env:SCPSL_MANAGED = 'D:\SteamLibrary\steamapps\common\SCP Secret Laboratory Dedicated Server\SCPSL_Data\Managed'
dotnet build Scp330PinkCandy.csproj -c Release
```

Output: `bin/Release/net48/Scp330PinkCandy.dll`.

Set `SCPSL_MANAGED` to the Managed directory in your server installation. The build uses its `LabApi.dll` and `Northwood.SCPSL.dll` as compile-time references.
