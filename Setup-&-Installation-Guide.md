# Getting Started Guide

## 📋 Prerequisites

### Required Software
- **Python**: 3.10 or higher
- **Node.js**: 18.0 or higher
- **npm**: 8.0 or higher
- **Git**: Latest version

### Optional but Recommended
- **VS Code**: With Python and JavaScript extensions
- **Postman**: For API testing
- **DBeaver**: For database management

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/SKIv1ain/KU-Hangout.git
cd KU-Hangout
```

### 2. Backend Setup

#### Create Virtual Environment
```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

#### Install Dependencies
```bash
pip install -r requirements.txt
```

#### Environment Configuration
Create `.env` file in `backend/` directory:
```env
SECRET_KEY=your-secret-key-here
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:5174
```

#### Database Setup
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

#### Start Development Server
```bash
python manage.py runserver
```
Backend will be available at: `http://localhost:8000`

### 3. Frontend Setup

#### Install Dependencies
```bash
cd frontend
npm install
```

#### Environment Configuration
Create `.env` file in `frontend/` directory:
```env
VITE_API_BASE=http://localhost:8000/api
```

#### Start Development Server
```bash
npm run dev
```
Frontend will be available at: `http://localhost:5173`

## 🔧 Development Tools Setup

### VS Code Extensions
- Python
- JavaScript (ES6) code snippets
- React snippets
- Django
- GitLens
- Prettier
- ESLint

### Recommended Settings
```json
{
  "python.defaultInterpreterPath": "./backend/venv/bin/python",
  "python.linting.enabled": true,
  "python.linting.pylintEnabled": true,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

## �� Testing Setup

### Backend Testing
```bash
cd backend
python manage.py test
```

### Frontend Testing
```bash
cd frontend
npm test
```

## 🐛 Troubleshooting

### Common Issues

#### Backend Issues
1. **Port 8000 already in use**
   ```bash
   python manage.py runserver 8001
   ```

2. **Database migration errors**
   ```bash
   python manage.py migrate --fake-initial
   ```

3. **CORS errors**
   - Check `CORS_ALLOWED_ORIGINS` in settings.py
   - Ensure frontend URL is included

#### Frontend Issues
1. **Port 5173 already in use**
   - Vite will automatically use next available port

2. **API connection errors**
   - Check `VITE_API_BASE` in .env
   - Ensure backend is running

3. **Module not found errors**
   ```bash
   npm install
   rm -rf node_modules package-lock.json
   npm install
   ```