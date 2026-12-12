# CornGuard AI Project Logbook

## CornGuard AI: An Image-Based Corn Leaf Disease Prediction System

### Weekly Activity Summary

| Sr.No | Week No | Contents / Activity | Date |
|---|---|---|---|
| 1 | Week 01 | Group Establishment | 10/08/2026 - 15/08/2026 |
| 2 | Week 02 | Topic Selection | 17/08/2026 - 22/08/2026 |
| 3 | Week 03 | Requirement Analysis & System Overview | 24/08/2026 - 29/08/2026 |
| 4 | Week 04 | System Architecture Design | 31/08/2026 - 05/09/2026 |
| 5 | Week 05 | Phase 1 of Implementation | 07/09/2026 - 12/09/2026 |
| 6 | Week 06 | Combined Design & Implementation | 14/09/2026 - 19/09/2026 |
| 7 | Week 07 | Phase 2 of Implementation | 21/09/2026 - 26/09/2026 |
| 8 | Week 08 | Phase 3 of Implementation | 28/09/2026 - 03/10/2026 |
| 9 | Week 09 | System Testing | 05/10/2026 - 10/10/2026 |
| 10 | Week 10 | Final Results & Analysis | 12/10/2026 - 17/10/2026 |
| 11 | Week 11 | Final Report & Conclusion | 19/10/2026 - 24/10/2026 |

---

## Week 01: Group Establishment

**Date:** 10/08/2026 - 15/08/2026

- The project group was formed for developing the CornGuard AI corn leaf disease prediction system.
- Roles and responsibilities were discussed and assigned among team members.
- Initial discussions were conducted on artificial intelligence, machine learning and agricultural disease detection.
- The importance of identifying corn leaf diseases at an early stage was discussed.

**Guide Interaction**

The project guide explained the project objectives, expected workflow and documentation requirements.

**Next Plan**

Finalize the project topic and study different plant disease detection approaches.

---

## Week 02: Topic Selection

**Date:** 17/08/2026 - 22/08/2026

- Different artificial intelligence and machine-learning project ideas were discussed.
- Various agricultural disease detection systems were studied.
- Corn leaf disease identification using image processing and deep learning was explored.
- Research papers and existing corn disease prediction approaches were reviewed.
- The final topic was selected: **CornGuard AI – An Image-Based Corn Leaf Disease Prediction System.**

**Guide Interaction**

The guide reviewed the selected topic and provided suggestions about the project scope and implementation approach.

**Next Plan**

Perform requirement analysis and study the dataset and required tools.

---

## Week 03: Requirement Analysis & System Overview

**Date:** 24/08/2026 - 29/08/2026

- The main objective of CornGuard AI was defined as classifying corn leaf images into different disease categories.
- The four classification categories were identified as Blight, Common Rust, Gray Leaf Spot and Healthy.
- Functional requirements related to image input, preprocessing, model training and disease prediction were identified.
- Non-functional requirements such as accuracy, performance and reliability were considered.
- The corn leaf image dataset was selected for model development and evaluation.
- Python, TensorFlow, NumPy and Matplotlib libraries were studied.

**Guide Interaction**

Project requirements, dataset suitability and system objectives were discussed with the guide.

**Next Plan**

Prepare the system architecture and define the image-processing and model-training workflow.

---

## Week 04: System Architecture Design

**Date:** 31/08/2026 - 05/09/2026

- The overall workflow of the CornGuard AI system was designed.
- The data-processing pipeline was planned, including dataset preparation, image splitting and preprocessing.
- A four-class image classification workflow using the MobileNetV2 deep-learning model was planned.
- Training, validation and testing stages were defined.
- Image resizing to 224 × 224 pixels was selected.
- The model prediction and evaluation process was outlined.

**Guide Interaction**

The proposed system architecture and model workflow were reviewed with the guide.

**Next Plan**

Begin dataset preparation and implementation of preprocessing modules.

---

## Week 05: Phase 1 of Implementation

**Date:** 07/09/2026 - 12/09/2026

- The corn leaf image dataset was organized into four categories: Blight, Common Rust, Gray Leaf Spot and Healthy.
- Dataset preparation and image verification procedures were performed.
- Duplicate image checking was included in the dataset preparation process.
- The dataset was divided into training, validation and testing sets.
- Image loading and preprocessing modules were prepared using TensorFlow.
- Image resizing and MobileNetV2 preprocessing were implemented.

**Guide Interaction**

The dataset preparation and image preprocessing workflow were discussed, and suggestions for improving the dataset were received.

