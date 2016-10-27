### Welcome to the JBrowse Server wiki!

The JBrowse Server is a node.js app using a [Sails.js](http://sailsjs.org/) framework.

## Goals
The goals of the JBrowse server is to provide a server-side processing framework for JBrowse that can potentially integrate with other processing frameworks, such as Galaxy.  The JBrowse project remains a stand-alone client-side app.  The JBrowse server complements it's functionality.

[JBlast](https://github.com/GMOD/jblast) is a model plugin for JBrowse Server, implementing both server and client-side plugins and integrating with Galaxy.

## Implementation
In addition to having many of the benefits of sails, JBrowse Server incorporate [Kue](https://www.npmjs.com/package/kue) as it's job queue framework.




