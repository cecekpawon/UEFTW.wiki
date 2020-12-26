[Home](./) | [Howto](./Howto) | [Releases](./Releases) | [Download](../blob/master/Releases)

***

### OpenRuntimeFtw

#### This page is under construction

| Label | Value |
| --- | --- |
| `<driver-guid>` | E386340B-1FBA-49BE-AC7F-E3152F0A8D23 |
| `<driver-name>` | OpenRuntimeFtw |

> OpenRuntimeFtw is an OpenCore OpenRuntime driver.

**Multiple places config plist to load** ([>>>](./Howto-Driver)):

**Sample of config** (Refer to embedded plist for more detail)

```xml
<dict>
  <key>ModuleOptions</key>
  <dict>
    <key>OcEarlyDebugLog</key>
    <true/>
    <key>OcHookDebugLog</key>
    <true/>
  </dict>
</dict>
```

`ModuleOptions`->`OcEarlyDebugLog`\
Immediately hook OcDebugLog on 1st run.

`ModuleOptions`->`OcHookDebugLog`\
Hook OcDebugLog into internal Log.
