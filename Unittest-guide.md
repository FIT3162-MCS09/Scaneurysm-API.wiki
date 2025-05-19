
# 🧪 Unit Test Setup for `Scaneurysm-API`

We’re aiming to write **unit tests with full line coverage** for the backend modules in:

- `src/api/services/`
- `src/ml_lambda/`

Each Python file should have a **corresponding test file** in:

##  src/tests/



## ✅ Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/FIT3162-MCS09/Scaneurysm-API.git
cd Scaneurysm-API
```

---

### 2. Get the .env File
- Message me on WhatsApp to get the .env file.
- ⚠️ Do NOT commit this file — it contains sensitive keys.
- If it is exposed, we’ll need to rotate all keys, so please keep it local and secure.

---

3. Install Docker

If you don’t already have Docker, download it here:

👉 https://www.docker.com/products/docker-desktop

⸻

4. Run the API Locally

Make sure you’ve placed the .env file in the root directory, then run:

```bash
docker-compose up --build
```

---

5. Start Writing Unit Tests
- Place all unit test files in src/tests/
- Each module should have its own dedicated test file.

📁 Example Mapping:

Source File	Test File
- src/api/services/preprocessing_service.py
- src/tests/test_preprocessing_service.py
- src/ml_lambda/analyzer.py
- src/tests/test_analyzer.py


---

✅ Testing Goals
- Aim for 100% Python line coverage for:
- Everything under src/api/services/
- Everything under src/ml_lambda/

---
