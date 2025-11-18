
---
layout: section
background: /containers.webp
---

# Running in containers

---

# Docker - Key Concepts

- layered filesystem (UnionFS)
- containerization (namespaces, cgroups)
- images (Dockerfile)
- registries (Docker Hub, private registries)
- (networking (bridge, host, overlay))
- volumes (data persistence)

---
layout: image
image: /overlay_constructs.webp
backgroundSize: 80%
---

# Docker - Layered filesystem

---
layout: image
image: pid-namespaces.png
backgroundSize: 40%
---

# Docker - Namespaces

---
layout: image
image: cgroups.png
backgroundSize: 40%
---

# Docker - Cgroups

---

# Docker - Registry

- Store and distribute images
- Public: Docker Hub, GitHub Container Registry
- Private: Artifactory, Harbor
- Image tagging and versioning

- Visit Docker Hub: (https://hub.docker.com/)

---
layout: two-cols-header
---

# Docker - Run an existing container

::left::

- Run 

```sh
docker run -d --name www nginx
```

- Check container is running

```sh
docker ps
```

- Stop the container

```sh
docker stop www
```

::right::

- Observe: 

```sh
docker ps
```

```sh
docker ps --all
```

- Remove the container:
   
```sh
docker rm www
```

---

# Docker - Access network port

- Run container with port mapping

```sh
docker -p 80:80 nginx
```

- What happens ?

- Map to host 8080

```sh
docker -p 8080:80 nginx
```

---
layout: section
---

# Containerizing a Node.js app

---
layout: two-cols-header
---

# Write your first Dockerfile

::left::

## Steps

<div class="text-xs" >

1. Navigate to `exercises/nodejs_server` directory
2. Create a `Dockerfile` in the project root
3. Choose the appropriate base image: `node:20-alpine`
4. Set up the working directory to `/app`
5. Copy `package*.json` files
6. Install dependencies with `npm ci --omit=dev`
7. Copy the application source code
8. Expose port 3000
9. Define the startup command: `node server.js`

</div>

::right::

```docker
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

---

# Validation

## Build your image

```sh
cd exercises/nodejs_server
docker build -t my-node-app .
```

## Expected outcome
- ✅ Build completes successfully
- ✅ No errors in the build output
- ✅ Image appears in `docker images` list


---

# Optimize with multi-stage builds

## Objective
Reduce image size using multi-stage builds

## Steps
1. Modify your existing `Dockerfile`
2. Create a `deps` stage for installing dependencies
3. Create a `runner` stage for the final application
4. Copy only `node_modules` from the deps stage
5. Compare image sizes before and after

---

# Validation

## Check image size

```sh
# Before optimization
docker images my-node-app

# After multi-stage build
docker build -t my-node-app:optimized .
docker images my-node-app:optimized
```

## Expected outcome
- ✅ Smaller image size with multi-stage build
- ✅ Application still works correctly
- ✅ Only production dependencies included

---
layout: two-cols-header
---

# Run and test the container

::left::

## Steps

- Run the container with proper port mapping (in detached mode)

```sh
docker run -d --name my-node-app -p 3000:3000 my-node-app:optimized
```

- Test the application endpoint

```sh
curl http://localhost:3000
```

::right::

- View container logs

```sh
docker logs my-node-app
```

- Stop and remove the container

```sh
docker stop my-node-app
docker rm my-node-app
```

---

# Validation

## Expected outcome

- ✅ Container starts without errors
- ✅ Application responds at `http://localhost:3000`
- ✅ You see "Hello World, it is [current date and time]"
- ✅ Logs show "Server is running on http://localhost:3000"

## Bonus

- Try running with `--rm` flag to auto-remove container on stop
- List running containers with `docker ps`
- Check container resource usage with `docker stats my-node-app`

---

# Debug common issues

## Objective
Practice debugging Docker containers

## Common issues to troubleshoot

### Missing dependencies

- Symptom: `Error: Cannot find module 'express'`
- Debug: Check if `npm ci` ran in the build
- Fix: Verify `package.json` was copied before install

### Port conflicts

- Symptom: `Error: bind: address already in use`
- Debug: Check what's using port 3000
- Fix: Use a different host port: `-p 8080:3000`

---

# Useful debugging commands

## Inspect running containers

```sh
# View detailed container info
docker inspect <container-id>

# Execute commands inside running container
docker exec -it <container-id> sh

# View real-time logs
docker logs -f <container-id>

# Check container resource usage
docker stats <container-id>
```

---

# Docker - Image tags

- Tag describes:
   - Registry
   - Repository
   - Image name
   - Version or tag

- Format: `[HOST[:PORT]/]NAMESPACE/REPOSITORY[:TAG]`

- Defaults: 
   - Host: `docker.io`
   - Tag: latest

- Moving tag: `latest`

---

# Docker - Image tags (cont)

- Tag the previously built image with 

```sh
docker tag my-nginx-image my-nginx-image:1.0
```

- Rebuild

```sh
docker build -t my-nginx-image:1.1 .
```

---

# Docker - Push image to registry

- Tag image with repository

```sh
docker tag my-nginx-image:latest docker.io/USERNAME/REPO:latest
```

- Push image to registry

```sh
docker push docker.io/USERNAME/REPO:latest
```

---

# Docker Volumes

- Persistent storage for containers
- Decouples data from container lifecycle
- Types: named volumes, bind mounts

---

# Docker Volumes - Example

<div class="text-xs">

- Ubuntu container with data persistence

```sh
docker run --rm -it -v .:/mnt ubuntu 
```

- Inside container:

```sh
cd /mnt
echo "Hello, Docker Volumes!" > data.txt
```

- Exit container and check host:

```sh
cat data.txt
```

</div>

---

# Docker Compose - Wordpress example

---
layout: two-cols-header
---

# Step 1: Run containers independently

::left::

Create a `docker-compose.yml` file:

<div class="text-xs">


```yaml
services:
  db:
    image: mysql
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
wordpress:
    image: wordpress:latest
```

</div>

::right::

- Run `docker compose up -d`
- Check both containers are running: `docker ps`
- Stop and remove containers: `docker compose down`

---
layout: two-cols-header
---

# Step 2: Add volumes

::left::

<div class="text-xs">


```yaml
services:
  db:
    image: mysql
    volumes:
      - db_data:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
   wordpress:
      image: wordpress:latest
volumes:
   db_data:
      driver: local
      driver_opts:
         type: none
         device: ./mysql_data
         o: bind
   wp_data:
```

</div>

::right::

- Run `docker compose up -d`
- Verify data persistence by checking DB dir
- Stop and remove containers: `docker compose down`


---
layout: two-cols-header
---

# Final Step: Expose ports and complete env vars

::left::

<div class="text-xs">

```yaml
services:
   db:
    image: mysql
    volumes:
      - db_data:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306

   wordpress:
      image: wordpress:latest
      ports:
         - 8080:80
      environment:
         - WORDPRESS_DB_HOST=db
         - WORDPRESS_DB_USER=wordpress
         - WORDPRESS_DB_PASSWORD=wordpress
         - WORDPRESS_DB_NAME=wordpress
volumes:
   db_data:
      driver: local
      driver_opts:
         type: none
         device: ./mysql_data
         o: bind
   wp_data:
```

</div>

::right::

- Run `docker compose up -d`
- Access Wordpress at `http://localhost:8080`
- Stop and remove containers: `docker compose down`

