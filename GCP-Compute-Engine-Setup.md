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

```
(base) ➜  ~ cd google-cloud-sdk 
(base) ➜  google-cloud-sdk gcloud init
Welcome! This command will take you through the configuration of gcloud.

Settings from your current configuration [default] are:
compute:
  region: us-central1
  zone: us-central1-c
core:
  account: amnah.emory@gmail.com
  disable_usage_reporting: 'True'
  project: prime-sign-398402

Pick configuration to use:
 [1] Re-initialize this configuration [default] with new settings 
 [2] Create a new configuration
Please enter your numeric choice:  1

Your current configuration has been set to: [default]

You can skip diagnostics next time by using the following flag:
  gcloud init --skip-diagnostics

Network diagnostic detects and fixes local network connection issues.
Checking network connection...done.                                                
Reachability Check passed.
Network diagnostic passed (1/1 checks passed).

Choose the account you would like to use to perform operations for this 
configuration:
 [1] amnah.emory@gmail.com
 [2] Log in with a new account
Please enter your numeric choice:  1

You are logged in as: [amnah.emory@gmail.com].

Pick cloud project to use: 
 [1] prime-sign-398402
 [2] Enter a project ID
 [3] Create a new project
Please enter numeric choice or text value (must exactly match list item):  1

Your current project has been set to: [prime-sign-398402].

Do you want to configure a default Compute Region and Zone? (Y/n)?  n

Your Google Cloud SDK is configured and ready to use!

* Commands that require authentication will use amnah.emory@gmail.com by default
* Commands will reference project `prime-sign-398402` by default
Run `gcloud help config` to learn how to change individual settings

This gcloud configuration is called [default]. You can create additional configurations if you work with multiple accounts and/or projects.
Run `gcloud topic configurations` to learn more.

Some things to try next:

* Run `gcloud --help` to see the Cloud Platform services you can interact with. And run `gcloud help COMMAND` to get help on any gcloud command.
* Run `gcloud topic --help` to learn about advanced features of the SDK like arg files and output formatting
* Run `gcloud cheat-sheet` to see a roster of go-to `gcloud` commands.
```

testing if everything qqworks fine 
```
(base) ➜  google-cloud-sdk gcloud info
Google Cloud SDK [445.0.0]

Platform: [Mac OS X, arm] uname_result(system='Darwin', node='Amnahs-Laptop.home', release='22.1.0', version='Darwin Kernel Version 22.1.0: Sun Oct  9 20:15:09 PDT 2022; root:xnu-8792.41.9~2/RELEASE_ARM64_T6000', machine='arm64')
Locale: ('en_US', 'UTF-8')
Python Version: [3.9.6 (default, Oct 18 2022, 12:41:40)  [Clang 14.0.0 (clang-1400.0.29.202)]]
Python Location: [/Library/Developer/CommandLineTools/usr/bin/python3]
OpenSSL: [LibreSSL 2.8.3]
Requests Version: [2.25.1]
urllib3 Version: [1.26.9]
Default CA certs file: [/Users/amnahsiddiqa/google-cloud-sdk/lib/third_party/certifi/cacert.pem]
Site Packages: [Disabled]

Installation Root: [/Users/amnahsiddiqa/google-cloud-sdk]
Installed Components:
  gsutil: [5.25]
  core: [2023.09.01]
  bq: [2.0.97]
  gcloud-crc32c: [1.0.0]
System PATH: [/Users/amnahsiddiqa/google-cloud-sdk/bin:/usr/local/bin:/System/Cryptexes/App/usr/bin:/usr/bin:/bin:/usr/sbin:/sbin:/Library/TeX/texbin:/Users/amnahsiddiqa/opt/anaconda3/bin:/Users/amnahsiddiqa/opt/anaconda3/condabin]
Python PATH: [/Users/amnahsiddiqa/google-cloud-sdk/lib/third_party:/Users/amnahsiddiqa/google-cloud-sdk/lib:/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python39.zip:/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9:/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/lib-dynload]
Cloud SDK on PATH: [True]
Kubectl on PATH: [/usr/local/bin/kubectl]

Installation Properties: [/Users/amnahsiddiqa/google-cloud-sdk/properties]
User Config Directory: [/Users/amnahsiddiqa/.config/gcloud]
Active Configuration Name: [default]
Active Configuration Path: [/Users/amnahsiddiqa/.config/gcloud/configurations/config_default]

Account: [amnah.emory@gmail.com]
Project: [prime-sign-398402]

Current Properties:
  [core]
    account: [amnah.emory@gmail.com] (property file)
    disable_usage_reporting: [True] (property file)
    project: [prime-sign-398402] (property file)

Logs Directory: [/Users/amnahsiddiqa/.config/gcloud/logs]
Last Log File: [/Users/amnahsiddiqa/.config/gcloud/logs/2023.09.09/22.25.45.020856.log]

git: [git version 2.37.1 (Apple Git-137.1)]
ssh: [OpenSSH_9.0p1, LibreSSL 3.3.6]


(base) ➜  google-cloud-sdk 
```