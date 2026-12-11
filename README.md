# Webian Shell Touch

A graphical shell for the web (touch version).

- [UI mockups](https://docs.google.com/presentation/d/e/2PACX-1vRW31WOIOGXZ97ni0-k_PAYwrkZbEam00LzKKF6eBtQHurT0HsIS8JF-ipRKqUPCwhjdbjBs9Wc7VtS/pub?start=false&loop=false&delayms=3000)


## Development

To get started hacking on Webian Shell Touch first make sure that you have [Git](https://git-scm.com/) installed.

Clone the repository from GitHub:

```
$ git clone https://github.com/webianproject/shell-touch.git
$ cd shell
```

### Build for Linux desktop

To build for Linux desktop, first make sure that you have [Node.js](https://nodejs.org/en/) and [npm](https://www.npmjs.com/) installed.

We recommend using nvm to install the version of Node.js and npm listed in the .nvmrc file of this repository:

```
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash
$ . ~/.bashrc
$ nvm install
$ nvm use
```

Install dependencies:
```
$ npm install
```

On Linux, Electron may need its Chromium sandbox helper to be owned by root
with the setuid bit enabled. If `npm start` reports that `chrome-sandbox` is
not configured correctly, run:

```
$ sudo chown root:root node_modules/electron/dist/chrome-sandbox
$ sudo chmod 4755 node_modules/electron/dist/chrome-sandbox
```

Start the application:

```
$ npm start
```

Or to run the application with developer tools enabled:

```
$ npm run develop
```

The application should then start up full screen.

