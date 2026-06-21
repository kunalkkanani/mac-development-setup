# 🚀 Mac Development & AI Workstation

This document is the single source of truth for rebuilding, maintaining, and operating my complete development workstation.

Goals:

* Reproducible setup
* Version isolation
* Local HTTPS
* Dockerized infrastructure
* Multi-language development
* Local AI experimentation
* Easy replication
* Consistent project structure

---

# Philosophy

Every project should be isolated.

Examples:

```text
Node Projects
→ nvm

Python Projects
→ pyenv + uv + venv

PHP Projects
→ Homebrew PHP versions

Rust Projects
→ rustup

Infrastructure
→ Docker

Local Domains & HTTPS
→ Caddy
```

This allows different projects to run different versions without conflicts.

Examples:

```text
Project A
Node 20

Project B
Node 22

Project C
Python 3.11

Project D
Python 3.12
```

Everything can coexist safely.

---

# Workspace Structure

Everything lives under:

```text
~/workspace
```

Structure:

```text
~/workspace

├── notes/
│
├── ai/
│   ├── openwebui/
│   └── comfyui/
│
└── projects/
```

---

## notes/

Contains documentation.

Examples:

```text
workstation.md
docker.md
git-ssh.md
```

---

## ai/

Contains AI tooling.

Current tools:

```text
OpenWebUI
ComfyUI Desktop
```

---

## projects/

Contains all repositories.

Rule:

```text
One repository = One folder
```

Examples:

```text
laravel-crm
nextjs-app
fastapi-agent
rust-service
```

Every project should contain:

```text
README.md
.env.example
.gitignore
```

---

# Applications

Install manually:

```text
Google Chrome
Warp
VS Code
Cursor
Slack
1Password
Claude Desktop
Docker Desktop
ComfyUI Desktop
```

---

# Homebrew

Install:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Add to shell:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile

source ~/.zprofile
```

Verify:

```bash
brew doctor
```

---

# Core Packages

Install:

```bash
brew install git

brew install caddy

brew install nvm

brew install pyenv

brew install uv

brew install ollama

brew install composer

brew install php

brew install php@8.3
```

---

# Shell Configuration

## ~/.zprofile

```bash
eval "$(/opt/homebrew/bin/brew shellenv)"
source ~/.zshrc
```

---

## ~/.zshrc

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"
[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"

export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"

eval "$(pyenv init -)"

export PATH="$HOME/.composer/vendor/bin:$PATH"

# Start SSH agent if not running
if ! pgrep -u "$USER" ssh-agent > /dev/null; then
  eval "$(ssh-agent -s)"
fi
```

Reload:

```bash
source ~/.zshrc
```

---

# Important Files To Backup

```text
~/.zshrc

~/.zprofile

~/.ssh/config

/opt/homebrew/etc/Caddyfile

~/workspace/notes
```

Everything else can be rebuilt.

---

# Git & SSH

## Generate SSH Key

```bash
ssh-keygen -t ed25519 -C "your-email@example.com"
```

Example:

```text
~/.ssh/id_ed25519_github_personal
```

---

## SSH Config

File:

```text
~/.ssh/config
```

Example:

```text
Host github-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github_personal
```

---

## Add Key

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_github_personal
```

---

## Test

```bash
ssh -T github-personal
```

---

## Clone Repository

```bash
git clone git@github-personal:username/repository.git
```

---

## Change Existing Remote

```bash
git remote set-url origin git@github-personal:username/repository.git
```

---

## Git Identity

```bash
git config --global user.name "Your Name"

git config --global user.email "your@email.com"
```

---

# Local Infrastructure

## Why Caddy?

Caddy provides:

```text
Local HTTPS
Reverse Proxy
Clean URLs
Automatic Certificates
```

Instead of:

```text
http://localhost:8001
```

We use:

```text
https://laravel-test.local
```

---

# Caddy

Start:

```bash
brew services start caddy
```

Check:

```bash
brew services list
```

Config file:

```text
/opt/homebrew/etc/Caddyfile
```

Edit:

```bash
nano /opt/homebrew/etc/Caddyfile
```

Example:

```text
laravel-test.local {
    reverse_proxy localhost:8001
}

