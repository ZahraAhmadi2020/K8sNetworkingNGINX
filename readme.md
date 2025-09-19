# Упражнение 303 - Сети

## Цель
Настройка веб-сервера Nginx в Kubernetes с помощью служб Deployment, ClusterIP, NodePort, LoadBalancer, port-forward и Ingress с Traefik.

## Среда
- Система: Ubuntu на VirtualBox (ARM64).
- Сеть: NAT с IP 10.0.2.15.
- Кластер: k3s с Traefik v3.3.6.
- Инструменты: kubectl, curl, Helm v3.17.3.

## Этапы реализации проекта

### 0. Подготовка среды
- Проверьте k3s:
```баш
 kubectl get nodes
