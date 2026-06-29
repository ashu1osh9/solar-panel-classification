# FLow

1000 Images

        │
        ▼
Load Dataset

        │
        ▼
Split Dataset

        │
        ├──────────────┐
        ▼              ▼
   Train (800)     Validation (200)

        │
        ▼
Resize

        │
        ▼
Normalize

        │
        ▼
Conv2D

        │
        ▼
ReLU

        │
        ▼
Pooling

        │
        ▼
Conv2D

        │
        ▼
Pooling

        │
        ▼
Flatten

        │
        ▼
Dense

        │
        ▼
Softmax

        │
        ▼
Prediction

        │
        ▼
Loss

        │
        ▼
Backpropagation

        │
        ▼
Update Conv Filters + Dense Weights

        │
        ▼
Next Training Image

        │
        ▼
After 800 Images

        │
        ▼
Validation (Only Prediction)

        │
        ▼
Validation Accuracy

        │
        ▼
Next Epoch


⭐ Ye ek line hamesha yaad rakhna:

Training Data ka flow:

Image
↓
CNN
↓
Prediction
↓
Loss
↓
Backpropagation
↓
Weight Update

Validation/Test Data ka flow:

Image
↓
CNN
↓
Prediction
↓
Accuracy Check
↓
Finish