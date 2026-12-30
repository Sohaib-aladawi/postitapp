<img width="100%" alt="Post IT" src="https://capsule-render.vercel.app/api?type=waving&color=0:3f2a1e,50:7a9a5a,100:d4a373&height=200&section=header&text=Post%20IT&fontSize=46&fontColor=ffffff&fontAlignY=35&desc=Share%20%C2%B7%20Connect&descSize=18&descAlignY=55&animation=fadeIn" />

<div align="center">

<img src="client/src/Images/Logo-big.png" width="220" alt="Post IT logo" />

<img alt="React" src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img alt="Redux Toolkit" src="https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white" />
<img alt="Express" src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" />
<img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
<img alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />

<p><i>A small social app where users sign up, log in and share posts. Built with the MERN stack.</i></p>

</div>

## ✨ Features

- 📝 **Share posts** and read everyone's posts on the home feed
- 🔐 **Register and log in** to your own account
- ✅ **Form validation** with React Hook Form and Yup
- 👤 **Profile page** for the signed-in user
- 🗂️ **State management** with Redux Toolkit (user and post slices)

## 🧱 Architecture

```mermaid
flowchart LR
    A[⚛️ React client<br/>Redux Toolkit] -- REST --> B[🟢 Express server]
    B -- Mongoose --> C[(🍃 MongoDB)]
```

| Server route | What it does |
| :-- | :-- |
| `POST /registerUser` | create an account |
| `POST /login` | log in |
| `POST /logout` | log out |
| `POST /savePost` | share a post |
| `GET /getPosts` | load the feed |

## 🛠️ Tech stack

<p align="center">
  <img alt="Tech stack" src="https://skillicons.dev/icons?i=react,redux,bootstrap,nodejs,express,mongodb" />
</p>

## 🚀 Getting started

**Server**

```bash
cd server
npm install
# add MONGODB_URI to a .env file
node index.js
```

**Client**

```bash
cd client
npm install
# add REACT_APP_API_URL to client/.env
npm start
```

## 👤 Author

<table>
  <tr>
    <td><img src="https://github.com/Sohaib-aladawi.png" width="80" alt="Sohaib Al-Adawi" /></td>
    <td>
      <b>Sohaib Al-Adawi</b><br />
      Full-stack web developer · Oman 🇴🇲<br />
      <a href="https://github.com/Sohaib-aladawi">GitHub</a> · <a href="https://linkedin.com/in/sohaib-aladawi">LinkedIn</a>
    </td>
  </tr>
</table>

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:d4a373,50:7a9a5a,100:3f2a1e&height=100&section=footer" />
