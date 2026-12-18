# Web Server

An educational Python HTTP server using the standard library. It serves text files, directory indexes/listings, and executes requested Python files through a simple CGI-style handler.

## Setup and usage

Requires Python 3; no third-party packages are needed.

```bash
git clone https://github.com/siaslas/Web-Server.git
cd Web-Server
python3 server.py
```

Open <http://localhost:8080/> for the repository directory listing or <http://localhost:8080/helloworld.py> to run the bundled demonstration script. Start the server in the directory you intend to serve; paths are resolved from its working directory. Stop with Ctrl+C.

The server binds all interfaces on port 8080. Use it only in a trusted local development environment: it executes Python files, has no authentication, and does not enforce a safe document-root boundary. File serving is text-oriented and is not a general binary-file server.
