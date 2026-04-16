# Radis on Local & Live Development (Windows) – Memurai
[![Youtube][youtube-shield]][youtube-url]
[![Facebook][facebook-shield]][facebook-url]
[![Instagram][instagram-shield]][instagram-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

Thanks for visiting my GitHub account!

## 1. Install Memurai

Download and install from:
[https://www.memurai.com/](https://www.memurai.com/)

It runs as a Windows service and uses port 6379.

---

## 2. Verify service

Open `services.msc` and confirm:

* Memurai service status: Running

---

## 3. Test Redis

Run:

```bat id="n3lqzq"
"C:\Program Files\Memurai\memurai-cli.exe" ping
```

Expected output:

```text id="q8m9op"
PONG
```

---

## 4. Laravel configuration (.env)

```env id="zv9h1k"
CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

---

## 5. Install Laravel Redis client

```bash id="g2wqfa"
composer require predis/predis
```

---

## 6. Clear config cache

```bash id="j8k1xv"
php artisan config:clear
php artisan cache:clear
```

---

## 7. Test in Laravel

```bash id="p4xqos"
php artisan tinker
```

```php id="m7l9kd"
Cache::put('test', 'ok', 10);
Cache::get('test');
```

---

# Production (Ubuntu VPS) – Redis Server

## 1. Install Redis server

```bash id="v8nq2s"
sudo apt update
sudo apt install redis-server -y
```

---

## 2. Start and enable service

```bash id="c1p9zt"
sudo systemctl enable redis-server
sudo systemctl start redis-server
sudo systemctl status redis-server
```

---

## 3. Test Redis

```bash id="x0wqld"
redis-cli ping
```

Expected output:

```text id="b9kq2m"
PONG
```

---

## 4. Install PHP Redis extension (important)

For PHP 8.3:

```bash id="t7zq1v"
sudo apt install php8.3-redis -y
```

Restart services:

```bash id="k4m8pl"
sudo systemctl restart php8.3-fpm
sudo systemctl restart nginx
```

---

## 5. Verify PHP extension

```bash id="r2x9sd"
php -m | grep redis
```

Expected output:

```text id="h9q1vn"
redis
```

---

## 6. Laravel production .env

```env id="u1k8zp"
CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=null
```

---

## 7. Clear Laravel cache

```bash id="w3p9xk"
php artisan config:clear
php artisan cache:clear
php artisan optimize:clear
```

---

# Summary

### Local (Windows)

* Memurai = Redis server replacement
* memurai-cli for testing

### Production (Ubuntu VPS)

* redis-server package
* php-redis extension required
* systemd service: redis-server

---

## Author

Developed and maintained by [MD. Rahatul Rabbi](https://github.com/learnwithfair).

---

## Follow

[<img src='https://cdn.jsdelivr.net/npm/simple-icons@3.0.1/icons/github.svg' alt='github' height='30'>](https://github.com/learnwithfair)
[<img src='https://cdn.jsdelivr.net/npm/simple-icons@3.0.1/icons/facebook.svg' alt='facebook' height='30'>](https://www.facebook.com/learnwithfair/)
[<img src='https://cdn.jsdelivr.net/npm/simple-icons@3.0.1/icons/instagram.svg' alt='instagram' height='30'>](https://www.instagram.com/learnwithfair/)
[<img src='https://cdn.jsdelivr.net/npm/simple-icons@3.0.1/icons/youtube.svg' alt='YouTube' height='30'>](https://www.youtube.com/@learnwithfair)

---

<!-- MARKDOWN LINKS -->
[youtube-shield]: https://img.shields.io/badge/-Youtube-black.svg?style=flat-square&logo=youtube&color=555&logoColor=white
[youtube-url]: https://youtube.com/@learnwithfair
[facebook-shield]: https://img.shields.io/badge/-Facebook-black.svg?style=flat-square&logo=facebook&color=555&logoColor=white
[facebook-url]: https://facebook.com/learnwithfair
[instagram-shield]: https://img.shields.io/badge/-Instagram-black.svg?style=flat-square&logo=instagram&color=555&logoColor=white
[instagram-url]: https://instagram.com/learnwithfair
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=flat-square&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/company/learnwithfair

#learnwithfair #rahtulrabbi #rahatul-rabbi #learn-with-fair
