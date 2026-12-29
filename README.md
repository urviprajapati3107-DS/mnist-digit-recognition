# Handwritten Digit Recognition with a CNN

A convolutional neural network that recognizes handwritten digits (0 to 9) from the MNIST dataset.

## Results
| Metric | Value |
|---|---|
| Test accuracy | 99.25% |
| Test loss | 0.0238 |
| Correct predictions | 9,925 of 10,000 |

![Confusion matrix](images/confusion_matrix.png)

## Data
60,000 training and 10,000 test images, 28 x 28 pixels, grayscale. The notebook downloads them through Keras.

## Model
Two convolution and max pooling layers (32 and 64 filters), a dense layer with 128 neurons, 50% dropout and a 10-class softmax output. Trained for 5 epochs with the Adam optimizer, using 10% of the training data for validation.

![Training and validation accuracy](images/training_accuracy.png)

## Next steps
Try data augmentation, and test on digits written by other people.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Mnist_project.ipynb
```

## Tools
Python, TensorFlow/Keras, NumPy, Matplotlib, scikit-learn
