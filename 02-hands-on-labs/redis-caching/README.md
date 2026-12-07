# Lab: Redis Caching

## Objective
Enable an application cache backed by Redis, observe cache hits and misses, test stale cached data, invalidate a key, inspect TTL, and examine session keys.

## Environment
- Lab directory: `/root/lab3`
- Services: application, Redis, PostgreSQL
- API endpoint tested: `http://localhost:8000/profile/7`
- Redis key observed: `user:7`

## What I did

### 1. Enabled the cache
Changed the application setting in `docker-compose.yml` from:

```yaml
CACHE_ENABLED: "false"
```

to:

```yaml
CACHE_ENABLED: "true"
```

Then recreated the application container:

```bash
docker compose up -d --force-recreate app
```

### 2. Observed a cache MISS and HIT
Requested the same profile endpoint:

```bash
curl localhost:8000/profile/7
```

The application logs showed the expected sequence:
- `CACHE MISS user:7 -> db`
- `CACHE HIT user:7`

This demonstrated that the first request fetched the value from the database and a subsequent request used the cached value.

### 3. Demonstrated stale cache and invalidation
Updated the user's bio directly in PostgreSQL:

```sql
UPDATE users
SET bio = 'I changed my bio'
WHERE id = 7;
```

The cached response continued to return the old value. I then deleted the Redis key:

```bash
redis-cli DEL user:7
```

The next request fetched the updated value from the database and repopulated the cache.

### 4. Inspected TTL
Checked the key's remaining lifetime:

```bash
TTL user:7
```

The observed TTL was approximately 3512 seconds. I then set a short expiration for testing:

```bash
EXPIRE user:7 5
```

### 5. Inspected session keys
Logged in while saving the cookie:

```bash
curl -c /root/lab3/cookies.txt localhost:8000/login
```

Then inspected Redis session keys:

```bash
redis-cli KEYS 'session:*'
```

## What I observed and learned
- **Cache MISS:** the requested key was not cached, so the application read from the database.
- **Cache HIT:** the application returned the cached value.
- **Stale cache:** changing the database directly did not automatically update the cached copy.
- **Invalidation:** deleting the stale key caused the next request to retrieve fresh data.
- **TTL:** expiration limits how long a cached entry remains available, but it does not by itself guarantee immediate consistency after every database update.
- **Shared session storage:** Redis can hold session state outside an individual application server, allowing multiple stateless application servers to access it.

## Key takeaway
Caching improves repeated reads, but cache consistency must be designed. TTL and explicit invalidation are tools for managing stale data; the right approach depends on how much staleness the application can tolerate.

## Screenshots
Add the original screenshots captured during the lab to this folder.

![Cache behavior and invalidation](screenshots/01-cache-behavior.png)
