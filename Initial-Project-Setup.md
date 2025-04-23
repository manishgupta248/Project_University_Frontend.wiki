# Install and Setup NextJS APP 'frontend'

Below is a step-by-step guide for setting up the Next.js frontend app named frontend for Django-NextJS Boilerplate project. The setup uses the latest version of npx create-next-app with the requested configuration and installs additional dependencies (axios, zustand, react-hook-form, react-hot-toast, and flowbite-react).

## Step 1: Set Up the Next.js Project: 

- in the terminal run following command to setup NextJs app frontend

```bash
       >> npx create-next-app frontend
```

- Select Options in setup
   - √ Would you like to use TypeScript? ... No 
   - √ Would you like to use ESLint? ...  Yes
   - √ Would you like to use Tailwind CSS? ... No / Yes
   - √ Would you like your code inside a `src/` directory? ...  Yes
   - √ Would you like to use App Router? (recommended) ...  Yes
   - √ Would you like to use Turbopack for `next dev`? ...  Yes
   - √ Would you like to customize the import alias (`@/*` by default)? ... No 

This generates a Next.js project in the frontend directory with the specified configuration

- Navigate to the project directory:
```bash
       >> cd frontend
```
- Install additional dependencies:
```bash
       >> npm install zustand axios react-hot-toast react-hook-form
       >> npm install flowbite-react
       >> npx flowbite-react@latest init
```
- Summary of Installed Dependencies
   - **Next.js:** Latest version with App Router, ESLint, and src/ directory.
   - **Tailwind CSS:** Version 4 or above, configured via postcss.config.js.
   - **Axios:** For HTTP requests to the Django backend.
   - **Zustand:** For state management.
   - **react-hook-form:** For form handling.
   - **react-hot-toast:** For toast notifications.
   - **flowbite-react:** For UI components, initialized with npx flowbite-react@latest init.

- Verify the project structure:
    - src/ directory contains app/ (for App Router), components/, etc.
    - postcss.config.js exists with Tailwind CSS configuration.
    - package.json includes the installed dependencies (axios, zustand, react-hook-form, react-hot-toast, flowbite-react, tailwindcss, etc.).

```text
frontend/
├── src/
│   ├── app/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   ├── components/
│   ├── lib/
│   ├── styles/
├── public/
├── package.json
├── tsconfig.json
├── next.config.js
├── .eslintrc.json
├── tailwind.config.js
├── postcss.config.js
```

- Run the development server:
```bash
       >> npm run dev
```
Open http://localhost:3000 in your browser to see the default Next.js welcome page.

## Basic Cleanup (Optional but Recommended)

- Clear default content:
 - Edit src/app/page.js to remove the default Next.js boilerplate content e.g., replace with a simple 
```text
<h1>Frontend</h1>.
```
  - Remove unused files like src/app/globals.css (or keep minimal Tailwind imports).

- Test Tailwind and Flowbite and environmental variables:
  - Add a Flowbite component (e.g., a button) to src/app/page.js to verify integration:
```jsx
import { Button } from 'flowbite-react';

export default function Home() {
  return (
    <div>
      <h1>Frontend</h1>
      <Button>Click me</Button>
      <h1>Environment Variables</h1>
      <p>API Base URL: {process.env.NEXT_PUBLIC_API_BASE_URL}</p>
      <p>Login Endpoint: {process.env.NEXT_PUBLIC_AUTH_LOGIN_ENDPOINT}</p>
    </div>
  );
}
```
Confirm the button renders with Tailwind styles.

## Step 2: Configure Environment Variables

- Create a .env.local file in the frontend root directory: This file will store environment variables for local development. Next.js uses the NEXT_PUBLIC_ prefix for variables exposed to the browser.

```bash
       >> echo > .env.local
```

- Update .env.local file



