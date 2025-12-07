# React Node.js AWS Deployment

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge&logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white)
![Webpack](https://img.shields.io/badge/Webpack-8DD6F9?style=for-the-badge&logo=webpack&logoColor=black)

</div>

## 📋 About

Full-stack application demonstrating React frontend with Node.js backend deployment on AWS. The project uses multi-stage Docker build to create optimized production images and showcases modern CI/CD practices for containerized applications.

## 🎯 Key Features

- ⚛️ **React 18** frontend with modern hooks
- 🚀 **Express.js** REST API backend
- 🐳 **Multi-stage Docker build** for optimal image size
- 📦 **Production-ready** bundling and optimization
- ☁️ **AWS deployment** ready
- 🎨 **Bootstrap 5** for responsive UI
- 🔄 **Hot reload** in development mode

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│            Multi-Stage Docker Build             │
├─────────────────────────────────────────────────┤
│                                                 │
│  Stage 1: UI Build (node:20)                   │
│  ├── Install React dependencies                │
│  ├── Build optimized production bundle         │
│  └── Output: /my-app/build                     │
│                                                 │
│  Stage 2: Server Build (node:20-slim)          │
│  ├── Install Express dependencies              │
│  ├── Copy built React app from Stage 1         │
│  └── Serve static files + API                  │
│                                                 │
└─────────────────────────────────────────────────┘
                        ↓
              Single Container (Port 3080)
              ├── React App (Static)
              └── Express API (/api/*)
```

## 🛠️ Technology Stack

### Frontend
- **React 18.3** - UI library with hooks
- **React Bootstrap 2.10** - UI component library
- **Bootstrap 5.3** - CSS framework
- **React Scripts 5.0** - Build tooling

### Backend
- **Node.js 20** - Runtime environment
- **Express 4.21** - Web framework
- **http-proxy-middleware 3.0** - API proxy

### DevOps
- **Docker** - Multi-stage containerization
- **Webpack 5** - Module bundler
- **Gulp 5** - Task automation
- **AWS** - Cloud hosting platform

## 📂 Project Structure

```
.
├── my-app/                     # React frontend
│   ├── src/                    # React source code
│   ├── public/                 # Static assets
│   ├── package.json           # Frontend dependencies
│   └── README.md              # React app docs
│
├── api/                        # Node.js backend
│   ├── server.js              # Express server
│   ├── package.json           # Backend dependencies
│   ├── gulpfile.js            # Gulp tasks
│   └── webpack.config.js      # Webpack configuration
│
├── Dockerfile                  # Multi-stage build
└── .dockerignore              # Docker ignore patterns
```

## 🚀 Quick Start

### Prerequisites

- Node.js 20+
- npm or yarn
- Docker (for containerized deployment)

### Local Development

#### Run Frontend Only
```bash
cd my-app
npm install
npm start
```
Frontend will run on `http://localhost:3000`

#### Run Backend Only
```bash
cd api
npm install
npm run dev
```
Backend will run on `http://localhost:3080`

#### Run Full Stack (Development)
```bash
# Terminal 1 - Backend
cd api
npm install
npm run dev

# Terminal 2 - Frontend
cd my-app
npm install
npm start
```

### Docker Deployment

#### Build Docker Image
```bash
docker build -t react-nodejs-app .
```

#### Run Container
```bash
docker run -p 3080:3080 react-nodejs-app
```

Application will be available at `http://localhost:3080`

## 🐳 Multi-Stage Docker Build

### Stage 1: UI Build
```dockerfile
FROM node:20 AS ui-build
- Install React dependencies with optimized settings
- Build production-ready React bundle
- Generate optimized static files
```

### Stage 2: Server Build
```dockerfile
FROM node:20-slim AS server-build
- Install only production dependencies (--omit=dev)
- Copy built React app from Stage 1
- Serve static files via Express
```

**Benefits:**
- 📉 Smaller final image size (uses slim variant)
- ⚡ Faster builds with layer caching
- 🔒 No dev dependencies in production
- 🎯 Single container for frontend + backend

## 🔌 API Endpoints

### GET `/api/users`
Returns list of all users
```json
[
  { "name": "John Doe" },
  { "name": "Jane Smith" }
]
```

### POST `/api/user`
Add a new user
```json
{
  "user": { "name": "John Doe" }
}
```

### GET `/`
Serves React application

## ☁️ AWS Deployment

### EC2 Deployment
```bash
# Build and push to Docker Hub
docker build -t your-username/react-nodejs-app .
docker push your-username/react-nodejs-app

# On EC2 instance
docker pull your-username/react-nodejs-app
docker run -d -p 80:3080 your-username/react-nodejs-app
```

### ECS/Fargate Deployment
1. Push image to Amazon ECR
2. Create ECS task definition
3. Configure service with load balancer
4. Map port 3080 to ALB target group

### Security Group Configuration
- **Inbound Rules:**
  - Port 80 (HTTP) - For web access
  - Port 443 (HTTPS) - For secure access
  - Port 3080 - If direct container access needed

## 🔧 Configuration

### Frontend Proxy
React development server proxies API requests to backend:
```json
"proxy": "http://localhost:3080"
```

### Express Static Files
Backend serves React build files:
```javascript
app.use(express.static(path.join(__dirname, '../my-app/build')));
```

## 📦 Build Scripts

### Frontend
```bash
npm run build     # Production build
npm test         # Run tests
npm start        # Development server
```

### Backend
```bash
npm start        # Run bundled server
npm run build    # Webpack bundle
npm run dev      # Development with nodemon
```

## 🔍 Docker Build Optimizations

- ✅ Multi-stage build reduces image size
- ✅ Layer caching for faster rebuilds
- ✅ `.dockerignore` excludes unnecessary files
- ✅ Increased fetch timeout for reliability
- ✅ Production-only dependencies in final stage

## 🛡️ Best Practices

- **Separation of Concerns:** Frontend and backend in separate directories
- **Environment Variables:** Use for configuration (ports, URLs)
- **Error Handling:** Implement proper error handling in production
- **Logging:** Add structured logging for debugging
- **Health Checks:** Implement `/health` endpoint for monitoring
- **CORS:** Configure properly for production domains

## 📊 Performance

- React production build with minification
- Code splitting for optimal loading
- Express static file serving with caching
- Lightweight Node.js slim base image
- Single-page application for fast navigation

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is created for educational purposes.

## 👨‍💻 Author

**Danila Nagornyi**

- GitHub: [@DanilaNagornyi](https://github.com/DanilaNagornyi)

---

<div align="center">

⭐ Star this repo if you find it useful!

</div>
