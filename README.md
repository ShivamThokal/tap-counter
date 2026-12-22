# 📿 Jaap Counter

A simple and interactive **Jaap (Tap) Counter** web application that
helps you keep track of your daily jaap or mantra repetitions. Set a
target, tap anywhere on the counter screen to increment the count, and
track your progress until you complete your goal.

## 🌐 Live Demo

[Open Jaap Counter](https://tap-counter-ten.vercel.app/)

## ✨ Features

-   **Custom target:** Set the number of repetitions you want to
    complete.
-   **Tap to count:** Tap anywhere on the active counter screen to
    increment the count.
-   **Live progress:** View the current count, remaining repetitions,
    progress bar, and completion percentage.
-   **Tap animation:** Get visual feedback whenever you tap.
-   **Vibration feedback:** Supported devices can provide a light
    vibration on each tap and a stronger vibration when the target is
    reached.
-   **Completion sound:** A short beep plays when you complete your
    target.
-   **Reset and restart:** Reset the current session or start a new jaap
    goal after completion.
-   **Responsive interface:** A focused counter interface designed for
    different screen sizes.

## 🛠️ Tech Stack

-   **React 18** -- UI development
-   **JavaScript** -- Application logic
-   **Tailwind CSS** -- Styling utilities
-   **CRACO** -- Create React App configuration
-   **React Router DOM** -- Routing
-   **Lucide React** -- Icons
-   **Radix UI** -- Accessible UI primitives

## 🚀 Getting Started

### Prerequisites

-   [Node.js](https://nodejs.org/) (includes npm)
-   [Git](https://git-scm.com/)

### 1. Clone the repository

``` bash
git clone https://github.com/ShivamThokal/tap-counter.git
```

### 2. Navigate to the project directory

``` bash
cd tap-counter
```

### 3. Install dependencies

``` bash
npm install
```

### 4. Start the development server

``` bash
npm start
```

Open **http://localhost:3000** in your browser.

## 📦 Production Build

Create an optimized production build:

``` bash
npm run build
```

The generated files will be available in the `build/` directory.

## 📖 How to Use

1.  Open the application.
2.  Enter the number of jaap repetitions you want to complete.
3.  Select **Start Jaap**.
4.  Tap anywhere on the active counter area to increase the count.
5.  Follow the progress bar and remaining count.
6.  When the target is reached, the application displays a completion
    message and provides sound/vibration feedback where supported.
7.  Select **New Japa** to begin another session.

## 📁 Project Structure

``` text
tap-counter/
├── public/
├── src/
│   ├── components/
│   │   ├── TapCounter.jsx
│   │   └── ui/
│   ├── App.js
│   ├── App.css
│   └── index.js
├── package.json
├── package-lock.json
├── tailwind.config.js
├── postcss.config.js
└── craco.config.js
```

## 📱 Browser Compatibility

The application works in modern browsers that support React. Vibration
feedback depends on device and browser support. Sound playback may be
subject to browser audio policies.

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

1.  Fork the repository.

2.  Create a feature branch:

    ``` bash
    git checkout -b feature/your-feature-name
    ```

3.  Commit your changes:

    ``` bash
    git commit -m "Add your feature"
    ```

4.  Push your branch:

    ``` bash
    git push origin feature/your-feature-name
    ```

5.  Open a Pull Request.

## 👨‍💻 Author

**Shivam Thokal**

-   GitHub: [@ShivamThokal](https://github.com/ShivamThokal)

------------------------------------------------------------------------

If you find this project useful, consider giving the repository a ⭐.
