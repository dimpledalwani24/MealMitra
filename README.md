🍱 MealMitra – Food Donation & Distribution Platform

MealMitra is a full-stack web application that connects food donors with people who need food. It helps reduce food wastage by allowing donors to share surplus food and receivers to discover and request available food based on their location.

The platform provides separate donor and receiver workflows, location-based food discovery, and request management.

 🌐 Live Demo

[MealMitra – Live Application](https://meal-mitra-five.vercel.app/)

*Note: The demo link should be retained only if the deployed application and its backend are currently working.*

✨ Features

 👤 Donor
- Register and log in as a donor.
- Post surplus food with quantity, category and expiry details.
- Detect pickup location using GPS.
- View and manage posted food listings.
- Receive and manage food requests.
- Accept or reject receiver requests.

🤝 Receiver
- Register and log in as a receiver.
- Discover available food listings.
- View nearby food and location details.
- Request food with a specified quantity.
- Track request status.
- Cancel pending food requests.

📍 Location-Based Functionality
- GPS-based location detection.
- Automatic address retrieval from geographic coordinates.
- Location-aware food discovery.
- Map-based donor and receiver views.

🔄 Food & Request Management
- Food expiry management.
- Validation to prevent requesting more food than the available quantity.
- Request status management.
- Prevention of multiple active claims for the same food item.

🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS, Shadcn UI |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Real-time Communication | Socket.IO |
| APIs | REST APIs |
| Version Control | Git, GitHub |

 📸 Application Screenshots

1. Landing Page
<img width="1307" height="590" alt="image" src="https://github.com/user-attachments/assets/70604fdb-e36d-4d7d-a515-078f18f33cf5" />


 2. Donor Dashboard
<img width="1281" height="585" alt="image" src="https://github.com/user-attachments/assets/6c6aab18-735a-4a2f-aed6-07fbfb9c56ed" />


 3. Post Food with GPS Location
<img width="402" height="520" alt="image" src="https://github.com/user-attachments/assets/98584784-eec2-4b0e-b28b-11f6e3099ba9" />


 4. Receiver Food Discovery
<img width="1287" height="580" alt="image" src="https://github.com/user-attachments/assets/2ffca68e-b0c5-4e88-a758-9957d78af202" />


 5. Food Request Management
<img width="416" height="587" alt="image" src="https://github.com/user-attachments/assets/91de72ff-ea18-48c0-9a88-19dfda82e9ee" />


 6. Donor Request Management
<img width="1329" height="639" alt="image" src="https://github.com/user-attachments/assets/387e7dae-340a-409c-8ab2-ab0624796b3b" />


 💻 Local Setup

 Prerequisites
- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas)

1. Clone the repository

```bash
git clone https://github.com/dimpledalwani24/MealMitra.git
cd MealMitra
```

2. Install frontend dependencies

```bash
npm install
```

3. Install backend dependencies

```bash
cd server
npm install
```

4. Configure environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

Create a `.env` file inside the `server` directory:

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
FRONTEND_URL=http://localhost:3000
```

Replace the example values with your own configuration. Never upload actual credentials or secret keys to GitHub.

5. Start the backend

From the `server` directory:

```bash
npm run dev
```

6. Start the frontend

Open another terminal in the project root:

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

👩‍💻 My Contributions

I worked on enhancing the existing MealMitra application, focusing on improving its food donation workflow, location functionality and request management.

Key enhancements implemented:

- Improved signup and authentication functionality.
- Implemented GPS-based pickup location detection and automatic address retrieval.
- Enhanced donor and receiver map functionality.
- Added food expiry management and validation.
- Implemented quantity validation to prevent requests exceeding available food.
- Added donor request rejection functionality.
- Implemented cancellation of pending receiver requests.
- Improved frontend-backend API integration and request handling.

🎯 Project Objective

MealMitra aims to make surplus food sharing more accessible and organized by connecting donors and receivers through a location-aware digital platform.

🙌 Acknowledgement

This project is based on the original [MealMitra repository](https://github.com/YaSi9R/MealMitra). I have maintained it as a fork and implemented additional enhancements and modifications.

