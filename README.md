# Containerized FastCGI Web Service & Nginx Reverse Proxy

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?style=flat-square&logo=nginx&logoColor=white)
![C](https://img.shields.io/badge/C-FastCGI-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Linux](https://img.shields.io/badge/Debian-Bookworm%20Slim-A81D33?style=flat-square&logo=debian&logoColor=white)
![CI](https://github.com/hulkar04/docker-nginx-fastcgi-proxy/actions/workflows/ci.yml/badge.svg)

## Overview

A lightweight, containerized web application architecture built with **Docker**, **Docker Compose**, **Nginx**, and a custom **C FastCGI** backend (`spawn-fcgi` + `libfcgi`). The project demonstrates minimal image construction, build-dependency cleanup, container hardening, and multi-container reverse-proxy networking.

## Key Features

- **Minimal Custom Docker Image:** Compiles the C FastCGI binary inside `debian:bookworm-slim` and purges build toolchains (`gcc`, `libc6-dev`, `libfcgi-dev`) in a single layer to minimize attack surface and image size.
- **Container Hardening (`src/part5/Dockerfile`):** Applies non-root execution and security best practices verified against container linting standards.
- **Multi-Container Reverse Proxy:** Orchestrates an isolated `app` FastCGI container behind an `nginx:stable` reverse proxy (`src/docker-compose.yml`), exposing HTTP traffic cleanly on port `80`.

## Project Structure

    .github/workflows/ci.yml      # GitHub Actions CI pipeline (Docker & Compose validation)
    src/
      Dockerfile                  # Slim Debian image with C FastCGI server & Nginx
      docker-compose.yml          # Multi-container orchestration (app + reverse proxy)
      part5/Dockerfile            # Hardened container configuration
      proxy/nginx.conf            # Reverse proxy routing configuration
      server/
        server.c                  # C FastCGI HTTP responder
        nginx/nginx.conf          # Internal FastCGI upstream configuration

## Quick Start

### Prerequisites

- **Docker Engine** (20.10+)
- **Docker Compose** (v2+)

### Build & Run with Docker Compose

    cd src
    docker compose up -d --build

### Verify Running Services

    curl -i http://localhost/
    curl -i http://localhost/status

### Stop & Clean Up

    cd src
    docker compose down --rmi local
