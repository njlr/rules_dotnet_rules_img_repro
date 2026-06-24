# rules_dotnet_rules_img_repro

Load the image into local registry:

```bash
bazel run //app:image_load
```

Run the image:

```bash
docker run --rm bazel/app:latest
```

```
Hello from F#
```
