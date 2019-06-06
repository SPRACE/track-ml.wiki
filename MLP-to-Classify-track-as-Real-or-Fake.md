## 1) create 6 different sets of fake tracks based on the first 10000 tracks using (Create_fake_tracks.py) from file **(for training only)**:

/data/trackMLDB/analysis/train_4_realv3

## 2) Create 6 different sets of fake tracks based on the first 10000 tracks using (Create_fake_tracks.py) from file **(for inference only)**:

/data/trackMLDB/analysis/train_5_realv3

## 3) Train the MLP (classify-Tracks.py) with 6 datasets created

The accuracy were similar accross all datasets

## 4) Evaluate the NN using a dataset unused in training phase (predict.py)

- Evaluation in a different dataset returns the same accuracy
- Predicting all the tracks of dataset unused in training phase achieved an accuracy of ~ 90%


