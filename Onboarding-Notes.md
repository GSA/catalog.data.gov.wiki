### Deploying to Cloud.gov

To manually deploy this application to a sandbox on cloud.gov will require some changes the manifest, among them deploying SOLR as a dockerized standalone application rather than a service as it is currently configured in `main`. 

To start, you will want to checkout the [`cloud-dot-gov-onboarding-changes`](https://github.com/GSA/catalog.data.gov/tree/cloud-dot-gov-sandbox-onboarding-changes) branch.

Follow the steps outlined [here](https://github.com/gsa/catalog.data.gov#deploying-to-cloudgov) with some minor additions:

1. When running the `vendor-requirements.sh` script for the first time, pass in `build` as an argument to pull down all the dependencies locally. 
2. To push solr as a separate service, once you have completed Step 1, you will run `cf push ((appname))-solr --vars-file vars.yml`
3. When creating the user-provided-service secrets, [these instructions here](https://github.com/GSA/data.gov/wiki/cloud.gov#secrets-management) will help you grab the correct info from an application running in  the `gsa-datagov` org and `development` space and push it into a file.
    1. run `cf cups` to create, insead of `uups`: `cf cups ((appname))-secrets -p ((path-to-your-local-secrets-file))`
