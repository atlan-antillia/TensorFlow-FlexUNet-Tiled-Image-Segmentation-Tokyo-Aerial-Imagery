<h2>TensorFlow-FlexUNet-Tiled-Image-Segmentation-Tokyo-Aerial-Imagery (2026/12/29)</h2>
Toshiyuki Arai<br>
Software Laboratory antillia.com<br><br>
This is the first experiment of Image Segmentation for <b>Tokyo-Aerial-Imagery</b> based on our 
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet</a> 
(TensorFlow Flexible UNet Image Segmentation Model for Multiclass), 
and a 512x512-pixels PNG 
<a href="https://drive.google.com/file/d/1vdv6W2qOFxizg1uASKFv80stwzxBN7Sj/view?usp=sharing">
<b>Tiled-Tokyo-Aerial-Imagery-ImageMask-Dataset.zip</b></a>, 
which was derived by us from the Github repository<br><br>
<a href="https://github.com/Tusaifei/Tokyo_dataset">
<b>Tokyo Dataset</b></a> by Tusaifei.
<br><br>
<b>Divide-and-Conquer Strategy</b><br>
Since the images and ground truths  in 
<a href="https://github.com/Tusaifei/Tokyo_dataset">
<b>Tokyo Dataset</b></a> are slightly large (1024x1024 pixels),
we adopted the following <b>Divide-and-Conquer Strategy</b> for building our segmentation model.
<br><br>
<b>1. Generate Tiled Image and Mask Dataset</b><br>
We generated an augmented PNG image and mask dataset of 1024x124 pixels from TIF <b>images</b> 
and <b>GroundTruth</b> files of the original <b>Tokyo dataset</b> by using 
<a href = "#class_color_mapping_table"><b>class color mapping table</b></a>
, and then generated a 512x512-pixels tiledly-split ImageMask dataset from the augmented one 
 by using a Python script <a href="./generator/TiledImageMaskDatasetGenerator.py">TiledImageMaskDatasetGenerator.py</a>.
<br><br>
<b>2. Train FlexUNet Model by Tiled ImageMask Dataset</b><br>
We trained and validated the TensorFlowFlexUNet model by using the Tiled-Tokyo-Aerial-Imagery-ImageMask-Dataset.
<br>
<br>
<b>3. Apply Tiled Image Segmentation Method</b><br>
We applied our Tiled-Image Segmentation inference (prediction) method to segment Tokyo-Aerial-Imagery
 for a mini_test images of 1024x1024 pixels.<br><br>
<hr>
<b>Actual Tiled Image Segmentation for Tokyo Aerial Imagery of 1024x1024 pixels </b><br>
As shown below, the masks predicted by this segmentation model's inference method are somewhat similar to the ground truth 
masks, 
although they differ in fine details.
<br><br>
<a href = "#class_color_mapping_table"><b>class color mapping table</b></a>
<br><br>
<table >
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: tiled_inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10003.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10003.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10003.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10004.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10004.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10004.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10005.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10005.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10005.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<a id = "class_color_mapping_table"><b>class color mapping table</b></a><br><br>
<table border=1 style='border-collapse:collapse;' cellpadding='5'>
<tr><th>Indexed Color</th><th>Color</th><th>RGB</th><th>Class</th></tr>
<tr><td>0</td><td with='80' height='auto'><img src='./color_class_mapping/Background.png' widith='40' height='25'></td><td>(0, 0, 0)</td><td>Background</td></tr>
<tr><td>1</td><td with='80' height='auto'><img src='./color_class_mapping/Tree.png' widith='40' height='25'></td><td>(0, 210, 0)</td><td>Tree</td></tr>
<tr><td>2</td><td with='80' height='auto'><img src='./color_class_mapping/Low vegetation.png' widith='40' height='25'></td><td>(210, 210, 0)</td><td>Low vegetation</td></tr>
<tr><td>3</td><td with='80' height='auto'><img src='./color_class_mapping/Building.png' widith='40' height='25'></td><td>(210, 20, 20)</td><td>Building</td></tr>
<tr><td>4</td><td with='80' height='auto'><img src='./color_class_mapping/Road.png' widith='40' height='25'></td><td>(20, 20, 210)</td><td>Road</td></tr>
</table>
<br>
<h3>1  Dataset Citation</h3>
The dataset used here was derived from the Github repository<br><br>
<a href="https://github.com/Tusaifei/Tokyo_dataset">
<b>Tokyo Dataset</b></a> by Tusaifei.
<br><br>
The following explanation  was taken from the website above.
<br><br>
<b>About Dataset</b><br>
The Tokyo dataset includes 0.5-m resolution images, two kinds of 10-m resolution LCPs, 
and two kinds of 30-m resolution LCPs to construct the training data pairs with different combinations.
<ul>
<li>
<b>The HR aerial images(0.5 m/pixel)</b> with red (R), green (G), blue (B) bands, were collected from the 
<a href="https://open-earth-map.org/">
OpenEarthMap</a> dataset where the image sources are from the <a href="https://www.gsi.go.jp/ENGLISH/">
Geospatial Information Authority of Japan</a>.
</li>
<li>
<b>The LR labels</b> with 10-m resolution were collected from (1) The ESA GLC10 provided by the 
<a href="https://www.esa.int/">
European Space Agency (ESA)</a>, and (2) The ESRI global LCPs, abbreviated as ESRI GLC10, provided by the ESRI Inc. and IO Inc. The 30-m resolution labels were collected from (1) The global LCPs GLC FCS30 provided by the Chinese Academy of Sciences, and (2) The Globeland30 provided by the National Geomatics Center of China.
</li>
<li>
<b>The HR (0.5 m) ground truths</b>  were obtained from the OpenEarthMap dataset and contained eight land-cover types.
</li>
</ul>
<b>License</b><br>
Unknown
<br><br>
<h3>
2. Tiled-Tokyo-Aerial-Imagery ImageMask Dataset
</h3>
 If you would like to train this Tokyo-Aerial-Imagery Segmentation model,
