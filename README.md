# learning-gcp-go

## Prereq

- Download gcloud
- Run `gcloud init`
  - Triggers login and getting credentials for gcloud
- Ran `gcloud services enable run.googleapis.com cloudbuild.googleapis.com`
- Added in code based on link below
- Ran `gcloud functions deploy learning-gcp-go --runtime go125 --entry-point GetUserDetails --trigger-http`
- Ran `curl -X '${GCLOUD_URL}'` 

## Ref

- https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-go-service#local-shell
- https://simonprickett.dev/writing-google-cloud-functions-in-go/
