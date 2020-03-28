# Deployment
The deployment of the pre-prod environment must be performed with any error.
# Running
## Initial fill
Check that the pending requests are filling correctly.
## No duplicate after re-run
Stop and start all containers in the pre-prod stack. No duplicate pending request must appear.
## No re-creation of processed requests
Process a few requests. Stop and start sync-service and all collector containers. No new request must appear.