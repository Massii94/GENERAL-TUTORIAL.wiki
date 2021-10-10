permutation to the indices

```
The (2,1,0) in transpose means the permutation to the indices:
image = image.permute(2,1,0).cpu().numpy()

For the CNN, it probably want turn a tensor of shape:
[width, height, channels]
into:
[channels, height, width]
```

Check pytorch version

```
python3
>>>import torch
>>>torch.__version__
```