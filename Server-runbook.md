# Server runbook

See leht on ChemReg serveri operatiivne single source of truth.
Deploy protsess on kirjeldatud lehel `Deployment.md`; siia koonduvad runtime seis, logid, backup/restore ja turvakontroll.

## Viimane kontroll

- Kogumise kuupaev: `2026-04-12`
- Kogumise allikas: `ssh ubuntu@193.40.157.182` (Command Prompt kaesud)
- Toorandmed: `wiki/Server-facts-raw.md`

## 1) Hosti baasinfo

- Hostname: `team-28`
- OS: `Ubuntu 24.04.4 LTS (Noble Numbat)`
- Kernel: `6.8.0-101-generic`
- Uptime: `up 5 weeks, 6 days, 18 hours, 24 minutes`
- Time zone: `Etc/UTC`

Kiirkontroll (Command Prompt):

```bat
ssh ubuntu@193.40.157.182 hostname
ssh ubuntu@193.40.157.182 uname -a
ssh ubuntu@193.40.157.182 cat /etc/os-release
ssh ubuntu@193.40.157.182 uptime -p
ssh ubuntu@193.40.157.182 timedatectl
```

## 2) Teenuste runtime seis

- Docker versioon: `28.2.2`
- Teenused on `Up`:
  - `chemreg-frontend` -> `0.0.0.0:3000->3000/tcp`
  - `chemreg-backend` -> `0.0.0.0:8080->8080/tcp`
  - `chemreg-db` -> `0.0.0.0:5432->5432/tcp`

Kiirkontroll:

```bat
ssh ubuntu@193.40.157.182 docker --version
ssh ubuntu@193.40.157.182 docker-compose -f /home/ubuntu/chemreg/docker-compose.yaml ps
ssh ubuntu@193.40.157.182 docker ps
```

## 3) Voork ja endpointid

- Sise-IPd: `192.168.42.17`, `172.17.0.1`, `172.18.0.1`
- DNS: `chemreg.zapto.org` -> `193.40.157.182`
- Valisendpoint: `https://chemreg.zapto.org/` -> `HTTP/1.1 200 OK` (`nginx/1.24.0`)
- Listening pordid: `22`, `80`, `443`, `3000`, `8080`, `5432`
- Endpointi kontroll:
  - `http://localhost:3000` -> `200`
  - `http://localhost:8080` -> `500` (teadaolev markus)
  - `http://localhost:8080/swagger-ui.html` -> `302`
  - `http://localhost:8080/v3/api-docs` -> `200`
- `ufw status` kontroll ebaonnestus ilma root oigusteta.

Kiirkontroll:

```bat
ssh ubuntu@193.40.157.182 hostname -I
ssh ubuntu@193.40.157.182 ss -tulpen
ssh ubuntu@193.40.157.182 ufw status
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:3000
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:8080
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:8080/swagger-ui.html
ssh ubuntu@193.40.157.182 curl -s -o /dev/null -w http_status:%{http_code} http://localhost:8080/v3/api-docs
```

## 4) Logid ja veadiagnostika

Viimases kontrollis:
- Frontend: `Compiled successfully`
- Backend: Spring Boot kaivitus edukas, Tomcat `8080`, Flyway migratsioonid valideeritud
- DB: PostgreSQL `16.13`, `ready to accept connections`

Olulised kaesud:

```bat
ssh ubuntu@193.40.157.182 docker logs --tail 100 chemreg-frontend
ssh ubuntu@193.40.157.182 docker logs --tail 100 chemreg-backend
ssh ubuntu@193.40.157.182 docker logs --tail 100 chemreg-db
ssh ubuntu@193.40.157.182 docker inspect -f {{.LogPath}} chemreg-frontend
ssh ubuntu@193.40.157.182 docker inspect -f {{.LogPath}} chemreg-backend
ssh ubuntu@193.40.157.182 docker inspect -f {{.LogPath}} chemreg-db
```

Docker json-log failide asukohad viimases kontrollis:
- `/var/lib/docker/containers/26736edc07d66662e6fa5531631d977d045929bfcde23ad78fee0261520ff746/26736edc07d66662e6fa5531631d977d045929bfcde23ad78fee0261520ff746-json.log`
- `/var/lib/docker/containers/e1f2a12d652a733e14788c2a4eb5d7e977db5da5d5730edd5fa24f31a02cd17b/e1f2a12d652a733e14788c2a4eb5d7e977db5da5d5730edd5fa24f31a02cd17b-json.log`
- `/var/lib/docker/containers/cdedef4794b20e019d5522efe72be2b2c1d7bbebe405fe38b6f1711a9b9ad64b/cdedef4794b20e019d5522efe72be2b2c1d7bbebe405fe38b6f1711a9b9ad64b-json.log`

## 5) Backup ja restore

Viimases kontrollis:
- `pg_dump` olemas: `pg_dump (PostgreSQL) 16.13`
- DB env:
  - `POSTGRES_USER=chemreg_user`
  - `POSTGRES_DB=chemreg`
- Testdump loodi failina `/tmp/chemreg-backup-test.sql` (suurus `77K`) ja eemaldati edukalt.

Backup protseduur (Command Prompt):

```bat
ssh ubuntu@193.40.157.182 docker exec chemreg-db pg_dump -U chemreg_user chemreg -f /tmp/chemreg-backup-$(date +%F-%H%M).sql
ssh ubuntu@193.40.157.182 docker exec chemreg-db ls -lh /tmp/chemreg-backup-*.sql
```

Taastamise kontroll (soovituslik testkeskkonnas):

```bat
ssh ubuntu@193.40.157.182 docker exec chemreg-db psql -U chemreg_user -d chemreg -c "SELECT now();"
ssh ubuntu@193.40.157.182 docker exec chemreg-db psql -U chemreg_user -d chemreg -c "\dt"
```

Kui on vaja taastada dump failist:

```bat
ssh ubuntu@193.40.157.182 docker exec -i chemreg-db psql -U chemreg_user -d chemreg < backup.sql
```

## 6) Turvakontrolli miinimum

- SSH:
  - kontrolli, et root-login oleks keelatud (`PermitRootLogin no`)
  - kontrolli, et parooliga login oleks piiratud (`PasswordAuthentication no`, kui votmepohine login toimib)
- Tulemuur:
  - `ufw status` vajab rooti; tee kontroll `sudo ufw status`
  - ava ainult vajalikud pordid: `22`, `80`, `443` (vajadusel sisevork `5432`)
- Uuendused:
  - tee regulaarselt turvauuendused (`sudo apt update && sudo apt upgrade -y`)
  - taaskivita teenused/parandused planeeritud hooldusaknas
- TLS:
  - HTTPS on aktiivne (`https://chemreg.zapto.org` -> `200`)
  - sertifikaadi detailid kontrolli root-oigustes LetsEncrypt kaustast

## Seotud lehed

- `Home.md`
- `Deployment.md`
- `Technical-overview.md`
