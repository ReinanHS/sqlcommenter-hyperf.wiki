To demonstrate the effectiveness of the Sqlcommenter Hyperf library, we will conduct two distinct tests. The measurement will be performed in a controlled Google Cloud Run environment with the following configurations:

- CPU always allocated
- Minimum number of instances: 1
- Maximum number of instances: 10
- Memory per instance: 2GB
- Number of vCPUs per instance: 2vCPU
- Maximum concurrent requests per instance: 500

To create the Cloud Run, you can execute the command below:

```shell
gcloud run deploy sample-sqlcommenter-hyperf-poc \
--image=reinanhs/sample-sqlcommenter-hyperf-poc:benchmarking \
--allow-unauthenticated \
--memory=1Gi \
--concurrency=1000 \
--min-instances=1 \
--max-instances=1 \
--set-env-vars=DB_HOST=$DB_HOST \
--set-env-vars=DB_DATABASE=$DB_DATABASE \
--set-env-vars=DB_USERNAME=$DB_USERNAME \
--set-env-vars=DB_PASSWORD=$DB_PASSWORD \
--set-env-vars=SQLCOMMENTER_ENABLE=1 \
--set-env-vars=GCP_PROJECT_ID=$GCP_PROJECT_ID \
--no-cpu-throttling \
--region=us-central1 \
--network=default \
--subnet=default \
--vpc-egress=private-ranges-only \
--project=$GCP_PROJECT_ID
```

There is complete documentation on how to recreate the environment used for the tests. In it, you'll find a detailed step-by-step guide, from setting up the database to configuring Cloud Run. Following this documentation is fundamental to understanding how the application was configured and how it behaved during the tests.

- [Project configuration on Google Cloud](https://github.com/ReinanHS/sample-sqlcommenter-hyperf-poc?tab=readme-ov-file#configura%C3%A7%C3%A3o-do-projeto-na-google-cloud)

## Performance analysis of the code block in the library

In the context of our application, a critical performance point is the code segment responsible for adding SQL comments to queries before their execution. This process is essential for the traceability and performance analysis of SQL queries, allowing queries to be monitored and analyzed more effectively.

To measure the performance of this operation, we use the `microtime(true)` function to capture the start and end times of the process. The difference between these times, multiplied by 1000, gives us the execution time in milliseconds. Here is the code snippet used for this measurement:

```php
$start = microtime(true);
$query = $proceedingJoinPoint->arguments['keys']['query'];

/** @var Connection $dbInstance */
$dbInstance = $proceedingJoinPoint->getInstance();

$proceedingJoinPoint->arguments['keys']['query'] = $this->appendSqlComments($query, $dbInstance->getDriverName());

$end = microtime(true);
$time_elapsed_ms = ($end - $start) * 1000;

$this->logger->debug(sprintf("Execution time Sqlcommenter code: %.2f ms", $time_elapsed_ms), [
    'execution_time' => $time_elapsed_ms,
]);
```

You can find the library with the version of the code above, specifically created for performance testing, through the following command:

```shell
composer require reinanhs/sqlcommenter-hyperf:dev-test/benchmarking
```

**Note:** This version is intended to be used for performance testing only.

### Investigation results

After collecting 10,000 execution time records for this operation, we calculated the average execution time, which was approximately **0.103 milliseconds (ms)**. This value indicates that inserting SQL comments into queries is an extremely fast operation, adding negligible overhead to the total query execution time.

To obtain this value, we created a Cloud Run environment as mentioned in the initial topics, detailing the specifications of the test execution environment. We used the K6 tool to make multiple requests to our test code. After multiple calls, we analyzed the generated logs. Below is an example of the filter used to analyze this information within Google Cloud:

![Cloud Logging Dashboard Image](https://github.com/user-attachments/assets/cf591667-2d68-4df1-b16d-3a5aa49a0714)

Using the Cloud Logging tool for analysis, we downloaded the last 10,000 records issued by the library related to execution time.

![Cloud Logging downloaded the last 10,000 records](https://github.com/user-attachments/assets/06702516-718d-42d4-ab70-7a4a9b80174a)

With this downloaded information, we could analyze and perform some operations to calculate the average execution time. The code below was used to calculate the average:

```php
<?php

// Reads the content of the JSON log file
$logContent = file_get_contents('./downloaded-logs-20240712-220042.json');

// Decodes the JSON content into an associative array
$logArray = json_decode($logContent, true);

// Gets the total number of items in the log array
$totalLogs = count($logArray);

// Initializes the variable for the sum of execution times
$totalExecutionTime = 0;

// Iterates over each log to sum the execution times
foreach ($logArray as $logEntry) {
    // Gets the execution time of the current log and converts it to float
    $executionTime = (float) $logEntry['jsonPayload']['context']['execution_time'];
    // Adds the execution time to the total sum
    $totalExecutionTime += $executionTime;
}

// Calculates the average execution time
$averageExecutionTime = $totalExecutionTime / $totalLogs;

// Displays the average execution time
var_dump($averageExecutionTime); // float(0.10319230556488038)

?>
```

### Conclusion

The analysis of the results demonstrates that the efficiency of the SQL comment insertion code is essential to ensure that our system maintains high performance even with the addition of detailed tracking. With an average of only 0.103 ms per operation, we can state that this code segment is optimized and does not negatively affect the overall system performance.

## Request latency performance test

Maecenas dignissim magna turpis, quis semper velit iaculis a. Aenean efficitur velit leo, sit amet laoreet turpis fermentum vel. Nam at tellus nec arcu convallis cursus. Vestibulum est enim, finibus ut malesuada eget, vestibulum vitae enim. Aliquam erat volutpat. Sed nec enim quis mauris lobortis egestas. In hac habitasse platea dictumst. Ut congue lorem id odio cursus, vel gravida tortor fermentum. Mauris pulvinar quam vel lorem vestibulum, sed sollicitudin est vestibulum. Mauris libero mi, ultricies ut egestas ac, gravida in justo. Integer et tempus nunc, quis feugiat eros. In at mi et turpis tincidunt fringilla.
