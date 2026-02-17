This lab transitions from managing single containers to **Orchestration**. In professional MLOps, a model rarely lives alone; it usually needs a database to store predictions, a cache for speed, and a frontend for users. **Docker Compose** is the tool that allows you to define and run these multi-container applications with a single command.

---

### **Part 1: The Docker Compose Blueprint**

#### **1. Declarative Infrastructure**

Instead of running five different `docker run` commands with messy arguments, you write a `docker-compose.yml` file. This file is **declarative**: you describe the *desired state* (e.g., "I want a Mongo DB and a Python App"), and Docker Compose makes it happen.

#### **2. Service Discovery (Internal DNS)**

When containers run within the same Compose file, they are automatically placed on a private network. They can talk to each other using their **Service Name** instead of IP addresses.

> *Example:* If your database service is named `db`, your app connects to `mongodb://db:27017`.

#### **3. Persistence & Volumes**

Containers are "stateless." If a container restarts, its data is wiped.

* **Volumes** are special folders managed by Docker that live outside the container. Even if you delete the container, the data in the volume stays safe on your hard drive.

---

### **Part 2: Hands-on Lab — The "Persistent" Calculator**

We will build a system where our Calculator saves its history to a **MongoDB** database.

**1. Create the Directory Structure:**

```text
calculator-compose/
├── src/
│   └── main.py
├── requirements.txt
├── Dockerfile
└── docker-compose.yml

```

**2. The Python App (`src/main.py`):**

```python
from pymongo import MongoClient
import os

# The hostname 'db' matches the service name in docker-compose.yml
client = MongoClient("mongodb://db:27017")
db = client.calc_history
collection = db.logs

def log_calc(expression, result):
    collection.insert_one({"expr": expression, "res": result})
    print(f"Logged: {expression} = {result}")

if __name__ == "__main__":
    log_calc("10 + 20", 30)
    print("History in DB:", list(collection.find({}, {'_id': 0})))

```

**3. The Orchestrator (`docker-compose.yml`):**

```yaml
services:
  app:
    build: .
    depends_on:
      - db  # Ensures the DB starts before the app

  db:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - calc_data:/data/db # Persists data here

volumes:
  calc_data: # Define the managed volume

```

---

### **Part 3: Advanced Concepts & Tweakings**

#### **1. The "Depends On" Healthcheck**

Sometimes the database is "running" but not yet ready to accept connections. We use **Healthchecks** to make the app wait until the DB is truly ready.

```yaml
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5

```

#### **2. Environment Variables & Security**

Never hardcode passwords. Use a `.env` file and reference it in Compose:

```yaml
    environment:
      - MONGO_INITDB_ROOT_PASSWORD=${DB_PASSWORD}

```

#### **3. Scaling**

Need more processing power? You can scale a specific service without changing the file:
`docker-compose up --scale app=3 -d`

---

### **Part 4: Training Exercises for Students**

#### **Exercise 1: The "Delete and Recover" Test**

* **Task:** Run the stack with `docker-compose up -d`. Verify data is saved. Run `docker-compose down`. Run `docker-compose up -d` again.
* **Goal:** Verify the history is still there. This proves the **Volume** is working.

#### **Exercise 2: Networking Isolation**

* **Task:** In the `docker-compose.yml`, remove the `ports` section from the `db` service.
* **Action:** Try to connect to the DB from your laptop using a GUI tool (like Compass). Then check if the `app` container can still see the DB.
* **Goal:** Understand that services can talk internally even if they are "hidden" from the outside world.

#### **Exercise 3: Resource Limits**

* **Task:** Add `deploy: resources: limits: memory: 100M` to the `app` service.
* **Goal:** Learn how to prevent a "memory leak" in one container from crashing the entire host computer.

#### **Exercise 4: Live Debugging (Bind Mounts)**

* **Task:** Add a volume mapping to the `app` service: `- ./src:/app/src`.
* **Goal:** Change the Python code on your laptop and see the changes reflected inside the container instantly without rebuilding.

---

### **Common Compose Commands**

* `docker-compose up -d`: Start everything in the background.
* `docker-compose ps`: View the status of the "stack."
* `docker-compose logs -f app`: Watch the live logs of the app service.
* `docker-compose down -v`: Stop everything and **delete** the volumes (clean slate).