django-test.local {
    reverse_proxy localhost:8002
}

fastapi-test.local {
    reverse_proxy localhost:8003
}

nextjs-test.local {
    reverse_proxy localhost:3001
}

openwebui.local {
    reverse_proxy localhost:3000
}

comfyui.local {
    reverse_proxy localhost:8188
}
```

Restart:

```bash
brew services restart caddy
```

---

# Hosts File

Edit:

```bash
sudo nano /etc/hosts
```

Example:

```text
127.0.0.1 laravel-test.local
127.0.0.1 django-test.local
127.0.0.1 fastapi-test.local
127.0.0.1 nextjs-test.local
127.0.0.1 openwebui.local
127.0.0.1 comfyui.local
```

---

# Local SSL

Trust certificates:

```bash
caddy trust
```

Certificates are issued by:

```text
Caddy Local Authority
```

---

# Docker

## Why Docker?

Different projects need different infrastructure versions.

Examples:

```text
MySQL 8
PostgreSQL 17
Redis 7
MongoDB 8
```

Installing everything directly on macOS becomes difficult to maintain.

Docker provides:

```text
Version Isolation
Easy Upgrades
Easy Cleanup
Consistent Environments
Reproducible Setup
```

---

# Docker Commands

Running containers:

```bash
docker ps
```

All containers:

```bash
docker ps -a
```

Start:

```bash
docker start container-name
```

Stop:

```bash
docker stop container-name
```

Logs:

```bash
docker logs -f container-name
```

Remove:

```bash
docker rm -f container-name
```

Cleanup:

```bash
docker system prune -a
```

Use carefully.

---

# Databases

## MySQL

Create:

```bash
docker run -d \
  --name mysql8 \
  -p 3307:3306 \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql:8
```

Connection:

```text
Host: 127.0.0.1
Port: 3307
User: root
Password: root
```

---

## PostgreSQL

Create:

```bash
docker run -d \
  --name postgres17 \
  -p 5433:5432 \
  -e POSTGRES_PASSWORD=postgres \
  postgres:17
```

Connection:

```text
Host: 127.0.0.1
Port: 5433
User: postgres
Password: postgres
```

---

## Redis

Create:

```bash
docker run -d \
  --name redis7 \
  -p 6379:6379 \
  redis:latest
```

Connection:

```text
Host: 127.0.0.1
Port: 6379
```

---

## MongoDB

Create:

```bash
docker run -d \
  --name mongodb8 \
  -p 27017:27017 \
  mongo:8
```

Connection:

```text
Host: 127.0.0.1
Port: 27017
```

---

# Node.js

Version Manager:

```text
nvm
```

---

## Install Version

```bash
nvm install 20
```

---

## Installed Versions

```bash
nvm ls
```

---

## Use Version

```bash
nvm use 20
```

---

## Default Version

```bash
nvm alias default 20
```

---

## Project Version

Create:

```text
.nvmrc
```

Example:

```text
20
```

Use:

```bash
nvm use
```

---

# New Next.js Project

Create:

```bash
cd ~/workspace/projects

npx create-next-app@latest nextjs-test

cd nextjs-test
```

Run:

```bash
npm run dev -- --port 3001
```

Caddy:

```text
nextjs-test.local {
    reverse_proxy localhost:3001
}
```

Hosts:

```text
127.0.0.1 nextjs-test.local
```

Access:

```text
https://nextjs-test.local
```

---

# Python

Version Management:

```text
pyenv
```

Dependency Management:

```text
uv
```

Environment Isolation:

```text
venv
```

Conda:

```text
Not used by default
```

---

## Install Python

```bash
pyenv install 3.12
```

---

## Installed Versions

```bash
pyenv versions
```

---

## Global Version

```bash
pyenv global 3.12
```

---

## Project Version

```bash
pyenv local 3.11
```

Creates:

```text
.python-version
```

---

## Verify

```bash
python --version

which python
```

---

# New FastAPI Project

Create:

```bash
cd ~/workspace/projects

mkdir fastapi-test

