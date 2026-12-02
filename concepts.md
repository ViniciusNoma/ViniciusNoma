<p align="right"><sub><b>English</b> &nbsp;·&nbsp; <a href="concepts.pt-BR.md">Português</a></sub></p>

# Concepts index

Find how I handled a specific problem. Each entry links to the code that does it, not just to a repository. Repositories are also tagged with these concepts as GitHub topics, so the topic links on my profile always list every repository that covers them.

[← Back to profile](README.md)

## Concurrency

- **Thread-safe shared state:** in-memory storage guarded by `sync.RWMutex` (readers in parallel, writers exclusive). → [`memory.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/memory/memory.go)
- **Race detection on every run:** all tests run with Go's race detector (`go test -race`). → [`Makefile`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/Makefile)
- **Parallel uploads without coordination:** multipart parts can be sent in any order or in parallel; ordering is checked only at completion. → [`ValidateCompleteParts`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/domain/multipart.go)

## Idempotency and retries

- **Retry-safe completion:** completing a multipart upload twice (e.g. after a lost response) returns the stored file instead of failing. → [`alreadyCompleted`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/multipart.go)
- **Idempotent deletes at the storage layer**, with the "404 for a missing file" rule kept in the application. → [`Files.Delete`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/files.go)

## Data integrity

- **No silent gaps:** parts must be exactly `1..N`; checking only the count lets a file miss a part. → [`ValidateCompleteParts`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/domain/multipart.go)
- **Content checked after assembly:** files that do not match the declared type are deleted. → [`verifyContent`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/multipart.go)
- **Abandoned uploads cleaned up** by a bucket lifecycle rule. → [`ConfigureAbortIncompleteUploads`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/multipart.go)

## Security on input

- **Content type from bytes, not from the client:** magic-byte sniffing; HTML renamed to `.png` is rejected. → [`detectContentType`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/files.go)
- **Server-generated keys:** random ID plus the extension of the detected type, so no path traversal or guessable keys. → [`NewKey`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/domain/file.go)
- **Size limits before reading the body** (`http.MaxBytesReader`) and strict JSON (unknown fields rejected). → [`handler.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/handler.go) · [`multipart.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/multipart.go)
- **No internal details in errors:** domain errors map to status codes; anything else is a logged 500. → [`statusFor`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/handler.go)

## Architecture

- **Ports owned by their consumer** (`FileStorage`, `MultipartStorage`), with S3 and in-memory adapters. → [`ports.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/usecase/ports.go)
- **Composition root** choosing the adapter from configuration (`STORAGE_DRIVER`), plus graceful shutdown. → [`main.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/cmd/api/main.go)
- **Large files without passing through the API:** presigned part URLs, the client sends bytes straight to the storage. → [`PresignUploadPart`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/multipart.go)

## Testing strategy

- **Contract tests that keep fakes honest:** one suite runs against the in-memory fake and a real S3 (parts sent through real presigned PUTs). → [`storagetest`](https://github.com/ViniciusNoma/go-s3-upload-api/tree/main/internal/storagetest)
- **API contract enforced by tests:** every HTTP test response is validated against `openapi.yaml`. → [`contract_test.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/httpapi/contract_test.go)
- **Integration tests with throwaway containers** (Testcontainers + RustFS). → [`s3_integration_test.go`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/s3_integration_test.go)
- **End to end in CI:** a smoke script and the Postman collection (Newman) against the Docker Compose stack. → [`ci.yml`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/.github/workflows/ci.yml)

## Error handling across boundaries

- **Infrastructure errors translated into domain errors** (`NoSuchKey`, `NoSuchUpload`, `EntityTooSmall`). → [`mapErr`](https://github.com/ViniciusNoma/go-s3-upload-api/blob/main/internal/adapter/storage/s3store/s3.go)
