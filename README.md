# 🚀 Mawari Node - Simple Management Script

## Назначение / Purpose

Простой скрипт для установки и управления Mawari Node с поддержкой русского и английского языков.

Simple script for installing and managing Mawari Node with Russian and English language support.

### 🚀 Быстрый запуск / Quick Launch
```bash
bash <(curl -s https://raw.githubusercontent.com/your-repo/mawari-node/master/mawari_node.sh)
```

---

## 💻 Требования к ноде / Node Requirements

| Компонент / Component | Требование / Requirement |
|----------------------|-------------------------|
| **CPU** | 2 vCPU |
| **RAM** | 4 GB |
| **Диск / Disk** | 50 GB SSD или больше / or higher |
| **Пропускная способность / Bandwidth** | 100Mbps |
| **ОС / OS** | Ubuntu 18.04+, Debian 10+, CentOS 7+ |

### Открытые порты / Open Ports

| Порт / Port | Протокол / Protocol | Назначение / Purpose |
|-------------|-------------------|---------------------|
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |
| 8080 | TCP | API |

---

## 🌐 Социальные сети проекта / Project Social Media

### Mawari Network
- **Website**: [testnet.mawari.net](https://testnet.mawari.net)
- **Mint NFT**: [testnet.mawari.net/mint](https://testnet.mawari.net/mint)
- **Faucet**: [hub.testnet.mawari.net](https://hub.testnet.mawari.net)
- **App**: [app.testnet.mawari.net](https://app.testnet.mawari.net)

---

## 🎛 Меню / Menu Structure

### Главное меню / Main Menu
1. **🚀 Установка / Install** - Полная установка Mawari Node
2. **⚙️ Управление / Manage** - Управление установленной нодой
3. **🗑️ Удаление / Remove** - Удаление Mawari Node
4. **❌ Выход / Exit** - Завершение работы

### Меню управления / Management Menu
1. **📋 Логи / Logs** - Просмотр логов ноды
2. **🔄 Перезапуск / Restart** - Перезапуск ноды
3. **🛑 Остановка / Stop** - Остановка ноды
4. **▶️ Запуск / Start** - Запуск ноды
5. **📍 Показать адрес владельца / Show Owner Address** - Отображение адреса NFT
6. **✏️ Изменить адрес / Change Owner Address** - Смена адреса владельца
7. **❓ Команды помощи / Help Commands** - Полезные Docker команды
8. **⬅️ Назад / Back** - Возврат в главное меню

---

## 🚀 Установка ноды / Node Installation

### 1. Подготовка к установке / Preparation

#### 1.1 Создание кошелька и получение NFT / Wallet Creation and NFT Acquisition

1. **Создайте новый кошелек** для ноды
2. **Перейдите на сайт**: [testnet.mawari.net/mint](https://testnet.mawari.net/mint)
3. **Подключите кошелек** - система предложит добавить новую сеть:
   - **Chain ID**: 576
   - **Network name**: Mawari Network Testnet
   - **RPC URL**: https://rpc.testnet.mawari.net/http
   - **Currency symbol**: MAWARI
   - **Block explorer URL**: https://explorer.testnet.mawari.net
4. **Получите токены** на [hub.testnet.mawari.net](https://hub.testnet.mawari.net)
5. **Заминтьте NFT** на [testnet.mawari.net/mint](https://testnet.mawari.net/mint)

### 2. Установка через наш скрипт / Installation via Our Script

#### 2.1 Автоматическая установка / Automatic Installation

```bash
# Запуск скрипта
bash mawari_node.sh

# Выберите язык / Select language
# Выберите "1) 🚀 Установка / Install"
```

**Скрипт автоматически выполнит:**
- Обновление системы
- Установку необходимых пакетов
- Установку Docker и Docker Compose
- Настройку адреса владельца NFT
- Запуск Mawari Node

#### 2.2 Ручная установка / Manual Installation

```bash
# 1. Обновление системы
sudo apt update && sudo apt upgrade -y

# 2. Установка Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

# 3. Установка Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# 4. Настройка переменных
export MNTESTNET_IMAGE=us-east4-docker.pkg.dev/mawarinetwork-dev/mwr-net-d-car-uses4-public-docker-registry-e62e/mawari-node:latest
export OWNER_ADDRESS=0xВАШ_АДРЕС

# 5. Запуск ноды
mkdir -p ~/mawari
docker run --pull always -d \
    --name mawari-node \
    -v ~/mawari:/app/cache \
    -e OWNERS_ALLOWLIST="$OWNER_ADDRESS" \
    "$MNTESTNET_IMAGE"
```

### 3. Активация Guardian Node Client

1. **Получите burner wallet** из логов ноды
2. **Отправьте 1 токен** на burner wallet адрес
3. **Перейдите на** [app.testnet.mawari.net/licenses](https://app.testnet.mawari.net/licenses)
4. **Подключите кошелек** и выберите лицензию
5. **Делегируйте** на burner wallet адрес
6. **Статус изменится** с pending на running

---

## 💾 Важные файлы / Important Files

### Конфигурационные файлы / Configuration Files

```bash
# Файлы находятся в / Files located in:
~/mawari/

# Важные файлы / Important files:
~/mawari/owner_address    # Адрес владельца NFT / NFT owner address
~/mawari/                 # Директория кэша / Cache directory
```

### Docker команды / Docker Commands

```bash
# Основные команды / Main commands
docker ps -a                    # Показать все контейнеры / Show all containers
docker logs mawari-node -f     # Логи в реальном времени / Real-time logs
docker restart mawari-node      # Перезапуск ноды / Restart node
docker stop mawari-node        # Остановка ноды / Stop node
docker start mawari-node       # Запуск ноды / Start node

# Полезные команды / Useful commands
docker system prune            # Очистка неиспользуемых ресурсов / Clean unused resources
docker images                  # Показать образы / Show images
docker rmi <image_id>          # Удалить образ / Remove image
```

---

## 🔧 Устранение неполадок / Troubleshooting

### Проблемы с установкой / Installation Issues

#### Docker не установлен / Docker not installed
```bash
# Переустановка Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
# Перезайдите в систему / Log out and log back in
```

#### Проблемы с правами / Permission Issues
```bash
# Добавление пользователя в группу docker
sudo usermod -aG docker $USER
newgrp docker
```

### Проблемы с нодой / Node Issues

#### Нода не запускается / Node won't start
```bash
# Проверьте логи
docker logs mawari-node

# Проверьте статус контейнера
docker ps -a

# Перезапустите через скрипт
bash mawari_node.sh
# Выберите "2) ⚙️ Управление / Manage" → "2) 🔄 Перезапуск / Restart"
```

#### Проблемы с burner wallet
```bash
# Найдите burner wallet в логах
docker logs mawari-node | grep -i burner

# Проверьте баланс на faucet
# Отправьте токены на burner wallet
```

---

### Логи и диагностика / Logs and Diagnostics

```bash
# Основные логи
docker logs mawari-node -f

# Последние 100 строк логов
docker logs mawari-node --tail 100

# Проверка статуса контейнера
docker ps -a | grep mawari-node

# Проверка использования ресурсов
docker stats mawari-node
```

---

**Создано командой CryptoCompass / Created by CryptoCompass Team**

*Версия / Version: 1.0.0*

---

## 🏆 CryptoCompass

### О нас / About Us

CryptoCompass - ваш проводник в мире криптовалют. Мы создаем простые и удобные инструменты для работы с блокчейн-нодами.

CryptoCompass - your guide in the world of cryptocurrencies. We create simple and convenient tools for working with blockchain nodes.

### 🌐 Наши социальные сети / Our Social Media

- **Twitter/X**: [@0xGreenFlag](https://x.com/0xGreenFlag) - Новости и обновления
- **YouTube**: [@beloglazovpro](https://www.youtube.com/@beloglazovpro) - Обучающие видео и гайды
- **Telegram**: [@beloglazovpro](https://t.me/beloglazovpro) - Канал CryptoCompass с эксклюзивным контентом

[![GitHub](https://img.shields.io/badge/GitHub-mawari--node-blue?style=flat-square&logo=github)](https://github.com/st567/mawari-node)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0.0-orange?style=flat-square)](https://github.com/st567/mawari-nod/releases)
