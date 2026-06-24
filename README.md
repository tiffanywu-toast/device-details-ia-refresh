# Device Hub Prototypes

A central repository for Device Hub prototypes used for concept exploration and user testing.

## Repository Structure

Each prototype lives in its own folder with dedicated documentation:

### `/device-details-new-ia/`
New information architecture prototype for Device Details page.
- Contains design mockups and assets
- See folder for detailed specifications

### `/device-management-visual/`
Interactive visualization of Device Management product strategy and feature evolution.
- See [`device-management-visual/SETUP.md`](device-management-visual/SETUP.md) for setup instructions
- Open `index.html` in a browser or run a local server

## Adding New Prototypes

When creating a new prototype:

1. Create a new folder with a descriptive name (e.g., `/feature-name-prototype/`)
2. Include a README or documentation file within the folder
3. Update this main README with a brief description and link
4. Keep prototype-specific files self-contained within their folder

## Local Development

For HTML prototypes, you can open files directly in a browser or use a local server:

```bash
# Using Python
python3 -m http.server 8000

# Using Node.js
npx serve

# Using PHP
php -S localhost:8000
```

Then navigate to the appropriate prototype folder (e.g., `http://localhost:8000/device-management-visual/`)

## Purpose

This repository serves as a workspace for:
- Rapid prototyping and experimentation
- User testing and feedback sessions
- Concept validation before full implementation
- Design iteration and exploration
