# OpenMusic API V2

OpenMusic API V2 adalah REST API musik berbasis Hapi.js dan PostgreSQL. Project ini memiliki modul album, song, user, authentication, playlist, dan collaboration.

## Fitur

- CRUD album dan song.
- Registrasi user.
- Authentication dengan JWT.
- Playlist user.
- Collaboration playlist.
- Validasi payload dengan Joi.
- Migration database dengan node-pg-migrate.

## Teknologi

- Node.js
- Hapi.js
- PostgreSQL
- JWT
- Joi
- Bcrypt
- node-pg-migrate

## Cara Menjalankan

1. Install dependency:

```bash
npm install
```

2. Buat file `.env` sesuai konfigurasi database dan JWT.
3. Jalankan migration:

```bash
npm run migrate up
```

4. Jalankan server:

```bash
npm start
```

## Catatan Portofolio

Project ini menunjukkan kemampuan membangun REST API modular dengan Hapi.js, PostgreSQL, JWT authentication, dan validasi request.

## Deskripsi GitHub

REST API musik berbasis Hapi.js dan PostgreSQL dengan album, song, user, auth, playlist, dan collaboration modules.
