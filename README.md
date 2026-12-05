# EnTouch — Backend API

**EnTouch** is a communication platform for deaf and mute users. It translates sign language videos to text, turns text back into sign language, and gives users a full social space: real-time chat, friends, and a community feed.

This repository contains the **ASP.NET Core 8 Web API** that powers the EnTouch mobile app. It was built as a graduation project in Computer Science (Higher Technological Institute, 2026).

---

## ✨ Features

**Authentication & accounts**
- Register / login with **JWT access tokens + refresh tokens** (ASP.NET Core Identity)
- Social login with **Google** and **Facebook**
- Forgot password with **OTP** sent by **email** (MailKit) or **SMS** (Twilio)
- User profile and personal settings

**Sign language**
- **Sign-to-text:** upload a video and get the translated text from an AI model
- **Text-to-sign:** generate a sign language video from text
- Video processing with **FFmpeg** before sending to the AI service
- Sign dictionary with search and a "sign of the day"
- Translation history per user

**Real-time chat (SignalR)**
- One-to-one messaging over a SignalR hub (`/chatHub`), including video messages
- Online users, last seen, read receipts and unread counters
- **Push notifications** with Firebase Cloud Messaging

**Social**
- Friends: requests, accept / reject, suggestions, search
- Community feed with posts, likes and comments (paginated)
- Media upload

---

## 🛠 Tech stack

| Area | Technology |
|---|---|
| Framework | ASP.NET Core 8 Web API, C# |
| Architecture | Clean Architecture (Domain / Application / Infrastructure / API) |
| Data | Entity Framework Core 8, SQL Server, code-first migrations |
| Auth | ASP.NET Core Identity, JWT Bearer, refresh tokens, Google & Facebook OAuth |
| Real-time | SignalR |
| Integrations | Firebase Cloud Messaging, Twilio SMS, SMTP email (MailKit), AI model API |
| Media | FFmpeg (Xabe.FFmpeg) |
| Docs | Swagger / OpenAPI with JWT support |

---

## 📁 Project structure

```
Backend/EnTouch.sln
├── EnTouch.Domain           # Entities: User, Message, Friendship, Post, Comment, Like, Translation, DictionarySign...
├── EnTouch.Application      # DTOs and request/response contracts
├── EnTouch.Infrastructure   # EF Core DbContext and migrations
└── EnTouch.API              # Controllers, SignalR hub, services, Program.cs
```

---

## 🔌 API overview

| Controller | Main endpoints |
|---|---|
| `Auth` | `POST register`, `login`, `refresh`, `logout` |
| `SocialAuth` | `POST google`, `facebook` |
| `ForgotPassword` | `POST send-otp`, `verify-otp`, `reset-password` |
| `User` / `Settings` | `GET me`, `GET/PUT settings` |
| `SignLanguage` / `Translation` | `POST translate`, `POST create`, `POST Transcript`, `GET my-history` |
| `Dictionary` | `GET`, `GET search`, `GET sign-of-the-day` |
| `Chat` | `GET conversations`, `GET conversation/{userId}`, `POST mark-as-read/{userId}`, `GET online-users`, `GET unread-count`, `GET last-seen/{userId}`, `POST register-device` |
| `Friends` | `GET`, `GET suggestions`, `GET pending`, `GET search`, `POST request/{id}`, `PUT accept/{id}`, `PUT reject/{id}`, `DELETE {id}` |
| `Community` | `GET feed`, `GET my-posts`, `POST post`, `DELETE post/{id}`, `POST post/{id}/like`, `GET post/{id}/comments`, `POST post/{id}/comment`, `DELETE comment/{id}` |
| `Media` | `POST upload` |

All routes are under `/api/{controller}`. Full, interactive documentation is available in **Swagger** at `/swagger` when the API runs.

---

## 🚀 Getting started

**Requirements:** .NET 8 SDK, SQL Server (or LocalDB), FFmpeg binaries.

```bash
git clone https://github.com/Bavly122/EnTouch-Backend.git
cd EnTouch-Backend/Backend
```

1. Copy `EnTouch.API/appsettings.example.json` to `EnTouch.API/appsettings.json` and fill in your own values (connection string, JWT key, email, Twilio, OAuth).
2. Put your Firebase service account file at `EnTouch.API/firebase-service-account.json` (needed for push notifications).
3. Put the FFmpeg executables in an `ffmpeg` folder next to the API build output.
4. Apply the migrations and run:

```bash
dotnet ef database update --project EnTouch.Infrastructure --startup-project EnTouch.API
dotnet run --project EnTouch.API
```

Then open `http://localhost:5106/swagger`.

> Secrets are **never** committed: `appsettings.json`, the Firebase key and publish profiles are ignored by git.

---

## 👤 Author

**Bavly** — Backend Developer (ASP.NET Core)