please down load our dataset <a href="https://drive.google.com/file/d/1vdv6W2qOFxizg1uASKFv80stwzxBN7Sj/view?usp=sharing">
<b>Tiled-Tokyo-Aerial-Imagery-ImageMask-Dataset.zip</b> </a>.
Expand the downloaded, and put it under <b>./dataset/</b> to be:
<pre>
./dataset
└─Tiled-Tokyo-Aerial-Imagery
    ├─test
    │   ├─images
    │   └─masks
    ├─train
    │   ├─images
    │   └─masks
    └─valid
        ├─images
        └─masks
</pre>
<br>
<b>Tiled-Tokyo-Aerial-Imagery Statistics</b><br>
<img src ="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/Tiled-Tokyo-Aerial-Imagery_Statistics.png" width="512" height="auto"><br>
<br>
As shown above, the number of images of train and valid datasets is not enough to use for a training set of our segmentation model.
<br><br>
<b>Train_images_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_masks_sample</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/train_masks_sample.png" width="1024" height="auto">
<br>
<h3>
3. Train TensorflowFlexUNet Model
</h3>
 We trained Tiled-Tokyo-Aerial-Imagery TensorFlowFlexUNet Model by using the 
<a href="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to ./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
, which simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>
<b>Model parameters</b><br>
Defined a small <b>base_filters=16</b> and a large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
image_width    = 512
image_height   = 512
image_channels = 3
input_normalize = True
normalization  = False
num_classes    = 3
base_filters   = 16
base_kernels  = (11,11)
num_layers    = 8
dropout_rate   = 0.03
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.0001
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and "dice_coef_multiclass".<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b >Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB color map</b><br>
RGB color map dict for Tiled-Tokyo-Aerial-Imagery  1+2 classes.<br>
<a href="#color-class-mapping-table">class color mapping table</a>
<pre>
[mask]
mask_file_format = ".png"
;Tiled-Tokyo-Aerial-Imagery 1+2
;      Background:black, Building:blue , Road: white           
rgb_map = {(0,0,0):0, (0, 0, 255):1, (255, 255, 255):2 }
</pre>
<b>Epoch change inference callbacks</b><br>
Enabled epoch_change_infer callback.<br>
<pre>
[train]
epoch_change_infer          = False
epoch_change_infer_dir      =  "./epoch_change_infer"
epoch_change_tiled_infer    = True
epoch_change_tiled_infer_dir= "./epoch_change_tiled_infer"
</pre>
By using this epoch_change_tiled_infer callback, on every epoch_change, the tiled inference procedure can be called
 for 6 images in <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> <br> 
