# 🧠💻 RRR Contest Website

A modern, responsive website for the **RRR Contest** (Refine • Recode • Rebuild) - a two-round programming challenge by CodeChef GPREC Chapter.

## 📋 Project Overview

This website guides contestants through a two-round programming competition:
- **Round 1**: Debugging Challenge (Select language → Kahoot quiz)
- **Round 2**: Optimization Challenge (HackerRank contest)

## 📁 File Structure

```
RRR contest/
├── index.html          # Landing page with event details
├── round1.html         # Round 1: Language selection & Kahoot
├── round2.html         # Round 2: Optimization challenge
├── style.css           # Modern, responsive styling
└── README.md           # This file
```

## 🎯 Features

### Home Page (index.html)
- Eye-catching hero section with event information
- Event details (venue, date, time, fee)
- Contest rounds overview
- Participation details
- Registration button linking to CodeChef registration

### Round 1: Debugging (round1.html)
- Interactive language selection with 8 programming languages:
  - Python, Java, C++, JavaScript, C#, Go, Rust, C
- Modal dialog that opens when a language is selected
- Direct link to language-specific Kahoot quiz
- Clean UI with emoji icons

### Round 2: Optimization (round2.html)
- Challenge overview with speed and code quality sections
- Contest rules (6 key rules)
- Optimization tips section
- Direct link to HackerRank platform

## 🎨 Design Highlights

- **Modern Color Scheme**: Purple/indigo gradient with accent colors
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Smooth Animations**: Hover effects and transitions throughout
- **Accessibility**: Clean typography and high contrast ratios
- **Fast Load**: Single CSS file, no external dependencies

## 🚀 How to Use

1. **Open the website**:
   - Open `index.html` in any modern browser
   - Or set up a local web server and navigate to `http://localhost`

2. **For Contestants**:
   - Visit home page to understand the contest
   - Click "Round 1" to select programming language and access Kahoot
   - Click "Round 2" to see optimization challenge details and access HackerRank
   - Use the navigation bar to move between pages

3. **Customization**:
   - Update Kahoot links in `round1.html` (lines with `kahoot.it`)
   - Modify HackerRank link in `round2.html` as needed
   - Adjust event details in `index.html`

## 🔧 Kahoot Quiz Links

Currently set to placeholder links. Update these in `round1.html`:

```javascript
const kahootLinks = {
    python: 'https://kahoot.it/?pin=YOUR-PIN',
    java: 'https://kahoot.it/?pin=YOUR-PIN',
    // ... add other languages
};
```

Replace `YOUR-PIN` with actual Kahoot quiz PINs for each language.

## 📱 Responsive Breakpoints

- **Desktop**: Full grid layout, optimized spacing
- **Tablet** (≤768px): Adjusted grid columns, flexible layouts
- **Mobile** (≤480px): Single column, optimized font sizes, full-width buttons

## 🎓 Contest Information

- **Event**: RRR - Refine • Recode • Rebuild
- **Organizer**: CodeChef GPREC Chapter
- **Date**: 26 March 2026 (Thursday)
- **Time**: 2:30 PM – 5:00 PM
- **Venue**: CSM Labs
- **Fee**: ₹80 per team
- **Team Size**: 1-2 members (max one 3rd-year per team)

## 💡 Features to Consider Adding

- Leaderboard page
- Submit solutions directly from website
- Timer for each round
- Scoreboard/Results page
- Judging criteria details
- Testimonials from past winners
- FAQ section
- Sponsor credits

## 🌐 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Opera (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📞 Contact & Support

For more information about the contest, visit the official CodeChef GPREC Chapter page or contact the event organizers.

---

**Made with ❤️ for CodeChef GPREC RRR Contest**
