# <center>CVRIE PROJECT</center>

## Project Information
CVRIE is the first AI project of the 2nd year at EPITECH (excluding internship).
* **Module:** G-AIA-400
* **Credits:** 3
* **Duration:** 5 weeks
* **Team Size:** 2 to 3 students 

## Project Presentation
The CVRIE project is split into two main parts
1. **Supervised Part:** Using a medical imaging dataset, we create and train a machine learning model to classify and predict diseases.
2. **Unsupervised Part:** Using a provided dataset of patient testimonials, we use clustering algorithms to group patients by their condition or degree of urgency

## Supervised Part
For the first assignment, we are tasked with solving a medical image classification problem using classical Machine Learning algorithms
* **Dataset:** We selected a specific medical imaging dataset containing different categories (e.g., various eye conditions). 
* **Exploratory Data Analysis (EDA):** We analyze the dataset to understand its distribution and identify any potential imbalances.
* **Pre-processing:** Machine learning models require structured data. We resize the images, convert them to grayscale, flatten them into 1D arrays, and normalize the pixel values.
* **Training & Evaluation:** We split the data into training and testing sets, then train multiple models (such as K-Nearest Neighbors, Support Vector Machines, etc.). We carefully document our trial and error process, explain the chosen loss functions, and provide a comparative analysis of the models' performances.

## Unsupervised Part
The second assignment simulates the hospital's admission process. We must group patients by conditions based solely on a provided dataset of text testimonial
* **Dataset:** An unlabeled dataset containing patient statements about their symptoms. We are not allowed to manually add labels.
* **Pre-processing:** We apply Natural Language Processing (NLP) techniques to clean the text (removing punctuation, lowering the case, and formatting) so the algorithms can process the similarities.
* **Clustering & Visualization:** We train unsupervised models (like K-Means) to logically group these testimonies into clusters. Finally, we visualize these clusters on charts, utilizing a specific "0x000000" column provided in the dataset to color the data points for the final defense.

## Disclaimer
This is an Academic Project. Do not sell it, and do not use it as a real medical assistant.