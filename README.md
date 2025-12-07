ProjectHub - Project Submission Platform

A clean, responsive web application for submitting and displaying creative projects. This project demonstrates form validation, localStorage data persistence, and dynamic content rendering with a modern UI.

✨ Features
Three-Page Interface

Home page with hero section and features

Form page for project submission

Display page to showcase submitted projects

Form Validation

Real-time validation for all fields

Email format verification

Visual error feedback

Data Persistence

Uses browser localStorage to save projects

Projects persist between browser sessions

Responsive Design

Mobile-first approach

Fully responsive across all devices

Clean, modern UI with Tailwind CSS

Interactive Elements

Smooth page transitions

Hover effects on cards

Dynamic project display

🛠️ Technologies Used
HTML5 - Semantic markup

Tailwind CSS - Utility-first CSS framework

JavaScript (ES6) - Client-side functionality

Font Awesome - Icons

LocalStorage API - Client-side data storage

📦 Installation
Clone the repository:

bash
git clone https://github.com/yourusername/projecthub.git
Navigate to the project directory:

bash
cd projecthub
Open the index.html file in your browser or use a local server:

bash
# Using Python
python -m http.server 8000

# Using Node.js with http-server
npx http-server
🎮 How to Use
Home Page

Click "Submit a Project" to go to the form page

Click "View Projects" to see submitted projects

Submit a Project

Fill in all required fields (Full Name, Email, Project Title, Description)

Click "Submit Project" to save

Form validates all inputs before submission

View Projects

All submitted projects display in a grid layout

Each card shows project details and submitter information

Click "Submit Your First Project" if no projects exist

📁 Project Structure
text
projecthub/
│
├── index.html          # Main HTML file
├── README.md           # This file
│
├── (Inline Styles)     # CSS is included in the HTML
├── (Inline Script)     # JavaScript is included in the HTML
│
└── (Dependencies)      # Loaded via CDN:
    ├── Tailwind CSS
    ├── Font Awesome
    └── Google Fonts
🔧 Code Features
Form Validation
javascript
function isValidEmail(email) {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
}
LocalStorage Management
javascript
// Save project
const projects = JSON.parse(localStorage.getItem('projects') || '[]');
projects.push(project);
localStorage.setItem('projects', JSON.stringify(projects));

// Load projects
const projects = JSON.parse(localStorage.getItem('projects') || '[]');
Responsive Grid
html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <!-- Project cards dynamically inserted here -->
</div>
🎨 Design Elements
Color Scheme: Indigo gradient with white and gray accents

Typography: Clean, readable fonts

Animations: Smooth transitions and hover effects

Icons: Font Awesome icons throughout

Cards: Modern card design with shadow effects

📱 Browser Compatibility
Chrome (latest)

Firefox (latest)

Safari (latest)

Edge (latest)


🤝 Contributing
Contributions are welcome! Please follow these steps:

Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📝 License
This project is licensed under the MIT License - see the LICENSE file for details.
