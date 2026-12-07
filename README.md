# DS4002 Case Study - Classifying Rock, Paper, Scissors Hand Gestures with a Fine-Tuned CNN

This repository has everything you need to work on a case study about image classification based on our DS4002 project 3. We start with the HaGRID hand-gesture dataset [1], [2] and turn it into our own rock, paper, scissors dataset by picking the fist, palm, and peace gestures and cropping each hand. Then we fine-tune a pretrained CNN (MobileNetV2) [3] to see if it can recognize the gestures with at least 80% accuracy on people it has never seen before. If it works, you can plug your model into a webcam game and play against the computer.

## Contents of Repository
 
**HOOK**
`Hook.pdf` is a one page document that outlines everything and tells you what you are being asked to make, you should start here.
 
**RUBRIC**
`Rubric.pdf` outlines the formatting, the criteria, and final expected results of the case study. This should be continually looked at throughout the project as it is the outline of the whole project
 
**DATA**
The `DATA` folder will hold the cropped rock, paper, and scissors images and the metadata for them. The original HaGRID annotation files are too large to store on github, so they must be downloaded during the project run. See `DATA/README.md` for the data dictionary and more info about what will be contained in the DATA folder. HaGRID is under CC BY-SA 4.0, so any images from it need credit to the original creators and the same license if you share your results.
 
**SCRIPTS**
The `SCRIPTS` folder holds the code. The process for going through the code and replicating everything can be found in `SCRIPTS/README.md` file, which will walk you through how to run everything and provide `TODO` tasks through the scripts to help with understanding the project
 
**REFERENCES**
- [1] A. Nuzhdin, A. Nagaev, A. Sautin, A. Kapitanov, and K. Kvanchiani, “HaGRIDv2: 1M Images for Static and Dynamic Hand Gesture Recognition,” arXiv:2412.01508, 2024. [Online]. Available: https://www.alphaxiv.org/abs/2412.01508
- [2] A. Kapitanov, K. Kvanchiani, A. Nagaev, R. Kraynov, and A. Makhliarchuk, “HaGRID – HAnd Gesture Recognition Image Dataset,” GitHub repository, 2022. [Online]. Available: https://github.com/hukenovs/hagrid. Accessed: Nov. 6, 2026.
 - [3] M. Sandler, A. Howard, M. Zhu, A. Zhmoginov, and L.-C. Chen, “MobileNetV2: Inverted residuals and linear bottlenecks,” in Proc. IEEE/CVF Conf. Computer Vision and Pattern Recognition (CVPR), 2018, pp. 4510–4520, doi: 10.1109/CVPR.2018.00474.
 
