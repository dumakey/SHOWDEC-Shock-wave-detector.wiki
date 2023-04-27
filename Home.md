SHOWDEC (SHOck Wave DEteCtor) is a deep learning-based tool to developed to detect the presence of a shock wave over Mach contours, fed via RGB images. These images are obtained using CFD and postprocessing tools. Thus SHOWDEC is a discriminator to detect whether there's a shock wave (1) or not (0) over an airfoil.

# Architecture & structure
The architecture is based on the usage of CNN, particularly taking advantage of the LeNet architecture. With the aim of developing a robust tool, the structure of the code is Python class-based. Furthermore, a setup template is used to configure all the parameters regarding the type of analysis, the training parameters, among others. 

# Training
The most representative training parameters to set up the case are the following:
* Learning rate
* Number of epochs
* Regularization parameters: L1, L2, dropout
* Batch size
* Activation functions (Relu, LeakyRelu, Elu, Swish, Tanh, Sigmoid)
* Training size (over the whole dataset provided)
* Possibility to add additional datasets, on top of the main one

# Dataset augmentation
Due to the lack of a huge dataset with which to comprehensively train the network, several techniques of data augmentation have been implemented, with the aid of OpenCV. The operations available are the following:
* Rotation
* Filtering
* Translation
* Flipping
* Zoom
* Image resizing

# Activation plotting
In order to deeply analyze the evolution of the network's training and to understand what it sees and how the prediction process evolves with the different parameters provided, an additional method has been implemented to plot the intermediate contours passing through the net.

<img src="https://user-images.githubusercontent.com/29286764/232027778-bf7ec667-0b59-49d7-a52d-f994989661f2.png"  width="500" height="400">

# Example over a representative dataset
As it has been stated above, CFD has been used to obtain the raw data from where to generate the dataset to feed SHOWDEC. The CFD tool selected is SU2, an opensource solver developed by the University of Stanford. Paraview has been configured to postprocess the flow solution and extract the Mach contours that conform the dataset of images.

Three cases have been computed:
* Flow over a high-subsonic aircraft with high aspect ratio wings. Due to this, the structure mounts a strut to enhance the response to aeroelastic problems such as buffetting. On top of the natural acceleration of the flow on the upper side of the wings comes the interaction between the pressure distributions of both surfaces, wing and strut, particularly in the junction region. This results in a complex flow configuration as plotted in the following figure:

<img src="https://user-images.githubusercontent.com/29286764/231094182-410202c2-c868-4ba3-8753-4a46817ea552.png"  width="400" height="300">

Mach contours over a wing slice, for the case of M_inf = 0.74 at AOA = 1 deg.


<img src="https://user-images.githubusercontent.com/29286764/231093801-bfa4bd61-b9c5-4d47-a9b3-480d47d5a21e.png"  width="400" height="300">

Mach contours over a wing slice, for the case of M_inf = 0.20 at AOA = 5 deg.

*Flow over a convertible aircraft-car flying at subsonic regime. The reason to include this case as well is due to the fact that this vehicle mounts low-aspect ratio wings, so that the influence of the rest of the surfaces over the wing is greater on this type of vehicle than on a typical aircraft.

The images from the dataset are obtained by generating Mach contour plots from transversal slices of the wing. These slices have been generated as well with a postprocessing CFD tool called Paraview, using two colour palettes in order to enrich the variety of slices that the network will use to be trained. For example, 

<img src="https://user-images.githubusercontent.com/29286764/233048792-b974d64f-bd07-45e5-8b37-bc569fdeee92.png"  width="400" height="300">

<img src="https://user-images.githubusercontent.com/29286764/233049293-45148a24-df8e-47e2-8988-d0bc0e747b98.png"  width="400" height="300">

The way the images have been labelled is by setting 1 (True) if a clear shockwave is observed (like in the left picture above) and 0 (False) otherwise (see the right picture above).

The datasets are the following for both cases:
- Case #1: 123 samples, 
- Case #2: 21 samples, all of them with no shockwave on it.

As stated above, since this amount of training samples is far from enough several techniques of data augmentation have been performed on this original dataset to greatly increase the number of samples. The following datasets have been defined:
- Augmented dataset #1: composed of slices based on the originals but with the operations of rotation and Gaussian filtering applied on them.
- Augmented dataset #2: the same operations that those applied in the augmented dataset #1 but with the additional horizontal flip operation.

Some examples of the new virtual slices:


<img src="https://user-images.githubusercontent.com/29286764/233053510-8e3344ad-ac1c-41a6-9296-a60611c360e1.jpg"  width="400" height="300">

<img src="https://user-images.githubusercontent.com/29286764/233053307-aa9886ac-1d53-4f95-bacc-70814c4bc5b2.jpg"  width="400" height="300">

<img src="https://user-images.githubusercontent.com/29286764/233053461-fd40e1ea-5e18-4bff-80a5-e2a22a85686a.jpg"  width="400" height="300">

<img src="https://user-images.githubusercontent.com/29286764/233053387-0ec7b972-9215-4b27-867e-e930a15c19d9.jpg"  width="400" height="300">

To sum up, the dataset that has been used to be splitted into training and cross-validation sets are composed of the following:

## Results
Several sensitivity analysis have been performed to find the optimal set of parameters that would output a decent performance. By training over a set of 5500 samples (including original and augmented samples) the neural network parameters are the following:
* Learning rate: 0.003
* Training size: 80 % (20% devoted to cross-validation and test)
* Activation function on hidden layers: leakyrelu
* Regularization: L1 = 0.0; L2 = 0.1; dropout = 0.1
* Number of epochs: 40
* Batch size: 16
* Input (image) shape:  50 x 30 px
* Optimizer: ADAM
  
<img src="https://user-images.githubusercontent.com/29286764/234810149-9a153348-8deb-461c-8444-7e738a5f8fc9.png"  width="400" height="300">

Loss function evolution (Binary Crossentropy) over the training and cross-validation datasets.

As for the prediction for the test dataset:

* Accuracy: 71.93 %
* Recall: 96.65 %
* Precision: 65.12 %
* F1 score: 77.78 %
* AUC: 74.45  %

# Improvements
The main aspect in which it's worth to strengthen the model has to do with the original samples, that is, the CFD cases over which the Mach slices are extracted to be fed to the model after an adequate postprocessing. Since for the analysis shown above only three CFD cases have been used (because of the lack of a greater variety), the model may not generalize well over new samples of different geometries. For future releases, it is intended to broaden the original dataset with new cases that may well help the model to better segregate.
