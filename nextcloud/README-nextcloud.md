# Nextcloud Docker Setup

## Stack
- **App**: LinuxServer.io Nextcloud (`lscr.io/linuxserver/nextcloud:latest`)
- **DB**: MariaDB (`mariadb:latest`)

## Struttura cartelle host

```
/media/linux/3tb/nextcloud/
├── data/          # dati utenti nextcloud (su disco 3tb NTFS)
├── config/        # configurazione nextcloud
│   └── www/nextcloud/config/config.php
└── docker-compose.yml
```

> **IMPORTANTE**: Cambia le password MySQL prima di avviare in produzione!

## Path importanti dentro container (LinuxServer)

| Cosa | Path dentro container |
|------|-----------------------|
| Config nextcloud | `/config/www/nextcloud/config/config.php` |
| Dati utenti | `/data` |
| Log nginx | `/config/log/nginx/` |

## Setup iniziale

### 1. Avvia i container
```bash
cd /media/linux/3tb/nextcloud
docker compose up -d
```

### 2. Trusted domains (accesso da rete locale)

Per default Nextcloud accetta solo `localhost`. Per raggiungerlo da altri PC in rete locale devi aggiungere IP:porta del server in `config.php`:

```php
'trusted_domains' =>
array (
  0 => 'localhost',
  1 => '192.168.1.xxx:8443',  // IP del PC che hosta nextcloud + porta
),
```

Trova IP del server:
```bash
hostname -I
```

Poi da altri PC accedi con:
```
https://192.168.1.xxx:8443
```

### 3. Fix permessi (disco NTFS - chmod non funziona)
Aggiungi in `config/www/nextcloud/config/config.php` prima di `);`:
```php
'check_data_directory_permissions' => false,
```

### 4. Accedi al web setup
```
https://localhost:8443
```

Nel wizard inserire:
- **Database**: MySQL/MariaDB
- **Cartella dati**: `/data` (default)
- **Utente DB**: `nextcloud`
- **Password DB**: quella nel compose
- **Nome DB**: `mydb`
- **Host DB**: `nextcloud-db`


## Comandi utili

```bash
# Avvia
docker compose up -d

# Ferma
docker compose down

# Log app
docker logs nextcloud-app

# Log db
docker logs nextcloud-db

# Entra nel container
docker exec -it nextcloud-app bash

# Riavvia solo app
docker restart nextcloud-app
```

## Note
- Il disco 3tb è NTFS: chmod non funziona, usare `check_data_directory_permissions = false`
- Per produzione seria: formattare disco in ext4 e rimuovere quella opzione
- Porta 8443 esposta con HTTPS (certificato self-signed LinuxServer)