**Next Plan**

Prepare the model architecture and begin model development and training.

---

## Week 06: Combined Design & Implementation

**Date:** 14/09/2026 - 19/09/2026

- The overall system design and implementation workflow were combined.
- A MobileNetV2-based deep-learning model was developed using transfer learning.
- Pretrained ImageNet weights were used for feature extraction.
- Global Average Pooling and Dropout layers were added to the model.
- A Softmax output layer was implemented for four-class classification.
- The Adam optimizer and categorical cross-entropy loss function were configured.
- Model training and validation procedures were prepared.

**Guide Interaction**

The MobileNetV2 model structure, training procedure and implementation progress were reviewed with the guide.

**Next Plan**

Train the model and improve its performance using fine-tuning techniques.

---

## Week 07: Phase 2 of Implementation

**Date:** 21/09/2026 - 26/09/2026

- The MobileNetV2 model was trained using the prepared corn leaf dataset.
- Training and validation performance were monitored.
- Early stopping and model checkpoint techniques were implemented.
- Learning-rate reduction was included to improve the training process.
- Fine-tuning of the MobileNetV2 model was performed.
- The trained model was saved for further prediction and evaluation.
- Training history was stored for performance analysis.

**Guide Interaction**

The guide reviewed the model training process and suggested evaluating the trained model using suitable performance metrics.

**Next Plan**

Develop the prediction module and prepare the final model evaluation process.

---

## Week 08: Phase 3 of Implementation

**Date:** 28/09/2026 - 03/10/2026

- The corn leaf disease prediction module was implemented using the trained model.
- Input images were resized and preprocessed before prediction.
- The model was configured to predict Blight, Common Rust, Gray Leaf Spot and Healthy categories.
- Prediction confidence scores and class probabilities were generated.
- Model evaluation and comparison procedures were prepared.
- Grad-CAM visualization was implemented to understand the important image regions influencing model predictions.
- Error-analysis procedures were prepared to identify incorrect classifications.

**Guide Interaction**

The implementation progress, prediction workflow and model visualization methods were reviewed with the guide.

**Next Plan**

Perform system testing and verify the prediction and evaluation results.

---

## Week 09: System Testing

**Date:** 05/10/2026 - 10/10/2026

- The dataset loading and image preprocessing modules were tested.
- Training, validation and testing procedures were checked.
- The trained MobileNetV2 model was tested using corn leaf images.
- Prediction outputs were checked for Blight, Common Rust, Gray Leaf Spot and Healthy categories.
- The image classification and confidence score outputs were verified.
- Errors found during prediction and model execution were examined.
- Grad-CAM visualizations and error-analysis outputs were reviewed.

**Guide Interaction**

Testing progress, model behaviour, prediction outputs and evaluation results were discussed with the guide.

**Next Plan**

Complete model comparison, analyze the final experimental results and prepare project documentation.

---

## Week 10: Final Results & Analysis

**Date:** 12/10/2026 - 17/10/2026

- Results from the trained and fine-tuned MobileNetV2 model were collected.
- Model performance was evaluated using accuracy, precision, recall and F1-score.
- Confusion matrix and classification reports were generated.
- Training and validation performance graphs were prepared.
- Model comparison and prediction results were analyzed.
- Grad-CAM visualizations were reviewed to understand the model's predictions.
- Experimental results were analyzed to understand the strengths and limitations of the system.

**Guide Interaction**

The experimental results, disease prediction outputs and model evaluation were presented to the guide for review.

**Next Plan**

Prepare the final project report, conclusion and future scope.

---

## Week 11: Final Report & Conclusion

**Date:** 19/10/2026 - 24/10/2026

- Project implementation details and experimental results were documented.
- The system workflow, dataset preparation, preprocessing and model-training methods were included in the final report.
- The four classification categories and prediction process were summarized.
- Model evaluation results and visualizations were included in the documentation.
- Project limitations and possible future improvements were identified.
- Final project documentation and presentation materials were prepared.

**Guide Interaction**

The final project work and documentation were reviewed with the guide, and feedback was considered.

**Next Plan**

Submit the completed project report and prepare for the final project demonstration.

---

## Team Members

- Member 1: [Siddhi Vitthal Patil]
- Member 2: [Mayuri Santosh Patil]
- Member 3: [Dipasha Pravin Mahajan]
- Member 4: [Tanuja Dhanraj Patil]

## Guided By

[Project Guide: Prof.S.P.Salunkhe]
