# MathCalculatorApp — Java 21 HTTP-приложение с Docker и CI/CD

Простое кроссплатформенное Java-приложение на **Java 21** с встроенным HTTP-сервером, упакованное в Docker-образ с использованием **multistage build**. Автоматическая сборка и публикация образа настроены через **GitHub Actions** с публикацией в **GitHub Container Registry (GHCR)**.

## Технологии

- **Язык:** Java 21
- **Сборка:** Apache Maven
- **Контейнеризация:** Docker (multistage build)
- **CI/CD:** GitHub Actions
- **Registry:** GitHub Container Registry (GHCR)

## Описание приложения

Приложение поднимает HTTP-сервер на порту `8080` и отвечает на любой GET-запрос текстовым сообщением. Это позволяет легко проверить работоспособность контейнера через `curl` или браузер.

## Запуск из Docker Registry (GHCR)

Опубликованный образ доступен в GitHub Container Registry.

### 1. Скачать образ

```bash
docker pull ghcr.io/qwerty8026/java-ci-cd-homework:latest
```
### 2. Запустить контейнер

```bash
docker run -d -p 8080:8080 --name homework-app ghcr.io/qwerty8026/java-ci-cd-homework:latest
```
### 3. Проверить работу

```bash
curl http://localhost:8080
```
