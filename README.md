<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Social Media Platform" />
</p>

<div align="center">

[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=node.js&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB_(Mongoose)-47A248?style=flat&logo=mongodb&logoColor=white)](https://mongoosejs.com/)
[![EJS](https://img.shields.io/badge/Templates-EJS-B4CA65?style=flat)](https://ejs.co/)
[![Swagger](https://img.shields.io/badge/API_Docs-Swagger_UI-85EA2D?style=flat&logo=swagger&logoColor=black)](https://swagger.io/)

</div>

A full-stack **Instagram-like social media platform** built with **Node.js**, **Express**, **MongoDB**, and **EJS**, featuring post publishing with media uploads, follow/unfollow graphs, likes, comments, saved posts, and interactive **Swagger** API documentation.

---

## Key Features

- **User Accounts & Auth:** Registration, login/logout, session & JWT support with `bcryptjs`, `express-session`, and `cookie-parser`.
- **Media Posts:** Create, edit, and delete posts with image/video uploads handled by `multer`.
- **Social Graph & Feed:** Follow/unfollow users to customize the home feed.
- **Engagement:** Like posts, comment, and bookmark/save posts to user profiles.
- **Interactive API Docs:** Integrated `swagger-ui-express` documentation for exploring backend endpoints.
- **Validation:** Schema validation via `joi` and `yup`.

---

## Getting Started

```bash
git clone https://github.com/mahdijafariii/Social_media.git
cd Social_media
npm install
```

Create a `.env` file in the project root:

```env
PORT=4002
MONGO_URI=mongodb://localhost:27017/social_media
JWT_SECRET=your_jwt_secret
```

Start the server:

```bash
node src/server.js
```
