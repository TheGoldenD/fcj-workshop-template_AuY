---
title: "System Integration and Testing"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

**On this page:** [Local](#part-5-7-2) · [AWS](#part-5-7-3) · [Results](#part-5-7-4) · [Corrections](#part-5-7-5) · [Tests](#part-5-7-6) · [Timing](#part-5-7-7) · [Accuracy](#part-5-7-8)

## 5.7.1 Set up a reproducible comparison {#part-5-7-1}

Run the same image twice: once in **Local** (L1) and once in **AWS On-demand** (C1), if available. Record the original dimensions, file checksum, application revision and model version. Keep the source file unchanged. If you only have the example screenshots, use them to practice the checks and mark your own tests as pending.

## 5.7.2 Run the Local baseline {#part-5-7-2}

1. In **Local**, choose a JPEG or PNG no larger than 10 MiB and no wider or taller than 4,096 pixels.
2. Check the center crop and select **Phân tích AI** (Analyze). Keep the original mask for comparison.

### Local CPU walkthrough

![Select Local and click “Chọn ảnh trên máy” (Choose an image), or drag the image into the upload area.](../../images/5-Workshop/demo/frame-9.jpg)

*Figure 5.7.1. Select Local and click “Chọn ảnh trên máy” (Choose an image), or drag the image into the upload area.*

![Preview the 1024 × 1024 Mars.jpg input before analysis.](../../images/5-Workshop/demo/frame-6.jpg)

*Figure 5.7.2. Preview the 1024 × 1024 Mars.jpg input before analysis.*

![The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.](../../images/5-Workshop/demo/frame-7.jpg)

*Figure 5.7.3. The button displays “Đang phân tích” (Analyzing) while SegFormer-B0 runs on the CPU.*

Mark two points on the resized image: one inside a uniform area and one on a boundary. Record their coordinates so you can inspect the same pixels in the AWS output.

## 5.7.3 Run one AWS On-demand request {#part-5-7-3}

**Check the quota first.** The daily limit is shared. An accepted upload counts even if the model fails.

1. If you already submitted this image, reuse the job ID. Skip steps 2–3 and open the existing result.
2. Otherwise, select **AWS Cloud · On-demand**, sign in through Cognito and check the preview. If the dashboard is busy, wait for the previous task to stop.
3. Select **Phân tích AI** once. Keep the tab open and record the job ID privately. When the dashboard shows **13/13**, download the ZIP.

### AWS sign-in and job tracking

![In the AWS Cloud session, choose “Đăng nhập AWS Cognito” to sign in.](../../images/5-Workshop/demo/frame-5.jpg)

*Figure 5.7.4. In the AWS Cloud session, choose “Đăng nhập AWS Cognito” to sign in.*

![Cognito sign-in form with account details redacted.](../../images/5-Workshop/demo/cognito.jpg)

*Figure 5.7.5. Cognito sign-in form with account details redacted.*

![After submitting the image, keep the tab open to track progress. The job ID is hidden.](../../images/5-Workshop/demo/aws-job.jpg)

*Figure 5.7.6. After submitting the image, keep the tab open to track progress. The job ID is hidden.*

The dashboard checks progress about every five seconds for up to 840 seconds. If the browser times out, look up the existing job ID and the matching ECS task before trying again. The job may have finished even if the browser missed the last update.

## 5.7.4 Interpret the layers {#part-5-7-4}

| File or layer | Question to answer |
|---|---|
| `input_resized.png` | Do the two runs show the same landmarks and padding? Align them before comparing pixels. |
| `mask_ids.png` | Which class did the model assign? Read integer IDs to count pixels. |
| `mask_color.png` and `overlay.png` | Does the predicted contour follow an actual edge or a shadow? Change opacity to inspect both layers. |
| `confidence.npy` | How much calibrated probability belongs to the leading class? |
| `entropy.npy` and `calibrated_entropy.npy` | Where are class probabilities spread out? Compare the maps before and after temperature scaling. |
| `terrain_concern.npy` | How do configured terrain weights and calibrated uncertainty combine? This illustrative layer cannot certify a safe route. |

Open the original image beside the overlay. At each point from the Local run, adjust opacity and compare the predicted class with the confidence and entropy maps. If the landmarks don’t line up, check cropping and padding first.

### Compare AWS and Local results

![The AWS viewer confirms 13/13 files. Select “Phân đoạn” (Segmentation) to compare the mask with the original.](../../images/5-Workshop/demo/aws-mask.jpg)

*Figure 5.7.7. The AWS viewer confirms 13/13 files. Select “Phân đoạn” (Segmentation) to compare the mask with the original.*

![In AWS, drag the divider on the “Mức lưu ý” (Terrain concern) layer to compare rocky areas with the original.](../../images/5-Workshop/demo/frame-3.jpg)

*Figure 5.7.8. In AWS, drag the divider on the “Mức lưu ý” (Terrain concern) layer to compare rocky areas with the original.*

![In Local, inspect the terrain concern layer, then open “Đánh giá” (Review) to start editing.](../../images/5-Workshop/demo/frame-8.jpg)

*Figure 5.7.9. In Local, inspect the terrain concern layer, then open “Đánh giá” (Review) to start editing.*

A pixel with probabilities `[0.50, 0.50, 0, 0]` has normalized entropy 0.5. A pixel with `[0.50, 0.25, 0.25, 0]` has entropy 0.75. Both have the same leading probability. Inspect which other classes compete before interpreting a bright entropy region.

### Lab · Recompute the review score

From the extracted archive directory, load the raw entropy array. The 256 × 256 frame contains 65,536 values. Rounding 10% up gives 6,554 pixels. The calculation below preserves padding and uses the threshold from the E1 configuration.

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

Compare the score with `uncertainty_top10_mean_entropy` in `result.json`. Small differences can arise from numeric precision. A large difference warrants checking whether you used the calibrated array, a PNG preview or an archive from a different run. Review the original value near the threshold before interpreting a flag change.

## 5.7.5 Record a human correction {#part-5-7-5}

In **Local**, choose a region where the prediction crosses a visible boundary. Select the correct class, edit the region and confirm. Export the original mask, the corrected mask and the edit history separately before reloading.

Keep the original prediction and the revised mask in different folders. Explain one change, for example: “The predicted boundary follows the shadow instead of the rock.” If the boundary is unclear, leave it unchanged and flag it for another reviewer.

**Optional check:** Save the two aligned, single-channel class masks as `mask_ids.png` and `corrected_ids.png`. Set the rectangle below to the bounds of your edit. The check passes only if at least one pixel changed and all changes fall within that rectangle.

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

## 5.7.6 Test cases and evidence {#part-5-7-6}

Use the table as a test plan. **Observed** refers to the archived example, not your own run. Mark a test as passed only after you collect the evidence for your job. Simulate quota and failure cases in a mock environment.

| ID | Input and action | Expected | Actual evidence | Status |
|---|---|---|---|---|
| TC01 | Choose a valid JPEG in Local. | Preview matches the file. | Screenshot shows Mars.jpg at 1024 × 1024. | Observed |
| TC02 | Select a text file. | No inference starts. | No recorded test. | Pending |
| TC03 | Select an image larger than 10 MiB. | Block the upload. | Client limit documented. | Pending |
| TC04 | Submit the E1.73 image once. | Job reaches SUCCEEDED. | Worker success log. | Observed |
| TC05 | Read a job without signing in. | Reject access without data. | No recorded response. | Pending |
| TC06 | Simulate ten admissions and request one more. | 429, no new task. | Policy in source. | Pending |
| TC07 | Edit a bounded region. | Only that region changes. | Pixel comparison needed. | Pending |
| TC08 | Download the AWS results. | ZIP opens with 13 distinct files. | E1.73 archive inventory. | Observed |
| TC09 | Match task ARN after completion. | ECS `STOPPED`, slot `FINISHED`. | Idle cluster alone is insufficient. | Verify |
| TC10 | Compare the archived checksums. | All 13 match. | E1.73 recorded 13/13. | Observed |

Expect four image files, four NumPy arrays, four preview images and one JSON file. Keep manual corrections and the separate S3 manifest outside this set.

### Verify the E1.73 On-demand archive

The workshop records one successful E1.73 job in Sydney on 30 December 2026. Its 13 result files matched the digests in `completed.json`. Use the reference list only for that archive. For a new run, compare the files with the manifest from **your own job**.

If you have the original ZIP, save the code as `verify.py` beside it and run `python3 verify.py`. The script reads the archive without extracting it. It checks the file names and reports the first checksum mismatch.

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

## 5.7.7 Compare startup, runtime and user wait {#part-5-7-7}

Use one job ID and one time zone. The table shows **E1.72** task timings from an earlier run. Compare the intervals within that run. The E1.73 worker logs in 5.6 cover only a portion of a different task.

| Interval | Calculation | Interpretation |
|---|---|---|
| ECS startup | `startedAt − createdAt` | E1.72 measured 41.267 s before RUNNING. |
| Task runtime | `stoppedAt − startedAt` | E1.72 measured 31.679 s including shutdown. |
| Task lifetime | `stoppedAt − createdAt` | E1.72 measured 72.946 s in total. |
| User wait | Verified result time minus click time. | Includes upload, admission, polling and retrieval. |

To compare Local and AWS, measure from the same click to the same verified result. Use the same input and model version. Record the first run separately so that startup time does not distort comparisons with later runs.

### Compare model time with the reviewer’s wait

Inspect the fields `model_load_seconds` and `single_warm_forward_and_postprocess_seconds` in the result metadata when available. The former describes initialization. In `predict.py` the latter starts before image preparation and ends after the prediction maps are computed. It excludes the browser's upload and the final archive download. Label these intervals explicitly when preparing a performance table.

If the model interval is similar on two runs but the user waits longer on one, inspect the timeline from submission to task start. Then compare the gap between worker success and the next successful browser poll. These two checks distinguish startup delay from delayed observation of a result that already exists.

## 5.7.8 Interpret the model’s evaluation results {#part-5-7-8}

To check one class, count correctly labeled pixels (TP), pixels added by mistake (FP) and missed pixels (FN). With 80 correct, 10 extra and 20 missed, **IoU = 80 / (80 + 10 + 20) ≈ 0.727**. Average the valid class scores to obtain mean IoU (mIoU). Only compare against independently reviewed labels.

The E1 model card reports a mean IoU of **0.831145** on validation and **0.769658** on the earlier `test_min3` set. The team used the validation set to select the model. Neither score measures the effect of your edits. To assess those, compare the original and corrected masks against the same independent labels.

**What to submit:** Include the image version, archive check, task state and one annotated boundary. Explain whether the review flag helped you find the issue. A verified archive shows that you received the intended files. It does not tell you whether every label is correct.

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)
