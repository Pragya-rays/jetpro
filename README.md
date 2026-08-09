# JetPro Media 🚀

> A modern social media management platform designed to help businesses and creators manage, organize, and grow their social media presence.

## 📌 About

**JetPro Media** is a social media management platform that brings essential social media management tools into one place. It provides a clean, responsive interface for managing content and handling social media-related workflows.

The platform is built with a lightweight frontend and a secure Node.js/Express backend, making it simple, fast, and easy to deploy.

## ✨ Features

* 📱 Social media management interface
* 📝 Content planning and management
* 📅 Post scheduling and planning
* 📊 Performance and analytics interface
* 📈 Social media growth tracking
* 🎯 Content organization
* 📬 Contact/enquiry form with email notifications
* 🛡️ Security headers and rate limiting
* 🌓 Light/Dark theme with persistent preference
* 📱 Fully responsive design

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* Vanilla JavaScript
* CSS Custom Properties
* Google Fonts — Archivo, Inter, Space Mono
* No frontend framework or bundler

### Backend

* Node.js 24.x
* Express 4
* Helmet
* express-rate-limit
* Nodemailer
* dotenv

### Architecture

* Single-page static frontend
* Express REST API
* `POST /api/contact` — contact/enquiry submission
* `GET /api/health` — API health check
* Honeypot spam protection using `company_url`
* SMTP-based email delivery
* Development JSON transport when SMTP is not configured

### Deployment

* Vercel
* Serverless Node.js function
* Static assets served from `public/`
* `vercel.json` deployment configuration

## 📂 Project Structure

```text
jetpro/
├── public/
│   └── index.html
├── api/
│   └── index.js
├── server.js
├── vercel.json
├── package.json
├── .env
├── .gitignore
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Make sure you have **Node.js 24.x** or a compatible version installed.

### 1. Clone the repository

```bash
git clone https://github.com/Pragya-rays/jetpro.git
cd jetpro
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm start
```

The application will be available at:

```text
http://localhost:3000
```

## 🔐 Security

JetPro Media includes several security measures:

* Helmet security headers
* Content Security Policy
* Rate limiting on the contact endpoint
* Honeypot spam protection
* Environment-based configuration
* No sensitive credentials stored in source code

> Never commit API keys, SMTP credentials, passwords, or other secrets to the repository.

## 🌐 API Endpoints

| Method | Endpoint       | Description                    |
| ------ | -------------- | ------------------------------ |
| `GET`  | `/api/health`  | Checks API/server health       |
| `POST` | `/api/contact` | Submits a contact/enquiry form |

## 📸 Screenshots

<img width="923" height="440" alt="{F86B66B1-9C68-401F-A344-85687F7CA69E}" src="https://github.com/user-attachments/assets/3a067d9c-6777-43ca-ad12-14a2ac4c9fa5" />


Example:

```markdown
<img width="928" height="431" alt="image" src="https://github.com/user-attachments/assets/173f5999-1b1d-49d2-bb33-9a3884b3e02e" />

```

## 🚀 Future Improvements

* Instagram API integration
* LinkedIn integration
* X (Twitter) integration
* Facebook integration
* AI-powered content generation
* Automated post scheduling
* Advanced analytics
* Hashtag recommendations
* Team collaboration
* Social media campaign management

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature/your-feature
```

3. Make your changes
4. Commit your changes

```bash
git commit -m "Add your feature"
```

5. Push your branch

```bash
git push origin feature/your-feature
```

6. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you find **JetPro Media** useful, consider giving the repository a star!
