# Kubeflow Vision Pipeline

The [MNIST database of handwritten digits](http://yann.lecun.com/exdb/mnist/) is often considered the "Hello World" of deep learning. Because the model itself is relatively simple, MNIST provides a useful example for focusing on the **ML pipeline and MLOps workflow** rather than on model complexity.

The goal of this project is to build an automated machine learning pipeline that covers the complete workflow, including **data acquisition, data preprocessing, model training, model deployment, and inference** using Kubernetes and Kubeflow.

The following diagram provides an overview of the application architecture:

[Application Overview](https://github.com/milad15A/kubeflow-vision-pipeline/blob/main/kubeflow-vision-pipeline/images/app-overview.jpg)

## Project Workflow

The project follows these steps:

1. Deploy a Kubernetes cluster and install Kubeflow
2. Access the Kubeflow Central Dashboard
3. Set up Jupyter Notebooks
4. Set up MinIO for object storage
5. Set up KServe for model serving
6. Create and execute an ML pipeline with Kubeflow Pipelines
7. Test model inference

## Components Used

* Kubernetes
* Kubeflow
* Kubeflow Pipelines
* Jupyter Notebook
* MinIO
* KServe
* TensorFlow
* Python
* Docker
