# Лабораторная работа: готовый образ Nginx в Docker

**Выполнил:** Сергей

**Цель работы:** запустить веб-сервер Nginx из готового образа Docker Hub, научиться управлять контейнером и отредактировать стартовую страницу `index.html`.

---

## 1. Проверка Docker

Проверил, что Docker установлен, и посмотрел его версию:

```shell
docker version
```

![Версия Docker](/dockerwork/nginx/img/docker_version.png)

## 2. Подготовка (чистый лист)

Посмотрел, какие контейнеры уже есть, остановил их и удалил остановленные:

```shell
docker ps -a
docker stop $(docker ps -q)
docker container prune -f
docker ps -a
docker images
```

После очистки контейнеров не осталось. Образы `hello-world` и `welcome-to-docker` не трогал, они учебные и нужны для других работ.

![Очистка контейнеров](/welcome-to-docker/img/prep_clean.jpg)

## 3. Получение образа Nginx и запуск контейнера

Нашёл образ на Docker Hub:

```shell
docker search nginx
```

![Поиск образа nginx](/dockerwork/nginx/img/docker_search.png)

Запустил контейнер. `docker run` сам скачал образ, создал и запустил контейнер:

```shell
docker run -d --name my-nginx -p 80:80 nginx
docker ps -a
```

![Запуск контейнера](/dockerwork/nginx/img/docker_run.png)

Образ появился в списке:

```shell
docker images
```

![Список образов](/dockerwork/nginx/img/docker_images.png)

Проверил, что Nginx отвечает. Первый способ, через `curl`:

```shell
curl http://localhost/
```

![curl](/dockerwork/nginx/img/curl_nginx.png)

Второй способ, в браузере по адресу http://localhost/:

![Nginx в браузере](/dockerwork/nginx/img/web_nginx.png)

### Остановка, перезапуск и удаление

```shell
docker stop my-nginx
docker restart my-nginx
docker stop my-nginx
docker rm my-nginx
```

![Остановка, перезапуск, удаление](/dockerwork/nginx/img/stop_restart.png)

### Второй контейнер из того же образа

Из одного образа можно запустить несколько контейнеров. Запустил второй на порту 81 с другим именем:

```shell
docker run -d --name nginx-my -p 81:80 nginx
```

![Второй контейнер](/dockerwork/nginx/img/second_container.png)

Страница второго контейнера по адресу http://localhost:81/:

![Nginx на порту 81](/dockerwork/nginx/img/web_nginx_81.png)

Потом удалил второй контейнер и сам образ:

```shell
docker stop nginx-my
docker rm nginx-my
docker rmi 6a3df739b631
```

![Удаление образа](/dockerwork/nginx/img/rm_image.png)

## 4. Повторный запуск

Снова запустил Nginx, образ скачался заново:

```shell
docker run -d --name my-nginx -p 80:80 nginx
docker images
```

![Образ после повторного запуска](/dockerwork/nginx/img/images_again.png)

Состояние контейнера:

```shell
docker ps
docker ps -a
```

![Контейнер](/dockerwork/nginx/img/container_ps.png)

## 5. Управление контейнером

### Мониторинг

Ресурсы, которые потребляет контейнер:

```shell
docker stats --no-stream
```

![docker stats](/dockerwork/nginx/img/stats.png)

Лог контейнера (видны запуск воркеров и мои запросы к серверу):

```shell
docker logs my-nginx
```

![docker logs](/dockerwork/nginx/img/logs.png)

### Работа внутри контейнера

Зашёл в контейнер:

```shell
docker exec -it my-nginx bash
```

Информация об ОС:

```shell
uname -a
cat /etc/os-release
```

![uname](/dockerwork/nginx/img/uname.png)

![os-release](/dockerwork/nginx/img/os_release.png)

Установил несколько программ:

```shell
apt update && apt install -y fastfetch htop inxi cmatrix hollywood caca-utils mc micro
```

Во время установки одна из программ спросила раскладку клавиатуры, я выбрал английскую (`1`):

![Установка программ](/dockerwork/nginx/img/apt_install.png)

`fastfetch` показывает сводку о системе:

```shell
fastfetch
```

![fastfetch](/dockerwork/nginx/img/fastfetch.png)

`htop` показывает процессы (видно мастер-процесс nginx и его воркеры):

```shell
htop
```

![htop](/dockerwork/nginx/img/htop.png)

`cmatrix`:

```shell
cmatrix
```

![cmatrix](/dockerwork/nginx/img/cmatrix.png)

`cacafire`:

```shell
cacafire
```

![cacafire](/dockerwork/nginx/img/cacafire.png)

`hollywood` запускает сразу несколько окон в tmux (atop, bmon, логи и другое):

```shell
hollywood
```

![hollywood](/dockerwork/nginx/img/hollywood.png)

## 6. Редактирование страницы Nginx

Главная часть работы. Стартовая страница лежит в контейнере по пути `/usr/share/nginx/html/index.html`. Я заменил её на свою, на русском языке, с добавлением стилей и своего имени. Готовый файл лежит рядом: [index.html](index.html).

```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Приветственная страница index.html</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #eaf2fb;
            color: #1f2d3d;
            text-align: center;
            padding-top: 80px;
        }
        h1 { color: #0b6bcb; }
        p  { font-size: 18px; }
        .author { margin-top: 40px; color: #556; }
    </style>
</head>
<body>
    <h1>Привет из контейнера index.html! 🐱</h1>
    <p>Эта страница отдаётся веб-сервером Nginx из Docker-контейнера.</p>
    <p>Лабораторная работа по Docker: готовый образ Nginx.</p>
    <p class="author">Выполнил: Сергей</p>
</body>
</html>
```

Проверил, что файл внутри контейнера изменился:

![index.html внутри контейнера](/dockerwork/nginx/img/edit_index.png)

Обновил страницу в браузере, изменения применились:

![Изменённая страница](/dockerwork/nginx/img/web_changed.png)

## Вывод

Научился брать готовый образ с Docker Hub, запускать из него контейнеры, смотреть их состояние, логи и нагрузку, заходить внутрь и менять файлы. Отредактировал стартовую страницу Nginx, и она отдаётся уже с моим текстом.
