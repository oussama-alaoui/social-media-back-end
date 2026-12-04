# Social Media Back-End

A REST API back-end for a social-media application, built with **Node.js, Express and MongoDB (Mongoose)**.

> Early back-end project (2022). Features below are inferred from the code structure (`index.js`, `models/`, `routes/`) and `package.json`.

## Tech stack

- Node.js + Express 4
- MongoDB via Mongoose
- `bcrypt` for password hashing, `helmet` for HTTP security headers, `morgan` for logging
- Configuration via environment variables (`dotenv`)

## Getting started

```bash
npm install
cp .env.example .env   # fill in your own values
node index.js
```

## Project structure

```
index.js    # app entry point
models/     # Mongoose models
routes/     # Express routes
```

## Environment variables

See `.env.example`. Never commit a real `.env` file.

## License

MIT — see [LICENSE](LICENSE).
