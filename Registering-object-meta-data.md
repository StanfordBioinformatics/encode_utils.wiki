Registering meta-data encompases both creating new objects and updating existing objects, such as libraries, biosamples, experiments, for example. This repository contains two tools for registering objects handling meta-data. The first is a more user-friendly route that entails filling out an Excel sheet. The second is client that you programatically access. Lets call these methods Excel and Client, respectively. 

### Method 1: The Excel method
It's simple - you fill out a tab-delimited file (I recommend using Excel) and then use the script [register_meta.py](https://github.com/StanfordBioinformatics/encode_utils/blob/master/MetaDataRegistration/register_meta.py). You don't use Excel directly with this script, instead you need to export the Excel sheet to a tab-delimited file, and use this as the script's input file. The tab-delimited file must have a header line in the first row, and the field names must match exactly to the corresponding names in the appropriate schema on the ENCODE Portal. For example, if you are registering new biosamples, then you can use field names that appear in the JSON profile/schema at https://www.encodeproject.org/profiles/biosample.json. 

There are a few subtleties to keep in mind regarding the formatting of values when it comes to arrays or objects. The values of some fields in a given schema are simple strings or integers. But some fields take an array of values. Consider the 'aliases' field that is present in all schemas, which takes an array of strings as it's value as indicated in the schemas. Let's say that you have two aliases for a given biosample, simply named "alias1" and "alias2". How can you enter array values in your tab-delimited file? You can just use JSON array syntax, which looks like this:

`["alias1", "alias2"]`

But you are also permitted to enter just `alias1, alias2`, or even `"alias1", "alias2"`. The choice is yours.

Things are different if you have an object as a value, or an array of objects. For example, take a look at the "introduced_tags" field in the [genetic_modifications](https://www.encodeproject.org/profiles/genetic_modification.json) profile.  