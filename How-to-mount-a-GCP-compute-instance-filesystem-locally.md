

## How to mount a GCP compute instance filesystem locally using `sshfs`

This guide assumes that:
- you already have an instance set up on GCP that you want to mount locally
- the GCP CLI (`gcloud`) is installed on your local machine 
- you have authenticated locally to your google account `gcloud auth login`


1. make sure your gcloud config is correct for the instance you're trying to access:
```bash
gcloud config configurations list
```
2. make a directory at the location you want to mount the file system, for example:
```bash
mkdir mnt/
mkdir mnt/<boxname>
```
3. populate your ~/.ssh/config file with aliases for the instances in your project using `gcloud compute config-ssh`
4. Download and install sshfs and FuseOSX: https://github.com/osxfuse/osxfuse/wiki/SSHFS#installation
5. mount away!
```bash
sshfs -o IdentityFile=~/.ssh/google_compute_engine \
<username>@<insance-name>.<region>.<project>:/path/to/location \
<path/to/local/mount/folder>
```

### Unmounting:

`umount <path/to/local/mount/folder>`