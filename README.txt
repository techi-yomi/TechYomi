================================================================================
                      TACHIYOMI WEBSITE - README
================================================================================

Thank you for using this modern, responsive multi-page website template!
This README contains all the information you need to set up, customize, 
and maintain your website.

================================================================================
                          TABLE OF CONTENTS
================================================================================

1. File Structure
2. How to Run the Site Locally
3. How to Customize
   - Changing Colors
   - Updating Links (Google Form, GitHub, Download)
   - Modifying Text Content
   - Changing Keywords and SEO
4. Technical Details
5. Browser Compatibility
6. Troubleshooting
7. Credits

================================================================================
                          1. FILE STRUCTURE
================================================================================

Tachiyomi3/
│
├── index.html          - Home page with hero section and features
├── about.html          - About page with mission and vision
├── contact.html        - Contact page with Google Form button
├── download.html       - Download page with download button
├── style.css           - All styling and responsive design
├── script.js           - Interactive features and animations
└── README.txt          - This file (instructions)

================================================================================
                    2. HOW TO RUN THE SITE LOCALLY
================================================================================

OPTION 1: Double-Click Method (Simplest)
-----------------------------------------
1. Navigate to the Tachiyomi3 folder
2. Double-click on "index.html"
3. Your default web browser will open the website

OPTION 2: Using a Local Server (Recommended for Development)
-------------------------------------------------------------
If you have Python installed:

1. Open Command Prompt or Terminal
2. Navigate to the Tachiyomi3 folder:
   cd D:\Tachiyomi3
   
3. Run a local server:
   - For Python 3:
     python -m http.server 8000
   
   - For Python 2:
     python -m SimpleHTTPServer 8000

4. Open your browser and go to:
   http://localhost:8000

OPTION 3: Using VS Code Live Server
------------------------------------
1. Install "Live Server" extension in VS Code
2. Right-click on index.html
3. Select "Open with Live Server"

================================================================================
                        3. HOW TO CUSTOMIZE
================================================================================

A. CHANGING COLORS
------------------
To change the color scheme:

1. Open "style.css" in any text editor
2. Find the ":root" section at the top (lines 7-17)
3. Modify these CSS variables:

   --primary-color: #21AFD5;     /* Main brand color (cyan/blue) */
   --secondary-color: #FFFFFF;   /* White */
   --accent-color: #010042;      /* Dark blue/navy */
   --text-color: #010042;        /* Text color */
   --text-light: #5a5a7f;        /* Lighter text color */

4. Save the file and refresh your browser

Example: To make the site more purple/pink:
   --primary-color: #9B51E0;
   --accent-color: #2D1B69;


B. UPDATING LINKS
-----------------

GOOGLE FORM LINK (Contact Page):
1. Open "contact.html"
2. Find the line with "docs.google.com/forms" (around line 103)
3. Replace the entire URL with your new Google Form link:
   
   OLD:
   href="https://docs.google.com/forms/d/e/1FAIpQLSfRSLzzN61nqHoShsauNcxU_iKP9Y9Tpl3CIvb8hYBChtVMOg/viewform?usp=header"
   
   NEW:
   href="YOUR_NEW_GOOGLE_FORM_URL"

GITHUB LINK:
1. Find all instances of "https://github.com/techi-yomi" in all HTML files
2. Replace with your GitHub URL
3. You can use Find & Replace (Ctrl+H) in most text editors:
   - Find: https://github.com/techi-yomi
   - Replace: https://github.com/your-username

DOWNLOAD LINK:
1. Open "download.html"
2. Find the line with "https://tachiyomi.site/download/" (around line 76)
3. Replace with your download URL:
   
   href="https://tachiyomi.site/download/"
   
   Change to:
   href="YOUR_DOWNLOAD_URL"

OFFICIAL SITE LINK:
1. Find all instances of "https://tachiyomi.site/" in all HTML files
2. Replace with your official site URL


C. MODIFYING TEXT CONTENT
--------------------------

HOME PAGE (index.html):
- Hero Title: Line 58-59 (<h1 class="hero-title">)
- Hero Subtitle: Line 60 (<p class="hero-subtitle">)
- Features: Lines 68-106 (feature-card sections)
- About Preview: Lines 113-131

ABOUT PAGE (about.html):
- Mission: Lines 66-79
- Vision: Lines 82-95
- Values: Lines 98-109
- What We Offer: Lines 113-126
- Join Our Community: Lines 130-146

CONTACT PAGE (contact.html):
- Main heading: Line 51 (<h1 class="page-title">)
- Contact info: Lines 62-80
- Form button text: Line 103

DOWNLOAD PAGE (download.html):
- Hero title: Line 51
- Download card: Lines 60-91
- Info cards: Lines 93-115
- Instructions: Lines 167-199

