# gcloud storage Cheat Sheet

A comprehensive reference for Google Cloud Storage CLI commands using the modern `gcloud storage` command set (recommended over the legacy `gsutil`).

## Setup & Configuration

```bash
# Authenticate
gcloud auth login

# Set default project
gcloud config set project PROJECT_ID

# View current config
gcloud config list
```

## Buckets

```bash
# Create a bucket
gcloud storage buckets create gs://BUCKET_NAME --location=US

# Create with storage class
gcloud storage buckets create gs://BUCKET_NAME --location=US --default-storage-class=NEARLINE

# List all buckets
gcloud storage buckets list

# Describe a bucket
gcloud storage buckets describe gs://BUCKET_NAME

# Delete a bucket (must be empty)
gcloud storage buckets delete gs://BUCKET_NAME

# Update bucket settings (e.g., versioning)
gcloud storage buckets update gs://BUCKET_NAME --versioning
gcloud storage buckets update gs://BUCKET_NAME --no-versioning

# Set uniform bucket-level access
gcloud storage buckets update gs://BUCKET_NAME --uniform-bucket-level-access
```

## Uploading & Downloading Objects

```bash
# Upload a file
gcloud storage cp ./local-file.txt gs://BUCKET_NAME/

# Upload a directory recursively
gcloud storage cp -r ./local-dir gs://BUCKET_NAME/remote-dir

# Download a file
gcloud storage cp gs://BUCKET_NAME/file.txt ./local-file.txt

# Download a directory recursively
gcloud storage cp -r gs://BUCKET_NAME/remote-dir ./local-dir

# Copy between buckets
gcloud storage cp gs://SRC_BUCKET/file.txt gs://DEST_BUCKET/

# Multi-threaded parallel upload (large files/many files)
gcloud storage cp -r ./big-dir gs://BUCKET_NAME/ --recursive
```

## Listing & Inspecting Objects

```bash
# List objects in a bucket
gcloud storage ls gs://BUCKET_NAME

# List recursively (all objects, nested)
gcloud storage ls -r gs://BUCKET_NAME/**

# List with details (size, date)
gcloud storage ls -l gs://BUCKET_NAME

# Get object metadata
gcloud storage objects describe gs://BUCKET_NAME/file.txt
```

## Moving, Renaming & Deleting

```bash
# Move/rename an object
gcloud storage mv gs://BUCKET_NAME/old-name.txt gs://BUCKET_NAME/new-name.txt

# Move between buckets
gcloud storage mv gs://SRC_BUCKET/file.txt gs://DEST_BUCKET/file.txt

# Delete a single object
gcloud storage rm gs://BUCKET_NAME/file.txt

# Delete multiple objects (wildcard)
gcloud storage rm gs://BUCKET_NAME/*.log

# Delete recursively (objects + "folders")
gcloud storage rm -r gs://BUCKET_NAME/folder/
```

## Syncing (rsync equivalent)

```bash
# Sync local directory to bucket
gcloud storage rsync ./local-dir gs://BUCKET_NAME/remote-dir

# Sync bucket to local directory
gcloud storage rsync gs://BUCKET_NAME/remote-dir ./local-dir

# Sync and delete extraneous files at destination
gcloud storage rsync ./local-dir gs://BUCKET_NAME/remote-dir --delete-unmatched-destination-objects

# Recursive sync (subdirectories)
gcloud storage rsync -r ./local-dir gs://BUCKET_NAME/remote-dir
```

## Permissions & IAM

```bash
# View IAM policy for a bucket
gcloud storage buckets get-iam-policy gs://BUCKET_NAME

# Add a role binding (e.g., viewer)
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member=user:someone@example.com \
  --role=roles/storage.objectViewer

# Remove a role binding
gcloud storage buckets remove-iam-policy-binding gs://BUCKET_NAME \
  --member=user:someone@example.com \
  --role=roles/storage.objectViewer

# Make an object publicly readable
gcloud storage objects update gs://BUCKET_NAME/file.txt --add-acl-grant=entity=AllUsers,role=READER
```

## Object Metadata & Attributes

```bash
# Set custom metadata
gcloud storage objects update gs://BUCKET_NAME/file.txt --custom-metadata=key=value

# Set cache control / content type
gcloud storage objects update gs://BUCKET_NAME/file.txt --cache-control="no-cache" --content-type="application/json"

# Set storage class on an object (rewrite)
gcloud storage objects update gs://BUCKET_NAME/file.txt --storage-class=COLDLINE
```

## Signed URLs & Access

```bash
# Generate a signed URL (temporary access)
gcloud storage sign-url gs://BUCKET_NAME/file.txt \
  --private-key-file=key.json \
  --duration=1h
```

## Lifecycle Management

```bash
# Apply a lifecycle policy from a JSON file
gcloud storage buckets update gs://BUCKET_NAME --lifecycle-file=lifecycle.json
```

Example `lifecycle.json`:
```json
{
  "rule": [
    {
      "action": {"type": "Delete"},
      "condition": {"age": 30}
    }
  ]
}
```

## Useful Flags (apply to many commands)

| Flag | Purpose |
|---|---|
| `-r` / `--recursive` | Operate recursively on directories/prefixes |
| `-a` | Include all versions of objects |
| `--dry-run` | Preview an operation without executing it |
| `-q` / `--quiet` | Suppress prompts/output |
| `--billing-project=PROJECT_ID` | Bill requests to a specific project (requester pays) |
| `-v` | Print object versioning/generation info in `ls` |

## Quick Tips

- **`gcloud storage` vs `gsutil`**: `gcloud storage` is the newer, faster, actively developed tool — prefer it for new scripts.
- Use wildcards (`*`, `**`) for pattern matching across objects and "folders."
- For huge transfers, `gcloud storage cp` automatically uses parallel composite uploads/downloads.
- Combine with `gcloud storage rsync --dry-run` to preview sync changes safely before applying them.
