# SkillSwap - Complete Beginner's Guide

## 🎯 What is SkillSwap?

Imagine you're good at **Python programming** but you want to learn **Web Design**. At the same time, your friend is great at **Web Design** but wants to learn **Python**.

**SkillSwap** is a desktop application that helps students like you find each other and exchange skills! It's like a **matchmaking app for learning** - but instead of dating, you're finding study partners.

---

## 🖥️ What Does "Desktop Application" Mean?

Unlike websites that you open in a browser (like Facebook or YouTube), SkillSwap is a **program that runs directly on your computer** - just like Microsoft Word or Spotify.

When you double-click to open it, a window appears on your screen where you can:
- Login with your account
- Browse other students' skills
- Book learning sessions
- Rate your learning partners
- See who's the best tutor on campus

---

## 🏗️ What is SkillSwap Built With?

Think of building an app like building a house. You need different materials:

### 1. **Java** - The Main Programming Language
- **What it is:** Java is like English or Spanish - but for computers! Programmers write instructions in Java, and the computer understands them.
- **Why Java?** It works on Windows, Mac, and Linux - write once, run anywhere!
- **In SkillSwap:** All the logic (how login works, how matching works, etc.) is written in Java.

### 2. **Java Swing** - The User Interface (UI)
- **What it is:** Swing is a toolkit that creates windows, buttons, text boxes, and other visual elements you see on screen.
- **Think of it like:** Building blocks for making the app's "face" - the part you interact with.
- **In SkillSwap:** Every screen you see (login screen, dashboard, profile page) is made with Swing.

### 3. **H2 Database** - Where Data is Stored
- **What it is:** A database is like a super-organized digital filing cabinet that stores all your information.
- **Why H2?** It's embedded (no server needed!), portable (one file), and perfect for desktop apps like SkillSwap.
- **In SkillSwap:** It remembers:
  - Your username and password
  - Your skills and profile
  - All the sessions you created
  - Messages between students
  - Ratings you gave and received

> 💡 **Want to know more?** Read [WHY_H2_DATABASE.md](WHY_H2_DATABASE.md) for a complete comparison with MySQL, PostgreSQL, and other databases!

### 4. **BCrypt** - Password Security
- **What it is:** A special way to scramble passwords so hackers can't steal them.
- **Example:** If your password is `pass123`, BCrypt stores it as `$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy`
- **In SkillSwap:** When you register, your password is scrambled. When you login, it checks if the scrambled version matches!

---

## 📁 How is the Project Organized?

Your SkillSwap folder is organized like a filing system. Here's what each folder does:

```
SkillSwap/
├── src/                          ← Where all the Java code lives
│   └── com/skillswap/
│       ├── Main.java             ← The starting point of the app
│       ├── model/                ← Data structures (what a "User" looks like, what a "Session" looks like)
│       ├── view/                 ← All the screens and windows you see
│       ├── dao/                  ← Code that talks to the database
│       └── util/                 ← Helper tools (password encryption, validation)
│
├── lib/                          ← External libraries (H2 database, BCrypt)
├── bin/                          ← Compiled code (computer-readable version)
├── tests/                        ← Test code to make sure everything works
│
├── build.bat                     ← Windows script to compile and run
├── build.sh                      ← Mac/Linux script to compile and run
├── ViewDatabase.bat              ← Opens the database viewer
└── README.md                     ← Instructions for using the app
```

---

## 🧩 Understanding the Architecture (MVC Pattern)

SkillSwap uses something called **MVC Architecture**. Think of it like a restaurant:

### **M = Model** (The Kitchen)
- **What it does:** Defines what data looks like
- **Files:** `User.java`, `Session.java`, `Booking.java`, `Rating.java`
- **Example:** A `User` has a name, email, password, skills, etc.

```java
// This is what a User "looks like" in code
public class User {
    private int id;
    private String name;
    private String email;
    private String password;
    private String skills;
    // ... more fields
}
```

### **V = View** (The Dining Room)
- **What it does:** What you see and interact with
- **Files:** `LoginFrame.java`, `DashboardFrame.java`, `FindMatchesFrame.java`
- **Example:** The login screen with email/password text boxes and a "Login" button

