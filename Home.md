# Hydra-bucket-service
This service is responsible for managing the buckets. A bucket is a subcategory of a skilltype. For example, buckets in the Java skilltype include OOP, SQL, and JUnit. The bucket bean is as follows:

* Bucket
  * Integer bucketId;
  * String bucketCategory
  * String bucketDescription
  * Boolean isActive

## Issues
* Swagger has been removed to allow tests to pass since Swagger is interfering with loading ApplicationContext. Suggested solution is to mock the desired Swagger beans using Mockito or a similar mocking framework.

## For further iterations
* Adding endpoint tests. REST-assured framework is suggested for this. For example of usage, check testing suite in Hydra-Question-Service.
* Adding integration testing between services. This requires both services to be running and adequate RabbitMQ configuration.