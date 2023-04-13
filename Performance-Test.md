```
-n requests     Number of requests to perform
-c concurrency  Number of multiple requests to make at a time
-p postfile     File containing data to POST. Remember also to set -T
-T content-type Content-type header to use for POST/PUT data, eg. 'application/json'

ab -T 'application/json' -n 10000 -c 100 -p  http://127.0.0.1:8080/health
```