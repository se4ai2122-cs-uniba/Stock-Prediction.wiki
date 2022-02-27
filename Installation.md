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


# Install Docker

To run all the containers of the project, Docker is required.




