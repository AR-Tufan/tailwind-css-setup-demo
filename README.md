**Tailwind CSS CLI Setup and Configuration Guide**

This repository serves as a starter boilerplate and documentation for setting up Tailwind CSS using the Tailwind CLI, Node.js, and Visual Studio Code.

**Prerequisites**

Ensure Node.js is installed on your system before proceeding with the installation.

Required Node.js Version: 12.3.0 or higher

Verification: Run the following command in your terminal to check your installed Node.js version:

node -v


Step-by-Step Installation

**1.** Initialize the Project

Generate a standard package.json file in your root directory:

npm init -y


**2.** Install Tailwind CSS

Install Tailwind CSS as a development dependency:

npm i -D tailwindcss


**3.** Generate Configuration File

Create the default tailwind.config.js configuration file:

npx tailwindcss init


**Recommended Editor Extension**

To enable class completion, syntax highlighting, and linting in Visual Studio Code:

Extension: Tailwind CSS IntelliSense

Author: Brad Cornes

Installation: Open VS Code, navigate to Extensions (Ctrl + Shift + X), search for Tailwind CSS IntelliSense, and select Install.

Project Structure and Build Setup

1. Configure File Paths

Update tailwind.config.js to specify the template paths where Tailwind utility classes will be used:

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{html,js}", "./*.html"],
  theme: {
    extend: {},
  },
  plugins: [],
}


2. Create the Source CSS File

Create a file at src/input.css and include the three primary Tailwind directives:

@tailwind base;
@tailwind components;
@tailwind utilities;


3. Build the Compiled CSS

Execute the CLI build process to compile source CSS into an output stylesheet:

npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch


Note: The --watch flag continuously monitors changes in source files and automatically updates the output CSS.

4. Configure NPM Build Script

Simplify the build execution by updating the scripts section in package.json:

"scripts": {
  "build": "npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch"
}


You can now start the build process using:

npm run build


Editor Optimization Tips

Live Reloading: Use the Live Server extension in VS Code to automatically refresh the browser during development.

Suppressing CSS Unknown Directive Warnings: If VS Code flags @tailwind directives as unknown rules, open Settings, search for css.lint.unknownAtRules, and set the value to ignore.
