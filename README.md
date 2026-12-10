 Лабораторная работа №11 — CI/CD

## Цель работы

Настройка автоматической интеграции, сборки, публикации и развёртывания приложения с использованием GitHub Actions, Docker Hub, Kubernetes и ArgoCD.

## 1. Continuous Integration

Создано Python-приложение с юнит-тестами. При отправке изменений в ветку dev выполняются Pylint, Pytest, сборка Docker-образа и проверка HTTP-сервера.

![CI pipeline](screenshots/01-ci.png)

## 2. Работа с ветками Git

Настроена защита основной ветки main. Изменения вносятся через Pull Request.

![Branch protection](screenshots/02-branch-protection.png)

![Pull Request](screenshots/03-pull-request.png)

## 3. Continuous Delivery

После слияния изменений в main автоматически собирается Docker-образ, публикуется в Docker Hub и обновляется Kubernetes-манифест в ветке release.

![CD pipeline](screenshots/04-cd.png)

![Docker Hub](screenshots/05-dockerhub.png)

## 4. Continuous Deployment

В Kubernetes установлен ArgoCD. Настроена автоматическая синхронизация приложения с веткой release.

![ArgoCD Pods](screenshots/06-argocd-pods.png)

![ArgoCD Sync](screenshots/07-argocd-sync.png)

## 5. Проверка полного CI/CD цикла

Первая версия приложения:

![Application v1](screenshots/08-app-v1.png)

После изменения исходного кода, прохождения CI и CD новая версия автоматически развёрнута через ArgoCD.

![Application v2](screenshots/09-app-v2.png)

## Вывод

В ходе лабораторной работы настроен полный CI/CD цикл: проверка исходного кода, автоматическое тестирование, сборка Docker-образа, публикация в Docker Hub и обновление приложения в Kubernetes средствами ArgoCD.
