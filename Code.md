This page is aimed to describe the way in which the tool has been programmed, as well as to add a brief user guide.

# Structure
The philosophy followed to structure the code has been to build a robust and scalable tool. With this purpose, a Python class-structure has been chosen to structure all the functions (methods) that would enable all the capabilities sought. The skeleton of the code is the following:

1. A main script, which would act with the role of 'execution flow manager', responsible of setting up the main environments to call other children scripts.
2. Children scripts, which would deal with each of the parts of the flow analysis:
* Case analysis reading: as the configuration of the case has been externalised (this will be explained later), this part is responsible of gathering all the analysis parameters.
* Data preprocessing: image edition, such as resizing or any of the operations available to augment the original dataset (rotation, filtering, zooming, flipping...). All these operations act on the raw dataset.
* Dataset preparation: conversion of the original dataset into tensorflow/keras dataset structures.
* Data augmentation: a script devoted to manage the dataset augmentation.
* Models configuration: a specific script where to store all the available models that can be selected to perform an analysis.
* Postprocessing: a script where to define methods that handle the results output and the way in which they are presented to be further analysed.

## Launch
The idea is to externalise as much as possible the launch process, or to split code edition (to set up the case parameters) from case configuration, so that a person who does not code in Python may be able to use the tool by filling a setup case sheet. In order to do that, a separate file (called launcher.dat) has been prepared where the main parameters needed to launch a case (or a bunch of cases) are included.

SHOWDEC has been structured in a way that from a user perspective it enables to perform a single training process or a sensitivity analysis, so as to ease the investigation of the effect of some parameter on the performance of the neural network. For this latter case, the parameters that are available for selection are: learning rate, L1, L2 regularization terms, dropout, activation function.
