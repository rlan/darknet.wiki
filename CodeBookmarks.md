## Weights

* Weight checkpoint saving error message: [parser.c](https://github.com/pjreddie/darknet/blob/80d9bec20f0a44ab07616215c6eadb2d633492fe/src/parser.c#L895)

## Data augmentation

* Exposure, saturation, hue: [random_distort_image(sized, hue, saturation, exposure);](https://github.com/pjreddie/darknet/blob/80d9bec20f0a44ab07616215c6eadb2d633492fe/src/data.c#L982)
* Random flops: [int flip = rand()%2;](https://github.com/pjreddie/darknet/blob/80d9bec20f0a44ab07616215c6eadb2d633492fe/src/data.c#L984)

## CNN

* Network type: [args.type = DETECTION_DATA](https://github.com/pjreddie/darknet/blob/80d9bec20f0a44ab07616215c6eadb2d633492fe/examples/detector.c#L53)
* Jitter: [float dw = jitter * orig.w;](https://github.com/pjreddie/darknet/blob/80d9bec20f0a44ab07616215c6eadb2d633492fe/src/data.c#L961)

## Backprob

* Stop backprob: [if(l.stopbackward) break;](https://github.com/pjreddie/darknet/blob/80d9bec20f0a44ab07616215c6eadb2d633492fe/src/network.c#L272)