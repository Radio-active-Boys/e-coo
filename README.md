# e-coo: Medusa + Next.js E-commerce Stack

This project consists of a Medusa backend and a Next.js storefront.

## Project Structure
- `my-medusa-store/`: The Medusa backend (Dockerized).
- `gravinx-storefront/`: The Next.js storefront.

---

## 1. Prerequisites
- Docker & Docker Compose
- Node.js & npm/yarn

---

## 2. Setup Instructions

### A. Start the Medusa Backend
The backend runs in Docker containers (API, PostgreSQL, Redis).

1.  **Configure Environment**:
    Open `my-medusa-store/.env` and ensure `STORE_CORS` allows your frontend:
    ```env
    STORE_CORS=*  # For local development
    ADMIN_CORS=http://localhost:5173,http://localhost:9000
    AUTH_CORS=http://localhost:5173,http://localhost:9000,http://localhost:8000
    ```

2.  **Start Containers**:
    ```bash
    cd my-medusa-store
    docker compose up --build -d
    ```

3.  **Access Admin**:
    - URL: `http://localhost:9000/app`
    - Login: `admin@example.com` / `supersecret`

---

### B. Configure Sales Channels & API Key
Before starting the frontend, you must link your API key to a sales channel.

1.  Go to **Settings > Publishable API Keys** in the Medusa Admin.
2.  Select or create a key.
3.  **IMPORTANT**: Click on the key and ensure it is added to the **"Default Sales Channel"**.
4.  Copy the token (e.g., `pk_bb08725...`).

---

### C. Start the Next.js Storefront
The storefront needs the API key from the step above.

1.  **Configure Environment**:
    Open `gravinx-storefront/.env.local` and set your key:
    ```env
    MEDUSA_BACKEND_URL=http://localhost:9000
    NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY=your_key_here
    NEXT_PUBLIC_BASE_URL=http://localhost:8000
    ```

2.  **Start the Storefront**:
    Always clear the cache after changing environment variables:
    ```bash
    cd gravinx-storefront
    # Windows:
    Remove-Item -Recurse -Force .next; npm run dev
    # Mac/Linux:
    rm -rf .next && npm run dev
    ```
    The storefront will be available at `http://localhost:8000`.

---

## Troubleshooting
- **500 API Error**: Usually caused by an incorrect or unlinked `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY`. Ensure it is linked to the Default Sales Channel in the Admin.
- **CORS Blocked**: Ensure `STORE_CORS` in the backend `.env` is set correctly and restart the backend container.
