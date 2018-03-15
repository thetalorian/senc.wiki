Nodes can be assigned specific puppet classes and settings by supplying a YAML file in a "nodes" subfolder that exists in the same folder as the senc script. Alternatively, a node file can specify one or more group names, and the senc script will return information from all of the listed groups (and their listed groups) to puppet.

Node files should have the following syntax:
    ---
    classes:
      - class1
      - class2
    parameters:
      param1: value1
      param2: value2
    groups:
      - group1
      - group2
The elements are:
classes - A YAML array of any puppet classes you want directly assigned to the node.
parameters - A YAML hash of top-level puppet variables you wish to set for the node.
groups - A YAML array of SENC group names you wish to expand.