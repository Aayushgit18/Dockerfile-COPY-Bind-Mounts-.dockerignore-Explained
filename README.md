# Dockerfile-COPY-Bind-Mounts-.dockerignore-Explained

## 1. Why COPY in Dockerfile if using Bind Mounts?

* **COPY** copies your project files *into the image* during build — creating a **snapshot** of your code.
* **Bind mounts** (used with `docker run`) link your local folder to the container’s folder *at runtime* — reflecting live code changes immediately.
* During **development**, bind mounts are great for instant updates.
* For **production**, bind mounts are *not used* — instead, you rely on the image snapshot made with COPY.

**Summary:**
COPY in the Dockerfile creates a production-ready image snapshot. Bind mounts are a dev convenience for live code updates. Both serve different purposes.

---

## 2. COPY Command Syntax

```dockerfile
COPY <source_path> <destination_path>
```

* `<source_path>`: Path relative to your Dockerfile location.
* `<destination_path>`: Path inside the container.

---

## 3. Example Dockerfile Snippet

```dockerfile
# Copy everything from current folder to /app in the container
COPY . /app

# Install dependencies inside container
RUN npm install

WORKDIR /app

CMD ["node", "index.js"]
```

---

## 4. Bind Mount Command (for development)

```bash
docker run -v $(pwd):/app -w /app node:14 node index.js
```

* `-v $(pwd):/app` mounts your local current directory (`$(pwd)`) into `/app` in the container.
* Changes you make locally reflect immediately in the running container.

---

## 5. Why Use `.dockerignore`?

* By default, `COPY . /app` copies **everything** in the folder.
* Sometimes you want to **exclude** files/folders (e.g., `node_modules`, `.git`) to:

  * Prevent copying unnecessary files
  * Speed up build process
  * Avoid overwriting container-generated files like `node_modules`

---

## 6. `.dockerignore` Syntax

* Plain list of files/folders to exclude, relative to the Dockerfile location.
* Similar to `.gitignore` but specific for Docker builds.

---

## 7. Example `.dockerignore` file

```
node_modules
.git
Dockerfile
```

* **node\_modules**: Prevents copying your local dependencies (which might be outdated).
* **.git**: Prevents copying your Git repo metadata.
* **Dockerfile**: Prevents copying Dockerfile itself into the image.

---

## 8. Summary Workflow

| Phase       | Use                       | COPY in Dockerfile | Bind Mount       | `.dockerignore`            |
| ----------- | ------------------------- | ------------------ | ---------------- | -------------------------- |
| Development | Live code updates         | Still needed       | Yes (bind mount) | Ignore local node\_modules |
| Production  | Snapshot of code in image | Yes (snapshot)     | No               | Ignore unnecessary files   |

---

# Quick Reference

```dockerfile
# Dockerfile
COPY . /app

# .dockerignore
node_modules
.git
Dockerfile
```

```bash
# Run container with bind mount (development)
docker run -v $(pwd):/app node:14 node index.js
