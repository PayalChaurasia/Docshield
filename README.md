# Docshield.

> Intelligent, privacy-focused document verification, security, and analysis platform.

Docshield is a modern web application designed to inspect, secure, and manage sensitive documents.
Built for speed and reliability, it provides intuitive workflows for validating file integrity, tamper detection, and structured document insights.

---

## ✨ Features

- Document Integrity & Tamper Check: Fast client-side and server-assisted verification of document authenticity.
- Privacy-First Architecture: Ensures sensitive document data remains secure throughout upload and inspection.
- Real-Time Analysis: Visual feedback, progress indicators, and actionable status reports.
- Modular Component Design: Built with accessible UI components powered by Radix UI and Tailwind CSS.
- Type-Safe & Fast: End-to-end TypeScript support with sub-second HMR via Vite.

---

## 🛠️ Tech Stack

- Framework: React 18 / Vite
- Language: TypeScript
- Styling: Tailwind CSS, shadcn/ui, Lucide Icons
- Testing: Vitest
- Package Manager / Runtime:** Bun & npm


---
## 🚀 Getting Started

Follow these steps to set up Docshield locally.

### Prerequisites

Make sure you have the following installed:

- Node.js (v18 or later)
- npm or Bun

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd Docshield
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL displayed in your terminal to access Docshield.

### Running Tests

Execute the following command to run the test suite:

```bash
npm run test
```

*Note: Available scripts may vary depending on the project's package.json configuration.*

## 📁 Project Structure

```text
Docshield/
├── public/              # Static assets and icons
├── src/                 # Application source code
│   ├── components/      # Reusable UI and layout components
│   ├── hooks/           # Custom React hooks
│   ├── lib/             # Utility functions and shared helpers
│   ├── pages/           # Application views and route screens
│   ├── App.tsx          # Root application component
│   └── main.tsx         # Application entry point
├── components.json      # shadcn/ui configuration
├── vite.config.ts       # Vite configuration
├── vitest.config.ts     # Vitest testing suite configuration
├── tsconfig.json        # TypeScript configuration
└── package.json         # Project metadata and dependencies
