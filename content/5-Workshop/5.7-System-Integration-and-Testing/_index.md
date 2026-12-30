---
title: "Integration tests and result review"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

The archived E1.73 job in Sydney produced a ZIP containing all 13 expected files. Their checksums matched the completion manifest. This establishes that the recorded result arrived intact. The accuracy of the terrain boundaries and the release of the execution slot require different evidence.

[Local](#part-5-7-1) · [AWS On-demand](#part-5-7-2) · [Corrections](#part-5-7-3) · [Archive](#part-5-7-4) · [Timing](#part-5-7-5)

## 5.7.1 Local image processing {#part-5-7-1}

The Local client accepts JPEG and PNG images up to 10 MiB, with neither dimension exceeding 4,096 pixels. The example shows the center crop before CPU inference. An equal file name would not establish that the AWS worker processed an identical crop.

![Figure 5.7.1. The Local dashboard accepts an image from the workstation.](../../images/5-Workshop/demo/frame-9.jpg)

*Figure 5.7.1. The Local dashboard accepts an image from the workstation.*

![Figure 5.7.2. The preview identifies the input as Mars.jpg, 1024 × 1024 pixels.](../../images/5-Workshop/demo/frame-6.jpg)

*Figure 5.7.2. The preview identifies the input as Mars.jpg, 1024 × 1024 pixels.*

![The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.](../../images/5-Workshop/demo/frame-7.jpg)

*Figure 5.7.3. The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.*

A matched comparison of Local (L1) and AWS (C1) depends on identical source bytes, crop, model weights and application revision. A point inside a uniform region and a point on a rock boundary serve different purposes: the first reveals a broad class mismatch, while the second reveals a small shift in alignment. The available screenshots do not document a matched pair.

## 5.7.2 AWS On-demand submission {#part-5-7-2}

The E1.73 record covers one accepted image. Cognito authenticated the reviewer, the browser uploaded the file to S3 and the API admitted the job. The shared quota counted that admission regardless of the eventual result.

![Figure 5.7.4. The cloud dashboard uses Amazon Cognito for sign-in.](../../images/5-Workshop/demo/frame-5.jpg)

*Figure 5.7.4. The cloud dashboard uses Amazon Cognito for sign-in.*

![Figure 5.7.5. The Cognito sign-in screen with account details hidden.](../../images/5-Workshop/demo/cognito.jpg)

*Figure 5.7.5. The Cognito sign-in screen with account details hidden.*

![Figure 5.7.6. The dashboard tracks the submitted image by job ID, hidden here for privacy.](../../images/5-Workshop/demo/aws-job.jpg)

*Figure 5.7.6. The dashboard tracks the submitted image by job ID, hidden here for privacy.*

The browser polls approximately every five seconds for up to 840 seconds. When this period ends, the browser stops polling, but the server may already have a result for the same job. A browser timeout alone does not establish a worker failure.

## 5.7.3 Prediction quality and manual corrections {#part-5-7-3}

A rock and its shadow illustrate the difference between class confidence and a correct boundary. The overlay places the predicted contour against the photograph. The underlying arrays describe how much probability the model assigned to competing classes at each pixel.

| File or layer | Contribution to the review |
|---|---|
| `input_resized.png` | Reference frame for landmarks and padding. |
| `mask_ids.png` | Integer terrain labels used for pixel counts. |
| `mask_color.png` and `overlay.png` | Predicted boundaries in relation to the original scene. |
| `confidence.npy` | Calibrated probability of the leading class. |
| `entropy.npy` and `calibrated_entropy.npy` | Uncertainty before and after temperature scaling. |
| `terrain_concern.npy` | Terrain weights combined with calibrated uncertainty. This score does not certify a safe route. |

![Figure 5.7.7. The AWS viewer reports 13 of 13 files and displays the segmentation overlay.](../../images/5-Workshop/demo/aws-mask.jpg)

*Figure 5.7.7. The AWS viewer reports 13 of 13 files and displays the segmentation overlay.*

![Figure 5.7.8. The divider separates the original image from the AWS terrain concern layer.](../../images/5-Workshop/demo/frame-3.jpg)

*Figure 5.7.8. The divider separates the original image from the AWS terrain concern layer.*

![Figure 5.7.9. Local mode includes the terrain concern layer and a separate review panel for corrections.](../../images/5-Workshop/demo/frame-8.jpg)

*Figure 5.7.9. Local mode includes the terrain concern layer and a separate review panel for corrections.*

**Uncertainty.** Two pixels can share the same leading probability but differ in entropy. For example, `[0.50, 0.50, 0, 0]` gives normalized entropy of 0.50, while `[0.50, 0.25, 0.25, 0]` gives 0.75. The second pixel has three plausible classes rather than two.

E1 averages the highest 10% of raw entropy values, including the padded area. Rounding up gives 6,554 of 65,536 pixels. The calculation below corresponds to `uncertainty_top10_mean_entropy` in `result.json`. A score at or above the configured threshold flags an image for review. It does not measure the percentage of incorrect pixels.

```python
import math
import numpy as np

h = np.load("entropy.npy", allow_pickle=False)
assert h.shape == (256, 256) and np.isfinite(h).all()
assert h.min() >= 0 and h.max() <= 1
k = math.ceil(0.1 * h.size)
score = np.sort(h.ravel())[-k:].mean(dtype=np.float64)
print(k, score, score >= 0.5229944672944172)
```

**Manual corrections.** Local supports separate exports of the original prediction, revised mask and edit history. A reviewer might move a boundary from the edge of a shadow to the edge of a rock. The example below compares `mask_ids.png` with `corrected_ids.png` and tests whether changes stayed inside a rectangle. It cannot tell whether the new labels are correct. The archive contains no paired masks documenting a completed edit.

```python
from PIL import Image
import numpy as np

before = np.asarray(Image.open("mask_ids.png"))
after = np.asarray(Image.open("corrected_ids.png"))
assert before.ndim == 2 and before.shape == after.shape
x0, y0, x1, y1 = 40, 60, 80, 90
assert 0 <= x0 < x1 <= before.shape[1]
assert 0 <= y0 < y1 <= before.shape[0]
changed = before != after
outside = changed.copy()
outside[y0:y1, x0:x1] = False
assert changed.any() and not outside.any()
print(int(changed.sum()))
```

**Model evaluation.** Intersection over Union (IoU) measures the overlap between a predicted class and an independently labeled region. For example, 80 correct, 10 extra and 20 missed pixels give an IoU of 80 / 110 ≈ 0.727. The E1 model card reports mean IoU of **0.831145** on the validation set used for model selection and **0.769658** on the earlier `test_min3` set. These figures describe the model datasets, not this photograph or the effect of manual edits.

## 5.7.4 Test coverage and archive integrity {#part-5-7-4}

The records support four of the ten cases. Five lack an execution record. The remaining case concerns the final ECS task and slot state, which the cluster summary alone cannot confirm.

| ID | Scenario | Expected behavior | Available evidence | Status |
|---|---|---|---|---|
| TC01 | Valid local JPEG | Matching preview | Mars.jpg, 1024 × 1024 | Observed |
| TC02 | Text file | No inference | No test record | Pending |
| TC03 | Image over 10 MiB | Upload blocked | Client limit only | Pending |
| TC04 | Single E1.73 submission | `SUCCEEDED` | Worker success log | Observed |
| TC05 | Unauthenticated read | No job data returned | No recorded response | Pending |
| TC06 | Eleventh admission | HTTP 429, no task | Policy in source only | Pending |
| TC07 | Bounded edit | No changes outside the edit | No paired masks | Pending |
| TC08 | Result archive | 13 distinct files | ZIP inventory | Observed |
| TC09 | Task shutdown | `STOPPED` and `FINISHED` | Matching task and slot records missing | Unconfirmed |
| TC10 | Archive checksums | All files match | E1.73: 13/13 | Observed |

The Sydney run on **30 December 2026** produced four image files, four NumPy arrays, four preview images and one JSON file. All 13 checksums matched `completed.json`. The manifest itself stayed in S3, outside the downloaded set.

The verification code below reads the saved ZIP directly and rejects missing, unexpected or duplicate names before comparing SHA-256 digests. The embedded hashes apply only to this archive. Each new prediction produces its own manifest.

```python
from hashlib import sha256
from zipfile import ZipFile

expected = dict(line.split() for line in """
calibrated_entropy.npy 5f295cd1cc6da37f2af90d6e3573174773ce4fbe591e11a2f20d14204cc7427a
calibrated_entropy_preview.png e90c712e666444c641315063c8cb776a6f78f5982cb8d6af3b19c57ba6228532
confidence.npy 06a2fb0d2b9fa502e6604fe939ba75244f98cff0e0a6bf0f93d8d73186eead46
confidence_preview.png 9369049bf27167d22368d15809c9832a8473d8a66c0b0eaf981b3a35110693c3
entropy.npy bc938dfe8d81e8c9b3c1ebafb3630199083fea7738b94dcabe44c48f8c500eea
entropy_preview.png 4e99dce0efc6250d18841292d661ecb47e02858e784f33ba7e024104bda75583
input_resized.png ba91a6e63f47be2761689b5434f4abb1b5828d8bdb040392eef88fd3434c8166
mask_color.png 2cdd5bc6ef1c4a0c531f6bc59656395d83f4ab5c21f98c89b53b84d50a472669
mask_ids.png 79552072763fa0ebe1ad354c7c6359bcf9ced542bd735a61dfe0db4b276e1511
overlay.png 2c6396b1dd3a277ff9dad3475fe8bc1b209f0862efe5baa3eb6ef89afa521787
result.json fd09a391e4457397f8142f72b0f02a49e3159a93ff7da39c98f44f027d891ea6
terrain_concern.npy 5f8fff858b08c3b2661945845da3b50b3f5e3bec058f653773852a1c040e2127
terrain_concern_preview.png 6e7bf0a59017732b2a7bcf164459a4470e9e24474752960aee50ecd33921737f
""".strip().splitlines())

with ZipFile("E1.73-results.zip") as archive:
    names = archive.namelist()
    if len(names) != len(expected) or set(names) != set(expected):
        raise SystemExit("Unexpected or duplicate file names")
    for name, digest in expected.items():
        if sha256(archive.read(name)).hexdigest() != digest:
            raise SystemExit(f"Checksum mismatch: {name}")
print("Verified all 13 files")
```

## 5.7.5 Task duration and reviewer wait time {#part-5-7-5}

The earlier **E1.72** task spent more time starting than running. The ECS timestamps below describe one task. The [E1.73 worker interval](../5.6-configure-cloudwatch/#part-5-6-3) comes from a different run, so adding the two measurements would give a misleading total.

| Interval | Calculation | Interpretation |
|---|---|---|
| ECS startup | `startedAt − createdAt` | E1.72 measured 41.267 s before RUNNING. |
| Task runtime | `stoppedAt − startedAt` | E1.72 measured 31.679 s including shutdown. |
| Task lifetime | `stoppedAt − createdAt` | E1.72 measured 72.946 s in total. |
| User wait | Verified result time minus click time. | Includes upload, admission, polling and retrieval. |

The metadata separates model loading (`model_load_seconds`) from preparation, prediction and postprocessing (`single_warm_forward_and_postprocess_seconds`). Neither field covers upload, task provisioning, polling or download. The recorded timestamps do not establish the total browser wait or a speed advantage over Local.

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)
