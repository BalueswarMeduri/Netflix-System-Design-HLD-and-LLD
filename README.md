# Netflix – System Design (HLD & LLD)

A system design of a Netflix-like video upload system that allows authorized content providers to upload large video files efficiently using AWS S3 Multipart Upload.

## 📑 Table of Contents

1. [Functional Requirements](#1-functional-requirements)
2. [Non-Functional Requirements](#2-non-functional-requirements)
3. [High-Level Design (HLD)](#3-high-level-design-hld)
4. [Upload Design Decision](#4-upload-design-decision)
5. [File Upload Flow](#5-file-upload-flow)
6. [Failure Handling](#6-failure-handling)
7. [Idempotency](#7-idempotency)
8. [Kafka Integration](#8-kafka-integration)
9. [Database Design](#9-database-design)

---

## 1. Functional Requirements

These describe what our Netflix video upload system should do.

- **Upload Video:** Authorized users should be able to upload large video files to the system.
- **Multipart Upload:** Large videos should be divided into smaller chunks and uploaded independently.
- **Resume Upload:** Users should be able to resume an interrupted upload without uploading the entire video again.
- **Upload Verification:** The system should verify all uploaded chunks before completing the upload.

## 2. Non-Functional Requirements

These describe how well our system should work.

- **Scalability:** The system should support large video uploads from multiple users simultaneously.
- **High Availability:** The upload service should remain available with minimal downtime.
- **Performance:** Video uploads should happen efficiently, with minimal latency.
- **Reliability:** Failed chunks should be retryable without losing successfully uploaded chunks.

## 3. High-Level Design (HLD)

The following diagram represents the overall architecture of our Netflix video upload system.

<img width="1565" height="722" alt="image" src="https://github.com/user-attachments/assets/af9c6287-6608-4a28-94f1-898a995cfc0a" />


## 4. Upload Design Decision

**Question: Who should upload the video to S3 – the Client or the Server?**

We have two approaches:

### Approach 1: Server-side Upload

In this approach:

1. The client sends the entire video file to our backend server.
2. The server receives the video.
3. The server uploads the video to AWS S3.

**Disadvantages:**

- The entire video travels through our backend servers.
- This increases server bandwidth and infrastructure costs.
- It puts additional load on backend servers.
- It adds an extra step to the upload process.

### Approach 2: Client-side Upload (Our Choice)

In this approach, the client uploads video chunks directly to AWS S3 using pre-signed URLs.

**Advantages:**

- The video does not need to pass through our backend servers.
- Reduces backend bandwidth and server load.
- Supports large video uploads using multipart upload.
- Allows multiple chunks to be uploaded independently.
- Failed chunks can be retried without uploading the entire video again.

**Design Decision:** We choose client-side upload because it reduces backend workload and allows large videos to be uploaded directly to S3.

However, the backend is still responsible for managing upload sessions, permissions, chunk configuration, and upload completion.

## 5. File Upload Flow

Let's understand how the system works when a content provider uploads a large video.

### Step 1: Initiate Upload

1. The client sends an upload request to the API Gateway.
2. The request includes an Idempotency Key to prevent duplicate upload sessions.
3. The API Gateway forwards the request to the Upload Service.

### Step 2: Permission and Storage Checks

1. The Upload Service calls the Permission Service.
2. The Permission Service checks whether the user is authorized to upload the video.
3. It also checks the available storage quota and upload restrictions.
4. If all checks pass, the upload process continues.

### Step 3: Create Upload Session

1. The Upload Service generates a unique Session ID.
2. It sends a Multipart Upload initiation request to AWS S3.
3. S3 returns a unique Upload ID.
4. The Upload Service stores the Session ID and Upload ID mapping in the Metadata DB.

### Step 4: Decide Chunk Size

The Upload Service decides:

- Total number of chunks.
- Size of each chunk.

We use multipart upload because uploading a very large video in a single request can take a long time and makes recovery difficult when a connection fails.

Dividing the video into smaller chunks allows us to upload parts independently and retry failed parts.

### Step 5: Generate Pre-signed URLs

1. The Upload Service generates pre-signed URLs for each chunk.
2. These URLs allow the client to upload chunks directly to S3 without exposing AWS credentials.
3. The Upload Service sends the Session ID and pre-signed URLs to the client.

### Step 6: Client Uploads Video Chunks

1. The client divides the video into chunks based on the configured chunk size.
2. It uploads each chunk directly to AWS S3 using its corresponding pre-signed URL.
3. S3 returns an ETag for every successfully uploaded part.
4. The client collects the part numbers and their corresponding ETags.

### Step 7: Verify and Complete Upload

1. After uploading all chunks, the client sends the Session ID, part numbers, and ETags to the Upload Service.
2. The Upload Service retrieves the corresponding Upload ID from the Metadata DB.
3. It verifies the uploaded parts against S3 using the ListParts API where required.
4. If all expected parts are present and valid, the Upload Service calls the CompleteMultipartUpload API.
5. S3 combines all the uploaded chunks into the final video.
6. The Metadata DB is updated with the upload status as COMPLETED.

## 6. Failure Handling

We need to handle failures during large video uploads.

**Scenario: What happens if some video chunks fail to upload?**

Imagine a content provider is uploading a 10 GB video divided into multiple chunks.

Suppose 7 chunks are successfully uploaded, but the internet connection fails while uploading the remaining chunks.

We should not ask the user to upload the entire video again.

Instead, we use the existing upload session to resume the upload.

### How does it work?

1. The client reconnects and sends the existing Session ID to the Upload Service.
2. The Upload Service retrieves the corresponding Upload ID from the Metadata DB.
3. It calls the S3 ListParts API to identify which chunks have already been uploaded.
4. It compares the uploaded parts with the expected parts.
5. The Upload Service generates new pre-signed URLs for the missing chunks.
6. These URLs are returned to the client.
7. The client uploads only the missing chunks.

This allows us to resume failed uploads without uploading the entire video again.

## 7. Idempotency

An Idempotency Key is used to prevent duplicate operations when clients retry the same upload request.

**Example:**

1. The client sends an upload request with an Idempotency Key.
2. The Upload Service creates an upload session.
3. Due to a network issue, the client does not receive the response.
4. The client retries the same request with the same Idempotency Key.
5. The Upload Service checks whether that key was already used by the same user for the same operation.
6. If an upload session already exists, it returns the existing session details instead of creating another upload session.

This prevents duplicate upload sessions when the same request is retried.

## 8. Kafka Integration

We use Kafka to support asynchronous communication with downstream services.

After the video upload is successfully completed:

1. The upload status is updated to COMPLETED in the Metadata DB.
2. An upload-completed event is published to Kafka.
3. Downstream services can consume this event and start their respective processing tasks.

**Why Kafka?**

- Decouples the upload service from downstream processing services.
- Supports asynchronous event processing.
- Allows multiple consumers to process upload events independently.
- Helps handle large volumes of upload events.

**Important:** Kafka carries upload-related events and metadata, not the actual video file chunks. The video content remains stored in AWS S3.

The detailed video processing and transcoding pipeline is outside the scope of this upload design.

## 9. Database Design

We use a NoSQL database to store upload metadata and session information.

The actual video content is stored in AWS S3, while the Metadata DB maintains the information required to manage each upload.

### Upload Metadata

| Field | Description |
|---|---|
| session_id | Unique application-level upload session ID |
| upload_id | S3 Multipart Upload ID |
| user_id | ID of the content provider |
| video_name | Original video file name |
| file_size | Total size of the video |
| chunk_size | Size of each chunk |
| total_chunks | Total number of chunks |
| object_key | S3 object key where the final video is stored |
| status | INITIATED / UPLOADING / COMPLETED / FAILED |
| created_at | Upload creation timestamp |
| completed_at | Upload completion timestamp |

### Important Notes

- **Session ID:** Generated by our application to identify an upload session.
- **Upload ID:** Generated by AWS S3 to identify a Multipart Upload.
- **ETag:** Returned by S3 for each successfully uploaded part and used during upload completion. It should not automatically be treated as an MD5 checksum.
- **Pre-signed URL:** Allows the client to upload video chunks directly to S3 without exposing AWS credentials.
- **Metadata DB:** Stores the mapping between Session ID and Upload ID, along with upload details.
- **AWS S3:** Stores the actual video content.
- **Kafka:** Handles upload-completed events for downstream asynchronous processing.

---

**Project Status:** System Design – Work in Progress 🚀

More details, including video processing, transcoding, download architecture, database schema, LLD, and additional failure-handling mechanisms, will be added as the project progresses.
