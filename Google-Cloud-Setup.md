# Prerequisites

1. A Google Cloud Platform (GCP) account.
2. A Google Cloud project with the Text-to-Speech API enabled.
3. The Google Cloud SDK installed and initialized.
4. Billing enabled on your GCP project.

# GCP Vercel Integration
- Follow the [GCP Vercel Integration Guide](https://www.gcpvercel.com/docs/usage) to configure GCP for production deployment. \
- Since we are initializing with GCP, we do not need to set `GOOGLE_APPLICATION_CREDENTIALS` manually.

# For local deployment
- Use the [Google Cloud SDK Initialization Guide](https://cloud.google.com/sdk/docs/initializing) to configure your local environment.
\
- Ensure you have vercel CLI installed `(npm i -g vercel)`.

# Testing
- Our web application is serverless in production but to run locally we will be using node.js server  
- Open two terminals:
  1. Run `vercel dev` in one terminal.
  2. Run `npm run dev` in another terminal.

- Our website is hosted at port 5173. To check POST requests, monitor the `vercel dev` terminal for logs and errors.

# Common Issues & Fixes

## Error: `Failed to generate TTS`
   Ensure that the Text-to-Speech API is enabled in GCP. \
   Check if the GCP project is properly initialized.

## Error: `403: Permission denied`
   Verify that the IAM permissions for your GCP account include roles/texttospeech.admin. \
   Run `gcloud auth application-default login `to authenticate properly. \
   Run `gcloud auth application-default print-access-token` to check access token is successfully generated. 


