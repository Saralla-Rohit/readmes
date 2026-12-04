::: {align="center"}
# 🛒 AmulKart

### Spring Boot ↔ Dockerized MySQL Connection

**Troubleshooting notes · Fedora · Docker · MySQL**

`<br/>`{=html}

![Architecture](https://img.shields.io/badge/Architecture-Fedora%20%2B%20Docker-blue)
![Database](https://img.shields.io/badge/Database-MySQL-4479A1)
![Status](https://img.shields.io/badge/Focus-Connectivity%20%26%20Authentication-success)
:::

------------------------------------------------------------------------

## 🎯 1. What was I trying to do?

The goal was to run the **AmulKart Spring Boot application directly on
Fedora**, while keeping **MySQL inside a Docker container**.

This gives a simple development setup:

-   ☕ Spring Boot runs natively on Fedora.
-   🐳 MySQL runs in Docker.
-   🔌 The application reaches MySQL through Docker's published host
    port.
-   🔐 MySQL authenticates the application using a dedicated database
    account.

### 🧭 Architecture at a glance

``` text
             🖥️ FEDORA HOST
      ┌──────────────────────────┐
      │                          │
      │   ☕ AmulKart             │
      │   Spring Boot app        │
      │   Running on port 8080   │
      │                          │
      └────────────┬─────────────┘
                   │
                   │ JDBC connection
                   │ 127.0.0.1:3307
                   ▼
      ┌──────────────────────────┐
      │     🐳 DOCKER            │
      │                          │
      │   Host port: 3307        │
      │          │               │
      │          ▼               │
      │   Container port: 3306   │
      │                          │
      │   ┌──────────────────┐   │
      │   │ 🐬 MySQL         │   │
      │   │ Database:        │   │
      │   │ amulkart         │   │
      │   └──────────────────┘   │
      └──────────────────────────┘
```

**Important:** `3307` is the port on Fedora. `3306` is the port inside
the MySQL container.

------------------------------------------------------------------------

## ⚠️ 2. Issue one --- Wrong hostname for where the app runs

The original Spring datasource URL was:

``` yaml
spring:
  datasource:
    url: jdbc:mysql://mysql:3306/amulkart
    username: dev_user
    password: ${DB_PASSWORD}
```

### Why was this a problem?

`mysql` is the Docker DNS name of the MySQL container. It is intended
for other containers that share a Docker network with MySQL.

But AmulKart was running **directly on Fedora**, outside Docker. It
could not rely on Docker's internal DNS name.

### ✅ Correct endpoint for this setup

``` yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3307/amulkart
```

This tells the application to connect to the Fedora host's published
port, which Docker forwards to the container's port `3306`.

------------------------------------------------------------------------

## 🔍 3. Issue two --- MySQL rejected the account

Even after testing the published port, the MySQL client returned:

``` text
ERROR 1045 (28000):
Access denied for user 'dev_user'@'172.18.0.1'
(using password: YES)
```

This error gave us the next clue.

MySQL was seeing the connecting client as **`172.18.0.1`**.

### 🧩 Where did `172.18.0.1` come from?

We inspected the MySQL container's Docker networks:

``` bash
docker inspect mysql --format \
'{{range $name,$net := .NetworkSettings.Networks}}Network: {{$name}} | IP: {{$net.IPAddress}} | Gateway: {{$net.Gateway}}{{println}}{{end}}'
```

The output showed:

  Docker network        Fedora bridge gateway   MySQL container IP
  ------------------- ----------------------- --------------------
  `spring-net`                   `172.18.0.1`         `172.18.0.2`
  `student-network`              `172.21.0.1`         `172.21.0.2`

We also checked Fedora's bridge interfaces:

``` bash
ip -4 addr show type bridge
```

This confirmed that `172.18.0.1` was the Fedora-side bridge gateway for
`spring-net`.

### 💡 Two addresses, two different jobs

``` text
Fedora application
       │
       │ Connects TO:
       │ 127.0.0.1:3307
       ▼
Docker port forwarding
       │
       │ MySQL OBSERVED the client AS:
       │ 172.18.0.1
       ▼
MySQL container :3306
```

  Address            Meaning
  ------------------ ------------------------------------------------
  `127.0.0.1:3307`   Destination the Fedora application connects to
  `172.18.0.1`       Client/source address MySQL observed

These addresses are not contradictory. One identifies the connection
destination; the other identifies the client as seen by MySQL after the
Docker forwarding path.

------------------------------------------------------------------------

## 🔐 4. Why did `dev_user@localhost` fail?

MySQL does not identify an account by username alone. It matches both
the **username and host**.

For example, these are separate MySQL accounts:

``` sql
'dev_user'@'localhost'
'dev_user'@'172.18.0.1'
'dev_user'@'%'
```

The account we had found was:

``` sql
'dev_user'@'localhost'
```

But the connection error showed:

``` sql
'dev_user'@'172.18.0.1'
```

So the existing `localhost` account did not match the connection MySQL
was receiving.

> **Key lesson:** A correct username and password do not guarantee
> access. The MySQL account's host component must also match the
> connecting client.

------------------------------------------------------------------------

## 🛠️ 5. Solution --- Create a matching, restricted account

Connect to MySQL as an administrator and create an account for the host
MySQL actually observed:

``` sql
CREATE USER 'dev_user'@'172.18.0.1'
IDENTIFIED BY 'YOUR_NEW_STRONG_PASSWORD';

GRANT SELECT, INSERT, UPDATE, DELETE,
CREATE, ALTER, INDEX, REFERENCES
ON amulkart.*
TO 'dev_user'@'172.18.0.1';
```

🔒 Replace the password placeholder with a new, strong password. Keep it
out of Git and do not reuse credentials previously exposed in
configuration or chat.

No `FLUSH PRIVILEGES` is needed after `CREATE USER` or `GRANT`.

### Why not use `%`?

You could create an account such as:

``` sql
'dev_user'@'%'
```

But `%` can match connections from a much wider range of hosts. A
specific host account is more restrictive and follows the **principle of
least privilege**.

⚠️ **Network caveat:** `172.18.0.1` is a Docker bridge gateway, not a
permanent identity. If Docker networking or forwarding changes, MySQL
may observe a different source address. Check the actual error before
changing the account.

------------------------------------------------------------------------

## ⚙️ 6. Final Spring Boot configuration

Use the Fedora host's published port:

``` yaml
spring:
  application:
    name: amulkart

  datasource:
    url: jdbc:mysql://127.0.0.1:3307/amulkart
    username: dev_user
    password: ${DB_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
```

Set the password in the environment used to launch Spring Boot:

``` bash
export DB_PASSWORD='YOUR_NEW_STRONG_PASSWORD'
```

Then start the application using your normal Maven or JAR command.

✅ Keep real passwords out of `application.yml` if that file is
committed to Git.

------------------------------------------------------------------------

## 🧪 7. Test the connection before starting Spring Boot

From Fedora, test the same host port and username:

``` bash
mysql -h 127.0.0.1 -P 3307 -u dev_user -p amulkart
```

Enter the password when prompted.

After login, verify the database:

``` sql
SELECT DATABASE();
SHOW TABLES;
```

If access is still denied, use the exact `user` and `host` in the error.
Do not assume MySQL is still seeing `172.18.0.1`.

------------------------------------------------------------------------

## 🗺️ 8. Which JDBC URL should I use?

The correct URL depends on **where the Spring Boot application runs**.

  ----------------------------------------------------------------------------
  Where the application runs          JDBC URL
  ----------------------------------- ----------------------------------------
  🖥️ Directly on Fedora               `jdbc:mysql://127.0.0.1:3307/amulkart`

  🐳 Container on `spring-net`        `jdbc:mysql://mysql:3306/amulkart`

  🐳 Container on `student-network`   `jdbc:mysql://mysql:3306/amulkart`
  ----------------------------------------------------------------------------

**Remember:**

-   Host application → published host port.
-   Container application → Docker DNS name and container port, provided
    both containers share a network.

------------------------------------------------------------------------

## 🧰 9. Useful diagnostic commands

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}🐳 Check the published port`</strong>`{=html}
```{=html}
</summary>
```
``` bash
docker port mysql
```

Expected mapping:

``` text
3306/tcp -> 0.0.0.0:3307
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}🌐 Inspect Docker networks and
gateways`</strong>`{=html}
```{=html}
</summary>
```
``` bash
docker inspect mysql --format \
'{{range $name,$net := .NetworkSettings.Networks}}Network: {{$name}} | IP: {{$net.IPAddress}} | Gateway: {{$net.Gateway}}{{println}}{{end}}'
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}🖥️ List Fedora bridge addresses`</strong>`{=html}
```{=html}
</summary>
```
``` bash
ip -4 addr show type bridge
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}🔐 List MySQL accounts for dev_user`</strong>`{=html}
```{=html}
</summary>
```
``` sql
SELECT user, host, plugin, account_locked
FROM mysql.user
WHERE user = 'dev_user';
```

```{=html}
</details>
```
```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}📋 Check account permissions`</strong>`{=html}
```{=html}
</summary>
```
``` sql
SHOW GRANTS FOR 'dev_user'@'172.18.0.1';
```

