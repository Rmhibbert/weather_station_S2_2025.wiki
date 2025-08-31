### Option 1: Local PostgreSQL Install
Pros:

* Direct install on the host system, no container overhead.

* Can integrate easily with tools already on your computer (pgAdmin, command line, etc.).

* No extra layer of abstraction — runs “natively” on the machine.

Cons:

* Harder to keep versions consistent across team members (e.g., you might be on Postgres 14, someone else on Postgres 16).

* If you break your local DB setup, it can be messy to reinstall.

* Can clash with other services using port 5432.

### Option 2: PostgreSQL in Docker
Pros:

* Portable — runs the same on any machine that has Docker.

* Easy to start/stop without messing with the host system.

* Can pull specific versions of Postgres (docker pull postgres:15) so the whole team is consistent.

* Easy to reset — if something breaks, remove the container and spin up a new one. Portable — runs the same on any machine that has Docker.

* Easy to start/stop without messing with the host system.

* Can pull specific versions of Postgres (docker pull postgres:15) so the whole team is consistent.

* Easy to reset — if something breaks, remove the container and spin up a new one.

Cons"

* Slight learning curve if you haven’t used Docker before.

* Needs Docker Desktop or Docker engine installed and running.

* Can feel “heavier” than a direct install, especially for small projects.

### Decision & Justification

For our project, we chose Dockerised PostgreSQL because:
It keeps the development environment consistent across all team members.
It’s quick to reset if something goes wrong, which saves time in sprints.
Our lecturer wanted us to practice with containerisation since it’s industry-relevant.
While a local install might have been simpler for one person, Docker made collaboration easier and more reliable.
This decision was based on looking at both approaches and weighing team needs, ease of setup, and long-term maintainability.

Bibliography (Example Resources)
* PostgreSQL Docker Image Documentation – https://hub.docker.com/_/postgres
* Docker Docs: “Postgres in Docker” – https://docs.docker.com/samples/postgresql_service/
* DigitalOcean: “How To Use PostgreSQL with Docker” – https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-docker
* PostgreSQL Official Downloads (Local Install) – [https://www.postgresql.org/download/](https://www.postgresql.org/download/?utm_source=chatgpt.com)