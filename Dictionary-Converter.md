## Operation
The dictionary converters should take a particular file type and convert it into a common Python dictionary. This will make it easy to expand the number of file types that reg-mapper can accept. Some file types, such as json and cson, already have such converters so it will be easy to add. The checking performed on the register maps can then be performed lower down in the chain which means that these files do not have to worry about checks. The input file types chosen should be able to be easily translated to a dictionary.

## Inputs
A object description file type. Examples of these are json, cson, and YAML, among others.

## Outputs
The output of each file converter should be a Python dictionary which matches the specification in the [Python Dictionary](https://github.com/aappl/reg-mapper/wiki/Python-Dictionary) page.
