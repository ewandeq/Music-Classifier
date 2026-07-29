### `creating_data.ipynb` (do not run):

* Extracts fifteen-second clips from the 700 `.mp3` files, then converts the 3,500 `.mp3` clips into spectrograms.
* Do not run this notebook, as it would recreate files that already exist in the Drive folder (`genre_extraits`).
* Labels the audio clips.
* Creates the training set, test set, and a `.csv` version of the training set.

### `general_tools.py`:

* Contains the functions used in `creating_data.ipynb`.

### `loading_data.ipynb`:

* Loads the data into `train_loader`, `val_loader`, and `test_loader`.
* Trains AlexNet.

### `training_tools.py`:

* Contains the classes used to generate the train, validation, and test loaders.
* Contains the AlexNet class.
* Contains the functions used for training and plotting the results.
