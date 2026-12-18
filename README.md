<div align="center">

# 📚 Paideia

**Kickstart your learning journey: a desktop e-learning app for students and teachers.**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Java_Swing-5382A1?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

<img src="PaideiaTest/src/Images/Homepage.PNG" width="49%" alt="Paideia home screen" />
<img src="PaideiaTest/src/Images/Loginpage.PNG" width="49%" alt="Paideia login screen" />

</div>

*Paideia* is the ancient Greek word for education. This Java Swing app gives learners and teachers their own dashboards for browsing and creating courses, with accounts and courses stored in MySQL.

## ✨ Features

- 🏠 Landing screen that leads learners and teachers to sign up or log in
- 🔐 **Sign up and log in** with input checks: strong passwords (regex), valid names and email format
- 🎓 **Student dashboard**: browse course categories (Language, Design, Professional, Freelancing), search courses, see My courses
- 🧑‍🏫 **Teacher dashboard**: everything students get, plus **Add Course**
- 🗄️ Accounts and teacher courses stored in MySQL through JDBC

<div align="center">
<img src="PaideiaTest/src/Dashboard/Images/StudentDashboard.PNG" width="49%" alt="Student dashboard layout" />
<img src="PaideiaTest/src/Dashboard/Images/TeacherDashboard.PNG" width="49%" alt="Teacher dashboard layout" />
</div>

## 🚀 Run it

1. Install **MySQL** and create a database named `paideiadb`.
2. Open the `PaideiaTest` folder in **VS Code** with the Java extensions, or in any Java IDE.
3. Add the MySQL Connector/J driver to the project's libraries.
4. Set your MySQL user name and password in `src/PaideiaDB.java` and `src/Dashboard/PaideiaDB.java`.
5. Run `Start.java`.

## 🗺️ Roadmap

From the original notes:

- [x] Strong password creation using regex
- [x] Invalid name entry check
- [ ] Show password button
- [ ] More accurate email check in `SignupFunctions.checkingEmailEntry()`
- [ ] Database check for duplicate usernames and emails
