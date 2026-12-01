# microscopic-marine-organism-detection
Computer vision has advanced by leaps and bounds in recent years. Detection models that used to need serious computing power can now run reasonably well on modest hardware, opening up the possibility of training a model to recognize and count marine microorganisms directly from microscope images. This is the heart of this project: a pipeline that goes from raw microscope image, through annotation, into a trained detection model, and out the other side with counts and identifications a biologist can trust and check.

**The objectives of this project are:**
1.	To establish a standardized microscopy image dataset using public archives and simulate environmental noise artifacts to create a controlled testing environment. 
2.	To implement and optimize a lightweight object detection and classification model capable of identifying and counting marine organisms under extreme class imbalances.

*Some of the limitations encountered during the project execution were:*
1.	Time constraints: Involved iterating through hundreds of images. 
2.	Hardware: The model required a dedicated GPU to be trained. Cloud GPUs are convenient for ordinary computers, but they often come with paid tiers.
3.	Dataset identification: Finding a suitable dataset was an intensive task which involved reading through plenty of literature and concluding why one dataset was better than the other. Publicly available dataset description is extremely limited in this field. Additionally, datasets are often highly region-specific, making generalization almost impossible.

**Dataset:** PMID2019. Since the chosen dataset contained more than **10000** images, a Python script was run to isolate **797** images of **5 species of interest**: *Coscinodiscus*, *Chaetoceros*, *Ceratium fusus*, *Skeletonema*, and *Eucampia*. 

These were saved into a separate subfolder along with their annotation files. 

**Model training and testing:** In the MATLAB environment, a script was run to split the images into 3 subsets: **Train (598 images), Validate (80 images), and Test (119 images)**. The **YOLOv4 pre-trained model**, available as an add-on from MathWorks, was chosen for training the model with the labeled images using a MATLAB script. A script was run in the MATLAB environment that supplied an unlabeled image set as the input to the trained model and extracted images labeled by the model based on its knowledge. 


**Dataset links:**
PMID2019 Dataset:
a.	https://github.com/joanconquerlee/PMID2019
b.	https://drive.google.com/drive/folders/1k8xGkoWvIg1EaOLcrQu3MKRp_Dq0uC_p