### **C = Controller/DAO** (The Waiters)
- **What it does:** Connects the View and Model - takes your actions and updates the database
- **Files:** `UserDAO.java`, `SessionDAO.java`, `BookingDAO.java`
- **Example:** When you click "Login", the DAO checks if your email/password match the database

**Why use MVC?**
- Keeps code organized
- Easy to fix bugs (know exactly where to look)
- Multiple people can work on different parts

---

## 🔄 How Does SkillSwap Actually Work?

Let's trace what happens when you use SkillSwap:

### **Scenario 1: Logging In**

1. **You type your email and password** → View (`LoginFrame.java`)
2. **You click "Login" button** → View sends data to DAO
3. **DAO asks database: "Is this user real?"** → (`UserDAO.java` queries database)
4. **Database responds: "Yes, here's their info"** → Returns User object
5. **Dashboard opens with your name** → View (`DashboardFrame.java`) displays your data

```
You → LoginFrame → UserDAO → Database → User object → DashboardFrame
```

### **Scenario 2: Booking a Session**

1. **You browse available sessions** → `FindMatchesFrame.java`
2. **You click "Book Session" button** → Calls `BookingDAO.createBooking()`
3. **DAO checks:**
   - Is the session full? (capacity check)
   - Have you already booked this? (duplicate check)
   - Is the date in the past? (validation)
4. **If all checks pass:**
   - New booking is saved to database
   - Automatic message is sent to the host
   - Notification badge [1] appears on your dashboard
5. **Screen refreshes** → You see "Booking Pending"

```
You → FindMatchesFrame → BookingDAO → Database checks → Success → Message sent
```

### **Scenario 3: Rating Someone**

1. **You complete a learning session**
2. **Status changes to "Completed"** → Database updates
3. **"Rate" button appears** → `MyExchangesFrame.java`
4. **You click "Rate" and give 5 stars** → `RateSessionDialog.java` opens
5. **You submit the rating** → `RatingDAO.createRating()` saves to database
6. **Partner's average rating updates** → Leaderboard recalculates
7. **Now your partner can rate YOU back!** → Bidirectional ratings ✅

```
You → Rate Button → RateSessionDialog → RatingDAO → Database → Leaderboard updates
```

---

## 🗄️ How Does the Database Work?

The database is like a spreadsheet with multiple tabs. Each "tab" is called a **table**.

### **Tables in SkillSwap:**

#### **1. Users Table**
Stores everyone who registered:

| id | name | email | password | skills | skills_to_learn |
|----|------|-------|----------|--------|-----------------|
| 1 | Alice Johnson | alice@uni.edu | $2a$10$... | Java, SQL | Python, ML |
| 2 | Bob Smith | bob@uni.edu | $2a$10$... | Python, ML | Java, SQL |

#### **2. Sessions Table**
All the teaching/learning sessions available:

| id | tutor_id | title | skill | scheduled_at | max_capacity | status |
|----|----------|-------|-------|--------------|--------------|--------|
| 1 | 1 | Java Workshop | Java | 2026-11-20 18:00 | 10 | open |
| 2 | 2 | Python 101 | Python | 2026-11-21 15:00 | 15 | open |

#### **3. Bookings Table**
Who booked which session:

| id | session_id | learner_id | status | created_at |
|----|------------|------------|--------|------------|
| 1 | 1 | 2 | pending | 2026-11-15 10:30 |
| 2 | 2 | 1 | confirmed | 2026-11-16 14:00 |

#### **4. Ratings Table**
Reviews after sessions complete:

| id | booking_id | rating | review | rated_by_learner |
|----|------------|--------|--------|------------------|
| 1 | 2 | 5 | Great teacher! | true |
| 2 | 2 | 5 | Good student! | false |

#### **5. Messages Table**
In-app messages between users:

| id | sender_id | receiver_id | content | is_read |
|----|-----------|-------------|---------|---------|
| 1 | 1 | 2 | Your booking is confirmed! | true |

#### **6. Exchange Requests Table**
Direct skill swap proposals:

| id | from_user_id | to_user_id | skill_offering | skill_requesting | status |
|----|--------------|------------|----------------|------------------|--------|
| 1 | 1 | 2 | Java | Python | accepted |

---

## 🎨 Key Features Explained

### **1. Smart Matching Algorithm**

