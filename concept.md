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


## epochs
means : -- if batch size = 32 
           then in group of 32 image will pass in the cnn and dense neural network ... and one image feature will pass in the 
Epoch 1

Image 1
↓

Learn

Image 2
↓

Learn

...

Image 800
↓

Learn

========================

Epoch 2

Image 1
↓

Already Learned

↓

Improve More

Image 2
↓

Improve More

...

Image 800
↓

Improve More

========================

Epoch 3

Same Images

↓

Even Better Learning
# back propogation 
              Batch Size = 32

Image1  ─┐
Image2  ─┤
Image3  ─┤
...      ├────────► CNN ───────► Dense ─────► Predictions                         
Image32 ─┘

                       │
                       ▼

         32 Predictions + 32 Actual Labels

                       │
                       ▼

                Average Loss

                       │
                       ▼

               Backpropagation

                       │
                       ▼

             Update All Weights

## image features 

Image1 → Features1

Image2 → Features2

...

Image32 → Features32

Ab har image ke features Dense Layer me jaate hain.

Features1  → Prediction1

Features2  → Prediction2

...

Features32 → Prediction32
## flows 

                 Batch = 32 Images

 Image1
 Image2
 Image3
 ...
 Image32
     │
     │
     ▼
 ┌───────────────────┐
 │       CNN         │
 │ (Same Filters)    │
 └───────────────────┘
     │
     ▼
32 Feature Maps
     │
     ▼
Dense Layer
     │
     ▼
32 Predictions
     │
     ▼
32 Individual Losses
     │
     ▼
Average Loss
     │
     ▼
ONE Backpropagation
     │
     ▼
ONE Weight Update
     │
     ▼
Next Batch