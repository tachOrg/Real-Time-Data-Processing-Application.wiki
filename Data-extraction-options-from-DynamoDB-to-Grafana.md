Grafana does not have a direct connection option from DynamoDB. If we go to the Data Source section there is no Data Source for DynamoDB.
Below are some options to generate a connection from DynamoDB to Grafana:

- You need to configure an instance as EC2 for a 'Datasource' connection to InfluxDB; once configured you can make use of the URL and port for configuration in Grafana.
To make use of InfluxDB you need to move the data from the DynamoDB table to another table in AWS Glue, for this you must create a table in AWS Glue along with the creation of a Job for its corresponding execution (this Job will be responsible for the extraction, transformation and loading of the data to the new table).

- Using Rockset you can make a connection to Grafana, in this [link](https://rockset.com/docs/grafana/) you can validate in detail the steps to follow to make this connection.

- Configure an API with AWS AppSync to make use of GraphQL; this will expose the DynamoDB data and its respective consumption from Grafana.

### Conclusion

AWS AppSync seems like the cheapest and most plausible solution. Let's go with it!