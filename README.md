# K3s Configs
These configuration files were used to set up a lightweight K3s cluster. They can also be used for a standard K8s cluster. The configuration template includes files for setting up MongoDB, Neo4j, and ArangoDB.

*Note:* For Neo4j and ArangoDB to function properly, authentication must be set up. Edit their respective secret files and add a base64 encoded authentication token. These files must be kept private.
