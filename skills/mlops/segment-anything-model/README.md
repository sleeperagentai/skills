# segment-anything-model

A guide to Meta's Segment Anything Model (SAM) for zero-shot image segmentation: cut out an object from a point or box prompt, or generate masks for everything in an image, with no task-specific training. Reach for it when you need masks for annotation, dataset building or a segmentation step in a vision pipeline.

## Example prompts

- "Segment every object in `desk.jpg` automatically with the ViT-B checkpoint and save an overlay image with each mask in a different colour."
- "Cut out the dog in `photo.jpg`. It is around pixel (500, 375). Save it as a transparent PNG."
- "I have 2,000 product photos with bounding boxes in `boxes.json`. Turn the boxes into masks and export them in COCO RLE format."

## Example output

![Left: a desk scene with a plate of fruit, a mug, a notebook and a pencil. Right: the same scene with 14 coloured SAM masks and their bounding boxes](readme-media/desk-masks.png)

Output of the first prompt above, captured from a real run of the skill (SAM ViT-B on CPU, `SamAutomaticMaskGenerator`). The input is a synthetic test image drawn for this example. The script also printed the masks, largest first:

```
Found 14 masks in 27.9s on cpu
 0 area= 433677 bbox=[0, 2, 959, 635] iou=1.031 stability=0.977
 1 area=  90419 bbox=[90, 151, 339, 338] iou=0.998 stability=0.989
 2 area=  57247 bbox=[125, 185, 270, 270] iou=0.982 stability=0.983
 3 area=  39831 bbox=[640, 380, 220, 180] iou=1.004 stability=0.990
 4 area=  33381 bbox=[560, 80, 250, 200] iou=0.995 stability=0.985
 ...
```

The core of the script:

```python
from segment_anything import sam_model_registry, SamAutomaticMaskGenerator

sam = sam_model_registry["vit_b"](checkpoint="sam_vit_b_01ec64.pth")
mask_generator = SamAutomaticMaskGenerator(
    model=sam, points_per_side=32, pred_iou_thresh=0.88,
    stability_score_thresh=0.95, min_mask_region_area=100)
masks = mask_generator.generate(image)   # dicts: segmentation, bbox, area, predicted_iou, ...
```
