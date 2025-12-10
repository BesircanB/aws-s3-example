# aws-s3-example




s3-upload-project/
│
├── backend/
│   ├── src/
│   │   ├── index.ts        # Express server
│   │   ├── routes/
│   │   │   └── upload.ts   # S3 upload route
│   │   ├── services/
│   │   │   └── s3.service.ts   # S3 client + upload logic
│   │   ├── middlewares/
│   │   │   └── multer.ts    # file upload handler
│   ├── package.json
│   ├── tsconfig.json
│   └── .env
│
├── frontend/ (optional)
│   ├── index.html
│   └── upload.js
│
└── .github/
    └── workflows/
        └── deploy.yml   # CI/CD workflow for EC2



| Layer                | Technology                     |
| -------------------- | ------------------------------ |
| Backend              | Node.js, TypeScript, Express   |
| Deployment target    | EC2 Ubuntu                     |
| File upload handling | Multer                         |
| AWS integration      | AWS SDK v3                     |
| ENV management       | dotenv                         |
| Storage              | S3 bucket                      |
| Secrets              | GitHub Actions Secrets         |
| CI/CD                | GitHub Actions                 |
| Frontend             | Optional minimal HTML or React |
