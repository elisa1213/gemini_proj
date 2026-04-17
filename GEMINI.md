# Workspace Project Context

This workspace serves as a multi-environment project containing a production-ready React Todo application and a collection of Python-based utility/learning scripts.

## Project Overview

- **Purpose:** Provide a functional task management interface via a web application, alongside Python scripts for data processing and basic automation.
- **Main Technologies:**
  - **Frontend:** React 19 (Web)
  - **Language:** TypeScript (for React), Python 3.x
  - **Tooling:** Create React App (CRA), npm
  - **State Management:** React Hooks (`useState`, `useEffect`) with `localStorage` persistence.
- **Architecture:**
  - `todo-app/`: A standalone React/TypeScript application managing task lifecycle and persistence.
  - `python/`: A directory for script-based logic, currently focused on string manipulation, formatting, and randomized utilities.

## Building and Running

### Todo Application (`todo-app/`)
- **Install Dependencies:** `npm install` (within the directory)
- **Run in Development:** `npm start`
- **Build for Production:** `npm run build`
- **Clean Artifacts:** `rm -rf build/`

### Python Utilities (`python/`)
- **Run Scripts:** `python3 python/<filename>.py`
  - Example: `python3 python/test001.py`

## Testing and Quality

- **Unit Testing (React):** `npm test` (Runs Vitest/Jest via `react-scripts`).
- **Type Checking:** `npm run typecheck` (Inferring usage of `tsc`).
- **Quality Standards:**
  - Functional React components are preferred over class components.
  - Local state persistence should be handled via `localStorage` hooks.

## Development Conventions

- **Commit Messages:** Recommended to follow the [Conventional Commits](https://www.conventionalcommits.org/) standard.
- **TypeScript:** Rigorous use of interfaces for data models (e.g., the `Todo` interface in `App.tsx`).
- **Python Styling:** Scripts use clear variable naming and documentation via comments, adhering to PEP 8 where applicable.
- **License Headers:** For any new production source code, ensure appropriate headers are included if mandated by project growth.

## Documentation

- Major architectural changes should be reflected in this `GEMINI.md`.
- New feature implementation in the `todo-app` should include updates to component-level documentation.
