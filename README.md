Manages purchase orders for the CICD-1 lab system. 
the port is 8082
endpoints are GET /api/orders and POST /api/orders

1. The Dockerfile only copies the finished jar from target, so the jar must exist first or the build fails.

2. An image is a read-only package. A container is a running copy of it.

3. It maps Windows port 8082 to container port 8082. EXPOSE alone only documents the port, so the app is not reachable from Windows without it.

4. Inside the Order container localhost is the container itself, so nothing is listening on 8081.

5. The database file is in the named volume, which docker compose down does not delete. An in-memory H2 database would be lost.

![Catalog and Order Docker images](images/docker-images.png)

Catalog Product retrieved after docker compose down followed by docker compose up -d: ID = 1, name = Lab7 Product
