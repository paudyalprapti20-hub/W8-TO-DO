# ToDoApp - Full-Stack Task Management Application

## Project Description

ToDoApp is a full-stack web application developed using React.js,
Node.js, Express.js, MongoDB, and Mongoose.

The application allows users to register, log in, create tasks,
view saved tasks, update task information, mark tasks as completed,
and delete tasks.

JWT authentication protects the dashboard and ensures that users
can access only their own tasks.

## Technologies Used

- React.js
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- Axios
- React Router
- Postman

## Project Structure

- `server/` - Backend application
- `todo-ui/` - Frontend application
- `README.md` - Project documentation

## Backend Configuration

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskdb
JWT_SECRET=your_generated_secret
UI_URI=http://localhost:5173
