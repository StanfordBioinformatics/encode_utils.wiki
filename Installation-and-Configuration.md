### Installation
1. Create a folder called encode_utils in a location where you will store the different releases.
2. Download the latest [release](https://github.com/StanfordBioinformatics/encode_utils/releases/latest) into this new folder, and unpack the tarball or zip file. For example, if the release is tagged as 1.0.0, you should now have the folder path /prefix-path/encode_utils-1.0.0, where prefix-path is folder path you chose to contain the release. To make the following steps easier, create the following variable:

   ```
   EU_RELEASE=/prefix-path/encode_utils-1.0.0/encode_utils

   ```

2. Update your PYTHONPATH environment variable as follows:
   ```
   export PYTHONPATH=${EU_RELEASE}:${PYTHONPATH}
   ```
3. Update your PATH environment variable as follows:
   ```
   export PATH=${EU_RELEASE}/MetaDataRegistration:${PATH}
   export PATH=${EU_RELEASE}/scripts:${PATH}
   ```
### Configuration
You must have API keys as an ENCODE submitter; if you haven't any yet, please check with your DCC Data Wrangler. 

This software expects to find a file called `dcc_submitters.json` in the $EU_RELEASE directory. In this file, you'll specify your DCC username, as well as your API keys.   

