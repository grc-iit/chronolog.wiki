# ChronoLog: Local Distributed Deployment Tutorial

In this tutorial, you'll set up a complete ChronoLog system on your local machine. Although ChronoLog is designed as a distributed system, we’ll use Docker and Docker Compose to simulate a multi-node environment from a single machine.

By the end, you'll have a functioning ChronoLog deployment with all its core components running in isolated containers and ready to ingest and serve event data.

---

## 1. Introduction

ChronoLog is a distributed shared log system optimized for high-performance event ingestion and playback. To explore its full architecture in a practical way, we will run it locally using containers that represent different ChronoLog roles.

This deployment will allow you to:

* Interact with ChronoLog as if it were running across multiple machines.
* Understand the role of each component in the system.
* Prepare your environment for further hands-on activities.

---

## 2. System Architecture

ChronoLog is composed of several core components, each serving a different function in the data pipeline:

* **ChronoVisor**: The central coordinator. It manages the lifecycle of recording groups and tracks system topology.
* **ChronoKeeper**: Responsible for ingesting event data from clients and organizing it in chunks.
* **ChronoGrapher**: Takes the event chunks from Keepers and performs merging and archiving.
* **ChronoPlayer**: Handles client queries and serves data back from storage.

In this local deployment, each of these components will run in its own container and communicate via a shared Docker network.

**Target configuration:**

* 1 ChronoVisor
* 3 ChronoKeepers
* 2 ChronoGraphers
* 2 ChronoPlayers

This setup provides a balanced view of ChronoLog’s distributed design and will support all the workshop exercises.

---

## 3. Prerequisites

Before you begin, make sure you have the following tools installed on your system:

* [Docker](https://docs.docker.com/get-docker/) (version **20.10.0** or newer)
* [Docker Compose](https://docs.docker.com/compose/install/) (version **2.0.0** or newer)

To confirm installation, run:

```bash
docker --version
```
```bash
docker compose version
```

If either of these commands fails or returns an older version, follow the installation links above before continuing.

---

## 4. Download the ChronoLog Docker Image

ChronoLog is packaged in a Docker image that contains all necessary binaries and configurations.

Pull the image from Docker Hub:

```bash
docker pull gnosisrc/chronolog:latest
```

You can verify the image was pulled successfully by listing your local images:

```bash
docker images
```

Expected output (image ID and timestamp may vary):

```
REPOSITORY            TAG       IMAGE ID       CREATED         SIZE
gnosisrc/chronolog    latest    29a8f587d930   3 months ago    4.72GB
```

---

## 5. Get the Deployment Script

To streamline the setup process, we provide a helper script that dynamically configures and launches all components using Docker Compose.

Download the script:

```bash
wget https://raw.githubusercontent.com/grc-iit/ChronoLog/pearc25/CI/docker/dynamic_deploy.sh
```

```bash
chmod +x dynamic_deploy.sh
```

This script accepts parameters that define how many components to launch and takes care of configuring them in the correct order.

---

## 6. Deploy ChronoLog Locally

Now you’re ready to launch the full system.

To simulate the desired architecture (1 Visor, 3 Keepers, 2 Graphers, 2 Players = 8 containers total), run:

```bash
./dynamic_deploy.sh -n 8 -k 3 -g 2 -p 2
```

Here’s what the flags mean:

* `-n`: Total number of containers (should match sum of all component instances + 1 for Visor)
* `-k`: Number of ChronoKeepers
* `-g`: Number of ChronoGraphers
* `-p`: Number of ChronoPlayers

The script will automatically generate a Docker Compose file and bring up all containers.

---

## 7. Check That Everything Is Running

Once the script completes, use Docker to verify that all containers are up:

```bash
docker ps
```

Look for 8 containers named `chronolog-c1`, `chronolog-c2`, ..., `chronolog-c8`, each running the `gnosisrc/chronolog:latest` image.

You should see output similar to this:

```
CONTAINER ID   IMAGE                       COMMAND                   CREATED          STATUS          PORTS     NAMES
992c94f743d4   gnosisrc/chronolog:latest   "bash -c '\n  sleep 5…"   19 seconds ago   Up 16 seconds             chronolog-c8
de22f2156205   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 17 seconds             chronolog-c3
50a40a8a1573   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 17 seconds             chronolog-c2
e3422d32c76a   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 17 seconds             chronolog-c7
8a6d6c6f7119   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 17 seconds             chronolog-c4
72bc061c9433   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 17 seconds             chronolog-c6
4964a2e35a3f   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 17 seconds             chronolog-c5
9411c39fa424   gnosisrc/chronolog:latest   "bash -c 'sudo servi…"    20 seconds ago   Up 18 seconds             chronolog-c1

```

If you see all 8 containers listed with a status like `Up XX seconds`, the deployment was successful.

---

## 8. Run the Health Check

To confirm that all ChronoLog components are properly initialized and communicating, run the provided health check script:

```bash
docker exec chronolog-c1 bash -c '~/chronolog_repo/test/system/health_check.sh'
```

This script will run a series of checks and return a summary of the system’s health. A successful output looks like:

```
========================================
🩺 ChronoLog System Health Check
========================================
Verifying ChronoLog distributed deployment readiness...
Initiating health checks...
[✓] 1. Container Status completed successfully.
[✓] 2. ChronoVisor Status completed successfully.
[✓] 3. Keeper Registration completed successfully.
[✓] 4. Grapher & Player Initialization completed successfully.
[✓] 5. Port Accessibility completed successfully.
========================================
✅  All checks passed. ChronoLog is ready for client connections.
========================================
```

If any check fails, review your container status and re-run the deployment script if needed.


## 9. Run the Writer client

To confirm that all ChronoLog components are properly initialized and communicating, run the provided health check script:

Generate Client Hosts File:

```bash
docker exec chronolog-c1 bash -c 'echo "chronolog-c1" > ~/chronolog_install/Release/conf/hosts_client'
```

Run Client: 

```bash
docker exec chronolog-c1 bash -c 'LD_LIBRARY_PATH=~/chronolog_install/Release/lib \
~/chronolog_repo/.spack-env/view/bin/mpiexec -n 4 \
-f ~/chronolog_install/Release/conf/hosts_client \
~/chronolog_install/Release/bin/client_lib_distributed_telemetry_writer \
-c ~/chronolog_install/Release/conf/default_client_conf.json \
-d 60 -i 5'
```

## 10. Run the Reader client
