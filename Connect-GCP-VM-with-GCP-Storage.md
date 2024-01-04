
## Connect GCP VM with GCP Storage 
```
# inside VM 
gcloud init #
# could o it directly on console and then use the name for copying ; works fine 
gcloud storage buckets create gs://testpmodbucket
#for more control i could use following 
#gcloud storage buckets create gs://BUCKET_NAME --project=PROJECT_ID --default-storage-class=STORAGE_CLASS --location=BUCKET_LOCATION --uniform-bucket-level-access
# Works same way for local versus remote storage
# gcloud storage cp Desktop/kitten.png gs://my-awesome-bucket
gsutil cp -r /home/amnah_cchmc gs://testpmodbucket
```