# HealthCheck - BMI & Ideal Weight Advisor

A clean, modern web application for calculating BMI, discovering ideal weight ranges, and tracking health metrics over time.

## 🎯 Features

### Landing Page (`index.html`)
- Welcoming hero section with app description
- Three main entry points:
  - **Continue as Guest** - Use tools without creating an account
  - **Login** - Sign in to an existing account
  - **Sign Up** - Create a new account to track progress
- Feature preview cards
- Animated background and smooth transitions

### Guest Mode (`guest.html`)
- **BMI Calculator**: Calculate your BMI with instant results
  - Inputs: Height (cm), Weight (kg)
  - Output: BMI value, health category, personalized suggestions
- **Ideal Weight Suggestion**: Get a healthy weight range
  - Inputs: Age, Height (cm)
  - Output: Weight range (min-max), detailed health information
- No data is saved (anonymous browsing)

### User Accounts
- **Sign Up** (`signup.html`): Create an account with validation
  - Name, email, password confirmation
  - Duplicate email detection
  - Password strength requirements (6+ characters)
- **Login** (`login.html`): Secure login with credential validation
  - Email and password authentication
  - Helpful error messages

### User Dashboard (`dashboard.html`)
- **Quick Stats**: View latest BMI, total records, and current status at a glance
- **BMI Calculator**: Same as guest mode, but results are saved
- **Ideal Weight Suggestion**: Get personalized recommendations
- **BMI History**: Track all your measurements
  - Date, BMI value, weight, health status
  - Delete individual entries
  - Clear entire history
  - Automatically sorted (newest first)
- **User Profile**: View your name and logout

## 📁 File Structure

```
healthcheck/
├── index.html          # Landing page
├── guest.html          # Guest mode with both tools
├── login.html          # User login page
├── signup.html         # User registration page
├── dashboard.html      # Logged-in user dashboard
├── style.css           # All styling (responsive design)
├── script.js           # (Embedded in HTML files)
└── README.md           # This file
```

## 🎨 Design Highlights

- **Color Scheme**: Health-focused palette with mint green and slate blue
  - Primary: Emerald green (#10b981) for trust and health
  - Secondary: Sky blue (#0ea5e9) for clarity
  - Accent: Warm amber (#f59e0b) for attention
- **Typography**: Clean, readable fonts with clear hierarchy
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Animations**: Smooth transitions and subtle micro-interactions
- **Accessibility**: Semantic HTML and clear visual hierarchy

## 💾 Data Storage

All user data is stored in **LocalStorage** (browser-based, no server required):

### Users Object
```javascript
{
  "user@example.com": {
    "name": "John Doe",
    "password": "hashedpassword123",
    "createdAt": "2025-02-25T...",
    "bmiHistory": [
      {
        "bmi": "24.5",
        "weight": 75,
        "height": 175,
        "category": "normal",
        "categoryLabel": "Normal Weight",
        "date": "2025-02-25T..."
      }
    ]
  }
}
```

### Current User
```javascript
"currentUser" → "user@example.com"
```

## 🔄 How It Works

### Guest Mode
1. Click "Continue as Guest" on the landing page
2. Use both calculators freely
3. Results are displayed but not saved
4. No account required

### With Account
1. **Sign Up**: Create account with name, email, password
2. **Login**: Enter credentials to access dashboard
3. **Calculate**: Use BMI and ideal weight tools
4. **Track**: All BMI calculations are automatically saved
5. **View History**: See all past measurements in an organized table
6. **Manage**: Edit or delete individual entries

## 📊 BMI Categories

The app categorizes BMI as follows:
- **Underweight**: BMI < 18.5 (Blue badge)
- **Normal Weight**: BMI 18.5-24.9 (Green badge)
- **Overweight**: BMI 25-29.9 (Amber badge)
- **Obese**: BMI ≥ 30 (Red badge)

Each category includes health suggestions and tips.

## 🚀 Getting Started

### Installation
1. Download all files to a folder
2. Keep the HTML, CSS, and ensure they're in the same directory
3. Open `index.html` in any modern web browser

### No Build Required
This project uses vanilla HTML, CSS, and JavaScript—no build tools, npm, or dependencies needed!

### Browser Support
- Chrome (recommended)
- Firefox
- Safari
- Edge
- Any modern browser with JavaScript enabled

## 🔐 Security Notes

⚠️ **Important**: This project uses browser LocalStorage for demonstration purposes only. 

For production use, consider:
- Moving to a backend server with proper authentication
- Using password hashing algorithms
- Implementing HTTPS
- Adding proper data validation

## 📝 Usage Examples

### Calculating BMI
1. Enter height in centimeters (e.g., 170)
2. Enter weight in kilograms (e.g., 75)
3. Click "Calculate BMI"
4. View result with category and health suggestions

### Finding Ideal Weight
1. Enter your age (e.g., 30)
2. Enter your height in centimeters (e.g., 170)
3. Click "Get Recommendation"
4. View suggested healthy weight range

## 🎯 Formulas Used

### BMI Formula
```
BMI = Weight (kg) / Height (m)²
```

### Ideal Weight Range
```
Min Weight = 18.5 × Height (m)²
Max Weight = 24.9 × Height (m)²
```

These are standard health formulas based on WHO guidelines.

## 🛠️ Customization

### Change Color Scheme
Edit the CSS variables at the top of `style.css`:
```css
:root {
    --primary: #10b981;           /* Main brand color */
    --secondary: #0ea5e9;         /* Secondary color */
    --accent: #f59e0b;            /* Accent color */
    /* ... more colors ... */
}
```

### Add New Features
- Extend the dashboard with charts (Chart.js)
- Add BMI goal setting
- Implement weight change tracking
- Add print/export functionality

### Modify Health Suggestions
Edit the `getBmiSuggestions()` function in the respective HTML files to customize health tips for each BMI category.

## 📱 Mobile Responsiveness

The app is fully responsive with:
- Mobile-first CSS approach
- Adaptive grid layouts
- Touch-friendly buttons
- Optimized spacing for small screens

Tested and working on:
- iOS Safari
- Android Chrome
- Tablets
- Desktop browsers

## 🐛 Troubleshooting

### LocalStorage Not Working
- Make sure LocalStorage is enabled in your browser
- Clear browser cache if experiencing issues
- Check browser console for errors

### Data Not Saving
- Ensure you're logged in (not in guest mode)
- Check that LocalStorage quota isn't exceeded
- Try clearing old history to free space

### Forms Not Submitting
- Ensure all required fields are filled
- Check that email format is valid
- Passwords must match and be 6+ characters

## 📄 License

This project is open-source and free to use and modify.

## 👨‍💻 Development

All code is vanilla JavaScript with no dependencies. Total file sizes:
- `index.html` (~3 KB)
- `guest.html` (~9 KB)
- `login.html` (~2 KB)
- `signup.html` (~4 KB)
- `dashboard.html` (~15 KB)
- `style.css` (~20 KB)

**Total: ~53 KB** (before gzip compression)

## 📞 Support

For questions or issues:
1. Check the code comments
2. Verify all files are in the same directory
3. Test in different browsers
4. Check browser console for errors (F12)

## ✨ Future Enhancements

Potential features for v2.0:
- Unit conversion (lbs/inches)
- Weight trend graph
- BMI goal tracker
- Data export to CSV
- Dark mode
- Multi-language support
- Push notifications for check-ins
- Nutrition recommendations
- Exercise suggestions

---

**Happy tracking!** 💪 Take care of your health with HealthCheck.
