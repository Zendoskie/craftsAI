# L&A Creative Crafts - AI Chatbot

A Django-based chatbot application for L&A Creative Crafts, an artisan studio specializing in handmade crafts and accessories.

## Features

- Beautiful craft-themed UI with warm, artisan-inspired design
- AI-powered chatbot focused on handmade crafts and artisan techniques
- Responsive design for desktop and mobile devices
- Conversation history maintained during session

## Setup Instructions

### 1. Install Dependencies

```bash
# Create virtual environment (if not already created)
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate  # On Linux/Mac
# or
venv\Scripts\activate  # On Windows

# Install dependencies
pip install -r requirements.txt
```

### 2. Configure API Key

The application uses OpenRouter API for AI responses. You need to configure a valid API key.

**Option 1: Environment Variable (Recommended)**
```bash
export OPENROUTER_API_KEY='your-api-key-here'
```

**Option 2: Settings File**
Edit `chatbot_project/settings.py` and update the `AI_API_KEY` value:
```python
AI_API_KEY = 'your-api-key-here'
```

**Getting an API Key:**
1. Visit [OpenRouter.ai](https://openrouter.ai/)
2. Sign up for an account
3. Navigate to your API keys section
4. Create a new API key
5. Copy the key and add it to your settings or environment variable

### 3. Run Database Migrations

```bash
python manage.py migrate
```

### 4. Start the Server

```bash
# Using the startup script
./start.sh

# Or manually
python manage.py runserver
```

The application will be available at `http://localhost:8000`

## Troubleshooting

### API Authentication Error: "User not found"

This error means your OpenRouter API key is invalid or expired. To fix:

1. **Check your API key**: Make sure the key in `settings.py` or environment variable is correct
2. **Get a new key**: Visit [OpenRouter.ai](https://openrouter.ai/) and generate a new API key
3. **Update configuration**: Either set the `OPENROUTER_API_KEY` environment variable or update `settings.py`

### Port Already in Use

If port 8000 is already in use, run the server on a different port:
```bash
python manage.py runserver 8001
```

## Project Structure

```
craftsAI/
├── chatbot_app/          # Main application
│   ├── templates/        # HTML templates
│   ├── views.py         # View functions
│   └── urls.py          # URL routing
├── chatbot_project/     # Django project settings
│   └── settings.py      # Configuration
├── manage.py            # Django management script
└── requirements.txt     # Python dependencies
```

## Customization

- **AI Model**: Change `AI_MODEL` in `settings.py` to use a different model from OpenRouter
- **System Prompt**: Edit `SYSTEM_PROMPT` in `chatbot_app/views.py` to customize the AI's behavior
- **UI Design**: Modify templates in `chatbot_app/templates/chatbot_app/` to change the appearance

## License

This project is for L&A Creative Crafts.