<b>Epoch_change_inference output at starting (1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (30,31,32)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at ending (61,62,63)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>

<br>
In this experiment, the training process was stopped at epoch 63 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/train_console_output_at_epoch63.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4. Evaluation
</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery</b> folder, 
and run the following bat file to evaluate TensorflowFlexUNet model for Tiled-Tokyo-Aerial-Imagery.<br>
<pre>
>./2.evaluate.bat
</pre>
This bat file simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetEvaluator.py  ./train_eval_infer.config
</pre>
Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/evaluate_console_output_at_epoch63.png" width="1024" height="auto">
<br><br>Image-Segmentation-Tiled-Tokyo-Aerial-Imagery

<a href="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to the tiledly split <b>Tiled-Tokyo-Aerial-Imagery/test</b> was not low, 
and dice_coef_multiclass  was not high as shown below.
<br>
<pre>
categorical_crossentropy,0.7164
dice_coef_multiclass,0.6513
</pre>
<br>
<h3>5. Inference</h3>
Please move to a <b>./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery</b> folder, and run the following bat file to infer segmentation regions for images by the Trained-TensorflowFlexUNet model for Tiled-Tokyo-Aerial-Imagery.<br>
<pre>
>./4.tiled_infer.bat
</pre>
This simply runs the following command.
<pre>
>python ../../../src/TensorFlowFlexUNetTiledInferencer.py ./train_eval_infer.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/mini_test_masks.png" width="1024" height="auto"><br>
<hr>
<b>Tiled Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/asset/mini_test_output_tiled.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Tokyo Aerial Imagery of 1024x1024 pixels</b><br>
As shown below, the masks predicted by this segmentation model's inference method are somewhat similar to the ground truth 
masks, 
although they differ in fine details.
<br>
<br>
<a href = "#class_color_mapping_table"><b>class color mapping table</b></a><br><br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: tiled_inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10007.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10007.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10007.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10008.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10008.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10008.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10009.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10009.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10009.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10010.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10010.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10011.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10011.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10011.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/images/10012.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test/masks/10012.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Tiled-Tokyo-Aerial-Imagery/mini_test_output_tiled/10012.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>
<b>1. Satellite Imagery Aerial-Imagery Segmentation</b><br>
Nithish<br>
<a href="https://medium.com/@nithishmailme/satellite-imagery-road-segmentation-ad2964dc3812">
https://medium.com/@nithishmailme/satellite-imagery-road-segmentation-ad2964dc3812
</a>
<br>
<br>
<b>2. Deep Learning-based Aerial-Imagery Segmentation Using Aerial Images: A Comparative Study</b><br>
Kamal KC, Alaka Acharya, Kushal Devkota, Kalyan Singh Karki, and Surendra Shrestha<br>
<a href="https://www.researchgate.net/publication/382973365_Deep_Learning-based_Aerial-Imagery_Segmentation_Using_Aerial_Images_A_Comparative_Study">
https://www.researchgate.net/publication/382973365_Deep_Learning-based_Aerial-Imagery_Segmentation_Using_Aerial_Images_A_Comparative_Study</a>
<br>
<br>
<b>3. A Comparative Study of Deep Learning Methods for Automated Aerial-Imagery Network<br>
Extraction from High-Spatial-ResolutionRemotely Sensed Imagery</b><br>
Haochen Zhou, Hongjie He, Linlin Xu, Lingfei Ma, Dedong Zhang, Nan Chen, Michael A. Chapman, and Jonathan Li<br>
<a href="https://uwaterloo.ca/geospatial-intelligence/sites/default/files/uploads/documents/march2025_zhou_10.14358_pers_24-00100r2.pdf">
https://uwaterloo.ca/geospatial-intelligence/sites/default/files/uploads/documents/march2025_zhou_10.14358_pers_24-00100r2.pdf
</a>
<br>
<br>
<b>4. Machine Learning for Aerial Image Labeling</b><br>
Volodymyr Mnih<br>
<a href="https://www.cs.toronto.edu/~vmnih/docs/Mnih_Volodymyr_PhD_Thesis.pdf">
https://www.cs.toronto.edu/~vmnih/docs/Mnih_Volodymyr_PhD_Thesis.pdf
</a>
<br>
<br>
<b>5.City-Scale Road Extraction from Satellite Imagery v2:
Road Speeds and Travel Times</b><br>
Adam Van Etten<br>
<a href="https://openaccess.thecvf.com/content_WACV_2020/papers/Van_Etten_City-Scale_Road_Extraction_from_Satellite_Imagery_v2_Road_Speeds_and_WACV_2020_paper.pdf">
https://openaccess.thecvf.com/content_WACV_2020/papers/Van_Etten_City-Scale_Road_Extraction_from_Satellite_Imagery_v2_Road_Speeds_and_WACV_2020_paper.pdf
</a>
<br>
<br>
<b>6. TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Shanghai-Road</b><br>
Toshiyuki Arai <br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Shanghai-Road">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Image-Segmentation-Aerial-Imagery-Shanghai-Road
</a>
<br>
<br>
<b>7. TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery-Massachusetts-Road</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery-Massachusetts-Road">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery-Massachusetts-Road
</a>
<br>
<br>
<b>8. TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery-Vegas-City-Road</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery-Vegas-City-Road">
https://github.com/atlan-antillia/TensorFlow-FlexUNet-Tiled-Image-Segmentation-Aerial-Imagery-Vegas-City-Road
</a>
<br><br>
<b>9. TensorFlow-FlexUNet-Image-Segmentation-Model</b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
<br>