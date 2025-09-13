Title	Breast Cancer model using PyTorch





Libraries	torch, numpy, pandas, sklearn (train/test split, StandardScaler, LabelEncoder, accuracy_score)



Dataset	Breast cancer dataset from GitHub (CSV)



Preprocessing	- Dropped id and unnamed columns

- Split into features (X) and labels (y)
- Train-test split (80/20)
- Standardization using StandardScaler
- Label encoding diagnosis (M/B)
- Conversion	Converted numpy arrays → PyTorch tensors

Custom Dataset	Defined Custom_dataset class using torch.utils.data.Dataset

DataLoader	Created train and test loaders (batch size = 32)

Model	MySimpleNN class with nn.Linear and nn.Sigmoid layers

Training Loop	(Later cells likely contain optimizer, loss function, and loop for training & evaluation)

Goal	Binary classification: detect breast cancer (Malignant/Benign)


Accuracy: 98.25%
