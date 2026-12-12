# rgbtxt-converter

## Clone and run (Node.js (Vite + React))

### Termux (Android)

```bash
pkg update && pkg upgrade -y
pkg install git nodejs-lts -y
git clone https://github.com/hamidmusavi988-coder/rgbtxt-converter.git
cd rgbtxt-converter
npm install
npm run dev -- --host 0.0.0.0
```

Then open http://127.0.0.1:5173 in your phone browser. Stop the server with `Ctrl+C`.
To update later: `cd rgbtxt-converter && git pull`, then run the install and start commands again.

### Terminal (PC / Linux / macOS / Windows)

Install [Git](https://git-scm.com/) and [Node.js LTS](https://nodejs.org/) first, then:

```bash
git clone https://github.com/hamidmusavi988-coder/rgbtxt-converter.git
cd rgbtxt-converter
npm install
npm run dev
```

Then open http://127.0.0.1:5173 in your browser. Stop the server with `Ctrl+C`.

Production build:

```bash
npm run build
npm run preview -- --host 0.0.0.0
```
