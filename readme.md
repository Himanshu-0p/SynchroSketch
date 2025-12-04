# SynchroSketch

<div align="center">
  <img src="https://res.cloudinary.com/zakaria-touil-ml/image/upload/v1710945834/sketchflow/ybajo3eztdl1fl2cysjo.png" alt="SynchroSketch Banner" width="100%" />
  
  <br />

  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
  ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
  ![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
  ![Socket.io](https://img.shields.io/badge/Socket.io-black?style=for-the-badge&logo=socket.io&badgeColor=010101)

  <h3>Real-time Collaborative Whiteboarding</h3>

  <p align="center">
    <a href="https://sketchflow.vercel.app/">Live Demo</a>
    ·
    <a href="https://github.com/zakaria-tl/sketchflow/issues">Report Bug</a>
    ·
    <a href="https://github.com/zakaria-tl/sketchflow/issues">Request Feature</a>
  </p>
</div>

---

## 📖 About

**SynchroSketch** is a powerful, real-time collaborative drawing tool designed to bring teams together. Built with modern web technologies, it allows users to create diagrams, sketches, and illustrations simultaneously, making remote collaboration seamless and efficient.

## ✨ Features

- **🤝 Real-Time Collaboration**: Work with multiple users on the same canvas instantly using WebSockets.
- **🎨 Intuitive Drawing Tools**:
    - **Basic Shapes**: Rectangles, circles, lines, arrows, diamonds, and freehand drawing.
    - **Customization**: Adjust stroke color, background color, stroke style (solid, dashed, etc.), and opacity.
- **🛠️ Advanced Controls**:
    - **Undo/Redo**: Never worry about mistakes with full history support.
    - **Zoom & Pan**: Navigate large diagrams with ease.
    - **Layers**: Organize complex drawings with a layer system.
    - **Selection & Manipulation**: Move, resize, delete, and duplicate elements effortlessly.
- **💾 Save & Share**: Export your work and import `.sketchFlow` files to continue later.

## 💻 Tech Stack

**Client:**
- [React](https://reactjs.org/)
- [Vite](https://vitejs.dev/)
- [Perfect Freehand](https://github.com/steveruizok/perfect-freehand) (for smooth ink)
- [Framer Motion](https://www.framer.com/motion/) (for animations)
- [Socket.io-client](https://socket.io/)

**Server:**
- [Node.js](https://nodejs.org/)
- [Express](https://expressjs.com/)
- [Socket.io](https://socket.io/)

## 🚀 Getting Started

Follow these steps to get a local copy up and running.

### Prerequisites

- Node.js (v16 or higher)
- npm

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/SynchroSketch.git
    cd SynchroSketch
    ```

2.  **Install Dependencies**

    *For Client:*
    ```bash
    cd client
    npm install
    ```

    *For Server:*
    ```bash
    cd ../server
    npm install
    ```

### Running the Application

1.  **Start the Server**
    ```bash
    cd server
    npm run dev
    ```
    The server will start on port `3001` (or your configured port).

2.  **Start the Client**
    Open a new terminal window:
    ```bash
    cd client
    npm run dev
    ```
    The client will start, usually at `http://localhost:5173`.

## 🤝 Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  <p>Built with ❤️ by the SynchroSketch Team</p>
</div>