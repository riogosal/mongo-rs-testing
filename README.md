# MongoDB Replica Set with Docker Compose

This project sets up a **MongoDB replica set** using Docker Compose.  
It includes helper scripts to simplify environment setup and replica set initialization.

---

## Project Structure

```
.
└── conf/
    └── mongo/
        ├── mongo-keyfile (auto-generated)
        └── setup.sh
├── .env.example
├── .env (auto-generated)
├── .gitignore
├── docker-compose.yaml
├── mongo-setup.sh (bash script to set up MongoDB environment)
├── README.md (this file)
```

---

## 1. Prerequisites

- Docker & Docker Compose installed
- Basic familiarity with shell scripts

---

## 2. Setup Instructions

### Step 1: Prepare environment

Run the helper script to copy `.env.example` → `.env` and generate a `mongo-keyfile`:

```bash
./setup-mongo.sh
```

This script will:

- Copy `.env.example` to `.env` (if `.env` doesn’t exist)
- Append missing env vars
- Generate a `mongo-keyfile` for replica set authentication

---

### Step 2: Start containers

```bash
docker compose up -d
```

This will launch:

- **mongo1, mongo2, mongo3** → MongoDB instances
- **mongo-init** → One-shot container to initialize the replica set

---

### Step 3: Check logs

To confirm replica set initialization:

```bash
docker logs mongo-init
```

You should see something like:

```
Replica set name is: mongo
MongoDB init process complete; ready for start up.
```

---

### Step 4: Verify replica set

Connect into one of the containers and check replica set status:

```bash
docker exec -it mongo1 mongosh -u root -p testing12345 --authenticationDatabase admin
```

Then run:

```js
rs.status();
```

---

## 3. Connect with MongoDB Compass

Since `mongo1`, `mongo2`, and `mongo3` are **Docker service hostnames**, Compass will not resolve them if you connect via `localhost`.

### Option 1: Use `/etc/hosts` (for local dev only)

Edit `/etc/hosts`:

```
127.0.0.1 mongo1
127.0.0.1 mongo2
127.0.0.1 mongo3
```

Then connect using:

```
mongodb://root:testing12345@mongo1:27017,mongo2:27017,mongo3:27017/?replicaSet=mongo&authSource=admin
```

### Option 2: Use container networking

If running an app inside Docker, simply use the service names (`mongo1`, `mongo2`, `mongo3`) in your connection string.

---

## 4. Cleanup

To stop and remove everything:

```bash
docker compose down -v
```

This removes containers and volumes (including MongoDB data).

---

## 5. Notes

- Use `/etc/hosts` only for local dev. In production, you’d typically connect via Docker internal DNS or Kubernetes services.
- Default root credentials are defined in `.env.example`. Change them before using in real deployments.

---

✅ You now have a **working MongoDB replica set** using Docker Compose!
