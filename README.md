# WebThings Shell

WebThings Shell is a web app runtime for smart displays.

![A UI mockup of WebThings Shell showing system toolbars](https://webthings.io/about/images/webthings_shell_ui_mockup.png)

It can be used to create your own touch screen control panel to view and interact with web applications, e.g. the web interface of [WebThings Gateway](https://webthings.io/gateway/).

- [UI mockups](https://docs.google.com/presentation/d/e/2PACX-1vRuYf4dpo1D9kfjkraS8T5MEyy-1ZWmVOch-ts8anU10RAbDyNVDy0SPF00gk5Of16EBcAhPBV6Og-1/pub?start=false&loop=false&delayms=3000)


## Development

To get started hacking on WebThings Shell first make sure that you have [Git](https://git-scm.com/) installed.

Clone the repository from GitHub:

```
$ git clone https://github.com/WebThingsIO/shell.git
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

Start the application:

```
$ npm start
```

Or to run the application with developer tools enabled:

```
$ npm run develop
```

The application should then start up full screen and load a WebThings Gateway web interface from http://gateway.local if available.

