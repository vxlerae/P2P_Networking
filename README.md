# Peer-to-Peer File Sharing System (Seeder–Leecher–Tracker)

## Overview

This project is a simplified peer-to-peer (P2P) file sharing system implemented in Python. It simulates how distributed systems like torrent networks work using three main components:

* **Seeder**: Shares files with other peers
* **Leecher**: Requests and downloads files
* **Tracker**: Maintains a list of available seeders for each file

The system uses **UDP for communication with the tracker** and **TCP for file transfer between peers**.

---

## Architecture

The system is composed of three main parts:

### 1. Tracker

* Maintains a registry of active seeders
* Maps filenames to available peer addresses
* Handles:

  * `REGISTER` requests from seeders
  * `Request <filename>` from leechers
* Returns a list of available seeders for a file

---

### 2. Seeder

* Registers itself with the tracker
* Listens for incoming connections from leechers
* Sends requested files over TCP
* Periodically responds to tracker “alive” checks

Key responsibilities:

* File registration with tracker (UDP)
* File transfer (TCP)
* Peer availability updates

---

### 3. Leecher

* Requests file availability from tracker
* Receives list of seeders
* Connects to a seeder via TCP
* Downloads file chunks and reconstructs the file locally

---

## How It Works

### Step 1: Seeder Registration

* Seeder sends a `REGISTER` message to the tracker:

```
REGISTER <file_name> <ip> <port>
```

---

### Step 2: Leecher Request

* Leecher requests file availability:

```
Request <file_name>
```

* Tracker responds with:

```
ip1:port1,ip2:port2,...
```

---

### Step 3: File Download

* Leecher connects to a seeder using TCP
* Requests the file
* Receives file in chunks until transfer is complete

---

## Technologies Used

* Python
* Socket Programming (TCP & UDP)
* Threading for concurrent connections
* File I/O handling

---

## Key Concepts Demonstrated

* Client-server architecture
* Peer-to-peer networking
* TCP vs UDP communication
* Thread-based concurrency
* Distributed system coordination
* File chunking and transfer

---

## How to Run

### 1. Start Tracker

Run the tracker script first:

```
python tracker.py
```

---

### 2. Start Seeder

```
python seeder.py
```

Enter the file you want to share when prompted.

---

### 3. Start Leecher

```
python leecher.py
```

Enter the file you want to download.

---

## Limitations

* No encryption or security layer
* Basic error handling
* Single tracker (no redundancy)
* File transfer is not chunk-verified (no checksum validation)
* Designed for local testing only (localhost)

---

## Possible Improvements

* Add file chunk verification (hashing / checksums)
* Support multiple trackers
* Improve concurrency handling for multiple downloads
* Add GUI for peer interaction
* Implement true chunk-based parallel downloading
* Add peer failure recovery

---

## Author

Created as a networking systems assignment to demonstrate:

* Peer-to-peer communication models
* Distributed file sharing concepts
* Socket programming with TCP/UDP
