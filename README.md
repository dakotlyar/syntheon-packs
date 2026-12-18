# syntheon-packs

Model packs for the NPU test in [Syntheon](https://github.com/dakotlyar/Syntheon). Syntheon downloads them by itself when you run an NPU test, so you normally never need to touch this repo. It's here so the downloads have a public, stable home, and so anyone can see exactly what the test runs.

There are no model files in git. Each pack is a GitHub release, and the files are release assets.

## Layout

One release per pack, tagged `<vendor>-<pack version>`:

| Release | Contents |
|---|---|
| `intel-2` | The Intel NPU pack: 3 models, 16 files, 668,881,672 bytes (about 669 MB) |

Every release has a `manifest.json` asset plus one asset per file listed in it. The manifest lists each file's path, size and SHA-256. GitHub release files can't sit in folders, so an asset's name is the manifest path with each `/` replaced by `__`:

```
manifest path:  intel/classify/resnet50-int8/1/resnet50.xml
asset name:     intel__classify__resnet50-int8__1__resnet50.xml
download URL:   https://github.com/dakotlyar/syntheon-packs/releases/download/intel-2/intel__classify__resnet50-int8__1__resnet50.xml
```

The app has the manifest's SHA-256 built in and checks every file against it as it downloads, so a file that doesn't match is thrown away. For `intel-2` the manifest's SHA-256 is:

```
49c667e586648da8e80f161e9173c4494f27452eb607221834a951a50e8bf6dd
```

## Checking a download by hand

```
sha256sum manifest.json        # should print the value above
sha256sum <asset>              # compare with the sha256 in manifest.json
```

and compare the file size with the `size` field too.

## Models in `intel-2`

All three were produced with the tooling in [`tools/npu-pack`](https://github.com/dakotlyar/Syntheon/tree/main/tools/npu-pack) in the Syntheon repo (see `QUANTIZE.md` there for the exact commands and tool versions: OpenVINO 2026.4.1, NNCF 3.4.0, optimum-intel 2.2.0). The tooling's `build.py` hashes the files and writes the manifest.

| Model | Used for | Where it came from | What was done to it | License |
|---|---|---|---|---|
| ResNet-50 (`resnet50-int8`) | Image classification | [torchvision](https://github.com/pytorch/vision) ResNet-50, `IMAGENET1K_V1` weights | Exported to ONNX, converted to OpenVINO IR, then quantized to INT8 with NNCF post-training quantization, calibrated on the 128 images of coco128 | BSD-3-Clause for torchvision (see below for the weights) |
| YOLOv8n (`yolov8n-int8`) | Object detection | [Ultralytics](https://github.com/ultralytics/ultralytics) YOLOv8n | Exported with `yolo export format=openvino int8=True` (INT8, calibrated by Ultralytics on coco8) | **AGPL-3.0** |
| TinyLlama 1.1B Chat (`llm-1b-int4`) | Text generation | [TinyLlama-1.1B-Chat-v1.0](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0) | Exported with `optimum-cli export openvino --weight-format int4 --sym --group-size 128 --ratio 1.0` into a stateful OpenVINO IR with its tokenizer and detokenizer | Apache-2.0 |

### Licenses

Each model keeps its own license. This repo has no license of its own beyond those. The full texts are in [`LICENSES/`](LICENSES/):

- `LICENSES/YOLOv8n-AGPL-3.0.txt`
- `LICENSES/TinyLlama-Apache-2.0.txt`
- `LICENSES/ResNet-50-torchvision-BSD-3-Clause.txt`

**YOLOv8n is AGPL-3.0.** The converted files here are a derivative of Ultralytics' YOLOv8n and are shared under the same license. The source for the model and for the export tool is the [Ultralytics repository](https://github.com/ultralytics/ultralytics), and the exact conversion steps are in the Syntheon repo's `tools/npu-pack/QUANTIZE.md`. If you use or redistribute these files, the AGPL-3.0 terms apply to you.

**TinyLlama is Apache-2.0**, as stated on its model page. Its license text asks you to keep the notice, so it's included.

**ResNet-50.** The code is torchvision's, which is BSD-3-Clause (text included). The weights were trained on ImageNet, and torchvision doesn't attach a separate license to them; ImageNet's own terms are for non-commercial research. Check them if you plan to use the ResNet-50 files for anything beyond running Syntheon's benchmark.

The tools used to convert the models (OpenVINO, NNCF, optimum-intel) aren't part of the files here, and their licenses don't apply to the converted output beyond what's above.

## Mirrors

Anyone can host the same files. A mirror uses the same flat layout: `<mirror>/<tag>/<asset>`. Syntheon has a setting for pointing the download at a mirror.
