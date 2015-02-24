# Using Surf as a Package in your Application

If you have a TYPO3 Flow application to which you want to add a deployment, installing Surf as a package within this application is the way to go. In this case you can either add the corresponding composer package to your distribution with the following command:

````shell
composer require typo3/surf:dev-master
````

or you can manually add the following lines of code to your `composer.json` file:

````json
"require": {
    "typo3/surf": "dev-master"
}
````

# Using Surf as a standalone Application

If you want to use Surf "standalone" - meaning you implement your own deployment application based on TYPO3 Flow and Surf - you can set up a `composer.json` file for your TYPO3 Flow distribution that looks somehow like this:

````json
{
    "name": "vendor/fancy-deployment",
    "description" : "Your fancy TYPO3 Surf Distribution",
    "license": "proprietary",
    "config": {
        "vendor-dir": "Packages/Libraries",
        "bin-dir": "bin"
    },
    "require": {
        "typo3/flow": "2.0.*",
        "doctrine/migrations": "@dev",
	"typo3/surf": "dev-master"
    },
    "require-dev": {
        "typo3/buildessentials": "2.0.*",
        "mikey179/vfsstream": "1.1.*",
        "phpunit/phpunit": "3.7.*"
    },
    "scripts": {
        "post-update-cmd": [
            "TYPO3\\Flow\\Composer\\InstallerScripts::postUpdateAndInstall",
            "PunktDe\\Surf\\Composer\\InstallerScripts::postUpdateAndInstall"
        ],
        "post-install-cmd": [
            "TYPO3\\Flow\\Composer\\InstallerScripts::postUpdateAndInstall",
            "PunktDe\\Surf\\Composer\\InstallerScripts::postUpdateAndInstall"
        ]
    }
}
````

After you created this file, you can run `composer install` to make composer create the distribution for you.