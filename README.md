
We will build:

* ✅ User Registration
* ✅ User Login
* ✅ JWT Token Generation
* ✅ Protected Route
* ✅ SQLite Database

---

# 📁 Project Structure

```
jwt_flask_app/
│
├── jwtt.py

```

---

# 🛠 Step 1: Install Required Packages

Open terminal inside project folder:

```bash
pip install flask flask-jwt-extended
```

Or create `requirements.txt`:

```
flask
flask-jwt-extended
```

Then run:

```bash
pip install -r requirements.txt
```

---

# 🗄 Step 2: Create `app.py`

Create a file named:

```
app.py
```

Paste this full working code:

```python
from flask import Flask, request, jsonify
from flask_jwt_extended import (
    JWTManager, create_access_token,
    jwt_required, get_jwt_identity
)
import sqlite3
import datetime

app = Flask(__name__)

# Secret key for JWT
app.config["JWT_SECRET_KEY"] = "super-secret-key"

jwt = JWTManager(app)

DATABASE = "database.db"


# ----------------------------
# Database Connection
# ----------------------------
def get_db_connection():
    conn = sqlite3.connect(DATABASE)
    conn.row_factory = sqlite3.Row
    return conn


# ----------------------------
# Create Table
# ----------------------------
def create_table():
    conn = get_db_connection()
    conn.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT UNIQUE NOT NULL,
            password TEXT NOT NULL
        )
    """)
    conn.commit()
    conn.close()


create_table()


# ----------------------------
# Register User
# ----------------------------
@app.route("/register", methods=["POST"])
def register():
    data = request.get_json()
    username = data.get("username")
    password = data.get("password")

    conn = get_db_connection()

    try:
        conn.execute(
            "INSERT INTO users (username, password) VALUES (?, ?)",
            (username, password)
        )
        conn.commit()
        return jsonify({"message": "User registered successfully"}), 201
    except sqlite3.IntegrityError:
        return jsonify({"message": "Username already exists"}), 400
    finally:
        conn.close()


# ----------------------------
# Login User
# ----------------------------
@app.route("/login", methods=["POST"])
def login():
    data = request.get_json()
    username = data.get("username")
    password = data.get("password")

    conn = get_db_connection()
    user = conn.execute(
        "SELECT * FROM users WHERE username = ? AND password = ?",
        (username, password)
    ).fetchone()
    conn.close()

    if user:
        access_token = create_access_token(
            identity=username,
            expires_delta=datetime.timedelta(hours=1)
        )
        return jsonify(access_token=access_token)

    return jsonify({"message": "Invalid credentials"}), 401


# ----------------------------
# Protected Route
# ----------------------------
@app.route("/protected", methods=["GET"])
@jwt_required()
def protected():
    current_user = get_jwt_identity()
    return jsonify(logged_in_as=current_user)


# ----------------------------
# Run App
# ----------------------------
if __name__ == "__main__":
    app.run(debug=True)
```

---

# ▶ Step 3: Run the Application

In terminal:

```bash
python jwtt.py
```

You should see:

```
Running on http://127.0.0.1:5000/
```

---

# 🧪 Step 4: Test Using Postman or Curl

---

## 🔹 Register User

**POST**

```
http://127.0.0.1:5000/register
```

Body (JSON):

```json
{
  "username": "admin",
  "password": "1234"
}
```

---

## 🔹 Login

**POST**

```
http://127.0.0.1:5000/login
```

Body:

```json
{
  "username": "admin",
  "password": "1234"
}
```

You will get:

```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJh..."
}
```

---

## 🔹 Access Protected Route

**GET**

```
http://127.0.0.1:5000/protected
```

Add Header:

```
Authorization: Bearer <your_token_here>
```

Response:

```json
{
  "logged_in_as": "admin"
}
```

---

# 🔐 How JWT Works (Step-by-Step)

1. User logs in
2. Server verifies credentials
3. Server creates JWT token
4. Client stores token
5. Client sends token in headers
6. Server verifies token before allowing access

---

# ⚠️ Important (Production Notes)

* ❌ Never store passwords as plain text
* ✅ Use `werkzeug.security.generate_password_hash`
* ✅ Use HTTPS
* ✅ Use environment variables for secret key

---