When you click "Find Matches", the app calculates **compatibility scores (0-100%)** for each potential partner:

**How it works:**
- If someone offers what you want to learn → +50 points
- If you offer what they want to learn → +50 points
- If your learning modes match (online/in-person) → Bonus points
- If your preferred times overlap → Bonus points

**Example:**
- You: Offer Java, Want Python, Online, Evenings
- Alice: Offer Python, Want Java, Online, Evenings
- **Match Score: 100%!** 🎉

### **2. Bidirectional Ratings**

After a session completes, **BOTH** people can rate each other:
- Learner rates the Tutor (How good was the teaching?)
- Tutor rates the Learner (Was the student engaged?)

This is **fair** because both perspectives matter!

### **3. Session Capacity Management**

When creating a session, you set a **max capacity (1-100)**:
- If 10 people book and capacity is 10 → Session full ❌
- Nobody else can book until someone cancels
- Prevents overbooking!

### **4. Automatic Messaging**

When something important happens, the app sends automatic messages:
- Booking accepted → "Your booking is confirmed!"
- Booking rejected → "Sorry, booking declined."
- Session deleted → "The session was cancelled."
- Booking completed → "Please rate your partner!"

### **5. Date/Time Pickers**

Instead of typing "2026-11-20 18:00", you use **spinner controls**:
- Click arrows to change date
- Click arrows to change time
- **Can't select past dates** → Prevents booking old sessions!

### **6. Notification Badges**

Small numbers like **[3]** appear on buttons showing:
- **My Sessions [2]** → You have 2 pending bookings
- **Messages [5]** → You have 5 unread messages
- **My Requests [1]** → You have 1 pending exchange request

Helps you stay updated at a glance!

### **7. Leaderboard**

Shows **Top 10** highest-rated students based on:
- Average rating (5-star system)
- Total number of ratings received
- Sorted from best to worst

Motivates people to be great tutors! 🏆

---

## 🔐 Security Features

### **1. Password Hashing (BCrypt)**
- Passwords are **never** stored in plain text
- Even if someone steals the database, they can't read passwords
- One-way encryption: Can't reverse `$2a$10$...` back to `pass123`

### **2. Input Validation**
- Email must be valid format: `name@example.com`
- Password must be at least 6 characters
- Name cannot be empty
- Prevents bad data from entering the database

### **3. SQL Injection Prevention**
- Uses **PreparedStatements** instead of raw SQL
- Prevents hackers from inserting malicious code
- Secure database queries

---

## 🚀 How to Run the App (Step-by-Step)

### **For Complete Beginners:**

**Step 1: Check if you have Java**
```powershell
java -version
```
- If you see version number → You have Java! ✅
- If you see error → Install Java from https://adoptium.net/

**Step 2: Open PowerShell in SkillSwap folder**
- Navigate to the folder containing your project
- Hold Shift + Right-click → "Open PowerShell window here"

**Step 3: Run the build script**
```powershell
.\build.bat
```
- This compiles all `.java` files into `.class` files (computer-readable)
- Then automatically runs the app

**Step 4: Login**
- Use email: `alice@uni.edu`
- Use password: `pass123`

**Step 5: Explore!**
- Click around
- Create sessions
- Find matches
- Send exchange requests

---

## 🛠️ What Happens When You Click "build.bat"?

Let's break down the build process:

```batch
@echo off
cd /d "%~dp0"
rmdir /s /q bin 2>nul
mkdir bin
javac -d bin -cp "lib/*" -encoding UTF-8 src/com/skillswap/**/*.java
if errorlevel 1 exit /b 1
java -cp "bin;lib/*" com.skillswap.Main
```

**Line by line:**

1. `@echo off` → Don't show commands in terminal (cleaner output)
2. `cd /d "%~dp0"` → Go to the SkillSwap folder
3. `rmdir /s /q bin 2>nul` → Delete old compiled files
4. `mkdir bin` → Create fresh bin folder
5. `javac -d bin -cp "lib/*" ...` → **Compile Java files**
   - `javac` = Java Compiler
   - `-d bin` = Put compiled files in bin folder
   - `-cp "lib/*"` = Include H2 and BCrypt libraries
   - `src/.../*.java` = Compile all Java source files