cd fastapi-test

pyenv local 3.11

uv venv

source .venv/bin/activate
```

Install:

```bash
uv pip install fastapi uvicorn
```

Create:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"status": "ok"}
```

Run:

```bash
uvicorn main:app --reload --port 8003
```

Caddy:

```text
fastapi-test.local {
    reverse_proxy localhost:8003
}
```

Hosts:

```text
127.0.0.1 fastapi-test.local
```

Access:

```text
https://fastapi-test.local
```

---

# New Django Project

Create:

```bash
cd ~/workspace/projects

mkdir django-test

cd django-test

pyenv local 3.12

uv venv

source .venv/bin/activate
```

Install:

```bash
uv pip install django
```

Create:

```bash
django-admin startproject config .
```

Run:

```bash
python manage.py migrate

python manage.py runserver 8002
```

Caddy:

```text
django-test.local {
    reverse_proxy localhost:8002
}
```

Hosts:

```text
127.0.0.1 django-test.local
```

Access:

```text
https://django-test.local
```

---

# PHP & Laravel

Managed by:

```text
Homebrew
```

---

## Check Version

```bash
php -v
```

---

## Switch Versions

PHP 8.3:

```bash
php83
```

PHP 8.5:

```bash
php85
```

---

## Composer

Install:

```bash
brew install composer
```

---

## Laravel Installer

```bash
composer global require laravel/installer
```

---

# New Laravel Project

Create:

```bash
cd ~/workspace/projects

laravel new laravel-test

cd laravel-test
```

Database:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3307
DB_DATABASE=laravel_test
DB_USERNAME=root
DB_PASSWORD=root
```

Run:

```bash
php artisan migrate

php artisan serve --port=8001
```

Caddy:

```text
laravel-test.local {
    reverse_proxy localhost:8001
}
```

Hosts:

```text
127.0.0.1 laravel-test.local
```

Access:

```text
https://laravel-test.local
```

---

# Rust

Version Manager:

```text
rustup
```

---

## Install

```bash
curl https://sh.rustup.rs -sSf | sh
```

---

## Verify

```bash
rustc --version

cargo --version
```

---

## Update

```bash
rustup update
```

---

## Stable

```bash
rustup default stable
```

---

## Nightly

```bash
rustup default nightly
```

---

# New Rust Project

Create:

```bash
cd ~/workspace/projects

cargo new rust-test

cd rust-test
```

Run:

```bash
cargo run
```

---

# AI Lab

Current AI Stack:

```text
Ollama
OpenWebUI
ComfyUI Desktop
```

---

# Ollama

Start:

```bash
brew services start ollama
```

Pull Model:

```bash
ollama pull llama3
```

Run:

```bash
ollama run llama3
```

List:

```bash
ollama list
```

---

# OpenWebUI

Installed using Docker.

Create:

```bash
docker run -d \
  -p 3000:8080 \
  -v ~/workspace/ai/openwebui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

Start:

```bash
docker start open-webui
```

Logs:

```bash
docker logs -f open-webui
```

Access:

```text
https://openwebui.local
```

Ollama Endpoint:

```text
http://host.docker.internal:11434
```

---

# ComfyUI Desktop

Installed using Desktop Application.

Settings:

```text
Host: 127.0.0.1
Port: 8188
```

Access:

```text
https://comfyui.local
```

---

# Standard Ports

```text
3000  OpenWebUI
3001  Next.js

8001  Laravel
8002  Django
8003  FastAPI

8188  ComfyUI

11434 Ollama

3307  MySQL
5433  PostgreSQL
6379  Redis
27017 MongoDB
```

---

# Troubleshooting

Reload shell:

```bash
source ~/.zshrc
```

Check ports:

```bash
lsof -i :3000
```

Kill process:

```bash
kill -9 PID
```

Check Docker:

```bash
docker ps
```

Check Node:

```bash
node -v

which node
```

Check Python:

```bash
python --version

which python
```

Check PHP:

```bash
php -v

which php
```

Check Caddy:

```bash
brew services list
```

Restart Caddy:

```bash
brew services restart caddy
```
