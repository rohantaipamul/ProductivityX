# How to View Database Records in MongoDB

This guide provides multiple methods to view and manage your ProductivityX database records.

## Method 1: MongoDB Compass (Recommended - GUI Tool)

MongoDB Compass is the official GUI tool for MongoDB. It's the easiest way to view and manage your database.

### Step 1: Download MongoDB Compass

1. Visit: https://www.mongodb.com/try/download/compass
2. Download MongoDB Compass for Windows
3. Install the application

### Step 2: Connect to Your Database

1. Open MongoDB Compass
2. In the connection string field, enter:
   ```
   mongodb://localhost:27017
   ```
   Or if you're using a custom port:
   ```
   mongodb://localhost:27017
   ```
3. Click "Connect"

### Step 3: View ProductivityX Database

1. In the left sidebar, you'll see a list of databases
2. Click on `productivityx` database
3. You'll see three collections:
   - `users` - User accounts
   - `tasks` - All tasks
   - `productivities` - Productivity metrics

### Step 4: View Records

1. Click on any collection (e.g., `users`)
2. You'll see all documents (records) in that collection
3. Click on any document to view its details
4. You can filter, sort, and search records using the toolbar

### Features in MongoDB Compass:
- ✅ View all documents in a collection
- ✅ Filter and search records
- ✅ Edit documents directly
- ✅ Add new documents
- ✅ Delete documents
- ✅ View database statistics
- ✅ Export data to JSON/CSV

---

## Method 2: MongoDB Shell (mongosh) - Command Line

If you prefer command line or don't want to install GUI tools.

### Step 1: Open Terminal/Command Prompt

Open PowerShell or Command Prompt

### Step 2: Connect to MongoDB

```bash
mongosh
```

Or if you need to specify connection:
```bash
mongosh mongodb://localhost:27017
```

### Step 3: View Databases

```bash
show dbs
```

### Step 4: Select ProductivityX Database

```bash
use productivityx
```

### Step 5: View Collections

```bash
show collections
```

You should see:
- users
- tasks
- productivities

### Step 6: View Records

**View all users:**
```bash
db.users.find().pretty()
```

**View all tasks:**
```bash
db.tasks.find().pretty()
```

**View all productivity records:**
```bash
db.productivities.find().pretty()
```

### Useful Commands:

**Count documents:**
```bash
db.users.countDocuments()
db.tasks.countDocuments()
db.productivities.countDocuments()
```

**Find specific record:**
```bash
db.users.findOne({ email: "user@example.com" })
```

**Find with filter:**
```bash
db.tasks.find({ status: "completed" }).pretty()
```

**Limit results:**
```bash
db.tasks.find().limit(10).pretty()
```

**Sort results:**
```bash
db.tasks.find().sort({ createdAt: -1 }).pretty()
```

---

## Method 3: VS Code Extension

If you use Visual Studio Code, you can view MongoDB directly in your editor.

### Step 1: Install MongoDB Extension

1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search for "MongoDB for VS Code"
4. Install the extension by MongoDB

### Step 2: Connect to Database

1. Click on the MongoDB icon in the left sidebar
2. Click "Add Connection"
3. Enter connection string: `mongodb://localhost:27017`
4. Click "Connect"

### Step 3: View Collections

1. Expand the connection
2. Expand `productivityx` database
3. Click on any collection to view documents

---

## Method 4: Studio 3T (Alternative GUI Tool)

Another popular MongoDB GUI tool.

### Step 1: Download Studio 3T

1. Visit: https://studio3t.com/download/
2. Download the free version
3. Install the application

### Step 2: Connect

1. Open Studio 3T
2. Click "New Connection"
3. Enter:
   - Server: `localhost`
   - Port: `27017`
4. Click "Test Connection" then "Save"
5. Double-click the connection to connect

### Step 3: View Data

1. Navigate to `productivityx` database
2. Click on collections to view documents

---

## Quick Reference: Database Structure

### Users Collection
```json
{
  "_id": ObjectId("..."),
  "name": "John Doe",
  "email": "john@example.com",
  "password": "hashed_password",
  "createdAt": ISODate("..."),
  "updatedAt": ISODate("...")
}
```

### Tasks Collection
```json
{
  "_id": ObjectId("..."),
  "userId": ObjectId("..."),
  "title": "Complete project",
  "description": "Finish the task",
  "category": "work",
  "priority": "high",
  "status": "completed",
  "scheduledDate": ISODate("..."),
  "scheduledTime": "09:00",
  "estimatedDuration": 60,
  "actualDuration": 45,
  "productivityScore": 85,
  "completedAt": ISODate("..."),
  "createdAt": ISODate("..."),
  "updatedAt": ISODate("...")
}
```

### Productivities Collection
```json
{
  "_id": ObjectId("..."),
  "userId": ObjectId("..."),
  "date": ISODate("..."),
  "tasksCompleted": 5,
  "tasksPlanned": 8,
  "totalWorkTime": 480,
  "productivityScore": 62.5,
  "focusTime": 360,
  "breaks": 2,
  "categoryBreakdown": {
    "work": 300,
    "personal": 60,
    "health": 0,
    "learning": 120,
    "other": 0
  },
  "createdAt": ISODate("..."),
  "updatedAt": ISODate("...")
}
```

---

## Troubleshooting

### Can't Connect to MongoDB

**Check if MongoDB is running:**
```bash
# Windows
net start MongoDB

# Check if service is running
sc query MongoDB
```

**Check MongoDB port:**
- Default port is 27017
- Make sure no firewall is blocking it

### Database Not Showing

If `productivityx` database doesn't appear:
1. Make sure you've run the application at least once
2. Create a user account through the app
3. The database will be created automatically when first document is inserted

### View Empty Collections

If collections appear empty:
1. Make sure you've created tasks through the application
2. Check if you're connected to the correct database
3. Verify your MongoDB connection string in `backend/.env`

---

## Recommended: MongoDB Compass

For beginners, **MongoDB Compass** is the best option because:
- ✅ Free and official MongoDB tool
- ✅ Easy to use GUI
- ✅ No command line needed
- ✅ Visual data browsing
- ✅ Built-in query builder
- ✅ Export capabilities

---

## Next Steps

After viewing your data, you can:
1. **Export data**: Use MongoDB Compass to export collections to JSON/CSV
2. **Backup database**: Export all collections for backup
3. **Analyze data**: Use the data for custom analysis
4. **Debug issues**: Check if data is being saved correctly

For more MongoDB commands, visit: https://docs.mongodb.com/manual/reference/method/

