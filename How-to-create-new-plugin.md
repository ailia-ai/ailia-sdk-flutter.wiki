# Create new plugin

```
export PATH=$PATH:/Users/kyakuno/flutter_arm64/bin
flutter create --template=plugin --platform=android,ios,linux,windows,macos ailia
```

# Create dart header from dart

```
dart run ffigen --config ffigen_ailia.yaml
```

[ffi interface](https://medium.com/axinc/ailia-sdk%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%A6flutter%E3%81%A7onnx%E5%BD%A2%E5%BC%8F%E3%81%AEai%E3%83%A2%E3%83%87%E3%83%AB%E6%8E%A8%E8%AB%96%E3%81%99%E3%82%8B-7c68509b296)

# Add native libraries

Edit linux/CMakeList.txt

```
set(ailia_bundled_libraries
  "${CMAKE_CURRENT_SOURCE_DIR}/x64/libailia.so"
  PARENT_SCOPE
)
```

Edit Windows/CMakeList.txt

```
set(ailia_bundled_libraries
  "${CMAKE_CURRENT_SOURCE_DIR}/x64/ailia.dll"
  PARENT_SCOPE
)
```

Edit macOS/ailia.podspec

```
  s.source_files     = 'Classes/**/*'
  s.vendored_libraries = '*.dylib'
```

Edit iOS/ailia.podspec

```
  s.source_files = 'Classes/**/*'
  s.vendored_libraries = '*.a'
  s.libraries = "ailia"
```

s.librariesを追加していないと、.aがリンクされない。

# Add frameworks

MetalPerformanceShadersを自動的にリンクしたい場合、下記のように記述します。

```
  s.framework = ["Accelerate", "MetalPerformanceShaders"]
```

# Windows dll

windows/x64はwindows/.gitignoreに追加されているので、git add -fする必要がある。

# Create document

```
dart doc
```