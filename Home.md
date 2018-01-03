# WizeQ Frontend


## Contents

[About](#About)  
[Prerequisites](#Prerequisites)  
[Install](#Install)  
[Running the Application](#Running)  
[Adding Development Environment Variables In `.env`](#Vars)  
[Linting and Unit Testing](#LNT)  
[Linting](#Linting)  
[Testing](#Testing)  
[Running Docker](#Docker)  
[Contributing](#Contributing)  

## <a name="About">About</a>

**WizeQ** is a platform where users can ask questions or provide suggestions either openly or anonymously.

## <a name="Prerequisites">Prerequisites</a>

You need to have the following tools installed on your computer.

   - [Node.js](https://nodejs.org/) v6.10.0 or higher.

   To install Node.js, download it from the [Node.js webpage](https://nodejs.org/).

   - [nvm](https://github.com/creationix/nvm).

   To install nvm, follow the instructions of the [README](https://github.com/creationix/nvm/blob/master/README.md).

   - [ESLint](http://eslint.org/) v4.1.1 or higher globally.

   To install ESLint globally, run:

   ```
   npm i -g eslint@^4.1.1
   ```

WizeQ uses npm version 5.0.0+ to run. If using an older version, **`package-lock.json`** is not generated/updated.

To install the latest version of npm globally, run: `npm install npm@latest -g`

## <a name="Install">Install</a>

To install the dependencies in the local **`node_modules`** folder, run:
```
npm install
```

By default, **`npm install`** installs all modules listed as dependencies in **`package.json`**.

## <a name="Running">Running the Application</a>

The npm start script runs the application. To run the project:

   1. In Terminal, run **`npm start`**.
   2. Open <http://localhost:3000> to view it in the browser.

The page reloads when you make edits.

You can also see any lint errors in the console.

## <a name="Vars">Adding Development Environment Variables In `.env`</a>

>**NOTE**: this feature is available with `react-scripts@0.5.0` and higher.

To define permanent environment variables, create a file called `.env` in the root of your project:
```
REACT_APP_SECRET_CODE=abcdef
```

These variables act as the defaults if the machine does not explicitly set them.

Refer to the [dotenv documentation](https://github.com/motdotla/dotenv) for more details.

>**NOTE**: If you are defining environment variables for development, you must have these defined for CI and/or hosting platform as well, consult in their documentation on how to do this. For example, see the documentation for [Travis CI](https://docs.travis-ci.com/user/environment-variables/) or [Heroku](https://devcenter.heroku.com/articles/config-vars).

## <a name="LNT">Linting and Unit Testing</a>

### <a name="Linting">Linting</a>

ESLint does the linting adhering to the [JavaScript Airbnb](https://github.com/airbnb/javascript) rules, with some exceptions listed in the `.eslintrc.json` file.

To lint all files within the project, excluding files and directories in the `.eslintignore` file:

```
npm run lint
```
To fix simple syntax and styling errors for a specific file:

```
npm run lint-fix file-name.js
```
To fix simple syntax and styling errors for all files within the directory, excluding files and directories in the `.eslintignore` file:

```
npm run lint-fix-all
```
>**NOTE**: Linting is automatically done at the end of `npm start`

### <a name="Testing">Testing</a>

WizeQ uses [Jest](https://facebook.github.io/jest/) as its test framework. Unit tests must be in a file with the extension `.test.js` or `.spec.js`.

To run the tests, use the following command:

```
npm test
```

This runs all tests on all changed files from the last test ran. The script excludes the files in the ignored paths listed in the `package.json` file. It also watches for files changed since the last commit and runs the tests in that files.

## <a name="Docker">Running Docker</a>

WizeQ contains all required configuration files to build a Docker image. If you need to build the image and mount the container, follow the next steps:

   1. Install [Docker](https://docs.docker.com/engine/installation/).
   
   2. Login to Docker with the Wizeline credentials.
   
   ```
   docker login devops.wize.mx:5000
   ```  
   3. Retrieve the Docker image.
   
   ```
   docker pull devops.wize.mx:5000/wl-node-6:2017-03-23
   ```  
   4. Build the image.
   
   ```
   docker build -t wizeq-front
   ```  
   5. Run the container.
   
   ```
   docker run --rm -ti -p 3000:3000 --env-file /path/to/your/project/.env --name wize-front-instance wizeq-front bash start.sh
   ```  
Now, it is up and running! When you enter <http://localhost:3000> in your browser, it displays the login screen.

## <a name="Contributing">Contributing</a>

[Making a new release](https://github.com/wizeline/wize-q-front/blob/02110aeaa26428bc0cec6846918694586179ea88/CONTRIBUTE.md).