### Dependencies 
Python 3X (2.7.9+ will also be fine). 

### DCC API Keys Configuration
You must have API keys as an ENCODE submitter; if you haven't any yet, please check with your DCC data wrangler. 

This software needs your ENCODE DCC api key and secret key in order to POST and PATCH objects to the ENCODE Portal. They must be supplied via the environment variables `DCC_API_KEY` and `DCC_SECRET_KEY`. You can declare these in your startup file (i.e. `.bashrc`, `.bash_profile`), or whichever method that your prefer. 

### Installation

You can use pip, do it manually, or use [VirtualEnv](https://virtualenv.pypa.io/en/stable/) + pip. I'll discuss the first two methods below. If you read on up VirtualEnv, you'll know how to install this package with pip in a virtual environment. 

#### pip
```
pip install https://github.com/StanfordBioinformatics/encode_utils/releases/latest
```
or
```
pip install --user https://github.com/StanfordBioinformatics/encode_utils/releases/latest
```
The latter way is useful if you are worried about overwriting any scripts that other packages already installed in your Python installation - You knew that pip would do this, without warning you, right? 

#### Manual Install
1. Create a folder called encode_utils in a location where you will store releases of this tool.
2. Download the latest [release](https://github.com/StanfordBioinformatics/encode_utils/releases/latest) into this new folder, and unpack the tarball or zip file. For example, if the release is tagged as 1.0.0, you should now have the folder path `/prefix-path/encode_utils-1.0.0`, where `prefix-path` is folder path you chose to contain the release. 

##### Setup
You'll need to update your PATH and PYTHONPATH environment variables. First, create the following variable to make the following steps easier: 
```
EU_RELEASE=/prefix-path/encode_utils-1.0.0

```

1. Update your PYTHONPATH environment variable as follows:
   ```
   export PYTHONPATH=${EU_RELEASE}:${PYTHONPATH}
   ```
2. Update your PATH environment variable as follows:
   ```
   export PATH=${EU_RELEASE}/encode_utils/MetaDataRegistration:${PATH}
   export PATH=${EU_RELEASE}/encode_utils/scripts:${PATH}
   ```
If you use environment modules on your system, you could wrap these commands in such a module. 


