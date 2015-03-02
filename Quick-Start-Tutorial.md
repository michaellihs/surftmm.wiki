# What is Surf?

Surf's a deployment tool that helps you transfer your web project from your development machine or continuous integration server to basically any other machine, i.e. your test and production servers.

It is written in PHP and ships as a package for the [TYPO3 Flow Framework](http://flow.typo3.org).

# Where can I get it?

You can simply use composer to add Surf as a package to your Flow application:

```shell
composer require typo3/surf:dev-master
```

or you can clone it from the [TYPO3 Git Server](https://git.typo3.org/Packages/TYPO3.Surf.git)

```shell
git clone https://git.typo3.org/Packages/TYPO3.Surf.git
```

# Your first Deployment

## Prerequisites

We assume that you have access to the machine you want to deploy your project to via ssh. Things get a lot easier, if you set up password-less ssh access with ssh-keys. [Find a tutorial for setting up passwordless ssh here.](http://askubuntu.com/questions/46930/how-can-i-set-up-password-less-ssh-login)

This tutorial will create a deployment with the name `quickstart`.

After installing Surf, you can now implement your very first deployment. Here are the quick steps to setup your deployment:

1. Create a new folder `Packages/Application/VendorName.Surf/Configuration`

1. Within the `Configuration` folder you just created, create a subfolder `Deployment`

1. Create an empty file `quickstart.php` within this `Configuration` folder. Your folder structure should now look like this:

````
Packages/Application
└── MichaelLihs.Surf
    └── Configuration
        └── Deployment
            └── quickstart.php
````

1. Now add the following content to your `quickstart.php` file:

````php

````

1. Now ssh to the server you want to deploy to and create the following directory structure

````
mkdir -p /__path__/__too__/__webspace__/__root__/staging/quickstart
````

2. Back on your development machine, go to the root directory of your Surf distribution and run the following command:

````shell
./flow surf:deploy quickstart --verbose
````