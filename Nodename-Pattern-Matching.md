If you don't want to, or can't, maintain a node file for each node in your environment, and you have the good fortune to be using a consistent naming convention, then you can take advantage of SENC's built in node name pattern matching to automatically assign groups to unlisted nodes.

To use this feature you need to provide a "matches" configuration file, in YAML format, located in the same folder as the senc script.

The matches file should contain a list of one-to-one match definitions, providing a group name as the key, and a pattern match regular expression as the value.

For example, say your environment contains three types of nodes: web, app, and database, split up into development and production tracks. If your naming convention is <track>_<role>_<#> (prod_web_01, dev_db_03, prod_app_06, etc.) then you can use the following:
    ---
    webservers: "_web_"
    appservers: "_app_"
    databaseservers: "_db_"
    production: "prod_"
    development: "dev_"
This will assign the group webservers to the web nodes, appservers to the app nodes, production to the production nodes, and so on.

To use this effectively you will need to make sure that your naming convention can be accurately matched. If you have nodes  web01 and webdb01 and try to assign the webservers group to "web", you're going to end up with apache running on your database. Try to make sure that the matching pattern you supply will only match the nodes you actually want it to.
And, if your naming convention hasn't quite found 100% adherence, you can always combine Pattern matching with explicit node definitions. SENC will automatically fall back to pattern matching if the requested node name is not explicitly defined, but if one of your prod_web_XX servers is a special case, you can add just that one into the nodes folder to bypass SENC's automatic assignment in favor of your manual one.