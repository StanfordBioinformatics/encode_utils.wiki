### Environment Variables

#### DCC API Keys
You must have API keys as an ENCODE submitter; if you haven't any yet, please check with your DCC data wrangler. 

This software needs your ENCODE DCC api key and secret key in order to POST and PATCH objects to the ENCODE Portal. They must be supplied via the environment variables `DCC_API_KEY` and `DCC_SECRET_KEY`. You can declare these in your startup file (i.e. `.bashrc`, `.bash_profile`), or whichever method that your prefer. 

#### Other 
The following environment variables only matter when doing a POST operation (regarding `encode_utils.connection.Connection.post`):
1. DCC_LAB - The default value to use for the 'lab' property in ENCODE profiles that include this. Only considered when not explicitly set in the payload. 
2. DCC_AWARD - The default value to use for the 'award' property in ENCODE profiles that include this. Only considered when not explicitly set in the payload. 