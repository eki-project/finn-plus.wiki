# 📦 finn.util.imagenet

---

<a id="finn.util.imagenet.get_val_images"></a>

#### get\_val\_images

```python
def get_val_images(n_images=100, interleave_classes=False)
```

Returns generator over (path_to_jpeg, imagenet_class_id) for the first n_images
in the ILSVRC2012 validation dataset. The IMAGENET_VAL_PATH environment variable
must point to the validation dataset folder, containing 1000 folders (one for
each ImageNet-1K class), in turn each containing 50 test images.

interleave_classes controls the ordering of the picked images. If False
(default), consecutive images will have the same class until that class has
no more images. Otherwise, consecutive images will be from classes 0, 1, 2...
and back to class 0 after the first 1000 images.

For more information on how to prepare the ILSVRC2012 validation dataset,
please see:
https://github.com/Xilinx/brevitas/blob/dev/brevitas_examples/imagenet_classification/README.md

<a id="finn.util.imagenet.load_resize_crop"></a>

#### load\_resize\_crop

```python
def load_resize_crop(img_path, layout=NCHW, dtype=np.float32)
```

Load, resize and center crop given image for standard ImageNet preprocessing,
return a numpy array.

<a id="finn.util.imagenet.measure_topk"></a>

#### measure\_topk

```python
def measure_topk(n_images, fxn_pre, fxn_exec, fxn_post, verbose=True, k=5)
```

Do top-k accuracy measurement on ILSVRC2012 with given functions.

<a id="finn.util.platforms"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*