#Decoding Autism from Brain Connectivity
Machine learning analysis of resting-state fMRI connectivity data from the ABIDE dataset to investigate autism classification and connectivity patterns in ASD.
Decoding Autism from Brain Connectivity

Overview: condensed version of final paper, final paper attatched
Autism Spectrum Disorder (ASD) is a highly heterogeneous neurodevelopmental condition characterized by differences in social, behavioral, and cognitive functioning. Despite extensive research, diagnosis remains behavior-based, and no single biological marker has been identified.

This project investigates whether resting-state functional MRI (fMRI) connectivity patterns can be used to distinguish individuals with ASD from neurotypical controls. Using a subset of the Autism Brain Imaging Data Exchange (ABIDE) dataset, I applied both supervised and unsupervised machine learning techniques to explore the relationship between brain connectivity and autism diagnosis.

The primary goal was to determine whether classification challenges arise from noisy data, limitations of current modeling approaches, or the underlying biological variability of autism itself.


Research Question

Can functional connectivity features derived from resting-state fMRI reliably predict ASD diagnosis, and does the structure of the data suggest that autism consists of multiple connectivity-based subtypes rather than a single homogeneous category?

⸻

Dataset

Source: Autism Brain Imaging Data Exchange (ABIDE)

The ABIDE dataset contains resting-state fMRI scans and phenotypic information collected from individuals with ASD and neurotypical controls across multiple international research sites.

For this project, a reduced dataset containing connectivity-based principal components (ConnPC1–ConnPC20) was analyzed.

Features

* Functional connectivity principal components
* Diagnostic label (ASD or Control)
* Resting-state fMRI-derived measurements

⸻

Methods

1. Exploratory Data Analysis

Initial analyses examined the distributions and relationships among connectivity features.

Techniques included:

* Histograms of connectivity components
* Summary statistics
* Correlation heatmaps
* Group mean comparisons

Key observations:

* Most features exhibited substantial overlap between ASD and control groups.
* Moderate correlations existed among some connectivity components.
* No single feature provided clear diagnostic separation.

⸻

2. Supervised Learning

To evaluate predictive power, two classification approaches were implemented:

Logistic Regression

* Standardized feature scaling
* Train/test split
* Cross-validation
* Feature importance analysis

K-Nearest Neighbors (KNN)

* Standardized feature scaling
* Cross-validation performance assessment

Results

Both models achieved moderate classification performance (~60–75% accuracy), consistent with prior literature.

Findings:

* Connectivity features contain meaningful diagnostic information.
* Classification performance exceeded chance levels.
* False positives and false negatives remained common.
* Cross-validation suggested limited overfitting.

These results indicate that ASD-related information exists within connectivity data but is distributed across many overlapping dimensions rather than forming a clear diagnostic boundary.

⸻

3. Unsupervised Learning

To investigate the intrinsic structure of the dataset independent of diagnosis:

Principal Component Analysis (PCA)

Used to reduce dimensionality and visualize connectivity patterns.

K-Means Clustering

Used to identify naturally occurring groups within the data.

Results

PCA visualization revealed substantial overlap between ASD and control participants.

K-Means clustering produced groups that did not align with diagnostic labels.

These findings suggest that the dominant patterns of variation in brain connectivity do not correspond directly to ASD versus control classification.

⸻

Feature Analysis: ConnPC6 vs. ConnPC19

To better understand which connectivity components contributed most to group differences and prediction, two features were examined in detail.

ConnPC6

* Largest average difference between ASD and control groups
* Captured major variance within the dataset
* Still showed significant overlap between groups

ConnPC19

* Most influential feature in logistic regression
* Strong predictive contribution despite smaller group differences
* Appeared to capture more stable patterns useful for classification

Interpretation

The feature with the greatest group difference was not the most predictive feature.

This distinction highlights an important machine learning principle: statistically different features are not necessarily the most useful for prediction.

Neither component alone could reliably separate ASD from control subjects, supporting the idea that autism-related connectivity differences are distributed across multiple dimensions.

⸻

Key Findings

* Functional connectivity contains measurable information related to ASD diagnosis.
* Connectivity features show substantial overlap between ASD and control groups.
* Logistic Regression and KNN achieved moderate classification performance (60–75% accuracy).
* PCA revealed no clear separation between diagnostic groups.
* K-Means clusters did not correspond to ASD diagnoses.
* Features with the largest group differences were not always the strongest predictors.
* Autism-related brain connectivity appears distributed across many overlapping patterns rather than a single defining signature.

⸻

Conclusion

This project demonstrates both the promise and limitations of using functional connectivity to classify autism.

While machine learning models successfully identified diagnostic information above chance levels, neither supervised nor unsupervised approaches revealed a clear separation between ASD and control participants. The findings support the view that autism represents a spectrum of neural connectivity patterns rather than a single neurobiological profile.

Future research should focus less on binary classification and more on understanding variability within autism, potentially identifying connectivity-based subtypes that may improve diagnosis, treatment, and personalized interventions.

⸻

#Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Jupyter Notebook


#Future Directions

* Analyze the full ABIDE dataset
* Explore neural networks and ensemble learning approaches
* Investigate connectivity relationships that are non linear
* Trying an approach that utilizes behavioral and clinical variables with data
* Advanced clustering methods to potentially identify subtypes of ASD 
* Personalized models of autism, as we have displayed, autism is highly heterogeneous, using binary classification may be insufficient 



#References

* Di Martino et al. (2014). The Autism Brain Imaging Data Exchange: Towards a large-scale evaluation of the intrinsic brain architecture in autism.
* Hodges et al. (2020). Autism Spectrum Disorder: Definition, Epidemiology, Causes, and Clinical Evaluation.
* Pedregosa et al. (2011). Scikit-Learn: Machine Learning in Python.