# HaishinKit API documentation
- This repository hosts the in api documentation for HaishinKit and its related projects.

## Table Of Contents
- [iOS, macOS, tvOS and visionOS](https://docs.haishinkit.com/swift/latest/documentation/)
- [Android](https://docs.haishinkit.com/kt/latest/)
- [Flutter](https://docs.haishinkit.com/dart/latest/)

## Directory rules
1. Place language-specific directories.
2. Place version numbers (e.g., 2.0.1). Use "latest" as a permalink to the most recent version.
    - Place the generated documents inside the directory.
```
├── swift
│   ├── latest
│   └── $version
├── kt
│   ├── latest
│   └── $version
└── dart
    ├── latest
    └── $version
```

## MCPHaishinKit development documentation

- [MCPHaishinKit](https://docs.haishinkit.com/mcp/development/documentation/mcphaishinkit/) is an optional Swift package, published here as a development snapshot, not a tagged release.
- `mcp/development/provenance.json` records the source revision and successful CI artifact.
- Regenerate from a passing `package-validation` CI artifact with Xcode 27.2:

```sh
docc process-archive transform-for-static-hosting MCPHaishinKit.doccarchive --output-path mcp/development --hosting-base-path /mcp/development
```

Keep the hosting base path aligned with the output directory. Review source revision and CI success before replacing this snapshot. Do not use `latest` until a versioned release exists.
