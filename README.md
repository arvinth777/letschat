# Let's Chat 🚀

An open-source, full-stack real-time chat application built with React, TailwindCSS, Firebase, Node.js, Express, MongoDB, and Socket.io.

<p align="center">
  <b>Live, secure, and modern chat for everyone.</b>
</p>

## Tech Stack

- **Frontend:** React, TailwindCSS
- **Authentication:** Firebase
- **Backend:** Node.js, Express
- **Database:** MongoDB
- **Real-time:** Socket.io

## Features

- 🔒 Secure registration/login via email & password
- 🖼️ Profile page with avatar and display name updates
- 🎲 Random avatar generation ([DiceBear API](https://avatars.dicebear.com/docs/http-api))
- 💬 Create chat rooms and chat in real-time
- 🟢 Online status indicators
- 🔍 User search functionality
- 😀 Emoji picker integration
- 🌗 Dark mode support

## Getting Started

Follow these steps to run the project locally:

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/lets-chat.git
   cd lets-chat-main
   ```
2. **Install dependencies**
   ```bash
   npm install
   cd frontend && npm install
   cd ../server && npm install
   ```
3. **Set up Firebase**
   - Go to the [Firebase Console](https://console.firebase.google.com/).
   - Create a new project or select an existing one.
   - In Project Settings, copy your Firebase config and paste values into `frontend/.env`.
   - For server-side admin, download your service account key and place it in `server/config/serviceAccountKey.json`.
4. **Set up Environment Variables**
   - Copy `.env.example` to `.env` in both `frontend` and root, and fill in your values.
   - For MongoDB, set `MONGO_URI` in root `.env`.
5. **Start the app**
   ```bash
   npm run dev
   ```
   The app will be available at [http://localhost:3000](http://localhost:3000).

> **Note:** Keep your `serviceAccountKey.json` and `.env` files secure. Never commit secrets to version control.

## Project Structure
```
lets-chat-main/
├── frontend/   # React + Tailwind client
├── server/     # Node.js + Express backend
├── README.md
└── ...
```

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License
This project is licensed under the ISC License.

