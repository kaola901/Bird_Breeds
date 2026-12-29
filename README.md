# Bird_Breeds

Bird_Breeds is a seven-class bird detection dataset. The class IDs match Bird_Monitors. Images are close-range bird photographs. Each image is 640×640.

The dataset is a seven-class subset of the public Roboflow dataset Bird Breeds -copy 2 by kongcv2024, released under the MIT License:

https://universe.roboflow.com/kongcv2024/bird-breeds-copy-2

## Classes

| ID | Name |
|----|------|
| 0 | egret |
| 1 | coot |
| 2 | spot_billed_duck |
| 3 | magpie |
| 4 | oriental_turtle_dove |
| 5 | spotted_dove |
| 6 | black_crowned_night_heron |

## Splits

| Split | Images | Boxes |
|-------|--------|-------|
| Train | 1815 | 2463 |
| Val | 174 | 221 |
| Test | 85 | 105 |
| Total | 2074 | 2789 |

| Class | Train | Val | Test | Total |
|-------|------:|----:|-----:|------:|
| egret | 363 | 25 | 11 | 399 |
| coot | 474 | 42 | 18 | 534 |
| spot_billed_duck | 393 | 40 | 16 | 449 |
| magpie | 282 | 24 | 13 | 319 |
| oriental_turtle_dove | 339 | 30 | 17 | 386 |
| spotted_dove | 318 | 31 | 16 | 365 |
| black_crowned_night_heron | 294 | 29 | 14 | 337 |

## Directory layout

```text
Bird_Breeds/
  data.yaml
  classes.txt
  images/train
  images/val
  images/test
  labels/train
  labels/val
  labels/test
```

Each label file is a YOLO txt file with the same stem as the corresponding image. Each line is:

```text
class_id x_center y_center width height
```

All coordinates are normalised to `[0, 1]`.

`classes.txt` lists the class names in ID order.

## data.yaml

```yaml
path: .
train: images/train
val: images/val
test: images/test
nc: 7
names:
  0: egret
  1: coot
  2: spot_billed_duck
  3: magpie
  4: oriental_turtle_dove
  5: spotted_dove
  6: black_crowned_night_heron
```

## Download

Download `Bird_Breeds.zip` from the Releases page:

https://github.com/kaola901/Bird_Breeds/releases
