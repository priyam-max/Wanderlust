# 🏡 Wanderlust – Full Stack Vacation Rental Platform

A full-stack Airbnb-inspired vacation rental platform that enables users to discover, create, review, and manage property listings. Wanderlust provides secure authentication, cloud-based image storage, interactive maps, and a seamless user experience through a responsive web interface.

---

## 🚀 Live Demo

🔗 **Live Application:**  
https://wanderlust-priya.onrender.com

🔗 **GitHub Repository:**  
https://github.com/priyam-max/Wanderlust

---

## ✨ Features

### 🔐 Authentication & Authorization
- User Registration and Login
- Secure session-based authentication using Passport.js
- Logout functionality
- Protected routes for authenticated users
- Only listing owners can edit or delete their listings

### 🏠 Property Listings
- Create new listings
- View all available listings
- View detailed property information
- Edit existing listings
- Delete listings

### 📸 Image Uploads
- Cloudinary integration for cloud image storage
- Image upload using Multer
- Optimized image management

### 🗺️ Maps & Location
- Mapbox integration
- Automatic geocoding of property locations
- Interactive maps with markers
- Property location display on listing detail pages

### ⭐ Reviews & Ratings
- Add reviews and ratings
- Delete reviews
- User-generated feedback system

### 🛡️ Security & Validation
- Server-side validation using Joi
- Authentication and authorization middleware
- Flash messages for user feedback

### ☁️ Deployment
- MongoDB Atlas database hosting
- Cloudinary media hosting
- Render deployment

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- Bootstrap 5
- EJS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- Passport.js
- Passport Local
- Express Session

### Cloud Services
- Cloudinary
- Render

### Maps & Geolocation
- Mapbox

### Validation
- Joi

---

# 📸 Project Screenshots

## 🏠 Home Page

![Home Page](screenshots/home.png)

---

## 📋 Listing Details Page

![Listing Details](screenshots/listing-details.png)

---

## 🗺️ Map Integration

![Map Integration](screenshots/mapbox.png)

---

## ➕ Create Listing Page

![Create Listing](screenshots/create-listing.png)

---

## 🔑 Login Page

![Login Page](screenshots/login.png)

---

## 👤 Register Page

![Register Page](screenshots/register.png)

---

## ⭐ Reviews & Ratings

![Reviews](screenshots/reviews.png)

---

## 🏗️ System Architecture

![Architecture](screenshots/architecture.png)

---

## 📂 Project Structure

```bash
Wanderlust/
│
├── controllers/
├── models/
├── routes/
├── views/
├── public/
├── utils/
├── screenshots/
├── middleware.js
├── cloudConfig.js
├── app.js
├── package.json
└── README.md
```

---

## ⚙️ Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/priyam-max/Wanderlust.git
cd Wanderlust
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
ATLASDB_URL=your_mongodb_atlas_connection_string

SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_TOKEN=your_mapbox_access_token
```

### Run the Application

```bash
node app.js
```

or

```bash
nodemon app.js
```

Open:

```bash
http://localhost:8080
```

---

## 🎯 Key Learnings

Through this project, I gained practical experience in:

- MVC Architecture
- RESTful Routing
- Authentication & Authorization
- Session Management
- MongoDB Relationships
- Cloudinary Integration
- Mapbox Integration
- Geocoding & Interactive Maps
- Backend Validation with Joi
- Full Stack Deployment on Render

---

## 🚀 Future Enhancements

- Category-Based Listing Filters
- Wishlist / Favorites
- Booking System
- Payment Gateway Integration
- User Profiles
- Availability Calendar
- Advanced Search & Filtering

---

## 👩‍💻 Author

- **Priya Choudhary**
- B.Tech, Electronics & Communication Engineering
- Bangalore Institute of Technology

---

## 📜 License

This project is developed for educational, learning, and portfolio purposes.