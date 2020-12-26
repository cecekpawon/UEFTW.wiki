[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### OpenCoreFtw

#### This page is under construction

| Label | Value |
| --- | --- |
| `<driver-guid>` | C5D9257F-D4E5-49DC-8A93-5FD103E145D1 |
| `<driver-name>` | OpenCoreFtw |

> OpenCoreFtw is an OpenCore driver.

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config** (Refer to embedded plist for more detail)

```xml
<dict>
  <key>Kernel</key>
  <dict>
    <key>Add</key>
    <array>
      <dict>
        <key>Arch</key>
        <string>x86_64</string>
        <key>BundlePath</key>
        <string>Lilu.kext</string>
        <key>Comment</key>
        <string>Patch engine</string>
        <key>Enabled</key>
        <true/>
        <key>ExecutablePath</key>
        <string>Contents/MacOS/Lilu</string>
        <key>MaxKernel</key>
        <string></string>
        <key>MinKernel</key>
        <string></string>
        <key>PlistPath</key>
        <string>Contents/Info.plist</string>
        <key>Identifier</key>
        <string>DADE1001-1B31-4FE4-8557-26FCEFC78275</string>
      </dict>
    </array>
  </dict>
  <key>ModuleOptions</key>
  <dict>
    <key>OcEarlyDebugLog</key>
    <true/>
    <key>OcHookDebugLog</key>
    <true/>
    <key>OcStorageRoot</key>
    <string>\EFI\CLOVER\Kext\Common</string>
  </dict>
</dict>
```

`Kernel`->`Add`\
To add Ozmosis kext style from FV fill "`Identifier`" string with correct GUID, or leave empty otherwise.

`ModuleOptions`->`OcEarlyDebugLog`\
Immediately hook OcDebugLog on 1st run.

`ModuleOptions`->`OcHookDebugLog`\
Hook OcDebugLog into internal Log.

`ModuleOptions`->`OcStorageRoot`\
Oc storage root for kexts / other stuffs later from disk. Self-module-dir will be used if none.
