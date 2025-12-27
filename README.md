# Blockchain + NFS + iSCSI reference project

Overview
- This project demonstrates a minimal blockchain service that stores metadata about files (SHA256, NFS path, optional iSCSI info).
- Files are saved on a mounted directory (intended to be an NFS mount exported from a separate server/container).
- A host operator can create file-backed iSCSI LUNs that point to files on that NFS share (so other machines can mount the LUN and update/read the contained file). The blockchain records the mapping and file integrity (hash).

Components
- node/ : Go HTTP server implementing a tiny blockchain and upload API.
- docker-compose.yml : brings up an NFS server and the node service (for local dev/testing).
- scripts/create_iscsi_lun.sh : host-side script template using targetcli to expose a file as an iSCSI LUN. Run on the iSCSI target host with root privileges.
- Usage examples shown below.

Prerequisites for production / realistic testing
- Host(s) with root access to run iSCSI target (targetcli / LIO) and mount NFS client.
- Linux kernel with iSCSI target modules or a proper iSCSI target implementation.
- open-iscsi on initiator machines to discover and mount the iSCSI target.
- If deploying in containers, target creation typically must be done on the host (privileged) or on a specially configured VM/container with the required kernel support.

Quickstart (local dev)
1. Start the NFS server and node:
   docker-compose up --build

2. Upload a file to the node:
   curl -F "file=@./example.txt" http://localhost:8080/upload

   The node stores the file under /data (inside container), computes SHA256, and appends a block with metadata:
   - file name, path (NFS path as mounted in container), SHA256, timestamp

3. Inspect the chain:
   curl http://localhost:8080/chain

Expose a file as an iSCSI LUN (host-side)
- The iSCSI target creation must be performed with root on the server that will host the iSCSI target. The LUN's backing file should be located on the exported NFS filesystem (so the backing storage is the NFS server's exported space).
- Use `scripts/create_iscsi_lun.sh` as a template. It calls `targetcli` to create a file-backed backstore and create an iSCSI target and LUN. You must adapt IQNs, sizes, and paths to your environment.

Security notes
- In production: use TLS for the HTTP API, enable authentication (API key / JWT), and protect the blockchain node.
- Protect NFS exports with export restrictions (client IPs, Kerberos if needed) and consider using iSCSI CHAP for initiator authentication.
- Make sure iSCSI LUNs exported from a single backing file are not mounted read/write from multiple initiators unless you have a clustered filesystem and the use-case expects that.

Next steps / production adaptations
- Replace in-memory blockchain with persisted storage (BoltDB / LevelDB / Postgres).
- Add consensus (raft) if you need multi-node trust.
- Add access control and auditing to the storage gateway and iSCSI provisioning.
- Integrate with orchestration (ansible/terraform) for automated LUN provisioning.
