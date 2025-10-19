# Netserve

**One-line summary**

Netserve is a lightweight command-line client and complementary Flask server for chunked file uploads, secure user accounts, and robust file sharing. It is engineered to make cloud storage more decentralized: multiple users can upload files with identical filenames without collision, and owners can share or revoke access.

---

## Overview

This wiki page is the canonical primer for developers and operators. It covers installation, core concepts, example workflows, API reference, and troubleshooting. The goal is to help you become productive quickly and to provide an auditable record of the system's behavior and expectations.

Key capabilities

* Chunked, resumable uploads (90 MB chunk size by default)
* Per-file ownership and shareable access control
* Safe on-disk storage that prevents filename collisions across users
* Simple CLI client (`netserve`) with commands: `serve`, `create`, `login`, `upload`, `list`, `share`, `delete`, `download`

Terminology (select)

* **Provenance**: metadata recording who uploaded a file and when; important for audits and accountability.
* **Throughput**: the rate at which data moves through the system; chunking helps optimize throughput for large files.
* **Idempotent operation**: an operation that can be repeated without changing the result beyond the initial application (for example `init_upload` returns a file id; uploading identical chunks twice should not corrupt final assembly).

---

## Quickstart — Server (development)

1. Install Python dependencies (use virtualenv recommended):

```bash
python3 -m venv venv
source venv/bin/activate
pip install flask werkzeug
```

2. Run the server (development mode):

```bash
python server.py
```

Server defaults to `0.0.0.0:5000`. Production deployments should run behind a WSGI server (gunicorn, uWSGI) and use HTTPS.

---

## Quickstart — Client (build)

Compile the client `netserve` (requires libcurl):

```bash
# Debian/Ubuntu prerequisites
sudo apt install build-essential pkg-config libcurl4-openssl-dev

g++ -std=c++17 -O2 -Wall -Wextra netserve.cpp -o netserve $(pkg-config --cflags --libs libcurl)
```

Make the binary globally available for convenience:

```bash
mkdir -p ~/.local/bin
mv netserve ~/.local/bin/
export PATH="$HOME/.local/bin:$PATH"  # add to ~/.profile for persistence
```

---

## Client Usage Examples

Save credentials (local):

```bash
netserve login alice password123
```

Set server URL (persisted locally):

```bash
netserve serve http://192.168.1.100:5000
```

Upload a file (client will chunk automatically):

```bash
netserve upload ./video.mp4
```

List your files (human readable sizes shown):

```bash
netserve list
```

Share a file by id or filename with another user:

```bash
netserve share abcdef12 username
```

Delete a file (owner only):

```bash
netserve delete abcdef12
```

Download a file (saved to `~/Downloads` by default):

```bash
netserve download report.pdf
```

---

## API Reference (essential endpoints)

This project intentionally keeps the HTTP API small and predictable. All endpoints below (except `/api/user/create`) use Basic Auth.

* `POST /api/user/create` — create a new user. Payload: `{ "username":..., "password":... }`.
* `POST /api/upload/init` — initialize an upload. Payload: `{ "filename":"name.ext", "total_size": 12345 }`. Returns `{ "file_id": "..." }`.
* `POST /api/upload/chunk` — multipart form upload of a chunk. Fields: `file_id`, `chunk_index`, `total_chunks` (optional), `filename` (optional). File field name: `chunk`.
* `GET /api/files` — list completed files owned by caller; returns a JSON array of `{ file_id, filename, size }`.
* `GET /api/files/shared` — list files visible to caller (owned or shared); includes `owner` and `shared_with`.
* `GET /api/download/<filename>` — downloads a file by visible filename for which the caller has permission.
* `GET /api/download_by_id/<file_id>` — unambiguous download by file_id (recommended for scripts).
* `POST /api/file/share` — share a file: `{ "file_id": "...", "share_with":"otheruser" }`.
* `DELETE /api/file/<file_id>` — delete a file (owner only).

Notes: responses are JSON and include helpful error messages and HTTP status codes.

---

## Storage model

To prevent collisions when many users upload files with identical visible filenames, Netserve stores assembled files on disk using a `stored_filename` that is guaranteed to be unique (for example, `file_id_originalname`). The public API and listings continue to expose the original `final_filename` so the user experience remains intuitive.

Metadata (`metadata.json`) maintains a small record per file including: `file_id`, `owner`, `filename` (submitted name), `final_filename`, `stored_filename`, `assembled`, `expected_chunks`, `shared_with` and optional timestamps. This enables auditability and administrative inspection.

---

## Security and operational considerations

* Use HTTPS in production to protect credentials in transit. Basic Auth is simple but should be used over TLS only.
* Credentials are hashed on the server using `werkzeug.security.generate_password_hash`.
* Server-side checks ensure only owners or explicitly shared users can download or delete files.
* File permissions: assembled files are stored under the `uploads/complete` directory; ensure correct filesystem permissions for your deployment model.
* For high-throughput or large-file workloads, monitor disk IO and configure chunk size appropriately. Chunking trades off memory footprint for throughput.

---

## Troubleshooting

* `413 Chunk too large`: client attempted to upload a chunk larger than 90 MB. The client is designed to split into 90 MB parts by default.
* `403 Invalid credentials`: verify username/password and ensure the client uses Basic Auth.
* `file not found on server` when downloading: verify the caller has access to that file (owner or shared) and that the file finished assembling.

---

## Contributing

Contributions are welcome. Typical workflows:

1. Fork the repository.
2. Create a branch for your change.
3. Submit a pull request with a clear description and reference to any issue you address.

Please include unit tests or reproducible manual test steps for server logic changes, and code comments for nontrivial concurrency logic (assembly, locks, and metadata updates).

---

## License

Choose a license that matches your intent. Example choices: MIT, Apache 2.0, or GPL. Add a `LICENSE` file to the repo root and update this wiki with the selected license.

---

## Next steps and roadmap ideas

* Integrate `nlohmann/json` into the C++ client for robust JSON parsing.
* Add `download_by_id` to the client for unambiguous downloads in automation scripts.
* Add upload resume and verification (checksums) for integrity guarantees.
* Consider server-side quota, retention policy, and audit logs for enterprise readiness.

---

If you want, I can also create additional wiki pages for `API Reference` (detailed), `Architecture` (diagrams), `Admin Guide` (deploying behind gunicorn/nginx and backup strategies), or `Developer Guide` (how to run unit tests and add features). Which page should I create next?
