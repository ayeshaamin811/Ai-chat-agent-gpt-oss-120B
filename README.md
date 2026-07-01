# AI Chat Agent using GPT-OSS-120B

A modern, full-stack AI chat application powered by Django and Groq API. This application provides an intelligent chat interface with user authentication, conversation management, and integration capabilities for WhatsApp and E-commerce platforms.

![Django](https://img.shields.io/badge/Django-5.2.11-green.svg)
![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Groq API](https://img.shields.io/badge/Groq-API-orange.svg)

## 🚀 Features

- **AI-Powered Chat**: Intelligent responses using GPT-OSS-120B model via Groq API
- **User Authentication**: 
  - Email/Password signup and login
  - Google OAuth integration
- **Conversation Management**: 
  - Create, rename, and delete conversations
  - Persistent chat history
- **Daily Usage Limits**: 100 free messages per day per user
- **Integration Support**:
  - WhatsApp Business API integration
  - E-commerce platform integration (Shopify, WooCommerce, Magento)
- **Modern UI**: Clean, responsive chat interface
- **RESTful API**: Well-structured API endpoints for all operations

## 📋 Prerequisites

- Python 3.10 or higher
- pip (Python package manager)
- Groq API Key ([Get one here](https://console.groq.com/))
- Google OAuth credentials (optional, for social login)

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/zain1873/AI-Chat-Agent-using-GPT-OSS-120B.git
cd AI-Chat-Agent-using-GPT-OSS-120B
```

### 2. Create Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/macOS
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory:

```env
# Django Settings
SECRET_KEY=your-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Groq API
GROQ_API_KEY=your-groq-api-key-here
FREE_TIER_DAILY_LIMIT=100

# Google OAuth (Optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

### 5. Run Database Migrations

```bash
python manage.py migrate
```

### 6. Create Superuser (Optional)

```bash
python manage.py createsuperuser
```

### 7. Run the Development Server

```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000`

## 📁 Project Structure

```
AI-Chat-Agent-using-GPT-OSS-120B/
├── ai_chat_project/
│   ├── __init__.py
│   ├── settings.py          # Django settings configuration
│   ├── urls.py              # Main URL routing
│   ├── wsgi.py
│   ├── asgi.py
│   ├── static/
│   │   ├── css/
│   │   │   └── style.css    # Main stylesheet
│   │   └── js/
│   │       └── app.js       # Frontend JavaScript
│   └── templates/
│       ├── base.html        # Base template
│       ├── index.html       # Landing page
│       ├── login.html       # Login page
│       ├── signup.html      # Registration page
│       ├── dashboard.html   # Main chat interface
│       └── settings.html    # User settings page
├── core/
│   ├── __init__.py
│   ├── models.py            # Database models
│   ├── views.py             # View controllers
│   ├── urls.py              # App URL routes
│   ├── forms.py             # Django forms
│   ├── adapters.py          # Social auth adapters
│   ├── admin.py             # Admin panel config
│   └── migrations/
├── manage.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 🔌 API Endpoints

### Authentication
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/signup/` | GET, POST | User registration |
| `/login/` | GET, POST | User login |
| `/logout/` | GET | User logout |

### Chat API
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/chat/` | POST | Send message to AI and get response |
| `/api/usage/` | GET | Get current user's daily message usage |

### Conversations API
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/conversations/` | GET | Get all user conversations |
| `/api/conversations/create/` | POST | Create new conversation |
| `/api/conversations/<id>/` | GET | Get specific conversation |
| `/api/conversations/<id>/update/` | POST | Update conversation |
| `/api/conversations/<id>/add-message/` | POST | Add message to conversation |
| `/api/conversations/<id>/delete/` | POST | Delete conversation |

### Settings API
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/dashboard/settings/` | GET, POST | User settings page |
| `/api/settings/` | GET | Get user settings (JSON) |

## 🗄️ Database Models

### Conversation
- Stores user chat conversations
- Fields: `id`, `title`, `user`, `messages` (JSON), `created_at`, `updated_at`

### DailyUsage
- Tracks daily message usage per user
- Fields: `user`, `date`, `message_count`
- Limits: 100 free messages per day

### UserSettings
- Stores user integration settings
- WhatsApp: `phone_number_id`, `access_token`, `enabled`
- E-commerce: `platform`, `store_url`, `api_key`, `api_secret`, `enabled`

## 🔧 Configuration

### Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Navigate to "APIs & Services" > "Credentials"
4. Create OAuth 2.0 Client ID
5. Add authorized redirect URIs:
   - `http://127.0.0.1:8000/accounts/google/login/callback/`
6. Add credentials to your `.env` file

### Groq API Setup

1. Visit [Groq Console](https://console.groq.com/)
2. Create an account or sign in
3. Generate an API key
4. Add the key to your `.env` file

## 🎨 Customization

### Changing the AI Model

In `core/views.py`, modify the model parameter:

```python
chat_completion = client.chat.completions.create(
    messages=groq_messages,
    model="openai/gpt-oss-120b",
    temperature=0.7,
    max_tokens=2048,
)
```

### Adjusting Daily Limits

In your `.env` file:
```env
FREE_TIER_DAILY_LIMIT=100
```

Or modify in `ai_chat_project/settings.py`:
```python
FREE_TIER_DAILY_LIMIT = int(os.getenv('FREE_TIER_DAILY_LIMIT', 100))
```

## 📦 Dependencies

Key dependencies include:

- **Django 5.2.11** - Web framework
- **django-allauth 65.14.3** - Authentication system
- **groq 0.20.0** - Groq API client
- **python-dotenv 1.2.1** - Environment variable management

See `requirements.txt` for the complete list.

## 🚀 Deployment

### Production Checklist

1. Set `DEBUG=False` in `.env`
2. Use a strong, unique `SECRET_KEY`
3. Configure `ALLOWED_HOSTS` properly
4. Use a production database (PostgreSQL recommended)
5. Set up proper SSL/HTTPS
6. Configure static file serving
7. Review Django's deployment checklist

### Example Production Settings

```env
DEBUG=False
SECRET_KEY=your-very-secure-production-secret-key
ALLOWED_HOSTS=yourdomain.com,www.yourdomain.com
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Zain**
- GitHub: [@zain1873](https://github.com/zain1873)

## 🙏 Acknowledgments

- [Groq](https://groq.com/) for the fast AI inference API
- [Django](https://www.djangoproject.com/) for the web framework
- [django-allauth](https://django-allauth.readthedocs.io/) for authentication

---