6. `if errorlevel 1 exit /b 1` → If compilation failed, stop
7. `java -cp "bin;lib/*" com.skillswap.Main` → **Run the app**
   - `java` = Java Runtime
   - `-cp "bin;lib/*"` = Look in bin and lib folders
   - `com.skillswap.Main` = Start from Main.java

---

## 🔍 Understanding the Code Structure

### **Example: User.java (Model)**

```java
public class User {
    // Fields (properties of a user)
    private int id;
    private String name;
    private String email;
    
    // Constructor (how to create a new user)
    public User(int id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }
    
    // Getters (how to read values)
    public String getName() {
        return name;
    }
    
    // Setters (how to change values)
    public void setName(String name) {
        this.name = name;
    }
}
```

**What this means:**
- A User has properties (id, name, email)
- You can create a User: `User alice = new User(1, "Alice", "alice@uni.edu");`
- You can read their name: `String name = alice.getName();`
- You can change their name: `alice.setName("Alice Johnson");`

### **Example: UserDAO.java (Controller)**

```java
public User login(String email, String password) {
    String sql = "SELECT * FROM users WHERE email = ?";
    
    try (Connection conn = DBConnection.getConnection();
         PreparedStatement ps = conn.prepareStatement(sql)) {
        
        ps.setString(1, email);
        ResultSet rs = ps.executeQuery();
        
        if (rs.next()) {
            String hashedPassword = rs.getString("password");
            if (PasswordUtil.check(password, hashedPassword)) {
                // Password matches! Create User object
                User user = new User();
                user.setId(rs.getInt("id"));
                user.setName(rs.getString("name"));
                user.setEmail(rs.getString("email"));
                return user;
            }
        }
    }
    return null; // Login failed
}
```

**What this does:**
1. Connect to database
2. Find user with that email
3. Check if password matches (using BCrypt)
4. If yes → Return User object
5. If no → Return null (login failed)

### **Example: LoginFrame.java (View)**

```java
JButton loginButton = new JButton("Login");
loginButton.addActionListener(e -> {
    String email = emailField.getText();
    String password = new String(passwordField.getPassword());
    
    User user = new UserDAO().login(email, password);
    
    if (user != null) {
        // Login success!
        dispose(); // Close login window
        new DashboardFrame(user).setVisible(true); // Open dashboard
    } else {
        // Login failed
        JOptionPane.showMessageDialog(this, "Invalid credentials!");
    }
});
```

**What this does:**
1. When "Login" button is clicked
2. Get email and password from text fields
3. Call `UserDAO.login()` to check credentials
4. If success → Close login window, open dashboard
5. If failed → Show error message

---

## 🧪 Testing the App

### **What are Tests?**

Tests are code that **checks if your code works correctly**. Think of it like:
- You write code to make a calculator
- You write tests to verify 2+2 equals 4

### **BookingFlowTest.java**

This test checks:
- ✅ Can users book sessions?
- ✅ Can hosts see the bookings?
- ✅ Does capacity limit work?
- ✅ Can't book past dates?
- ✅ Concurrent bookings handled correctly?

**Run test manually:**
```powershell
javac -cp "bin;lib/*" -d bin tests/BookingFlowTest.java
java -cp "bin;lib/*" BookingFlowTest
```

If you see `PASS: ...` → Everything works! ✅

---

## 📊 Database Relationships

How tables connect to each other:

```
Users Table
    ↓ (one user creates many sessions)
Sessions Table
    ↓ (one session has many bookings)
Bookings Table
    ↓ (one booking has ratings from both sides)
Ratings Table
```

**Example:**
- Alice (User id=1) creates "Java Workshop" (Session id=1)
- Bob (User id=2) books it (Booking id=1, links to Session 1 and User 2)
- After completion, Bob rates Alice (Rating id=1, rated_by_learner=true)
- Alice rates Bob (Rating id=2, rated_by_learner=false)

---

## 🎓 Learning Path

If you want to understand this project deeply:

### **1. Learn Java Basics (2-3 weeks)**
- Variables and data types
- If statements and loops
- Classes and objects
- Methods (functions)

**Resources:**
- Codecademy Java course (free)
- "Head First Java" book
- YouTube: "Java for Beginners"

### **2. Learn Object-Oriented Programming (1 week)**
- Classes and objects
- Inheritance
- Encapsulation
- Polymorphism

