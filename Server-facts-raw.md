# Server facts (raw collection)

Kogumise kuupaev: 2026-04-12
Kogumise allikas: `ssh ubuntu@193.40.157.182`
Kontekst: kaesud jooksutatud Command Prompt kaudu.

## 1) Hosti baasinfo

### Kasutatud kaesud

```bat
ssh ubuntu@193.40.157.182 hostname
ssh ubuntu@193.40.157.182 uname -a
ssh ubuntu@193.40.157.182 cat /etc/os-release
ssh ubuntu@193.40.157.182 uptime -p
ssh ubuntu@193.40.157.182 timedatectl
```

### Tulemused

- Hostname: `team-28`
- OS: `Ubuntu 24.04.4 LTS (Noble Numbat)`
- Kernel: `6.8.0-101-generic`
- Uptime: `up 5 weeks, 6 days, 18 hours, 24 minutes`
- Time zone: `Etc/UTC`

## 2) Dockeri runtime seis

### Kasutatud kaesud

```bat
ssh ubuntu@193.40.157.182 docker --version
ssh ubuntu@193.40.157.182 docker-compose -f /home/ubuntu/chemreg/docker-compose.yaml ps
ssh ubuntu@193.40.157.182 docker ps
```

### Tulemused

- Docker: `28.2.2`
- Compose teenused on `Up`:
  - `chemreg-frontend` -> `0.0.0.0:3000->3000/tcp`
  - `chemreg-backend` -> `0.0.0.0:8080->8080/tcp`
  - `chemreg-db` -> `0.0.0.0:5432->5432/tcp`

## 3) Voorgu- ja endpointi andmed

### Kasutatud kaesud

```bat
ssh ubuntu@193.40.157.182 hostname -I
ssh ubuntu@193.40.157.182 ss -tulpen
ssh ubuntu@193.40.157.182 ufw status
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:3000
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:8080
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:8080/swagger-ui.html
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:8080/v3/api-docs
```

### Tulemused

- Serveri IPd: `192.168.42.17`, `172.17.0.1`, `172.18.0.1`
- Valis-DNS kontroll:
  - `chemreg.zapto.org` lahendub aadressile `193.40.157.182`
- Valisendpoint:
  - `https://chemreg.zapto.org/` tagastab `HTTP/1.1 200 OK`
  - Response header: `Server: nginx/1.24.0 (Ubuntu)`
- Listening pordid (olulised):
  - `22` (ssh)
  - `80` ja `443` (nginx)
  - `3000` (frontend konteiner)
  - `8080` (backend konteiner)
  - `5432` (postgres konteiner)
- `ufw status` andis: `ERROR: You need to be root to run this script`
- Endpointide kontroll:
  - `http://localhost:3000` -> `http_status:200`
  - `http://localhost:8080` -> `http_status:500`
  - `http://localhost:8080/swagger-ui.html` -> `http_status:302`
  - `http://localhost:8080/v3/api-docs` -> `http_status:200`
- SSL sertifikaadi olemasolu kaudne kinnitus:
  - `https://chemreg.zapto.org` teenindab HTTPS liiklust pordil `443` edukalt (`200 OK`)
  - sertifikaadifaili detailvaadet (`/etc/letsencrypt/...`) ei saanud lugeda ilma korgemate oigusteta

## 4) Logi andmed

### Kasutatud kaesud

```bat
ssh ubuntu@193.40.157.182 docker logs --tail 40 chemreg-frontend
ssh ubuntu@193.40.157.182 docker logs --tail 40 chemreg-backend
ssh ubuntu@193.40.157.182 docker logs --tail 40 chemreg-db
ssh ubuntu@193.40.157.182 docker inspect -f {{.LogPath}} chemreg-frontend
ssh ubuntu@193.40.157.182 docker inspect -f {{.LogPath}} chemreg-backend
ssh ubuntu@193.40.157.182 docker inspect -f {{.LogPath}} chemreg-db
```

### Tulemused

- Frontend log: `react-scripts start`, `Compiled successfully`
- Backend log: Spring Boot kaivitus edukas, Tomcat `8080`, Flyway migratsioonid valideeritud
- DB log: PostgreSQL `16.13`, database system `ready to accept connections`
- Docker json-log failide asukohad:
  - `/var/lib/docker/containers/26736edc07d66662e6fa5531631d977d045929bfcde23ad78fee0261520ff746/26736edc07d66662e6fa5531631d977d045929bfcde23ad78fee0261520ff746-json.log`
  - `/var/lib/docker/containers/e1f2a12d652a733e14788c2a4eb5d7e977db5da5d5730edd5fa24f31a02cd17b/e1f2a12d652a733e14788c2a4eb5d7e977db5da5d5730edd5fa24f31a02cd17b-json.log`
  - `/var/lib/docker/containers/cdedef4794b20e019d5522efe72be2b2c1d7bbebe405fe38b6f1711a9b9ad64b/cdedef4794b20e019d5522efe72be2b2c1d7bbebe405fe38b6f1711a9b9ad64b-json.log`

## 5) Backupi kontroll

### Kasutatud kaesud

```bat
ssh ubuntu@193.40.157.182 docker exec chemreg-db pg_dump --version
ssh ubuntu@193.40.157.182 docker exec chemreg-db printenv POSTGRES_USER
ssh ubuntu@193.40.157.182 docker exec chemreg-db printenv POSTGRES_DB
ssh ubuntu@193.40.157.182 docker exec chemreg-db pg_dump -U chemreg_user chemreg -f /tmp/chemreg-backup-test.sql
ssh ubuntu@193.40.157.182 docker exec chemreg-db ls -lh /tmp/chemreg-backup-test.sql
ssh ubuntu@193.40.157.182 docker exec chemreg-db rm -f /tmp/chemreg-backup-test.sql
ssh ubuntu@193.40.157.182 docker exec chemreg-db ls -lah /var/lib/postgresql/data
```

### Tulemused

- `pg_dump` olemas: `pg_dump (PostgreSQL) 16.13`
- DB env:
  - `POSTGRES_USER=chemreg_user`
  - `POSTGRES_DB=chemreg`
- Testdump õnnestus:
  - fail `/tmp/chemreg-backup-test.sql`
  - suurus: `77K`
  - fail eemaldati peale kontrolli
- PostgreSQL data katalogi sisu loetav konteineris (`/var/lib/postgresql/data`)

## Kokkuvote

Serveri `193.40.157.182` hosti-, Dockeri-, voorgu-, logi- ja backupi andmed on kogutud reaalsest keskkonnast.
Peamine markus: backend root endpoint (`/`) tagastab `500`, samas OpenAPI endpointid on saadaval.
