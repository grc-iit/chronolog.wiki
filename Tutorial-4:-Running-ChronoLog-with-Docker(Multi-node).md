## **Welcome!**
If you’re looking to run **ChronoLog in a multi-node setup**, this tutorial will guide you through the process using **Docker Compose**. By the end, you’ll have a fully operational **distributed ChronoLog environment**, where multiple containers work together to provide a realistic deployment.

## **What Is This Tutorial About?**
This tutorial covers everything you need to:  
✅ **Deploy a multi-node version of ChronoLog** using Docker.  
✅ **Configure and run different system setups**, adapting to various deployment needs.  
✅ **Understand how to interact with the system**, including running workloads and using ChronoLog efficiently.  

If you’re new to ChronoLog or just want a **simpler way to run it**, check out our **Single-Node Tutorial**:  
📌 **[Tutorial: Running ChronoLog with Docker (Single-Node)](link-to-single-node-tutorial)**  

That tutorial walks you through **a quick deployment of ChronoLog inside a single container**, which is ideal for testing and development.  

However, if you’re ready to **scale up** and explore **multi-node deployments**, let’s get started! 🚀  

## **Before We Start: What is Docker & Docker Compose?**
Docker is a tool that allows you to run applications inside **lightweight, isolated environments** called **containers**. This eliminates dependency conflicts and simplifies deployment, as everything is pre-packaged and ready to use.

Docker Compose is a tool used to **orchestrate multiple containers**. Instead of manually managing each container, Docker Compose lets you define an entire multi-container system in a single configuration file (`docker-compose.yml`), making it easy to deploy ChronoLog across multiple nodes.

