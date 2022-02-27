# Install Git

## Install Git on Windows

Navigate to the latest Git for Windows installer and download the latest version.
Once the installer has started, follow the instructions as provided in the Git Setup wizard screen until the installation is complete.
Open the windows command prompt (or Git Bash if you selected not to use the standard Git Windows Command Prompt during the Git installation).
Type git version to verify Git was installed.

Once you have Git installed you can clone this repository with the command:


```
https://github.com/se4ai2122-cs-uniba/Stock-Prediction.git
```

# Install Python

The version of Python used in this project is 3.7. Is it mandatory that you use this specific version of it.

However, if you have already installed other versions of Python in your system, you can always use tools such as Conda or Pyenv to manage them.

# Install DVC

You can install DVC as a simple Python library, with the package manager pip previously installed.

To install it only for the current user, run:

```
pip install --user dvc 
```

If you want to install it system-wide, instead, run (on Windows, remove the sudo and run in an administrator console):

```
sudo pip install dvc
```

It is important that you also install the dependencies needed to use Google Drive as external storage. This can be done by installing the following package:

```
pip install --user "dvc[gdrive]"
```

**HOW DVC WORKS :**

DVC usually runs along with Git. Git is used as usual to store and version code (including DVC meta-files). DVC helps to store data and model files seamlessly out of Git, while preserving almost the same user experience as if they were stored in Git itself. To store and share the data cache, DVC supports multiple remotes - any cloud (S3, Azure, Google Cloud, etc) or any on-premise network storage (via SSH, for example).

![image](https://user-images.githubusercontent.com/95639326/155764505-545dd4a1-22c1-423c-81bb-4e876c5d67c2.png)

Train Dataset

```
dvc run -n train -d src/train.py -d data/stock_dataset.csv -o data/processed/X_train.csv -o data/processed/X_valid.csv -o data/processed/y_train.csv -o data/processed/y_valid.csv python src/train.py
```

Evaluate Dataset

```
dvc run -n evaluate -p evaluate.epochs,evaluate.batch_size,evaluate.verbose -d src/evaluate.py -d data/processed/X_valid.csv -d data/processed/X_train.csv -d data/processed/y_valid.csv -d data/processed/y_train.csv -o data/predicted/ python src/evaluate.py
```

Visualize

Having built our pipeline, we need a good way to understand its structure. Seeing a graph of connected stages would help. DVC lets you do so without leaving the terminal!

```
dvc dag
```


![dvc](https://user-images.githubusercontent.com/95639326/155896884-35d1c002-400c-4079-b37b-15f324a6b7bb.png)