To edit:
1. Open the relevant HTML file in a text editor
2. Find the text you want to change
3. Replace it while keeping the HTML tags intact
4. Save and refresh your browser


D. CHANGING KEYWORDS AND SEO
-----------------------------

META DESCRIPTIONS:
Each HTML file has a meta description tag in the <head> section:
<meta name="description" content="YOUR DESCRIPTION HERE">

Update this for each page (lines 5-6 in each HTML file).

PAGE TITLES:
Change the <title> tag in each HTML file (around line 7):
<title>Your New Title - Tachiyomi</title>

KEYWORDS IN CONTENT:
The keyword "Tachiyomi" is naturally integrated throughout the content.
To add or modify keywords:
1. Open the HTML file
2. Find paragraph text (<p> tags)
3. Add your keywords naturally within sentences
4. Link keywords to relevant URLs using <a> tags

Example:
<p>Experience <a href="https://tachiyomi.site/" target="_blank">Tachiyomi</a> features...</p>


================================================================================
                        4. TECHNICAL DETAILS
================================================================================

TECHNOLOGIES USED:
- HTML5 (Semantic markup)
- CSS3 (Custom properties, Grid, Flexbox)
- Vanilla JavaScript (ES6+)

FONTS:
- Primary: Poppins (loaded from Google Fonts)
- Fallback: System fonts (Arial, sans-serif)

RESPONSIVE BREAKPOINTS:
- Desktop: 1200px and above
- Tablet: 969px - 1199px
- Mobile: 640px - 968px
- Small Mobile: Below 640px

FEATURES:
- Responsive navigation with mobile menu
- Smooth scroll animations
- Intersection Observer for lazy loading
- Button ripple effects
- Keyboard navigation support
- Accessible design (ARIA labels, semantic HTML)

COLOR PALETTE:
- Primary: #21AFD5 (Cyan/Turquoise)
- Secondary: #FFFFFF (White)
- Accent: #010042 (Dark Navy Blue)
- Text: #010042 (Dark Navy Blue)
- Light Text: #5a5a7f (Grayish Blue)

================================================================================
                      5. BROWSER COMPATIBILITY
================================================================================

SUPPORTED BROWSERS:
✓ Chrome (latest 2 versions)
✓ Firefox (latest 2 versions)
✓ Safari (latest 2 versions)
✓ Edge (latest 2 versions)
✓ Opera (latest 2 versions)

MOBILE BROWSERS:
✓ Chrome Mobile
✓ Safari Mobile (iOS)
✓ Samsung Internet
✓ Firefox Mobile

MINIMUM REQUIREMENTS:
- JavaScript enabled
- CSS3 support
- Modern browser (released after 2018)

================================================================================
                        6. TROUBLESHOOTING
================================================================================

PROBLEM: Styles not loading
SOLUTION: 
- Check that style.css is in the same folder as HTML files
- Clear browser cache (Ctrl+Shift+Delete)
- Ensure file path in <link> tag is correct: href="style.css"

PROBLEM: JavaScript not working
SOLUTION:
- Check that script.js is in the same folder
- Open browser console (F12) to check for errors
- Ensure JavaScript is enabled in browser settings

PROBLEM: Mobile menu not opening
SOLUTION:
- Check that script.js is loaded at the end of <body>
- Clear browser cache
- Test in different browser

PROBLEM: Google Form not opening
SOLUTION:
- Verify the Google Form URL is correct
- Ensure the form is set to "Anyone with the link" in Google Forms settings
- Check that target="_blank" attribute is present

PROBLEM: Links not working
SOLUTION:
- Check for typos in URLs
- Ensure http:// or https:// is included in external links
- Verify internal links don't have extra spaces

PROBLEM: Layout broken on mobile
SOLUTION:
- Check that viewport meta tag is present in <head>:
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
- Test in browser's responsive design mode (F12 → Toggle device toolbar)

================================================================================
                           7. CREDITS
================================================================================

DESIGN & DEVELOPMENT:
- Created for Tachiyomi project
- Designed & Developed by Techi Yomi
- GitHub: https://github.com/techi-yomi

RESOURCES:
- Google Fonts (Poppins)
- SVG Icons (GitHub icon embedded)
- Color palette inspired by Tachiyomi brand

INSPIRATION:
- Layout inspired by https://tachiyomi.site/
- Modern design principles
- User-centric approach

================================================================================

LICENSE:
This template is free to use and modify for your project.

SUPPORT:
For questions or support, visit the contact page or GitHub repository.

VERSION: 1.0.0
LAST UPDATED: 2024

================================================================================
                         END OF README
================================================================================

Enjoy your new website! If you need any assistance, feel free to reach out
through the contact form or GitHub.
