# JalSanchay - Rooftop Rainwater Harvesting (RTRWH) Assessment Platform


## 🌊 Overview

**JalSanchay** is an intelligent web-based platform designed to assess the feasibility of Rooftop Rainwater Harvesting (RTRWH) systems and provide AI-powered recommendations for optimal implementation. The platform integrates geospatial analysis, groundwater data, soil characteristics, and rainfall patterns to deliver comprehensive rainwater harvesting solutions.

Built as part of **Smart India Hackathon (SIH) - BYTE_X Challenge**, this application supports water conservation efforts across India by making advanced rainwater harvesting assessments accessible to farmers, urban communities, and organizations.

## ✨ Key Features

### 🎯 Core Assessment Features
- **Feasibility Analysis**: Comprehensive evaluation of rainwater harvesting viability based on location-specific data
- **Structure Recommendations**: AI-generated design recommendations for recharge pits, trenches, and shafts
- **Cost Estimation**: Detailed cost analysis with ROI calculations and payback periods
- **Groundwater Assessment**: Integration with government groundwater data systems
- **Rainfall Analysis**: Historical rainfall patterns and seasonal distribution analysis
- **Soil Characteristics**: Geospatial soil data analysis for optimal infiltration planning

### 🤖 AI-Powered Intelligence
- **Claude AI Integration**: Anthropic's Claude AI generates personalized recommendations
- **Structured Analysis**: Sections include Executive Summary, Benefits, Cost Analysis, and Implementation Plans
- **Natural Language Explanations**: Human-friendly explanations of technical findings
- **Risk Mitigation**: Identifies potential challenges and provides solutions

### 🔐 Security & Authentication
- **JWT-based Authentication**: Secure token-based user sessions
- **Password Hashing**: bcrypt-powered password security
- **PostgreSQL Integration**: Robust database with user management
- **Protected Routes**: Secured API endpoints with token validation

### 🌍 Multilingual Support
- **Multiple Languages**: Support for English and Hindi
- **i18n Integration**: Using `next-intl` for internationalization
- **Localized Content**: Tailored experience for different regions

### 📱 User Experience
- **Interactive Dashboard**: Data visualization with charts and maps
- **Real-time Calculations**: Live updates as users modify inputs
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Dark Mode Support**: Eye-friendly interface with dark theme option
- **Print Reports**: Generate and print comprehensive assessment reports

### 🎤 Voice Integration
- **Voice Input Support**: Speech-to-text capability for accessibility
- **Multilingual Voice**: Support for English and Hindi voice commands
- **Accessibility**: Enhanced usability for users with different needs

## 🏗️ Architecture

### Technology Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Next.js 15, React 19, TypeScript, TailwindCSS, Leaflet |
| **Backend** | FastAPI, Python, SQLAlchemy, PostgreSQL |
| **AI/ML** | Anthropic Claude API, LangChain, Sentence Transformers, FAISS |
| **GIS** | GeoPandas, Rasterio, Leaflet Maps |
| **Authentication** | JWT, bcrypt, python-jose |
| **Voice** | Vosk, PyAudio |

### Project Structure

```
SIH-BYTE_X/
├── Frontend/                     # Next.js React Application
│   └── byte_x/
│       ├── src/
│       │   ├── app/             # Next.js 15 app directory
│       │   │   ├── login/       # Authentication pages
│       │   │   ├── signup/
│       │   │   ├── assessment/  # Main assessment form
│       │   │   ├── report/      # Results and AI recommendations
│       │   │   └── ...
│       │   ├── components/      # Reusable React components
│       │   ├── lib/             # Utility functions
│       │   ├── contexts/        # React contexts
│       │   ├── utils/           # Helper utilities
│       │   └── types/           # TypeScript types
│       ├── public/              # Static assets
│       └── package.json
│
├── Backend/                      # FastAPI Python Application
│   ├── app/
│   │   ├── main.py             # FastAPI entry point
│   │   ├── models.py           # Database models
│   │   ├── schemas.py          # Pydantic schemas
│   │   ├── auth.py             # Authentication logic
│   │   ├── database.py         # Database configuration
│   │   ├── routers/            # API route handlers
│   │   │   ├── auth_api.py
│   │   │   ├── assessment_api.py
│   │   │   ├── chatbot_api.py
│   │   │   ├── groundwater_api.py
│   │   │   └── rainfall_api.py
│   │   ├── anthropic_service.py    # AI recommendations
│   │   ├── aquifer_service.py      # Groundwater analysis
│   │   ├── soil_service.py         # Soil data handling
│   │   ├── chatbot_service.py      # Conversational AI
│   │   ├── voice_service.py        # Voice processing
│   │   └── aquifers/               # Geospatial data
│   ├── requirements.txt
│   └── README.md
│
├── AUTHENTICATION_README.md      # Detailed auth documentation
└── README.md                     # This file
```

