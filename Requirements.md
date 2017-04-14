
## Corner Case Requirements

- Have way to restart processing of a specific bucket. (e.g. recovery from S3 outage)

    Could be a cli that scans the bucket and sends the "normal" events to the function.