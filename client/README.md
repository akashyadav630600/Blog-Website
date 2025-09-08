📝 MERN Blog App
A full-stack blogging platform built with the MERN stack (MongoDB, Express.js, React, Node.js). Users can create, edit, and delete blog posts, manage their profiles, and explore content from others in a clean, responsive UI.

🚀 Features
🧑‍💻 User Authentication (JWT-based)

✍️ Create, Edit, Delete Blog Posts

📚 View All Posts & Individual Post Pages

🔍 Search & Filter Posts

🖼️ Upload Images with Posts

🎨 Responsive Design (Mobile-Friendly)

🛡️ Protected Routes for Authenticated Users

🌐 RESTful API Integration

🛠️ Tech Stack
Frontend	Backend	Database	Other
React	Node.js	MongoDB	JWT, Axios, Multer, Mongoose
📦 Installation
1. Clone the repository
bash
git clone https://github.com/yourusername/your-blog-app.git
cd your-blog-app
2. Install dependencies
Backend
bash
cd server
npm install
Frontend
bash
cd client
npm install
3. Set up environment variables
Create a .env file in the server directory:

env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
4. Run the app
Backend
bash
npm start
Frontend
bash
npm start
