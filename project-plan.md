# Project Plan: Etsy Automation

## 1. Project Setup (Node.js & Environment)

- [x] Create the project folder.
- [x] Run `npm init -y` to initialize the project and create `package.json`.
- [x] Install necessary packages: `npm install axios dotenv nodemailer python-shell`.
- [x] Create `.env` file and populate with API keys and email credentials.
- [x] Set up a basic file structure (`index.js`, `python_scripts/`, etc.).

## 2. API Access & Authentication

- [ ] Apply for and receive Etsy API personal access key.
- [ ] Generate Figma API personal access token.
- [ ] Implement Etsy OAuth 2.0 flow to get access and refresh tokens.

## 3. Figma & Python Scripting

- [ ] Create the Figma design template with clear text layer names.
- [ ] Write the `figma_generator.py` script to:
  - [ ] Take personalization text as a command-line argument.
  - [ ] Use the Figma API to replace template text.
  - [ ] Export the file as a PDF.

## 4. Node.js Logic

- [ ] Write the Etsy listener script in `index.js`:
  - [ ] Poll the Etsy API for new orders.
  - [ ] Extract key order details (ID, name, personalization text).
  - [ ] Handle Etsy API rate limits and errors gracefully.
- [ ] Add the logic to call the Python script from Node.js, passing the personalization data.

## 5. File Storage & Email Notification

- [ ] Set up cloud storage (e.g., Google Drive) and get API credentials.
- [ ] Add script to upload the generated PDF to cloud storage.
- [ ] Write email notification function using `nodemailer`:
  - [ ] Include order details and a link to the PDF.
  - [ ] Handle email delivery and errors.

## 6. Testing & Deployment

- [ ] Perform end-to-end testing with a dummy order.
- [ ] Set up a scheduler (e.g., cron job or serverless function) to run the Node.js script periodically.
- [ ] Document the review process for yourself (what to check, where to find links).

## 7. Handling Revisions (Future Improvement)

- [ ] Set up a simple Google Sheet or command-line interface for re-running orders with corrected text.
