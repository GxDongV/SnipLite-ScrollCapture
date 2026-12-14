# SnipLite Scroll Capture

[Scroll Capture 0.1.23](https://github.com/GxDongV/SnipLite-ScrollCapture/releases/tag/v0.1.23) is included in [SnipLite 0.4.0](https://github.com/GxDongV/SnipLite/releases/tag/v0.4.0). No separate installation is needed for that version.

Turn off automatic scrolling to start in the middle of a page and capture in either direction. The thumbnail highlights the current view in light blue. Click to review a section, or drag the top and bottom grips to trim the result. Automatic scrolling pauses at the bottom. Click **Finish** to open the image in SnipLite.

## Standalone installation

In SnipLite 0.3.17 or later, open **Preferences → Plugins → Discover plugins** to install or update Scroll Capture. You can also download the `.snipplugin` from Releases and import it under **Preferences → Plugins**, including on SnipLite 0.3.16. Restart SnipLite to apply an update.

## Build

Use the .NET 10 SDK on Windows. From a [SnipLite source checkout](https://github.com/GxDongV/SnipLite/tree/v0.4.0) alongside this repository, pack the SDK into a local folder, then build the plugin.

```powershell
dotnet pack ../SnipLite/src/SnipLite.Plugin.Abstractions/SnipLite.Plugin.Abstractions.csproj -c Release -o ./sdk
./package.ps1 -SdkSource ./sdk
```

SnipLite provides the SDK assembly at runtime.

## License

The 0.1.23 plugin source is available under [MPL-2.0](LICENSE). Earlier MIT-licensed code retains its [MIT notice](LICENSE-MIT). The [SnipLite plugin SDK](https://github.com/GxDongV/SnipLite/blob/v0.4.0/LICENSE-MIT) remains under MIT.
