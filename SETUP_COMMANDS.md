# Complete Setup Commands for Turborepo Login System

Follow these commands step by step to set up the entire project:

## 1. Initial Project Setup

\`\`\`bash
# Create project directory
npx create-turbo@latest turborepo-login-system
cd turborepo-login-system

# Initialize the root package.json (copy the provided package.json content)
# Create turbo.json (copy the provided turbo.json content)
# Create .gitignore (copy the provided .gitignore content)
\`\`\`


## 4. Setup apps/webs
npx create-next-app@latest apps/web --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"

# From turborepo root
cd apps/web

Thought for 4sThat's the **correct approach** for Turborepo. Let me give you the proper steps - we install shadcn in the web app first, then copy components to the shared package.

## Fresh Setup Steps (Correct Way)

### Step 1: Setup Web App with shadcn/ui First

```shellscript
# From turborepo root
cd apps/web

# Initialize shadcn in web app
npx shadcn@latest init
```

### Step 2: Add Components to Web App

```shellscript
# Still in apps/web
npx shadcn@latest add button
npx shadcn@latest add input
npx shadcn@latest add label
npx shadcn@latest add card
```

### Step 3: Create UI Package Structure (No node_modules!)

```shellscript
# From turborepo root
mkdir -p packages/ui/src/components
mkdir -p packages/ui/src/lib
```

### Step 4: Create Simple Package.json for UI Package

```shellscript
cd packages/ui
```

Create `packages/ui/package.json`:

```json
{
  "name": "@repo/ui",
  "version": "0.0.0",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": {
    ".": "./src/index.ts",
    "./globals.css": "./src/globals.css"
  },
  "peerDependencies": {
    "react": "^18.2.0",
    "@radix-ui/react-label": "^2.0.2",
    "@radix-ui/react-slot": "^1.0.2",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0",
    "lucide-react": "^0.344.0",
    "tailwind-merge": "^2.2.1"
  },
  "devDependencies": {
    "@types/react": "^18.2.61",
    "typescript": "^5.3.3"
  }
}
```

### Step 5: Copy Components from Web App to Package

```shellscript
# Copy shadcn components from web app to package
cp -r ../../apps/web/components/ui/* ./src/components/
cp ../../apps/web/lib/utils.ts ./src/lib/
cp ../../apps/web/app/globals.css ./src/
```

### Step 6: Create Package Index File

Create `packages/ui/src/index.ts`:

```typescript
// Export all components
export * from "./components/button"
export * from "./components/input" 
export * from "./components/label"
export * from "./components/card"

// Export utils
export * from "./lib/utils"
```

### Step 7: Update Web App to Use Package

```shellscript
cd ../../apps/web
```

Update `apps/web/package.json` to add the UI package:

```json
{
  "dependencies": {
    "@repo/ui": "workspace:*",
    "next": "14.1.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "@radix-ui/react-label": "^2.0.2",
    "@radix-ui/react-slot": "^1.0.2",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0",
    "lucide-react": "^0.344.0",
    "tailwind-merge": "^2.2.1"
  }
}
```

### Step 8: Install Dependencies from Root

```shellscript
# From turborepo root
cd ../..
npm install
```

### Step 9: Update Web App Imports

In `apps/web/app/layout.tsx`:

```typescript
import "@repo/ui/globals.css" // Import from package now
```

In your pages, change imports from:

```typescript
// OLD - from local components
import { Button } from "@/components/ui/button"
```

To:

```typescript
// NEW - from shared package
import { Button } from "@repo/ui"
```

### Step 10: Clean Up Web App (Optional)

```shellscript
cd apps/web
# Remove local components since we're using the package now
rm -rf components/ui
rm lib/utils.ts
```

### Step 11: Configure Tailwind in Web App

Update `apps/web/tailwind.config.js`:

```javascript
module.exports = {
  content: [
    "./app/**/*.{js,ts,jsx,tsx}",
    "../../packages/ui/src/**/*.{js,ts,jsx,tsx}" // Include package components
  ],
  theme: {
    extend: {},
  },
  plugins: [require("tailwindcss-animate")],
}
```

### Step 12: Test Everything

```shellscript
# From turborepo root
npm run dev
```

## Key Points:

- ✅ **No node_modules in packages/ui** - it only has source code
- ✅ **Dependencies are peerDependencies** - the web app provides them
- ✅ **Copy components from web app** - don't install shadcn twice
- ✅ **Web app imSports from package** - `import { Button } from "@repo/ui"`


This way, your package is just source code that gets bundled with your apps, and you avoid duplicate installations!

✅ **Turborepo monorepo setup**
✅ **Shared UI package with shadcn/ui components**
✅ **Modern login form component**
✅ **Next.js web application**
✅ **TypeScript configuration**
✅ **ESLint configuration**
✅ **Tailwind CSS styling**
✅ **Responsive design**
✅ **Loading states and error handling**

The login form component is fully reusable and can be imported into any application within the monorepo!
\`\`\`
