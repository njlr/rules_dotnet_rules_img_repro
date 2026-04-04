# rules_dotnet_rules_img_repro

Load the image into local registry:

```bash
bazel run //app:image_load
```

Run the image:

```bash
docker run --rm bazel/app:latest
```

Observe that it has bundled a macOS application build:

```
/app: line 35: /app.runfiles/rules_dotnet++dotnet+dotnet_aarch64-apple-darwin/dotnet: cannot execute binary file: Exec format error
/app: line 35: /app.runfiles/rules_dotnet++dotnet+dotnet_aarch64-apple-darwin/dotnet: Success
```
