# ITI Student Portal Dashboard 🎓

A fully responsive, modern student dashboard created as a final project for the Information Technology Institute (ITI). This portal is built using a component-based architecture with plain HTML, CSS, and vanilla JavaScript, leveraging the power of Bootstrap 5 for styling and layout.

## ✨ Features

* **Fully Responsive:** Adapts seamlessly to mobile, tablet, and desktop screens.
* **Dark Mode Ready:** Built-in dark theme support using Bootstrap 5.3.
* **Component-Based Architecture:** Sections like the Navbar, Hero, Profile, and Footer are separated into individual HTML files and injected dynamically using JavaScript `fetch()`. This keeps the codebase clean and maintainable.
* **Comprehensive Dashboard:** Includes sections for:
  * Student Profile & Statistics
  * Current Courses with Progress Bars
  * Weekly Schedule (Responsive Table)
  * Assignments & Due Dates
  * Grades Overview
  * Campus Announcements
  * Contact Instructor Form

## 🛠️ Technologies Used

* **HTML5:** Semantic markup and modular component files.
* **Bootstrap 5.3:** For the responsive grid system, styling, dark mode, and UI components (Cards, Badges, Tables, Forms, Tooltips).
* **JavaScript (Vanilla):** For dynamically loading HTML components and initializing Bootstrap tooltips.

## 📂 Project Structure

\`\`\`text
📁 project-folder/
├── 📁 assets/
│   └── 📁 imgs/             # Project images and profile pictures
├── index.html               # Main entry point and layout container
├── navbar.html              # Navigation bar component
├── hero.html                # Welcome banner component
├── profile.html             # Student profile card component
├── stats.html               # KPI and statistics widgets
├── courses.html             # Enrolled courses cards
├── schedule.html            # Weekly timetable
├── assignments.html         # Pending and completed tasks
├── grades.html              # Academic performance table
├── announcement.html        # Latest news cards
├── contact.html             # Communication form
└── footer.html              # Page footer component
\`\`\`

## 🚀 How to Run Locally

Because this project uses the JavaScript `fetch` API to load local HTML files, **it cannot be run by simply double-clicking the `index.html` file** (this will cause a CORS error in the browser). You must serve it through a local web server.

**Option 1: Using VS Code (Recommended)**
1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension.
3. Right-click on `index.html` and select **"Open with Live Server"**.

**Option 2: Using Python**
If you have Python installed, open your terminal in the project folder and run:
\`\`\`bash
python -m http.server
\`\`\`
Then open your browser and go to `http://localhost:8000`.


## 👨‍💻 Author

**Abdelrahman Mostafa**
* Frontend Track