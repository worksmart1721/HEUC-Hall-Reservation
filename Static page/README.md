# HEUC Hall Reservation System

## Project Overview
This is a static hall information site for Hope Enterprise University College (HEUC), built with HTML and CSS only. The admin dashboard currently has no stored records.

## Features

### Customer Features
- **Home Page**: Welcome section with overview of the service
- **Halls Display**: View all three halls (Main Hall, Café Hall, Corridor Hall) with:
  - Capacity information
  - Pricing details
  - Available features/amenities
- **Reservation Request Form**: Enter event and contact details, then send the request using your email app
- **Account UI Mockups**: Separate user login and registration pages, with demo admin dashboard access through the user login form
- **Responsive Design**: Works on desktop, tablet, and mobile devices

### Admin Features
- **Admin Dashboard**: Empty sections for overview, bookings, halls, calendar, and customers

## File Structure
```
Static page/
├── index.html          # Main customer-facing page
├── account.html        # User login mockup
├── register.html       # User registration mockup
├── admin.html          # Admin dashboard page
├── README.md           # This file
├── css/
│   ├── styles.css      # Styles for main page
│   └── admin-styles.css # Styles for admin dashboard
└── images/
    └── (place your images here)
```

## How to Use

### For Customers:
1. Open `index.html` in a web browser
2. Browse available halls and their details
3. Click "Book Now" or scroll to the booking section
4. Complete the reservation form; it opens your email app with the request details. Send the email to contact the hall manager.
5. Use **User Login** and the **Create a new account** link to open the separate account pages. For demo admin navigation, enter username `admin` and any password on the login page.

### For Administrators:
1. Open `admin.html` in a web browser
2. Use the sidebar links to view the sample dashboard sections

## Technical Details

### Technologies Used
- **HTML5**: Page structure and content
- **CSS3**: Responsive styling and layout

Open `index.html` directly in a modern browser. No npm install or build step is required.

## Limitations (As documented in the project)

1. **Static demo only**: The dashboard has no stored records and cannot be changed.
2. **No online booking storage or availability checking**: The reservation form opens an email draft; the request is sent only after you send it from your email app. Contact the hall manager to check availability.
3. **No authentication**: The login and registration pages are visual mockups only; they do not verify passwords or save accounts. The HTML-only login form accepts the username `admin` and any non-empty password to open the public dashboard. The dashboard is not secure for real administrative use.
4. **No online payment processing**.

## Future Improvements (Recommendations)

1. **Backend Integration**:
   - Add a server (Node.js, PHP, or Python)
   - Implement a proper database (MySQL, MongoDB)
   - Enable real user authentication

2. **Payment Integration**:
   - Connect to payment gateways
   - Automated payment verification

3. **Multi-language Support**:
   - Add Amharic language option
   - Implement language switcher

4. **Email Notifications**:
   - Automatic confirmation emails
   - Booking status updates

5. **Advanced Features**:
   - User accounts with booking history
   - Real-time availability checker
   - Mobile app version
   - Report generation (PDF invoices, analytics)

## Color Scheme
- Primary: #2c3e50 (Dark blue-gray)
- Secondary: #3498db (Blue)
- Accent: #e74c3c (Red)
- Success: #27ae60 (Green)
- Warning: #f39c12 (Orange)

## Group Members
1. Hiwot Molla - RCS/445/25
2. Selwa Bahiru - RCS/466/25
3. Eman Sebah - RCS/480/25
4. Hayat Shemsu - RCS/2022T/25
5. Taol G/Selassie - RCS/2023T/25
6. Kirubel Daniel - RCS/452/25

## Instructor
Ashenafi Worku

## Institution
Hope Enterprise University College (HEUC)
Addis Ababa, Ethiopia

## Submission Date
November 26, 2026

## License
This project is created for educational purposes as part of Internet Programming 1 course.

---

**Note**: This is a prototype/demo system. For production use, significant security, scalability, and functionality improvements would be required.
