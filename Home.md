TREMPPI is currently developed tool for modelling and analysis of qualitative regulatory and signalling networks.

**THIS IS A PRE-ALPHA VERSION, INTERESTED USERS SHOULD CONTACT DEVELOPERS AT esther@fi.muni.cz**

## DOWNLOAD
The only binary distribution as of now is for Ubuntu.
### UBUNTU
[Ubuntu 32-bit binary](http://dibimath.github.io/tremppi). Requires Ubuntu packages Boost 1.55+, Gecode 3.6+, Python 3.2+
### COMPILE
See README of the project.

## USAGE

    tremppi command [options]
            browse: open the IDE
            bias: label parametrizations with their bias
            configure: call to explicitly recreate data configuration files
            correlations: create a correlations graph report
            express: create the logical expressions for all the parametrizations
            impact: label with the impact of a regulator on its target
            init: create a new model with a model viewer
            qualitative: get qualitative analysis of the known data
            quantitative: get summary of up till now known data
            regulations: create an regulations graph based on a statistical analysis
            sign: label the edges of individual with their signs
            spawn: read a model and create a database of parametrizations based on the model
            update: update the javascript and html files in the project directory
            validate: conduct a model checking to validate parametrizations against LTL properties
            witness: produce a witness for the given LTL properties (needs validation first)