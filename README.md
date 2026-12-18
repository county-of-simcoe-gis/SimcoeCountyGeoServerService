# SimcoeCountyGeoServerService
Windows Service to start/stop GeoServer

This works with the "Platform Independent Binary" downloaded from: http://geoserver.org/release/stable/

The GeoServer dev team is no longer able to provide the Windows installer that also came with a Windows service, so there is no elegant way to start and stop GeoServer. This service runs your GeoServer startup and shutdown scripts, allows GeoServer to start automatically when the Windows server reboots, and writes startup/shutdown messages and errors to the Windows Event Viewer. An optional monitoring script can also run on a timer.

## Requirements

- Windows with the .NET Framework 4.8 runtime.
- The GeoServer "Platform Independent Binary" with Java installed. The service runs as LocalSystem, so Java must be on the system PATH (not just a user PATH).
- An Administrator PowerShell session to install and remove the service.
- To build the service yourself: Visual Studio with the .NET Framework 4.8 Developer Pack.

## Get the Service

Either download the latest `CustomService.exe` from the [Releases](https://github.com/county-of-simcoe-gis/SimcoeCountyGeoServerService/releases) page, or build it:

1. Open `GeoServerService.sln` in Visual Studio.
2. Select the **Release** configuration and build.
3. Copy `GeoServerService\bin\Release\CustomService.exe` and `CustomService.exe.config` from the output folder.

Keep `CustomService.exe` and `CustomService.exe.config` in the same folder.

## Setup

1. Install GeoServer (Platform Independent Binary) to a folder such as `C:\geoserver`. The `bin` folder contains `start.jar`.
2. Create a startup script and a shutdown script in the GeoServer `bin` folder. The `Examples` folder contains sample scripts:
   - `Examples\jetty-startup.bat`: `java -jar start.jar STOP.PORT=28282 STOP.KEY=secretkey`
   - `Examples\jetty-shutdown.bat`: `java -jar start.jar STOP.PORT=28282 STOP.KEY=secretkey --stop`

   Copy them into the `bin` folder (or point the settings at wherever you keep them). Change `STOP.KEY` to your own value, and use the same port and key in both scripts.
3. Copy `CustomService.exe` and `CustomService.exe.config` to a permanent folder, such as `C:\GIS\GeoServerService`.
4. Edit `CustomService.exe.config` to match your paths (see [Configuration](#configuration)).
5. Install the service as an Administrator. The `-Name` must match the `ServiceName` setting (`GeoServer` by default):

   ```powershell
   New-Service -Name "GeoServer" -DisplayName "GeoServer" -Description "Custom GeoServer Service" -BinaryPathName "C:\GIS\GeoServerService\CustomService.exe"
   ```

   The service is created with a startup type of Automatic, so it starts when the server reboots.
6. Start the service:

   ```powershell
   Start-Service -Name "GeoServer"
   ```

7. Check the Event Viewer under **Windows Logs > Application**. Entries use the source named by `ServiceName`. When GeoServer is running, the web UI is at `http://localhost:8080/geoserver` by default.

## Configuration

All settings are in `CustomService.exe.config`, in the `CustomService.Properties.Settings` section.

| Setting | Default | Description |
|---------|---------|-------------|
| `ServiceName` | `GeoServer` | Event Viewer source name and the name used in log messages. Keep it equal to the `-Name` used when installing the service. |
| `StartupPath` | `C:\geoserver\bin\startup.bat` | Full path to the script that starts GeoServer. Required. |
| `ShutdownPath` | `C:\geoserver\bin\shutdown.bat` | Full path to the script that stops GeoServer. |
| `WorkingDir` | `c:\geoserver\bin` | Folder the scripts run from. Must exist. Required. |
| `MonitorPath` | `C:\geoserver\bin\monitor.bat` | Full path to an optional monitoring script. |
| `MonitorDelay` | `0` | How often, in milliseconds, to run `MonitorPath` (for example, `60000` for every minute). `0` disables monitoring. |

Restart the service after changing the configuration file.

## How It Works

- **Start:** The service checks that `StartupPath` and `WorkingDir` exist. If either is missing, it logs an error and fails to start. Otherwise it runs `StartupPath` and reports Running. It does not wait for GeoServer to finish starting.
- **Monitor:** If `MonitorDelay` is greater than `0`, the service runs `MonitorPath` on that interval while it is running. The service does not check the script's output or exit code.
- **Stop:** The service runs `ShutdownPath` hidden and with no input, so a `pause` in the script returns instead of blocking. It waits up to 60 seconds for the script to finish, then logs the script's exit code and output to the Application log. If it takes longer, a warning is logged and the service still reports Stopped.

## Uninstall

```powershell
Stop-Service -Name "GeoServer"
Remove-Service -Name "GeoServer"
```

`Remove-Service` requires PowerShell 6 or later. In Windows PowerShell 5.1, use `sc.exe delete GeoServer` instead.

## Troubleshooting

- **Service fails to start:** Check the Application log in the Event Viewer. The most common cause is a wrong `StartupPath` or `WorkingDir`.
- **Service is Running but GeoServer is not responding:** Run `StartupPath` by hand from `WorkingDir` to confirm the script works. Make sure Java is on the system PATH.
- **Environment variables:** The service does not set `GEOSERVER_HOME` or any other variable. If your scripts need one, set it as a system environment variable.
- **Shutdown warning in the log:** The shutdown script did not exit within 60 seconds. The service still stops, but check whether GeoServer shut down cleanly.
