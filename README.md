# Sprint Report - CEI.APAC1 26.2 I2

An interactive, modern sprint report webpage with beautiful UI and animations.

## 📁 Project Structure

```
├── index.html              # Main HTML file
├── styles.css              # All CSS styles and animations
├── script.js               # JavaScript functionality
├── ASC.png                 # Logo image (header)
├── Burndown26.2.I2.png     # Burndown chart image
├── Velocity26.2.I2.png     # Velocity chart image
├── ItemsMoved26.2.I2.png   # Items moved to other teams
└── README.md               # This file
```

## 🚀 Deploying to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name your repository (e.g., `sprint-report`)
   - Make it Public
   - Don't initialize with README (we already have files)
   - Click "Create repository"

2. **Upload your files**
   - On the repository page, click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `styles.css`
     - `script.js`
     - `README.md`
     - `ASC.png`
     - `Burndown26.2.I2.png`
     - `Velocity26.2.I2.png`
     - `ItemsMoved26.2.I2.png`
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to your repository Settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

4. **Access your site**
   - Wait 1-2 minutes for deployment
   - Your site will be available at: `https://yourusername.github.io/sprint-report/`

### Method 2: Using Git Command Line

1. **Initialize git repository**
   ```bash
   git init
   git add index.html styles.css script.js README.md ASC.png Burndown26.2.I2.png Velocity26.2.I2.png ItemsMoved26.2.I2.png
   git commit -m "Initial commit: Sprint Report CEI.APAC1 26.2 I2"
   ```

2. **Connect to GitHub**
   ```bash
   git remote add origin https://github.com/yourusername/sprint-report.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages** (follow step 3 from Method 1)

## ✨ Features

### 6 Interactive Slides:
1. **📊 Sprint Stats** - Comprehensive sprint statistics (33→52 SP committed, 49 delivered)
2. **📈 Burndown Chart** - Visual burndown chart for the sprint
3. **⚡ Velocity Chart** - Detailed velocity metrics for I1 and I2 with visual chart
4. **🔄 Items Moved** - Items moved to other teams
5. **📝 Major Stories** - All major Azure DevOps work items with links
6. **🏆 Wall of Fame** - Team recognition and achievements (13 recognitions!)

### Key Features:
- ✨ Beautiful gradient animations
- 📱 Fully responsive design
- ⌨️ Keyboard navigation (Arrow keys)
- 🎨 Modern UI with hover effects
- 🚀 Fast loading and smooth transitions
- 📊 Embedded sprint charts and metrics
- 🖼️ ASC logo in header

## 🎮 Usage

### Navigation:
- Click the navigation buttons at the top
- Use **Arrow Left/Right** keys to navigate between slides
- Scroll to view more content on each slide
- All sprint data, charts, and images are embedded and ready to view

## 🛠️ Customization

### To modify the content:
1. Edit `index.html` for content changes
2. Edit `styles.css` for styling changes
3. Edit `script.js` for functionality changes

### To change colors:
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    /* ... more variables */
}
```

## 📊 Sprint Information

- **Sprint**: CEI.APAC1 – 26.2 I2
- **Period**: 12/Feb/26 - 25/Feb/26
- **Initial Commitment**: 33 Story Points
- **Final Commitment**: 52 Story Points (+19 SP increase)
- **Delivered**: 51 Story Points
- **Carryover**: 1 Story Point (Arc Event story testing)
- **Success Rate**: 98.08%

## 🌟 Team Achievements

- Nikhil - Completed spikes for 833875 & detailed knowledge transfer
- Raj & Parthiban - Fixed high priority Charter verification hooks defects
- Gargi - ArcEvent issue resolution & swift feature execution
- Pavan - Quick KRW currency issue fix
- Ambika - Swift execution of recurring fee feature
- Raj & Amey - Credit Note Peppol format feature
- Harshita - 828025 and 828017 E2E completion & team support
- Team - Excellent coordination with new ADO boards and kanban strategy

## 🎯 Performance Highlights

- **I1**: 42 committed → 37.5 delivered (89.3% delivery)
- **I2**: 52 committed → 51 delivered (98.08% delivery)
- **I2 vs Estimate**: +54.55% increase over estimated capacity
- **Outstanding performance** with new ADO workflow

## 📝 License

This project is created for internal sprint reporting purposes.

## 🤝 Support

For any issues or questions, please contact your team lead.

---

Made with ❤️ using HTML, CSS, and JavaScript