For a deeper dive, check out:
- [Docker Overview](https://docs.docker.com/get-started/overview/)
- [Install Docker](https://docs.docker.com/get-docker/)
- [Docker Compose Overview](https://docs.docker.com/compose/)
- [Install Docker Compose](https://docs.docker.com/compose/install/)

---

### **Check if Docker & Docker Compose are Installed**
Before continuing, let’s verify that **Docker** and **Docker Compose** are installed on your system.

#### **Check Docker Installation**
Run the following command:
```bash
docker --version
```
If Docker is installed, you should see a version number.

#### **Check Docker Compose Installation**
Run:
```bash
docker compose version
```
If you see a version number, Docker Compose is installed.

If either of these commands fails, follow the installation guides linked above to set them up before proceeding.

---

Now that we have Docker and Docker Compose ready, let’s move on to setting up the multi-node ChronoLog environment! 🚀

## **Setting Up the ChronoLog Multi-Node Environment**
Before we deploy ChronoLog across multiple nodes, we need to **download and set up the required files**. This includes:  
✅ The **ChronoLog Docker image**, which contains all dependencies pre-installed.  
✅ The **Docker Compose configuration file**, which defines how ChronoLog runs across multiple containers.  

---

### **Step 1: Download the ChronoLog Docker Image**
The ChronoLog image is hosted on **Docker Hub**. To ensure you have the latest version, run:  
```bash
docker pull gnosisrc/chronolog:latest
```
This command:  
- **Pulls the latest version** of ChronoLog.  
- Ensures you have the **correct dependencies and pre-configured environment**.  

To verify the image is available locally, run:  
```bash
docker images | grep chronolog
```
You should see `gnosisrc/chronolog` listed.  

If you’re unsure whether the image was downloaded correctly or want to test it before proceeding, refer to our **Single-Node Tutorial**, which guides you through launching ChronoLog in a simple environment:  
📌 **[Tutorial: Running ChronoLog with Docker (Single-Node)](link-to-single-node-tutorial)**  

---

### **Step 2: Download the Docker Compose Configuration**
To orchestrate multiple ChronoLog nodes, download the `docker-compose.yml` file:  
```bash
wget https://raw.githubusercontent.com/grc-iit/ChronoLog/refs/heads/develop/CI/docker/distributed.docker-compose.yaml
```
This file defines how multiple ChronoLog containers interact.

To verify that the file was downloaded successfully, run:
```bash
ls | grep docker-compose.yml
```

---

### **Step 3: Ensure Your System Meets the Requirements**
Before launching ChronoLog, confirm that your system has:  
✅ **At least 4GB RAM** (Recommended: **8GB or more**).  
✅ **At least 4 CPU cores** for multi-node operations.  
✅ **Sufficient disk space** (ChronoLog stores log data).  
✅ **No conflicting ports in use**. You can check for occupied ports using:
```bash
netstat -tulnp | grep LISTEN
```

---

### **What’s Next?**
Now that we have all the required tools, we’re ready to **deploy ChronoLog in a multi-node environment** using Docker Compose. Let’s move on to launching the system! 🚀

## **Running the Default ChronoLog Multi-Node Setup**
Now that we have everything set up, it’s time to launch the **default multi-node ChronoLog environment** using Docker Compose. This configuration will start multiple containers and establish networking between them automatically.

---

### **Step 1: Navigate to the Directory with `docker-compose.yml`**
Ensure that you are in the directory where `docker-compose.yml` was downloaded:
```bash
cd /path/to/docker-compose.yml
```
If you followed the previous steps, this should be the same directory where you ran `wget`.

To verify that the file is present, run:
```bash
ls | grep docker-compose.yml
```
If the file appears in the output, you are in the correct location.

---

### **Step 2: Start ChronoLog with Docker Compose**
To start the ChronoLog multi-node setup, run:
```bash
docker compose up -d
```
This command:
- **Launches all defined services** (`c1`, `c2`, `c3`, `c4`, etc.).
- **Runs the containers in detached mode** (`-d` means they run in the background).
- **Sets up the internal ChronoLog network** (`chronolog_net`).
- **Shares the `shared_home` volume** among containers.

To monitor the startup process, you can check the running containers with:
```bash
docker ps
```
You should see multiple containers, including `chronolog-c1`, `chronolog-c2`, `chronolog-c3`, and `chronolog-c4`.

---

### **Step 3: Access the Primary Node (`c1`)**
ChronoLog requires deployment from a primary node (`c1`). To enter it, run:
```bash
docker exec -it chronolog-c1 bash
```
Once inside, you should see a terminal prompt similar to:
```bash
grc-iit@c1:~$
```
This confirms that you are inside the `c1` container.

---

### **Step 4: Verify That All Containers Are Running**
Inside `c1`, run the following command to check if the ChronoLog components are active:
```bash
pgrep -la chrono
```
You should see processes for:
- **ChronoVisor** (log controller)
- **ChronoKeepers** (log storage managers)
- **ChronoGrapher** (query and indexing service)
- **ChronoPlayer** (stream processor)

If all processes are running, your ChronoLog deployment is successful! 🚀

---

### **Step 5: View Container Logs (Optional)**
If you want to check the logs of a specific container:
```bash
docker logs chronolog-c1
```
For real-time logs:
```bash
docker logs -f chronolog-c1
```

To check logs for all containers:
```bash
docker compose logs -f
```

---

### **Stopping the Multi-Node Setup**
If you need to stop the running ChronoLog environment:
```bash
docker compose down
```
This will:
- **Stop and remove all running containers**.
- **Keep the shared volume (`shared_home`) intact**.

To **completely reset everything**, including volumes:
```bash
docker compose down -v
```

---

### **What’s Next?**
Now that ChronoLog is running in a multi-node setup, the next step is **deploying the ChronoLog system inside the containers**. Let’s move on! 🚀

## **Customizing ChronoLog Setups**
The default ChronoLog deployment launches a balanced multi-node setup. However, you may need a different configuration depending on your use case. This section explains how to modify the **Docker Compose setup** to scale specific ChronoLog components.

---

### **Understanding the ChronoLog Components**
ChronoLog consists of several key components:

| Component       | Function |
|----------------|----------|
| **ChronoVisor** | Global log controller (only one is needed). |
| **ChronoKeeper** | Log storage manager (can scale). |
| **ChronoGrapher** | Query and indexing service (can scale). |
| **ChronoPlayer** | Stream processor (can scale). |

By default, the **Docker Compose file** launches:
- **1x ChronoVisor**
- **1x ChronoKeeper**
- **1x ChronoGrapher**
- **1x ChronoPlayer**

---

### **Scaling ChronoLog Components Dynamically**
If you want to scale the number of Keepers, Graphers, or Players, you can use Docker Compose’s **scaling feature**.

#### **Example: Running 1 ChronoVisor but 3 of Each Other Component**
To launch **one ChronoVisor** (`c1`), but **three Keepers, Graphers, and Players**, run:

```bash
docker compose up -d --scale c2=3 --scale c3=3 --scale c4=3
```

- `--scale c2=3` → Runs **3 ChronoKeepers**.
- `--scale c3=3` → Runs **3 ChronoGraphers**.
- `--scale c4=3` → Runs **3 ChronoPlayers**.
- **ChronoVisor (`c1`) remains a single instance**.

To verify that the scaling worked, run:
```bash
docker ps
```
You should see multiple containers for `c2`, `c3`, and `c4`.

---

### **Important Note on Persistent Configurations**
The scaling approach above **only applies while the containers are running**. If you restart or shut down the system, the setup will return to its default configuration.  
If you want to **permanently modify the number of instances**, you would need to **edit the `docker-compose.yml` file manually**.

---

### **Verifying the Custom Setup**
Once the system is running, check that all components are active by running:
```bash
docker ps
```
or inside `c1`:
```bash
pgrep -la chrono
```
If everything is running as expected, your **custom ChronoLog setup is ready!** 🚀

---

### **Stopping the Custom Setup**
To stop all containers, run:
```bash
docker compose down
```

If you want to **reset everything**, including shared volumes:
```bash
docker compose down -v
```

---

### **What’s Next?**
Now that we’ve seen how to modify ChronoLog setups, let’s move on to **deploying ChronoLog inside the multi-node environment**! 🚀