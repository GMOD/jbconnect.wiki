# Plugin Architecture

JBrowse server provides a standard mechanism for extending the function of the server through a plugin architecture that leverages sails framework.

## Theory of Operation
Server plugins are implemented as Sails [Project Hooks](http://sailsjs.org/documentation/concepts/extending-sails/hooks/project-hooks). Normally, project hooks reside in the api/hooks directory of the server.  In our model, the hook is packaged together with the client-side plugin, which resides in the jbrowse/plugins directory, under a directory called hooks.

```
/jbrowse
    /plugins
        /JBlast
            /css
            /js
            /hooks <-- package hook in here
        /HTMLNeatFeatures
        /CanvasNeatFeatures
```

The server's app.js calls findhooks.js module to search jbrowse plugins (in the plugins) that contains hooks.  findhooks creates a symbolic link of each hook it finds in the servers api/hooks directory before app.js fully launches sails.

This method requires the sails app to be started with `npm start` and not `sails lift`, as lift will ignore the code in app.js.

Note: before `npm start`, the servers config file (config/globals.js) must reference absolute location of the jbrowse directory, so that the plugins can be found.
config/globals.js
```
var g = {
    jbrowse: {
        jbrowseRest: "http://localhost:1337",
        jbrowsePath: "/var/www/html/jbrowse/"
    }
```

If the plugin hook incorporates npm modules that are not included in the JBrowse Server, it may be necessary to execute `npm install .` in the hook's directory.


 

  