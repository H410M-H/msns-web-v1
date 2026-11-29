# MSNS-Web v1 — School Management System Prototype

[![CI](https://github.com/H410M-H/msns-web-v1/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/H410M-H/msns-web-v1/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/H410M-H/msns-web-v1?include_prereleases&style=flat-square)](https://github.com/H410M-H/msns-web-v1/releases) [![Discussions](https://img.shields.io/github/discussions/H410M-H/msns-web-v1?style=flat-square)](https://github.com/H410M-H/msns-web-v1/discussions)

Foundational v1 prototype of the **M. S. Naz High School Management System**, built using the **T3 Stack** (Next.js, tRPC, Prisma, NextAuth, Tailwind CSS, Radix UI) with containerization (`Dockerfile`). Superseded in production by `H410M-H/msns-home` and `H410M-H/msns-build`.

## 📸 Visual Preview (Live Production Evolution — `msns.edu.pk`)

![MSNS Live Portal](docs/screenshots/msns-production.png)

## 🗄️ Core Schema Models

`users` · `sessions` · `classes` · `students` · `StudentClass` · `employees` · `fees` · `SalaryAssignment` · `SalaryIncrement`

## 🚀 Getting Started

```bash
git clone https://github.com/H410M-H/msns-web-v1.git
cd msns-web-v1
npm ci
cp .env.example .env    # DATABASE_URL, NEXTAUTH_URL
./start-database.sh
npx prisma db push
npm run dev
```

Or build with Docker:

```bash
docker build -t msns-web-v1 .
docker run -p 3000:3000 --env-file .env msns-web-v1
```
