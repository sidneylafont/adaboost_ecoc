# AdaBoost ECOC (Adaptive Boosting Error Correcting Output Codes)

An implementation combining AdaBoost with ECOC (Error-Correcting Output Codes) from scratch for multiclass classification. This repository implements a framework to train multiple binary classifiers (using AdaBoost) and aggregate them via ECOC to solve multiclass problems.

# Overview

This project builds a multiclass classifier by combining AdaBoost (as the base learner) with ECOC coding schemes. Instead of training a single multiclass model, the ECOC framework decomposes the multiclass task into several binary tasks (with appropriate coding), and AdaBoost is used to train each binary classifier. During inference, the ensemble of binary predictions is decoded (via Hamming distance or other decoding strategies) to produce the final class.

## Datasets

* Spambase Dataset
* Voter Dataset (one-hot encoded)
* CRX dataset (one-hot encoded)

For implementation and results see: adaboost_ecoc.ipynb
