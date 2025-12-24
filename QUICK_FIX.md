# Quick Fix Guide for Registration Error

## Step-by-Step Debugging

### 1. **Check Server is Running**
Open terminal and run:
```bash
npm start
```

You should see:
```
Server is running on http://localhost:3000
Connected to MySQL database
```

If you see "Database connection error", go to step 2.

---

### 2. **Check MySQL Database**

#### Make sure MySQL is running:
- **Windows**: Check Services (services.msc) - MySQL should be running
- Or open MySQL Workbench and try to connect

#### Create the database:
```bash
mysql -u root -p < database.sql
```

Or manually in MySQL:
```sql
CREATE DATABASE IF NOT EXISTS sweeyam2026;
USE sweeyam2026;
-- Then copy and paste the CREATE TABLE statement from database.sql
```

---

### 3. **Check .env File**
Create a `.env` file in the root directory with:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=sweeyam2026
PORT=3000
```

**Important**: Replace `your_mysql_password_here` with your actual MySQL root password!

---

### 4. **Check Browser Console**
1. Open the registration page
2. Press F12 to open Developer Tools
3. Go to Console tab
4. Submit the form
5. Look for error messages - they will now show specific errors

---

### 5. **Check Server Console**
Look at the terminal where the server is running. You should see:
- "Registration request received"
- "Executing SQL query with values: ..."
- Either success or specific error message

---

### 6. **Common Errors & Solutions**

#### Error: "Cannot connect to server"
- **Solution**: Make sure `npm start` is running
- Check if port 3000 is available

#### Error: "Database connection error"
- **Solution**: 
  - Check MySQL is running
  - Verify .env file has correct password
  - Make sure database exists (run database.sql)

#### Error: "Table 'registrations' doesn't exist"
- **Solution**: Run the database.sql script

#### Error: "ER_DUP_ENTRY"
- **Solution**: This email is already registered (normal if trying same email twice)

---

### 7. **Test the API Directly**

Open browser console and test:
```javascript
fetch('/api/register', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({
        fullName: 'Test User',
        email: 'test@example.com',
        phone: '1234567890',
        institution: 'Test University',
        degreeOrTitle: 'Student',
        registrationType: 'student'
    })
})
.then(r => r.json())
.then(console.log)
.catch(console.error);
```

This will show you the exact error message.

---

## Still Not Working?

1. **Check all dependencies installed**:
   ```bash
   npm install
   ```

2. **Verify file structure**:
   ```
   SWEeyam/
   ├── server.js
   ├── database.sql
   ├── .env (create this!)
   ├── index.html
   ├── register.html
   ├── js/
   │   └── register.js
   └── package.json
   ```

3. **Restart everything**:
   - Stop the server (Ctrl+C)
   - Restart MySQL service
   - Run `npm start` again

