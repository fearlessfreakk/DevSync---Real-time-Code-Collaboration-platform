# DevSync - Real-time Code Collaboration platform

DevSync is a fast, interactive, and robust real-time code collaboration web application. It allows multiple users to seamlessly collaborate on code within the same virtual room and execute code snippets in over 15 programming languages.

Built with the **MERN stack**, **Socket.IO** for real-time synchronization, and **JDoodle API** for remote code execution.

## 🚀 Key Features

- **Real-time Collaboration:** Create or join a virtual "room" using a unique room ID and write code together in real-time.
- **Code Execution Environment:** Compile and run code directly from the browser. Supports 16+ programming languages including Python, Java, C++, Node.js, Go, Rust, Ruby, PHP, and more.
- **Instant Synchronization:** Changes made by one user are instantly reflected on all connected clients' editors. 
- **Syntax Highlighting:** Powered by CodeMirror for an interactive and customizable coding experience.
- **User Identification:** Set your username to identify yourself to others in the collaborative room.

## 💻 Technologies Used

**Frontend:**
- **React.js:** Building the robust and dynamic front-end interface.
- **CodeMirror:** Fully-featured browser-based code editor.
- **React Router DOM:** For seamless client-side routing.
- **Axios:** For making API requests to the compilation server.
- **Bootstrap / Custom CSS:** Styling the application.

**Backend:**
- **Node.js:** Running the JavaScript server.
- **Express.js:** Handling RESTful API requests and routing.
- **Socket.IO:** Enabling dual-directional real-time communication between clients and the server.
- **JDoodle API:** External compiler API for secure and fast code execution.

## 🛠️ Installation & Setup

If you want to run DevSync locally or contribute to its development, follow these steps. You will need Node.js installed on your machine.

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/devsync.git
cd devsync
```

### 2. Setup the Server (Backend)

1. Navigate to the server directory:
   ```bash
   cd server
   ```
2. Install server dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   Create a `.env` file in the `server` directory and add your JDoodle API credentials (you can get them by creating an account on jdoodle.com):
   ```env
   PORT=5000
   jDoodle_clientId=your_jdoodle_client_id
   kDoodle_clientSecret=your_jdoodle_client_secret
   ```
   *(Note: The environment variable for the secret is named `kDoodle_clientSecret` as configured in the server).*
4. Start the backend server:
   ```bash
   npm start
   ```

### 3. Setup the Client (Frontend)

1. Open a new terminal and navigate to the client directory:
   ```bash
   cd client
   ```
2. Install frontend dependencies:
   ```bash
   npm install
   ```
3. Start the React development server:
   ```bash
   npm start
   ```

The application will launch in your default browser at `http://localhost:3000`.

## 🎮 Usage

1. Open the DevSync application (either your local instance or the live demo).
2. Enter a **Room ID** (or generate a new unique one) and enter your **Username**.
3. Share the Room ID with your peers so they can join the identical room.
4. Select your preferred programming language from the dropdown. 
5. Start writing, collaborating, and compiling code together!

## 👨‍💻 Author

**Arup Mishra**
