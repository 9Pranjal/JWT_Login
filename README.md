# JWT Login + Profile API

## Requirements
- Node.js LTS
- MongoDB local server or MongoDB Atlas
- VS Code and Postman

## Setup
1. Extract the ZIP and open the `jwt-lab` folder in VS Code.
2. Open the VS Code terminal in this folder.
3. Run `npm install`.
4. Create `.env` by copying `.env.example`:
   - PowerShell: `Copy-Item .env.example .env`
5. Edit `.env`. For local MongoDB, use `mongodb://127.0.0.1:27017/jwt_lab`. For Atlas, replace `MONGO_URI` with your Atlas connection string.
6. Replace `JWT_SECRET` with a long random secret. Never share `.env`.
7. Run `npm run dev`.
8. Wait for `MongoDB connected successfully.` and `Server running at http://localhost:5000`.

## Postman tests
Base URL: `http://localhost:5000`

### Register
POST `/api/auth/register`
Body > raw > JSON:
```json
{
  "name": "Practical Student",
  "email": "student@example.com",
  "password": "pass123"
}
```
Expected: 201 Created. Use a new email if registering again.

### Login
POST `/api/auth/login`
Body > raw > JSON:
```json
{
  "email": "student@example.com",
  "password": "pass123"
}
```
Expected: 200 OK and a JWT token. Copy the token privately.

### Profile
GET `/api/auth/profile`
Authorization > Bearer Token > paste the token from login.
Expected: 200 OK with profile data.

Remove the token and send again to test protection. Expected: 401 Unauthorized.

## API table
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Register and hash password |
| POST | /api/auth/login | Verify password and create JWT |
| GET | /api/auth/profile | Protected user profile |

## Logout note
JWT is stateless in this basic practical. Client-side logout removes the token from the client, but the token remains valid until expiry. Immediate server-side invalidation requires a token blacklist or token-version mechanism.


## Frontend website (React + Tailwind CSS)

The `client` folder contains the login, registration, and protected profile UI.

### Run the complete project

Keep the backend terminal running, then open a second terminal:

**Terminal 1 — backend (project root):**
```powershell
npm install
npm run dev
```

**Terminal 2 — frontend:**
```powershell
cd client
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

The frontend calls the existing API at `http://localhost:5000`. Registration creates a MongoDB user, login receives and stores a JWT token in browser local storage, and the profile screen sends that token as a Bearer token. Logging out removes the token from the browser.

If you already have a working `.env` file in the project root, keep it. Do not replace it with `.env.example`.
