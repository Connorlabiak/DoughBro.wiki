## What secrets does the app store?
DoughBro deals with a few different secrets for different purposes:
* Plaid has a secret which backend uses to create access tokens. Access tokens are used to sync transactions.
  * The local dev environment stores this in secrets.json
  * The deployed versions hold this from Google Secrets and set them through Google Cloud Run
* Firebase has a bunch of secrets/info in different places
  * The Frontend stores several Firebase variables for the client. This is mainly for auth.
  * The Backend stores the actual Firebase secret locally in secrets.json
  * The Google Cloud Run deployment sets these variables automatically because GCR and Firebase communicate themselves.
