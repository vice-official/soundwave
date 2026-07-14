<div align="center">

# 🎵 SoundWave

### Modern Fullstack Music Platform built with Next.js

A modern music streaming platform powered by the Spotify API, featuring server-side rendering, secure authentication, a persistent audio player, and local user data storage.

<img src="https://img.shields.io/github/license/USERNAME/REPOSITORY?style=for-the-badge" />
<img src="https://img.shields.io/github/stars/USERNAME/REPOSITORY?style=for-the-badge" />
<img src="https://img.shields.io/github/last-commit/USERNAME/REPOSITORY?style=for-the-badge" />

---

### Built With

<img src="https://skillicons.dev/icons?i=nextjs,ts,tailwind,redux,postgres,prisma,supabase,npm,git,vscode" />

<img src="https://img.shields.io/badge/Auth.js-black?style=for-the-badge&logo=auth0&logoColor=white"/>
<img src="https://img.shields.io/badge/Spotify_API-1DB954?style=for-the-badge&logo=spotify&logoColor=white"/>
<img src="https://img.shields.io/badge/Shadcn_UI-000000?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white"/>

</div>

---

# ✨ Features

- 🔐 Secure Spotify OAuth authentication
- ⚡ Server Components (React Server Components)
- 🚀 Dynamic SSR pages
- 🎧 Persistent global music player
- ❤️ Local playlists
- 🕒 Listening history
- 🔄 Automatic Spotify token refresh
- 🎨 Responsive modern UI
- 🌙 Dark mode
- 📱 Fully adaptive design

---

# 🏗 Tech Stack

| Technology | Purpose |
|------------|---------|
| Next.js App Router | Fullstack Framework |
| TypeScript | Type Safety |
| Redux Toolkit | Global Player State |
| Auth.js (NextAuth v5) | Spotify Authentication |
| Tailwind CSS | Styling |
| Shadcn UI | UI Components |
| Prisma ORM | Database ORM |
| PostgreSQL (Supabase) | Data Storage |
| Framer Motion | Animations |
| Spotify Web API | Music Data |

---

# 📂 Project Structure

```text
src
│
├── app
│   ├── api
│   │   └── auth
│   ├── library
│   ├── playlist
│   │   └── [id]
│   ├── search
│   ├── history
│   ├── layout.tsx
│   └── page.tsx
│
├── components
│   ├── Player
│   └── ui
│
├── hooks
│   └── useAudio.ts
│
├── lib
│
├── services
│
├── store
│
├── prisma
│
└── types
```

---

# ⚙️ Architecture

```text
                 Spotify API
                      │
                      │
          Server Components (RSC)
                      │
      ┌───────────────┴───────────────┐
      │                               │
 Next.js App Router             Auth.js (Spotify)
      │                               │
      └───────────────┬───────────────┘
                      │
               React Client
                      │
               Redux Toolkit
                      │
              Global Audio Player
                      │
          HTML5 Audio + Preview URL
                      │
              Route Handlers (API)
                      │
          Prisma ORM + PostgreSQL
                 (Supabase)
```

---

# 🚀 Main Functionality

## Authentication

- Spotify OAuth
- Secure JWT sessions
- Automatic Refresh Token Flow
- Server-side session validation

---

## Music

- Browse playlists
- Search tracks
- Artist pages
- Album pages
- Top tracks
- New releases

---

## Player

- Play / Pause
- Progress bar
- Volume control
- Shuffle
- Repeat
- Next / Previous
- Persistent playback between routes

---

## Local Features

Unlike a regular Spotify client, SoundWave includes its own backend.

- Personal playlists
- Listening history
- User profile
- Favorite tracks
- Custom playlist covers

---

# 🗄 Database Schema

```text
User
 ├── id
 ├── spotifyId
 ├── name
 ├── email
 ├── image
 ├── history[]
 └── localPlaylists[]

Playlist
 ├── id
 ├── name
 ├── description
 ├── coverUrl
 ├── tracks[]
 └── user

ListeningHistory
 ├── id
 ├── trackId
 ├── trackName
 ├── artistName
 ├── coverUrl
 ├── user
 └── listenedAt
```

---

# 🔐 Environment Variables

```env
DATABASE_URL=

AUTH_SECRET=

AUTH_SPOTIFY_ID=

AUTH_SPOTIFY_SECRET=

NEXTAUTH_URL=
```

---

# 🛠 Installation

```bash
git clone https://github.com/username/soundwave.git

cd soundwave

npm install
```

Create `.env`

```bash
cp .env.example .env
```

Run Prisma

```bash
npx prisma generate

npx prisma migrate dev
```

Start development server

```bash
npm run dev
```

---

# 🛣 Development Roadmap

## Phase 1

- [x] Initialize Next.js
- [x] Configure Tailwind
- [x] Configure Shadcn UI
- [x] Configure Prisma
- [x] Connect Supabase

## Phase 2

- [ ] Spotify Authentication
- [ ] Session Management
- [ ] Refresh Token Flow

## Phase 3

- [ ] Homepage
- [ ] Playlist Pages
- [ ] Search

## Phase 4

- [ ] Global Audio Player
- [ ] Redux Toolkit
- [ ] Playback Controls

## Phase 5

- [ ] Listening History
- [ ] Local Playlists
- [ ] User Profile

## Phase 6

- [ ] Animations
- [ ] Responsive Design
- [ ] Performance Optimization

---

# 📸 Preview

> Screenshots will be added after the first release.

---

# 📄 License

Distributed under the MIT License.

---

<div align="center">

Made with ❤️ using Next.js

</div>
