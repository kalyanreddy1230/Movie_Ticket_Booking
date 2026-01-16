# 🎬 Movie Ticket Booking App

The **Movie Ticket Booking App** is an interactive web-based application built using **Python** and **Streamlit** that allows users to browse movies, select showtimes, and book tickets in a simple, visually engaging interface. It’s designed to simulate a real-world movie booking system while demonstrating how data-driven applications can be built using modern Python frameworks.  

This project showcases how front-end interactivity, backend data management, and automation (like QR code generation) can come together to create a complete end-to-end experience.

---

## 🌟 Key Highlights

- Interactive and responsive **Streamlit UI**
- Dynamic movie listing with posters and details
- Real-time seat selection and booking confirmation
- Automatic **QR code generation** for each booking
- Modular design for easy database or API integration
- Lightweight and deployable on any cloud platform

---

## 🧠 Project Concept

The idea behind this project is to create a **data-centric system** that mimics the workflow of a real movie ticket booking platform.  
It demonstrates how structured data (movies, showtimes, and bookings) can be managed efficiently and presented interactively to users.  

The app uses **Streamlit** for the front-end interface and **Pandas** for data manipulation.  
All movie information, including posters, titles, and showtimes, is stored in structured data sources (CSV or database).  
When a user books a ticket, the booking details are stored in a separate dataset and a **QR code** is generated instantly using the `qrcode` library.

---

## 🧩 Architecture Overview

The application follows a simple modular structure:

1. **Frontend (Streamlit UI)**  
   Displays movie posters, handles user interactions, and collects booking details.

2. **Backend (Data Handling)**  
   Uses Pandas DataFrames to manage movie and booking data.  
   Can be easily extended to use databases like SQLite, MySQL, or PostgreSQL.

3. **QR Code Generator**  
   Automatically generates a unique QR code for each confirmed booking.  
   The QR code can later be scanned for entry validation.

4. **Data Storage**  
   - `movies.csv` or database table for movie details  
   - `bookings.csv` or database table for user bookings  

---

## 📂 Project Structure

Movie_Ticket_booking/ │ ├── app.py # Main Streamlit application ├── kalyan_app.py # Alternate or extended version ├── posters/ # Folder containing movie posters │ ├── avatar.jpg │ ├── og.jpg │ └── pushpa2.jpg ├── project/ # Additional project files or modules ├── venv/ # Virtual environment ├── Untitled-1.py # Temporary or test script └── requirements.txt # Python dependencies


---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/Movie_Ticket_booking.git
   cd Movie_Ticket_booking
Create and activate a virtual environment

python3 -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
Install dependencies

pip install -r requirements.txt
Run the Streamlit app

streamlit run app.py
Access the app Open the URL displayed in the terminal, typically:
http://localhost:8501

🧾 Example Workflow
Launch the app and view the Available Movies section.
You’ll see movie posters for Avatar, OG, and Pushpa 2 displayed with “View” buttons.

Click on a movie to view details such as showtimes and available seats.

Select your preferred showtime and seat, then confirm your booking.

Once confirmed, the app generates a QR code that acts as your digital ticket.

The booking details are stored in a local file or database for future reference.

🧱 Data Management
The app currently uses Pandas DataFrames to simulate database tables.
Two main datasets are used:

Movies Dataset: Contains movie titles, genres, durations, ratings, and poster paths.
Bookings Dataset: Stores user details, selected movie, showtime, seat number, and generated QR code path.
This setup allows for easy migration to a relational database such as SQLite or PostgreSQL if needed.
The modular design ensures minimal code changes when scaling up to production.

🌐 Deployment Options
The app can be deployed on:

Streamlit Cloud (free and simple)
Google Cloud App Engine
Heroku
AWS EC2 or Lambda
Deployment involves pushing the project to GitHub and connecting it to the chosen platform.
Streamlit automatically handles hosting and scaling for small to medium workloads.

🧭 Future Enhancements
Add user authentication and role-based access (admin, user)
Integrate payment gateways like Stripe or Razorpay
Implement seat map visualization using Plotly or Matplotlib
Store data in cloud databases like BigQuery or Firestore
Add email/SMS notifications for booking confirmations
Enable analytics dashboards for tracking bookings and revenue
