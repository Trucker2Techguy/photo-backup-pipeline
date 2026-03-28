# photo-backup-pipeline

# 📸 Photo Backup Pipeline (iPhone → AWS S3)

## Overview

Designed and implemented a personal data pipeline to extract, normalize, and securely store iPhone photos in AWS S3. The solution handles inconsistent metadata, bulk file processing, and secure cloud access using IAM.

---

## 🔧 Technologies Used

* AWS S3 (object storage)
* AWS IAM (access control)
* AWS CLI (command-line interface)
* ExifTool (metadata extraction & renaming)
* Windows PowerShell
* iCloud (source system)

---

## 🧱 Architecture

```
iPhone Photos (Album)
        ↓
iCloud (sync layer)
        ↓
Local PC (data processing)
        ↓
AWS S3 (durable storage)
```

---

## 🚀 Implementation Steps

### 1. Data Extraction

* Exported ~1800 photos/videos from iCloud web interface
* Handled iCloud limitations (batch download limits, inconsistent ordering)
* Consolidated files into a local working directory:

  ```
  C:\Photos\Andrew\
  ```

---

### 2. Data Cleaning & Normalization

* Identified inconsistent file naming (`IMG_####`, mixed formats)
* Used ExifTool to rename files based on metadata:

#### Primary pass (photos)

* Used `DateTimeOriginal` (photo capture timestamp)

#### Fallback pass (videos / missing metadata)

* Used `CreateDate` or `FileModifyDate`

#### Final naming format:

```
Andrew_YYYY-MM-DD_HH-MM-SS.jpg
```

* Ensured:

  * chronological sorting
  * unique filenames
  * consistent naming convention

---

### 3. Handling Dirty Data

* Discovered inconsistent or missing EXIF metadata
* Applied multi-pass renaming strategy:

  * primary → fallback fields
* Accepted minor edge-case inconsistencies (~5%)

---

### 4. Cloud Upload (AWS S3)

* Created S3 bucket for storage
* Used AWS CLI for reliable bulk upload:

```powershell
aws s3 sync "C:\Photos\Andrew" s3://andrew-photos-from-jaimes-phone/
```

* Avoided browser upload limitations (timeouts, failures)

---

### 5. Access Control (IAM)

* Created IAM user for programmatic access
* Configured access keys via AWS CLI
* Attached S3 permissions:

  * `AmazonS3FullAccess` (initial setup)

---

### 6. Debugging & Troubleshooting

* Resolved:

  * CLI not recognized (PATH issue)
  * AccessDenied (missing IAM permissions)
  * InvalidAccessKeyId (credential mismatch)
  * PowerShell variable parsing issues

---

### 7. Data Cleanup in S3

* Identified duplicate objects caused by renaming
* Used pattern-based filtering to remove old files:

  * `IMG_*` variants
* Learned S3 behavior:

  * no true rename (copy + delete model)
  * case-sensitive object keys

---

### 8. Security Practices

* Rotated exposed access keys immediately
* Avoided use of root account
* Used IAM user for all operations

---

## ✅ Results

* Successfully processed ~1800 files (~1.8 GB)
* Achieved:

  * consistent naming convention
  * chronological ordering
  * secure cloud storage
* Eliminated duplicates and inconsistent filenames
* Built a repeatable workflow for future uploads

---

## 💡 Key Learnings

* Object storage systems (S3) do not support native renaming
* Metadata in real-world datasets is often inconsistent
* CLI tools are more reliable than web interfaces for bulk operations
* IAM permissions are critical (authentication vs authorization)
* Case sensitivity matters in cloud object storage

---

## 🔄 Future Improvements

* Automate pipeline (PowerShell or Python script)
* Implement hash-based deduplication
* Create private photo viewer (S3 + CloudFront)
* Apply least-privilege IAM policies
* Automate incremental uploads

---

## 📌 Summary

This project demonstrates hands-on experience with:

* data ingestion and transformation
* cloud storage (AWS S3)
* access control (IAM)
* command-line tooling
* real-world troubleshooting

---

## 🧠 Resume Bullet (Short Version)

> Built a local-to-cloud photo ingestion pipeline using AWS S3, including metadata normalization with ExifTool, bulk file processing, and secure IAM-based access control.
