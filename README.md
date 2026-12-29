# Demo web and api with Laravel

## Architecture
```
web -> api -> mysql
```


## 1. Initial Laravel project
```
$docker-compose up init_web
$docker-compose up init_api
```

## 2. Copy `Dockerfile` to `web` and `api` directories
```
$cp Dockerfile web/
$cp Dockerfile api/
```

## 3. Build and start API
```
$docker-compose up -d api --build --wait
$docker-compose ps
```

Check API : http://localhost:8081/

## 4. Build and start Web
```
$docker-compose up -d web --build --wait
$docker-compose ps
```

Check Web : http://localhost:8080/
