# theos/sdks
This repository contains patched iOS SDKs containing private symbols. These were removed from official SDKs starting in Xcode 7.3 and the iOS 9.3 SDK.

To use with Theos, [download this repo](https://github.com/theos/sdks/archive/master.zip), extract, and copy whichever SDKs you desire into `$THEOS/sdks/`.

Generated using [create_patched_sdk.sh](tools/create_patched_sdk.sh) and inoahdev’s [tbd v2.2](https://github.com/inoahdev/tbd/releases/tag/2.2) using binaries retrieved from iOS Device Support directory or extracted from an IPSW.

## Folder names and SDK versions

Each folder name is the iOS (or tvOS) version that the private symbols were taken from. The public headers come from the closest official Apple SDK at or below that version, so the version reported by `SDKSettings.plist` can be lower than the folder name:

| Folder | SDK version in `SDKSettings.plist` |
|---|---|
| `iPhoneOS15.6.sdk` | 15.5 |
| `iPhoneOS16.5.sdk` | 16.4 |
| `AppleTVOS10.2.sdk` | 10.1 |
| `AppleTVOS11.4.sdk` | 11.0 |
| `AppleTVOS12.4.sdk` | 12.1 |

Use the folder name as the `TARGET` version (for example `iphone:clang:16.5`).
