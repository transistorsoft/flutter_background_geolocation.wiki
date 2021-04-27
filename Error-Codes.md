When an error occurs in a `failureFn` or `error` event, you will be provided an error-code as follows:

| Code | Error |
|-------|-----|
| 0 | Location unknown |
| 1 | Location permission denied |
| 2 | Network error |
| 3 | Heading Failure |
| 4 | Region Monitoring Denied |
| 5 | Region Monitoring Failure|
| 6 | Region Monitoring Setup Delayed |
| 7 | Region Monitoring Response Delayed |
| 11 | Error Deferred Failed |
| 12 | Deferred Not Updating Location |
| 13 | Deferred Accuracy Too Low |
| 14| Deferred Distance Filtered |
| 15| Deferred Canceled |
| 100| Failed to fetch a location of desired `minimumAccuracy` |
| 408 | Location timeout |
| 409 | Location request cancelled |
