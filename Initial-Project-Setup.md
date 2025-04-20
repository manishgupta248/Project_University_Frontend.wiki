# Install and Setup NextJS APP 'frontend'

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
```

- Verify the project structure:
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
