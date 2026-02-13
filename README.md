# ChatApp

A real-time chat application built with **Django**, **WebSockets**, and a simple frontend.  
This project enables users to create profiles, join chat spaces, and exchange messages in real time. The backend is developed with Django, and it also includes an API for user profiles.

## 🚀 Features

- User signup and login  
- Create and manage user profiles  
- Real-time chat rooms (spaces)  
- Simple UI with message rendering  
- Profile and relatives management  
- REST API endpoints for profiles

## 🧠 Tech Stack

- **Backend:** Django, Django REST Framework  
- **Real-Time:** Django Channels / WebSockets  
- **Database:** SQLite (default)  
- **Frontend:** HTML, CSS, JavaScript  
- **Real-Time Messaging:** WebSocket-based views and socket handling  
- **Deployment-ready:** Dockerfile included

## 📦 Installation

1. Clone the repository

```bash
git clone https://github.com/Baye1er/ChatApp.git
cd ChatApp
```

## Create and activate virtual environment
`python3 -m venv venv
source venv/bin/activate`     # Windows: venv\Scripts\activate

## Install dependencies

`pip install -r requirements.txt`

## Apply migrations

`python manage.py migrate`


## Run development server

`python manage.py runserver`

Visit http://127.0.0.1:8000 in your browser.

## API Endpoints

Method	Endpoint	Description
GET	/api/profiles/	List all profiles
POST	/api/create_profile/	Create a new profile

## Project Structure

```
ChatApp/
 ├── api/                # API app with endpoints
 ├── my_app/             # Core app with models, views, templates
 ├── static/             # Static files
 ├── templates/          # HTML templates
 ├── Dockerfile          # Docker config
 ├── manage.py           # Django project entrypoint
 └── requirements.txt    # Python dependencies
 ```

## How It Works

Users can register and sign in

Profiles are stored via Django ORM and exposed through REST endpoints

Message exchange is handled through WebSocket/real-time views

Chat spaces group messages and users

## Testing

You can add Django tests under the tests/ folder and run them with:

`python manage.py test`



