# Practica: Ansible con 5 servidores Ubuntu en Docker

Esta practica crea 5 servidores Ubuntu con SSH usando Docker Compose y luego usa Ansible para automatizar tareas en todos los servidores.

## Archivos

- `Dockerfile`: imagen Ubuntu con `openssh-server`, usuario `ansible` y sudo sin password.
- `docker-compose.yml`: levanta 5 servidores Ubuntu.
- `inventario.ini`: inventario de Ansible con usuario y clave `ansible`.
- `ansible.cfg`: configuracion de Ansible para usar el inventario e ignorar advertencias SSH.
- `playbook.yml`: playbook que automatiza la configuracion solicitada.

## 1. Levantar los servidores

```bash
docker compose up -d --build
```

Los servidores quedan publicados en los puertos:

```text
servidor1 -> localhost:2221
servidor2 -> localhost:2222
servidor3 -> localhost:2223
servidor4 -> localhost:2224
servidor5 -> localhost:2225
```

## 2. Instalar Ansible en WSL/Ubuntu

En Windows, primero instalar WSL si no esta instalado:

```powershell
wsl --install
```

Luego abrir Ubuntu/WSL e instalar Ansible:

```bash
sudo apt update
sudo apt install -y ansible sshpass
```

## 3. Ejecutar el playbook

Desde la carpeta del proyecto:

```bash
ansible all -m ping
ansible-playbook playbook.yml
```

## Automatizacion realizada

El playbook hace lo siguiente en los 5 servidores:

- Actualiza la cache de paquetes APT.
- Crea el usuario `itla`.
- Crea la carpeta `/home/ansible/app`.
- Crea el archivo `/home/ansible/app/hola.txt`.
- Instala las aplicaciones `cowsay` y `htop`.

## Detener los servidores

```bash
docker compose down
```
