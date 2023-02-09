# Architecture
![code_scanning drawio](https://user-images.githubusercontent.com/13606809/217708893-9011c546-1fc5-48fc-903a-13de4c9c323c.png)

## Trigger scan
When the user trigger to scan a repository, the application server will insert to database a new scan event that has status is `queued`, then the server will send a job message to the Redis job queue. When the job queue receive a message, the consumer will poll the message from the queue and start scanning.

The consumer will call to the processor that will start scanning the repository. Whenever it found a vulnerability, it will insert the vulnerability to the database. After done the scanning process, it will update the final status is `success` or `failed` to the scan event.

## Get the result of the scan
When the use request to get the result of the scan through the scan uuid, it will get the detail of the scan event include the vulnerabilities when it failed.
When the scan event is at the final status such as `success` or `failed`, it will cache the result to improve the performance for the next request.

# Database design
![code_scanning_db - public - scan_events](https://user-images.githubusercontent.com/13606809/217719741-adeea8de-d0f0-4f2d-b936-37162e045536.png)

The uuid of scan event is used to track and fetch the result after trigger the scan.

There datetime fields `queuedAt`, `processedAt`, `successAt` and `failedAt` are used to capture the time when the change status happen.
For example, when a scan event is in queue, it will have `queuedAt` datetime value and status is `queued`, then the processor process the queued scan event, it will change the status to `processing` and set `processedAt` is at that time.

The vulnerabilities table is only created when there some vulnerabilities are found on the scan event. It will capture the file path and the line of vulnerability.