### **3. Learn Java Swing (1 week)**
- JFrame (windows)
- JButton, JTextField (UI components)
- Event listeners (button clicks)
- Layouts (organizing components)

### **4. Learn SQL/Databases (1 week)**
- SELECT, INSERT, UPDATE, DELETE
- Tables and relationships
- Primary keys and foreign keys
- Joins

### **5. Understand MVC Architecture (2 days)**
- Model: Data structures
- View: User interface
- Controller: Business logic

**Total estimated learning time: 6-8 weeks** to fully understand SkillSwap!

---

## 🐛 Common Issues & Solutions

### **Issue 1: "java is not recognized"**
**Problem:** Java not installed or not in PATH  
**Solution:** Install Java from https://adoptium.net/ and restart terminal

### **Issue 2: "Cannot find symbol" errors**
**Problem:** Missing libraries or compilation errors  
**Solution:** Make sure `lib/` folder has `h2-1.4.200.jar` and `jbcrypt-upstream.jar`

### **Issue 3: App window doesn't open**
**Problem:** GUI not supported (headless mode)  
**Solution:** Make sure you're on a system with display (not SSH)

### **Issue 4: "Database locked"**
**Problem:** App already running  
**Solution:** Close all SkillSwap windows and try again

---

## 🌟 What Makes This Project Good?

### **For Learning:**
- ✅ Real-world project (not just theory)
- ✅ Uses industry-standard tools
- ✅ Proper architecture (MVC)
- ✅ Security best practices (password hashing)
- ✅ Well-organized code

### **For Your Resume:**
- ✅ Full-stack desktop application
- ✅ Database integration
- ✅ User authentication
- ✅ Complex features (matching algorithm, ratings)
- ✅ GitHub portfolio piece

### **Skills Demonstrated:**
- Java programming
- Object-oriented design
- Database design
- UI/UX development
- Security implementation
- Testing
- Version control (Git)

---

## 🎯 Next Steps

### **To Improve SkillSwap:**

1. **Add more features:**
   - Profile pictures
   - Chat system (real-time messaging)
   - Calendar view for sessions
   - Email notifications
   - Search and filters

2. **Make it prettier:**
   - Custom themes
   - Better colors and fonts
   - Icons and images
   - Animations

3. **Add more security:**
   - Email verification
   - Password reset
   - Two-factor authentication
   - Session timeouts

4. **Deploy it:**
   - Create installer (Windows .exe, Mac .dmg)
   - Add auto-update feature
   - Create user manual
   - Set up crash reporting

---

## 📚 Glossary of Terms

**API** - Application Programming Interface (how different parts of code communicate)

**BCrypt** - Password hashing algorithm (security)

**Class** - Blueprint for creating objects (like a cookie cutter)

**DAO** - Data Access Object (code that talks to database)

**Database** - Organized storage for data (like a digital filing cabinet)

**GUI** - Graphical User Interface (what you see and click)

**H2** - Embedded database (like SQLite but for Java)

**JDBC** - Java Database Connectivity (how Java talks to databases)

**JFrame** - Window in Swing (the main container)

**MVC** - Model-View-Controller (architecture pattern)

**Object** - Instance of a class (like a cookie from the cutter)

**OOP** - Object-Oriented Programming (style of coding)

**SQL** - Structured Query Language (language for databases)

**Swing** - Java toolkit for building desktop UIs

---

## 🤝 Credits

**Created by:** Prachi Gautam  
**GitHub:** https://github.com/PrachiGautam24/SkillSwap  
**Tech Stack:** Java 8+, Swing, H2 Database, BCrypt  
**Architecture:** MVC Pattern

---

## 💡 Final Thoughts

SkillSwap is a **complete, professional desktop application** that demonstrates:
- Strong Java programming skills
- Database design and integration
- User interface development
- Security best practices
- Real-world problem-solving

Even if you're new to programming, this guide should help you understand **what** each part does, **why** it's important, and **how** everything works together!

**Happy learning!** 🚀

---

**Questions?** Check these files:
- `README.md` - Quick start guide
- `SETUP_GUIDE.md` - Installation instructions
- `HOW_TO_VIEW_DATABASE.md` - Database tips
- `HOW_TO_SHARE_APP.md` - Sharing instructions
