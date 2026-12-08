# RentRide – Vehicle Rental (Frontend)

React + Vite + Bootstrap 5 + custom CSS. No backend: data is kept in the browser's localStorage
(users, vehicles, bookings), so you can click through the whole flow. Passwords are stored in plain
text for demo purposes only – replace `src/store.js` with Flask API calls when you connect a backend.

## Run
    npm install
    npm run dev

## Demo admin
    admin@rentride.com / admin123

## Pages
Public: Home, Register, Login, ForgotPassword, NewPassword
User:   UserLogin, UserDashboard, Views, BuyRentHours, Payment, UserBooking, AlertTimeout, DownloadInvoice
Admin:  AdminLogin, AdminDashboard, AddProducts, EditProducts, BookingList
