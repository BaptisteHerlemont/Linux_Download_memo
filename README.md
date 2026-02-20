# Cheat sheet - download files on Linux

Goal: a quick memo of commands to download/fetch files, with useful options, use cases, and specifics.

## 1) curl
Use cases:
- Download a file over HTTP/HTTPS

Basic commands (examples, options only):
- Download a file: `curl -L -O URL`
- Download and save under a different name: `curl -L -o new_name.ext URL`

Useful options:
- `-L` : follow HTTP redirects
- `-O` : save with the remote file name
- `-o <file>` : save with a chosen name

Specifics:
- By default, no progress bar in non-interactive mode. Use `-#` for a compact progress bar.

Examples:
- `curl -L -O https://example.com/file.zip`
- `curl -L -o archive.zip https://example.com/file.zip`

## 2) wget
Use cases:
- Robust downloads (retries, resume)
- Simple mirroring of a site or directory

Basic commands (examples, options only):
- Download a file: `wget URL`
- Download and save under a different name: `wget -O new_name.ext URL`

Useful options:
- `-O <file>` : output to a fixed name
- `-q` : quiet

Specifics:
- Very handy for simple mirroring.
- Less convenient than curl for fine-grained header handling.

Examples:
- `wget https://example.com/file.zip`
- `wget -O archive.zip https://example.com/file.zip`

## 3) rsync
Use cases:
- Copy files from an SSH server
- Incremental sync (only copies differences)

Basic command:
- `rsync -avz user@host:/path/ /local/`

Useful options:
- `-a` : archive mode (permissions, dates)
- `-v` : verbose
- `-z` : compression
- `--partial --progress` : resume + progress
- `--include/--exclude` : filter

Specifics:
- Very efficient for updates.
- Requires SSH access.

Examples:
- `rsync -avz user@host:/data/file.zip ./`

## 4) scp
Use cases:
- Quick copy of a file to/from an SSH server

Basic commands:
- Local to server: `scp ./file user@host:/path/`
- Server to local: `scp user@host:/path/file ./`

Useful options:
- `-P 2222` : SSH port
- `-r` : copy a directory

Specifics:
- Simple, but not incremental like rsync.
