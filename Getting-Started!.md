# Netserve

**One-line summary**

Netserve is a lightweight command-line client and complementary Flask server for chunked file uploads, secure user accounts, and robust file sharing. It is engineered to make cloud storage more decentralized: multiple users can upload files with identical filenames without collision, and owners can share or revoke access.

---

## Overview

This wiki page should go over most things about the project and is intended to be updated regularly.

Key capabilities

* Chunked, resumable uploads (90 MB chunk size by default)
* Per-file ownership and shareable access control
* Safe on-disk storage that prevents filename collisions across users
* Simple CLI client (`netserve`) with commands: `server`, `create`, `login`, `upload`, `list`, `share`, `delete`, `download`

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

## How To Use The Client

Save credentials (local):

```bash
netserve login <username> <password>
```

Set server URL (persisted locally):

```bash
netserve server <URL>
```

Upload a file (client will chunk automatically):

```bash
netserve upload <directory>
```

List your files (human readable sizes shown):

```bash
netserve list
```

Share a file by id or filename with another user:

```bash
netserve share <file> <username>
```

Delete a file (owner only):

```bash
netserve delete <file>
```

Download a file (saved to `~/Downloads` by default):

```bash
netserve download <file>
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

MIT License

Copyright (c) 2025 Seth Jones

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