## 🚀 Quick Start

### Prerequisites
- Python 3.9+
- Node.js 18+
- PostgreSQL 12+
- Anthropic API key
- Git

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/SIH-BYTE_X.git
   cd SIH-BYTE_X/Backend
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: env\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your database and API credentials
   ```
   Required variables:
   ```
   DATABASE_URL=postgresql://user:password@localhost/jalsanchay
   ANTHROPIC_API_KEY=your-anthropic-api-key
   JWT_SECRET_KEY=your-jwt-secret-key
   ```

5. **Initialize the database**
   ```bash
   python setup_vectordb.py
   ```

6. **Run the development server**
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```
   Backend available at: `http://localhost:8000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd Frontend/byte_x
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your API endpoints
   ```
   Example:
   ```
   NEXT_PUBLIC_API_URL=http://localhost:8000
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```
   Frontend available at: `http://localhost:3000`

## 📚 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/signup` | Register new user |
| `POST` | `/auth/login` | User login |
| `GET` | `/auth/me` | Get current user (requires token) |
| `GET` | `/auth/health` | Health check |

### Assessment Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/assessment/` | Complete rainwater harvesting assessment |
| `GET` | `/assessment/{id}` | Retrieve assessment results |

### Data Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/groundwater/depth/{location}` | Get groundwater depth data |
| `GET` | `/rainfall/{location}` | Get rainfall patterns |
| `GET` | `/soil/{location}` | Get soil characteristics |

### Chatbot Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/chatbot/chat` | Send message to AI chatbot |
| `POST` | `/chatbot/voice` | Process voice input |

For detailed API documentation, see [Backend README](Backend/README.md)

## 🔐 Authentication

The platform uses JWT (JSON Web Tokens) for secure authentication:

1. **User Registration**: Create account with email and password
2. **Login**: Obtain JWT token upon successful authentication
3. **Token Management**: Token stored securely in frontend
4. **Protected Routes**: API requests include token in Authorization header

See [AUTHENTICATION_README.md](AUTHENTICATION_README.md) for detailed setup instructions.

## 🤖 AI Integration

### Anthropic Claude API
The platform leverages Anthropic's Claude AI for intelligent recommendations:

- **Comprehensive Analysis**: Processes soil, rainfall, groundwater, and technical data
- **Personalized Recommendations**: Generates tailored implementation strategies
- **Cost-Benefit Analysis**: Provides financial insights and ROI calculations
- **Government Incentives**: Identifies applicable subsidies and tax benefits

### LangChain Integration
- Vector storage for efficient data retrieval (FAISS)
- Document processing and semantic search
- Conversation memory for context-aware responses

## 📊 Data Sources

- **Geospatial Data**: Aquifer and soil data from GeoJSON files
- **Groundwater Index**: FAISS-indexed groundwater level data
- **Rainfall Station Data**: Historical rainfall patterns from weather stations
- **Government Resources**: Integration with official water management systems

## 🛠️ Development

### Technology Highlights

**Frontend**
- Modern React with TypeScript
- Server Components with Next.js 15 App Router
- TailwindCSS for responsive styling
- Leaflet maps integration
- Real-time data visualization with Recharts

**Backend**
- FastAPI for high-performance async APIs
- SQLAlchemy ORM for database management
- Pydantic for data validation
- CORS enabled for secure frontend communication

### Code Style & Standards
- TypeScript for type safety
- Python type hints
- ESLint for code quality
- Following component-based architecture

### Testing
Test files available for key components:
```bash
# Run backend tests
python -m pytest Backend/

# Run frontend tests
npm test
```

## 📋 Features in Development

- [ ] Export reports as PDF with GIS visualizations
- [ ] Mobile app with offline support
- [ ] Advanced time-series rainfall analysis
- [ ] Integration with IoT sensors for real-time monitoring
- [ ] Community forum for users to share experiences
- [ ] Android and iOS native application

### Development Workflow
1. Follow existing code style and patterns
2. Write descriptive commit messages
3. Add tests for new features
4. Update documentation as needed
5. Test both frontend and backend before submitting PR

## 📝 Documentation

- [Backend README](Backend/README.md) - Backend setup and API details
- [Frontend README](Frontend/byte_x/README.md) - Frontend setup and components
- [Authentication Documentation](AUTHENTICATION_README.md) - Auth system details
- [AI Integration Guide](Frontend/AI_INTEGRATION.md) - AI recommendations setup
- [Voice Setup Documentation](Backend/VOICE_SETUP_README.md) - Voice features



