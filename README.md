<div align="center">

# PHOTO · публикация фотоинструментов

**Репозиторий конфигурации GitHub Actions для сборки и публикации PHOTO из основного проекта Goldlexx Tools.**

![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Deployment-2088FF?logo=githubactions&logoColor=white)
![Source](https://img.shields.io/badge/Source-goldlexx%2Fgoldlexx--tools-181717?logo=github)

[PHOTO](https://photo.goldlexx.ru/) · [Основной исходный код](https://github.com/goldlexx/goldlexx-tools)

</div>

## Назначение

Этот репозиторий не содержит исходный код приложения. Он отвечает за отдельный процесс публикации фотоинструментов на домене [photo.goldlexx.ru](https://photo.goldlexx.ru/).

Единая кодовая база, интерфейс, обработчики и тесты находятся в [goldlexx/goldlexx-tools](https://github.com/goldlexx/goldlexx-tools). Workflow этого репозитория получает конкретный commit SHA исходного проекта, собирает направление PHOTO и публикует подготовленный статический артефакт в GitHub Pages.

## Как работает публикация

1. Запуск workflow вручную через **Actions → Deploy PHOTO to GitHub Pages**.
2. Передача полного 40-символьного SHA коммита из `goldlexx/goldlexx-tools`.
3. Проверка формата SHA и точного совпадения checkout-коммита.
4. Проверка ожидаемого origin и корневого base path GitHub Pages.
5. Установка Node.js 24 и зависимостей исходного проекта.
6. Сборка направления PHOTO и подготовка лицензионных материалов.
7. Проверка release-материалов и публикация через GitHub Pages.

Workflow находится в [`.github/workflows/pages.yml`](.github/workflows/pages.yml).

## Важные ограничения

- Не редактируйте приложение в этом репозитории — здесь нет его исходников.
- Для изменений интерфейса и логики используйте `goldlexx/goldlexx-tools`.
- Публикуйте только проверенный commit SHA после успешного CI основного репозитория.
- Workflow проверяет, что Pages настроен на `https://photo.goldlexx.ru` и корневой путь.
- Этот репозиторий содержит только конфигурацию публикации.

## Статус

PHOTO публикуется отдельно от главного портала и DOCUMENTS, но собирается из общей кодовой базы.