```{=html}
</details>
```

------------------------------------------------------------------------

## 🛡️ 10. Security consideration --- Published port exposure

The earlier `docker port mysql` output showed:

``` text
3306/tcp -> 0.0.0.0:3307
3306/tcp -> [::]:3307
```

This means Docker published the MySQL port on all host IPv4 and IPv6
interfaces, not only loopback.

If remote access is not required, consider binding the published port to
loopback when recreating the container:

``` text
127.0.0.1:3307:3306
```

Review firewall rules and dependencies before changing this. Other
applications or Kubernetes workloads may rely on host port `3307`.

------------------------------------------------------------------------

## 🧠 11. Final takeaway

The troubleshooting involved **two separate problems**:

  -----------------------------------------------------------------------
  Problem                 Reason                  Fix
  ----------------------- ----------------------- -----------------------
  ❌ Wrong connection     `mysql` is              Use `127.0.0.1:3307`
  hostname                Docker-network DNS; the 
                          app runs on Fedora      

  ❌ MySQL access denied  Existing account was    Create a matching
                          `dev_user@localhost`,   host-specific account
                          but MySQL observed      and grant only needed
                          `172.18.0.1`            database privileges
  -----------------------------------------------------------------------

### ✅ Final architecture

``` text
☕ Spring Boot on Fedora
       |
       | jdbc:mysql://127.0.0.1:3307/amulkart
       ▼
🐳 Docker published port
       |
       | 3307 → 3306
       ▼
🐬 MySQL container
       |
       ▼
🗄️ amulkart database
```

**In one sentence:** I kept Spring Boot running natively on Fedora and
MySQL inside Docker, corrected the host-to-container connection
endpoint, and fixed MySQL's host-based account matching so the
application could access its database with limited privileges.
