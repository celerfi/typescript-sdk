# Development Guide

## Setup

1. Install dependencies: `npm install`
2. Start development mode: `npm run dev`
3. Build for production: `npm run build`

## Architecture Overview

- `src/core/`: Core client and HTTP handling
- `src/services/`: Feature-specific modules
- `src/types/`: TypeScript type definitions
- `src/errors/`: Custom error classes
- `src/utils/`: Helper utilities

## Adding a New Service Module

1. Create new file in `src/services/`
2. Define service class that receives HTTP client
3. Add types in `src/types/`
4. Export from `src/index.ts`
