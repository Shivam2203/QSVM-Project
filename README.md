Quantum Support Vector Machine (QSVM) with Pulsar Dataset

This project implements a Quantum Support Vector Machine (QSVM) to classify pulsar stars using quantum kernel methods. It uses PennyLane, Scikit-Learn, and Matplotlib to process data, compute quantum kernels, train the QSVM, and evaluate its performance.

Features

    Quantum kernel calculation using PennyLane's QNode framework.
    Preprocessing that scales the input data between 0 and π for compatibility with quantum circuits.
    Classical Support Vector Classifier (SVC) training using the quantum kernel.
    Performance evaluation with metrics like accuracy, precision, recall, specificity, and F1 score.
    Visualizations, including kernel matrix heatmaps, a confusion matrix, and decision boundaries using PCA.

Requirements

    Python 3.8 or newer
    Libraries:
        pandas
        numpy
        pennylane
        scikit-learn
        matplotlib
        seaborn
