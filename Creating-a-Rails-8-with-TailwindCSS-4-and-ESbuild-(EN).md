# Creating a Rails 8 with TailwindCSS 4 and ESbuild

This document summarizes the steps taken to set up a Rails 8 application with TailwindCSS 4 and Esbuild for JavaScript bundling.

## 0. Project Creation

The Rails 8 application was created with TailwindCSS using the following command:

```bash
rails new tailrails --css tailwind
```

This command creates a new Rails application with:
- Rails 8.0.2
- TailwindCSS 4 pre-configured
- SQLite database
- All necessary gems for a modern Rails application

### 0.1. Install TailwindCSS Dependencies

After creating the project, install the TailwindCSS CLI and dependencies:

```bash
npm install tailwindcss @tailwindcss/cli
```

## 1. Initial Setup

After creating the project, the first step was to start the Rails server to ensure everything was working correctly.

```bash
bundle exec rails s
```

The server successfully started on:
- http://127.0.0.1:3000
- http://[::1]:3000

## 2. Adding JavaScript Bundling with Esbuild

The next step was to add `esbuild` for JavaScript asset bundling.

### 2.1. Add `jsbundling-rails` Gem

The `jsbundling-rails` gem was added to the `Gemfile`:

```ruby
# Gemfile
gem "tailwindcss-rails"
# Build and bundle JavaScript assets with esbuild
gem "jsbundling-rails"
```

### 2.2. Install the Gem

The new gem was installed using Bundler:

```bash
bundle install
```

### 2.3. Run the Esbuild Installer

The `esbuild` installer was run to configure the project:

```bash
bundle exec rails javascript:install:esbuild
```

This command performed the following actions:

*   Added `esbuild` as a development dependency using `yarn`
*   Created `app/javascript/application.js` as the entry point for JavaScript
*   Updated `app/views/layouts/application.html.erb` to include the JavaScript bundle
*   Created `bin/dev` script to start both Rails server and JavaScript bundler concurrently
*   Created `Procfile.dev` for the development environment
*   Added a `build` script to `package.json` for building JavaScript assets
*   Built the initial JavaScript bundle

## 3. Adding a "Hello, World!" Feature

To demonstrate the JavaScript setup, a simple "Hello, World!" feature was added.

### 3.1. Create the `hello_world` Function

A `hello_world` function was added to `app/javascript/application.js`:

```javascript
// app/javascript/application.js
// Entry point for the build script in your package.json

window.hello_world = function() {
  alert("Hello, World!");
}
```

The function was attached to the `window` object to make it globally accessible.

### 3.2. Trigger the Function from HTML

An `onclick` event was added to the `<h1>` tag in `app/views/home/index.html.erb` to call the `hello_world` function when clicked:

```erb
<%# app/views/home/index.html.erb %>
<div class="bg-gray-700 text-rose-500 p-6">
  <h1 class="font-bold text-red-500 text-4xl" onclick="hello_world()">Home#index</h1>
  <p>Find me in app/views/home/index.html.erb</p>
</div>
```

### 3.3. Rebuild JavaScript Assets

Finally, the JavaScript assets were rebuilt to include the new function:

```bash
yarn build
```

## Final Project Structure

The completed project includes:

- **Rails 8.0.2** with modern asset pipeline
- **TailwindCSS 4** for styling
- **Esbuild** for JavaScript bundling
- **Interactive JavaScript functionality** demonstrating the complete setup

## Running the Application

### Option 1: Using bin/dev (Recommended)

To start the development environment with both Rails server and JavaScript bundling:

```bash
bin/dev
```

### Option 2: Running Processes in Separate Terminals

For better control and debugging, you can run each process in a separate terminal:

**Terminal 1 - Rails Server:**
```bash
rails server
```

**Terminal 2 - TailwindCSS Watcher:**
```bash
npm run watch:css
```

**Terminal 3 - JavaScript Build (when needed):**
```bash
yarn build
```

Note: The JavaScript build typically only needs to be run when you make changes to JavaScript files. The TailwindCSS watcher will automatically rebuild CSS when you make changes to your views or stylesheets.

### Accessing the Application

The application will be available at http://localhost:3000, and clicking the "Home#index" heading will display a "Hello, World!" alert.
