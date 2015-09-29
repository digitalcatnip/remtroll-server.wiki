# Remtroll Server
This wiki provides addition configuration options for RemTroll Server to help those with more advanced setups.

## Prerequisites
You must have [NodeJS](https://nodejs.org/en/) installed to run the RemTroll server.

RemTroll is hosted on npm.  Make sure you have the [latest version](https://docs.npmjs.com/getting-started/installing-node) installed before installing RemTroll.

## Install
To install from the command line, run:
`npm install remtroll-server -g`

You will then be able to run remtroll-server by doing the following:
`remtroll-server <config path>`
where config path is the path to your configuration file.  This is optional as you can edit the configuration file in the module directory where remtroll-server is installed.

## Configuration
By default, the config file will be stored in the cfg folder inside the module.  You can create your own configuration file.

The configuration file is in the JSON format.  The format is as follows:
