# Windows Prerequisites and Installation Guide

Date: 2026-04-22  
Project: E-Commerce Backend API (Laravel 11 + PostgreSQL + Redis + Docker)

## 1. What You Need

## Required (minimum to start this project)

1. Git
2. Docker Desktop (with Docker Compose v2)
3. Composer (for Laravel install and PHP dependencies)
4. PHP 8.3 CLI (required by Composer/Laravel tooling on host)

## Recommended (strongly useful)

1. VS Code
2. Postman or Insomnia (API testing)
3. TablePlus, DBeaver, or pgAdmin (database inspection)
4. RedisInsight (Redis queue/cache inspection)

## Optional (quality of life)

1. Node.js LTS (for tooling/scripts if needed later)
2. Make-like task runner (or just use shell scripts)

## 2. Install in This Exact Order (Windows)

Use PowerShell as Administrator.

## Step A: Install Winget (if missing)

Winget is usually preinstalled on modern Windows 11.

Check:

```powershell
winget --version
```

If missing, install/repair App Installer from Microsoft Store, then re-open terminal.

## Step B: Install Git

```powershell
winget install --id Git.Git -e --source winget
```

Verify:

```powershell
git --version
```

## Step C: Install Docker Desktop

```powershell
winget install --id Docker.DockerDesktop -e --source winget
```

After install:

1. Start Docker Desktop.
2. Enable WSL2 integration when prompted.
3. Wait until Docker shows "Engine running".

Verify:

```powershell
docker --version
docker compose version
```

## Step D: Install PHP 8.3

```powershell
winget install --id PHP.PHP.8.3 -e --source winget
```

If this package ID is unavailable on your machine, use:

```powershell
winget search php
```

Then install a PHP 8.3 package from the list.

Verify:

```powershell
php -v
```

## Step E: Install Composer

Preferred:

```powershell
winget install --id Composer.Composer -e --source winget
```

If winget package is unavailable, install from:

- https://getcomposer.org/download/

Verify:

```powershell
composer --version
```

## Step F: Install VS Code (if needed)

```powershell
winget install --id Microsoft.VisualStudioCode -e --source winget
```

## Step G: Install API Client (optional but recommended)

Postman:

```powershell
winget install --id Postman.Postman -e --source winget
```

Insomnia:

```powershell
winget install --id Kong.Insomnia -e --source winget
```

## Step H: Install DB GUI (optional)

DBeaver:

```powershell
winget install --id dbeaver.dbeaver -e --source winget
```

TablePlus (if package exists in your feed):

```powershell
winget search tableplus
```

## Step I: Install RedisInsight (optional)

```powershell
winget install --id Redis.RedisInsight -e --source winget
```

## 3. Post-Install Checks

Run all of these in a new terminal:

```powershell
git --version
docker --version
docker compose version
php -v
composer --version
```

If all commands return versions, your machine is ready.

## 4. Common Fixes

## "Command not found" after install

1. Close all terminals.
2. Open a new terminal.
3. If still failing, restart Windows.

## Docker command exists but engine not running

1. Open Docker Desktop.
2. Wait for status "Running".
3. Retry docker commands.

## Composer fails because PHP is missing

Install PHP first, then reinstall Composer.

## WSL2 issues

Run in elevated PowerShell:

```powershell
wsl --install
```

Then reboot and reopen Docker Desktop.

## 5. What We Need Specifically for This Project

At minimum, before code scaffolding we need:

1. Docker Desktop
2. Docker Compose v2
3. Composer
4. PHP 8.3
5. Git

Everything else is optional but useful.

## 6. Next Command Sequence Once Installs Are Done

From project root:

```bash
composer create-project laravel/laravel . "^11.0"
composer require php-open-source-saver/jwt-auth
```

Then we proceed with:

1. Docker files
2. Environment wiring
3. `/api/v1/health`
4. Migrations and enums
