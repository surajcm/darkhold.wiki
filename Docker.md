# Usage
## Docker
```bash
docker run \
  --name Darkhold \
  --restart unless-stopped \
  -v "./Darkhold/db:/tmp/db" \
  -p 8181:8181/tcp \
  surajcm/darkhold
```

## docker-compose
```yaml
version: '2'
services:
  darkhold:
    image: surajcm/darkhold
    container_name: darkhold
    volumes:
      - /path/to/Darkhold/Database:/tmp/db
    ports:
      - 8181:8181/tcp
    restart: unless-stopped
```

# Parameters
| Parameter | Function | Optional |
| :---- | :--- | --- |
| `/path/to/Darkhold/Database:/tmp/db` | Darkhold database folder. | :heavy_check_mark: |
| `8181:8181/tcp` | Default Darkhold port. | :x: |
| `restart unless-stopped` | Restart container always unlesss stopped manually | :heavy_check_mark: |