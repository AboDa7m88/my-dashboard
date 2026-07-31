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

The project follows a simple component-based approach to keep the code clean and maintainable. 

* **`index.html`**: This is the main skeleton of the dashboard. It contains the empty layout containers (like `<div id="navbar"></div>`).
* **Component Files**: Each section of the page (like the navbar, profile, or courses) has its own separate `.html` file.
* **JavaScript Engine**: Inside `index.html`, a custom script uses the `fetch()` API to load all the individual component files and inject them into the main page dynamically.

Here is the visual layout of the files and folders:

```text
📦 Student-Portal-Project
 ┣ 📂 assets
 ┃ ┗ 📂 imgs               # Contains all project images (logo, profile pic, course banners)
 ┣ 📜 index.html           # Main entry point, layout skeleton, and fetch script
 ┣ 📜 announcement.html    # Component: Announcements section
 ┣ 📜 assignments.html     # Component: Assignments list group
 ┣ 📜 contact.html         # Component: Contact instructor form
 ┣ 📜 courses.html         # Component: Course cards
 ┣ 📜 footer.html          # Component: Page footer
 ┣ 📜 grades.html          # Component: Grades table
 ┣ 📜 hero.html            # Component: Welcome banner & alerts
 ┣ 📜 navbar.html          # Component: Top navigation bar
 ┣ 📜 profile.html         # Component: Student details card
 ┣ 📜 schedule.html        # Component: Weekly timetable
 ┗ 📜 stats.html           # Component: Quick statistics widgets

## 🚀 How to Run Locally (Important!)

⚠️ **Note:** You cannot just double-click the `index.html` file to open it in your browser. Because this project uses the JavaScript `fetch()` API to dynamically load the HTML components, opening it directly from your file system will cause a browser security error (CORS policy) and the page will appear blank.

To view the project, you must run it through a local web server. Choose one of the easy options below:

### Option 1: Using VS Code (Easiest & Recommended)
1. Open the main project folder in **Visual Studio Code**.
2. Go to the Extensions tab on the left sidebar (or press `Ctrl + Shift + X`).
3. Search for the **Live Server** extension (by Ritwick Dey) and click Install.
4. Open your `index.html` file in the editor.
5. Right-click anywhere inside the code and select **"Open with Live Server"** (Alternatively, you can click the **"Go Live"** button located at the bottom-right corner of the VS Code window).
6. Your browser will automatically open the live project at `http://127.0.0.1:5500`.

### Option 2: Using Python (If you have Python installed)
1. Open your terminal or command prompt.
2. Navigate to your main project folder.
3. Run the following command:
   ```bash
   python -m http.server


## 🌐 Live Demo

You can view the live version of this project here: 
[https://singular-praline-bfa870.netlify.app/]

## 👨‍💻 Author

**Abdelrahman Mostafa**
* Frontend Track