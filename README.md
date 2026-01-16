Project Title:
Railway Ticket Booking System (C Language)

Description:
This project is a console-based Railway Ticket Booking System developed using the C programming language.
The system allows users to book train tickets, view available and booked seats, cancel tickets, search train information, and update passenger details.

Key Features:
Book new railway tickets with seat and route selection
Display available and booked seats
Cancel tickets using Ticket ID
Search train name, departure time, and available routes
Update passenger information
Automatically generate unique Ticket IDs
This project uses structures, arrays, functions, and basic file handling concepts of C, making it suitable for beginners and academic purposes.


How to run the project:
This Railway Ticket Booking System works using structures, arrays, and functions in C.
Initialization
Program শুরু হলে initializeTrain() function train name, departure time এবং সব seat available (0) করে সেট করে।
Total seat সংখ্যা নির্ধারিত (MAX_SEATS = 20)।
Menu-Driven System
main() function-এ একটি loop ব্যবহার করা হয়েছে।
User menu থেকে option select করে (book, cancel, search, update, exit)।
switch case দিয়ে নির্দিষ্ট function call হয়।
Ticket Booking Logic
User প্রথমে route select করে।
তারপর available seat দেখানো হয়।
Seat free থাকলে সেটাকে booked (1) করা হয়।
Passenger information একটি structure array-তে store হয়।
প্রতিটি ticket-এর জন্য একটি unique Ticket ID auto-generate হয়।
Seat Management
Seats একটি integer array দিয়ে manage করা হয়।
0 মানে seat available
1 মানে seat booked

Ticket Cancellation Logic
User Ticket ID দেয়।
Program passenger list search করে।
Ticket পাওয়া গেলে seat আবার available করা হয়।
Passenger list update করা হয়।
Update Passenger Information
Ticket ID দিয়ে passenger search করা হয়।
Name, age, contact update করা যায়।

Train Search
Train name, departure time এবং available routes দেখানো হয়।
