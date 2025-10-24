# Portfolio Website

A professional portfolio website for a Public Policy professional with experience in healthcare and nonprofit sectors.

## 🌐 Live Demo

Once deployed to GitHub Pages, your site will be available at: `https://[username].github.io/[repository-name]`

## 📋 Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with smooth animations and transitions
- **Easy to Customize**: Simple HTML structure with well-organized CSS and JavaScript
- **Sections Include**:
  - Hero section with call-to-action
  - About Me
  - Education timeline
  - Professional Experience
  - Skills & Expertise
  - Contact information
- **Interactive Elements**:
  - Smooth scrolling navigation
  - Mobile hamburger menu
  - Scroll-to-top button
  - Fade-in animations on scroll
  - Active navigation highlighting

## 🚀 Quick Start

### Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/[username]/[repository-name].git
   cd [repository-name]
   ```

2. Open `index.html` in your web browser to view the site locally

3. Edit the content in `index.html` to personalize the portfolio:
   - Update personal information in the hero section
   - Add education details
   - Update work experience
   - Modify skills and expertise
   - Add contact information (email, LinkedIn, etc.)

### Customization Guide

#### Update Personal Information

1. **Hero Section** (`index.html` lines 30-50):
   - Change the title and subtitle
   - Update the description
   - Modify availability dates

2. **About Section** (`index.html` lines 55-75):
   - Write your personal bio
   - Highlight your background and goals

3. **Education Section** (`index.html` lines 80-110):
   - Add university names
   - Include degree information
   - Add graduation dates and achievements

4. **Experience Section** (`index.html` lines 115-165):
   - Update job titles and organizations
   - Add date ranges
   - List key achievements and responsibilities

5. **Skills Section** (`index.html` lines 170-230):
   - Customize skill categories
   - Add or remove specific skills

6. **Contact Section** (`index.html` lines 235-270):
   - Add your email address
   - Include LinkedIn profile URL
   - Optionally add phone number or other contact methods

#### Customize Colors

Edit the CSS variables in `styles.css` (lines 1-15):
```css
:root {
    --primary-color: #2563eb;  /* Main brand color */
    --primary-dark: #1e40af;   /* Darker shade for hovers */
    /* ... other colors */
}
```

## 📦 Deployment to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**:
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name it (e.g., `portfolio` or `my-portfolio`)
   - Choose "Public"
   - Click "Create repository"

2. **Upload files**:
   - Click "uploading an existing file"
   - Drag and drop all files (`index.html`, `styles.css`, `script.js`, `README.md`)
   - Commit the changes

3. **Enable GitHub Pages**:
   - Go to repository Settings
   - Scroll to "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click "Save"
   - Your site will be published at `https://[username].github.io/[repository-name]`

### Method 2: Using Git Command Line

1. **Initialize and push to GitHub**:
   ```bash
   # Navigate to the project directory
   cd sreya-portfolio
   
   # Initialize git repository
   git init
   
   # Add all files
   git add .
   
   # Commit files
   git commit -m "Initial commit - Portfolio website"
   
   # Add remote repository (replace with your repo URL)
   git remote add origin https://github.com/[username]/[repository-name].git
   
   # Push to GitHub
   git branch -M main
   git push -u origin main
   ```

2. **Enable GitHub Pages** (same as Method 1, step 3)

### Method 3: One-Line Deployment

If you want to use a custom domain or automate deployment, you can use GitHub Actions. Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

## 🎨 Adding Your Own Content

### Adding a Profile Photo

1. Add an image file to the project directory (e.g., `profile.jpg`)
2. In `index.html`, add this to the hero section:
   ```html
   <img src="profile.jpg" alt="Profile Photo" class="profile-photo">
   ```
3. Add styling in `styles.css`:
   ```css
   .profile-photo {
       width: 200px;
       height: 200px;
       border-radius: 50%;
       object-fit: cover;
       margin-bottom: 2rem;
       border: 5px solid white;
       box-shadow: 0 10px 30px rgba(0,0,0,0.2);
   }
   ```

### Adding a Resume Download Button

1. Add your resume PDF to the project (e.g., `resume.pdf`)
2. Add a button in the hero section:
   ```html
   <a href="resume.pdf" download class="btn btn-primary">Download Resume</a>
   ```

## 🛠️ Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter)

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 License

This project is open source and available for personal use.

## 🤝 Support

If you need help customizing or deploying your portfolio, feel free to:
- Open an issue on GitHub
- Refer to [GitHub Pages documentation](https://docs.github.com/en/pages)

## ✨ Tips for Success

1. **Keep content concise**: Focus on your most impressive achievements
2. **Use action verbs**: Start bullet points with strong action verbs
3. **Quantify achievements**: Include numbers and metrics where possible
4. **Update regularly**: Keep your portfolio current with new skills and experiences
5. **Test on mobile**: Ensure the site looks great on all devices
6. **Proofread**: Check for spelling and grammar errors
7. **Get feedback**: Ask friends or mentors to review your portfolio

## 🔄 Making Updates

After initial deployment, you can update your portfolio by:

1. Edit the files locally
2. Commit changes:
   ```bash
   git add .
   git commit -m "Update experience section"
   git push
   ```
3. Changes will be live on GitHub Pages within a few minutes

---

**Good luck with your job search starting January 2026!** 🎉
