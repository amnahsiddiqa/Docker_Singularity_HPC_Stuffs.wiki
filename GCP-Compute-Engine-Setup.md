Step 1: Create a GCP Account
If you don't already have a GCP account, you can sign up for one at https://cloud.google.com/.

Step 2: Set Up GCP SDK on Your Mac
You'll need the Google Cloud SDK installed on your Mac to interact with GCP resources. You can download and install it from https://cloud.google.com/sdk/docs/install.

```

Download from here https://cloud.google.com/sdk/docs/install
macOS 64-bit
(ARM64, Apple M1 silicon)
```

copy this to home directory  and run 

```
(base) ➜  ~ ./google-cloud-sdk/install.sh
Welcome to the Google Cloud CLI!

To help improve the quality of this product, we collect anonymized usage data
and anonymized stacktraces when crashes are encountered; additional information
is available at <https://cloud.google.com/sdk/usage-statistics>. This data is
handled in accordance with our privacy policy
<https://cloud.google.com/terms/cloud-privacy-notice>. You may choose to opt in this
collection now (by choosing 'Y' at the below prompt), or at any time in the
future by running the following command:

    gcloud config set disable_usage_reporting false

Do you want to help improve the Google Cloud CLI (y/N)?  ?N
Please enter 'y' or 'n':  n


Your current Google Cloud CLI version is: 445.0.0
The latest available version is: 445.0.0

┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                   Components                                                   │
├───────────────┬──────────────────────────────────────────────────────┬──────────────────────────────┬──────────┤
│     Status    │                         Name                         │              ID              │   Size   │
├───────────────┼──────────────────────────────────────────────────────┼──────────────────────────────┼──────────┤
│ Not Installed │ App Engine Go Extensions                             │ app-engine-go                │  4.3 MiB │
│ Not Installed │ Appctl                                               │ appctl                       │ 18.5 MiB │
│ Not Installed │ Artifact Registry Go Module Package Helper           │ package-go-module            │  < 1 MiB │
│ Not Installed │ Cloud Bigtable Command Line Tool                     │ cbt                          │ 10.8 MiB │
│ Not Installed │ Cloud Bigtable Emulator                              │ bigtable                     │  6.7 MiB │
│ Not Installed │ Cloud Datastore Emulator                             │ cloud-datastore-emulator     │ 36.2 MiB │
│ Not Installed │ Cloud Firestore Emulator                             │ cloud-firestore-emulator     │ 42.5 MiB │
│ Not Installed │ Cloud Pub/Sub Emulator                               │ pubsub-emulator              │ 61.2 MiB │
│ Not Installed │ Cloud Run Proxy                                      │ cloud-run-proxy              │ 11.4 MiB │
│ Not Installed │ Cloud SQL Proxy                                      │ cloud_sql_proxy              │  7.3 MiB │
│ Not Installed │ Google Container Registry's Docker credential helper │ docker-credential-gcr        │          │
│ Not Installed │ Kustomize                                            │ kustomize                    │  7.4 MiB │
│ Not Installed │ Log Streaming                                        │ log-streaming                │ 11.9 MiB │
│ Not Installed │ Minikube                                             │ minikube                     │ 32.9 MiB │
│ Not Installed │ Nomos CLI                                            │ nomos                        │ 28.0 MiB │
│ Not Installed │ On-Demand Scanning API extraction helper             │ local-extract                │ 13.7 MiB │
│ Not Installed │ Skaffold                                             │ skaffold                     │ 22.4 MiB │
│ Not Installed │ Terraform Tools                                      │ terraform-tools              │ 63.6 MiB │
│ Not Installed │ anthos-auth                                          │ anthos-auth                  │ 19.2 MiB │
│ Not Installed │ config-connector                                     │ config-connector             │ 55.6 MiB │
│ Not Installed │ enterprise-certificate-proxy                         │ enterprise-certificate-proxy │  6.1 MiB │
│ Not Installed │ gcloud Alpha Commands                                │ alpha                        │  < 1 MiB │
│ Not Installed │ gcloud Beta Commands                                 │ beta                         │  < 1 MiB │
│ Not Installed │ gcloud app Java Extensions                           │ app-engine-java              │ 65.1 MiB │
│ Not Installed │ gcloud app PHP Extensions                            │ app-engine-php               │ 21.9 MiB │
│ Not Installed │ gcloud app Python Extensions                         │ app-engine-python            │  8.5 MiB │
│ Not Installed │ gcloud app Python Extensions (Extra Libraries)       │ app-engine-python-extras     │ 27.3 MiB │
│ Not Installed │ gke-gcloud-auth-plugin                               │ gke-gcloud-auth-plugin       │  7.4 MiB │
│ Not Installed │ kpt                                                  │ kpt                          │ 14.6 MiB │
│ Not Installed │ kubectl                                              │ kubectl                      │  < 1 MiB │
│ Not Installed │ kubectl-oidc                                         │ kubectl-oidc                 │ 19.2 MiB │
│ Not Installed │ pkg                                                  │ pkg                          │          │
│ Installed     │ BigQuery Command Line Tool                           │ bq                           │  1.6 MiB │
│ Installed     │ Cloud Storage Command Line Tool                      │ gsutil                       │ 11.3 MiB │
│ Installed     │ Google Cloud CLI Core Libraries                      │ core                         │ 21.7 MiB │
│ Installed     │ Google Cloud CRC32C Hash Tool                        │ gcloud-crc32c                │  1.2 MiB │
└───────────────┴──────────────────────────────────────────────────────┴──────────────────────────────┴──────────┘
To install or remove components at your current SDK version [445.0.0], run:
  $ gcloud components install COMPONENT_ID
  $ gcloud components remove COMPONENT_ID

To update your SDK installation to the latest version [445.0.0], run:
  $ gcloud components update


Modify profile to update your $PATH and enable shell command completion?

Do you want to continue (Y/n)?  Y

The Google Cloud SDK installer will now prompt you to update an rc file to bring the Google 
Cloud CLIs into your environment.

Enter a path to an rc file to update, or leave blank to use [/Users/amnahsiddiqa/.zshrc]:  
Backing up [/Users/amnahsiddiqa/.zshrc] to [/Users/amnahsiddiqa/.zshrc.backup].
[/Users/amnahsiddiqa/.zshrc] has been updated.

==> Start a new shell for the changes to take effect.


For more information on how to get started, please visit:
  https://cloud.google.com/sdk/docs/quickstarts


(base) ➜  ~ 
```

Step 3: Authenticate with GCP
Open a terminal on your Mac and run the following command to authenticate with your GCP account: