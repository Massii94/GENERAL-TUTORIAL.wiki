1- yoluv5 hyperparemeters evolution
```
append "--evolve" to training command:
"python train.py --img 640 --batch 1 --epochs 3 --data ../CustomDataset/CustomDataset.yaml --weights yolov5s.pt  --cache --evolve"

Notice #1:
yolov5 uses genetic algorithm for optimization and the default value of generation is 300, however you can change it by "--evolve 1000" for example. BTW, 300 generation is suitable for this propose.

Notice #2:
yolov5 uses /data/hyp.scratch.yaml file by default to initialize hyperparemeters.
when you run the above command, new hyperparemeters file will be saved in /runs/evolve/hyp.evolve.yaml.

Notoce #3:
if you get the error "Namespace(adam=False, batch_size=16, bucket='', cache_images=True, cfg='./models/yolov5s.yaml', data='./data/coco128.yaml', device='', epochs=3, evolve=True, global_rank=-1, hyp='data/hyp.scratch.yaml', image_weights=False, img_size=[640, 640], local_rank=-1, logdir='runs/', multi_scale=False, name='', noautoanchor=False, nosave=False, notest=False, rect=False, resume=False, single_cls=False, sync_bn=False, total_batch_size=16, weights='', workers=8, world_size=1)
Traceback (most recent call last):
File "train.py", line 525, in
hyp[k] = max(hyp[k], v[1]) # lower limit
KeyError: 'anchors'", you can try two ways:
WAY1: comment line 501 in train.py (anchors)
WAY2: autoanchor will create new anchors if a value is found for hyp['anchors'], overriding any anchor information you specify in your model.yaml. i.e. you can set anchors: 5 to force autoanchor to create 5 new anchors per output layer, replacing the existing anchors. Hyperparameter evolution will evolve you an optimal number of anchors using this parameter.

Notice #4:
when the optimization finished, start training by new hyperparemeters file:
"python train.py --img 640 --batch 1 --epochs 3 --data ../CustomDataset/CustomDataset.yaml --weights yolov5s.pt --hyp /runs/evolve/hyp.evolve.yaml --cache"

usefull links:
https://github.com/ultralytics/yolov5/issues/607
https://bleepcoder.com/yolov5/694218624/coco-finetuning-evolution