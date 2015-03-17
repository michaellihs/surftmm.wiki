# Simulate

You can use `surf:simulate` to run a simulation of the deployment:

````
./flow surf:simulate -verbose <deployment name>
````

# Problems

## cp: ... No such file or directory
The following error occurs, if (parts of) the directory does not exist:

````
$staging: "cp -RPp /var/apache/.../staging/typo3_src.git/cache/transfer/. /var/apache/.../staging/typo3_src.git/releases/20150317172513"
    > cp: /var/apache/.../staging/typo3_src.git/releases/20150317172513: No such file or directory
````

Solution: Create the folder and set proper file permissions:

````
mkdir -p /var/apache/.../staging/typo3_src.git/releases/
````
