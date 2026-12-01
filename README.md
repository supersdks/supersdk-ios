# SuperSDK for iOS (Swift Package)

Binary Swift package of the SuperSDK iOS XCFramework. Published automatically by the SuperSDK
release pipeline; every version is a tag. Do not edit this repository by hand.

Latest published here: `3.0.28-SNAPSHOT`

## Add the package

Xcode: File → Add Package Dependencies…, enter `https://github.com/supersdks/supersdk-ios.git`, choose
**Exact Version** and enter the version.

Package.swift:

```swift
dependencies: [
    .package(url: "https://github.com/supersdks/supersdk-ios.git", exact: "3.0.28-SNAPSHOT")
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "SuperSDK", package: "supersdk-ios")
    ])
]
```

- Test builds are `x.y.z-SNAPSHOT`, releases are `x.y.z`. A version range such as
  `from: "3.0.0"` never selects a `-SNAPSHOT` tag, so pin test builds with `exact:`.
- Requires iOS 16+. The binary is served from `cdn.supersdk.com`; SwiftPM verifies it against the
  checksum in `Package.swift`.
- Push notifications (SuperPush) are a separate package with the same version:
  `https://github.com/supersdks/supersdk-ios-push-firebase.git`.

Documentation: https://www.superplatform.ai/ios/
