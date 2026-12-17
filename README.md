# 📚 Study Bud – Collaborative Study Room Platform

**Study Bud** is a Django-based web application designed to help learners connect, create study rooms, discuss topics, and collaborate with other students in an interactive learning environment.

The platform allows users to create learning communities, join discussions, share messages, and manage their study rooms.

## ✨ Features

- **User Authentication:** User registration, login, and logout functionality.
- **Study Rooms:** Create, update, and delete study rooms.
- **Topic-Based Learning:** Organize study rooms around specific learning topics.
- **Room Discussions:** Send and view messages within study rooms.
- **Participant Management:** Track users participating in study rooms.
- **Search Functionality:** Search rooms and topics using keywords.
- **User Profiles:** View user profiles, created rooms, and messages.
- **Access Control:** Restrict room modifications to room owners and message deletion to message authors.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| SQLite | Database |
| HTML | Frontend templates |
| Django ORM | Database operations |
| Django Authentication | User management |

## 📂 Project Structure

```text
study-rooms/
│
├── base/
│   ├── migrations/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── admin.py
│
├── studybud/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── Templates/
├── static/
├── db.sqlite3
└── manage.py
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone https://github.com/Pankhurigupta07/study-rooms.git
```

**2. Navigate to the project directory**

```bash
cd study-rooms
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

**5. Install Django**

```bash
pip install django
```

**6. Apply database migrations**

```bash
python manage.py migrate
```

**7. Start the development server**

```bash
python manage.py runserver
```

**8. Open the application**

Visit:

```text
http://127.0.0.1:8000/
```

## 🎯 Project Objectives

- Build a collaborative learning platform using Django.
- Implement user authentication and authorization.
- Understand Django models, views, templates, and URL routing.
- Perform database operations using Django ORM.
- Develop interactive study rooms with discussion functionality.

## 📌 Future Enhancements

- Real-time messaging using Django Channels and WebSockets.
- Room-based notifications.
- File and resource sharing.
- Advanced user search and room recommendations.
- Improved responsive UI.

## 👩‍💻 Author

**Pankhuri Gupta**

B.Tech – Computer Science and Engineering

- GitHub: [Pankhurigupta07](https://github.com/Pankhurigupta07)
- LinkedIn: [Pankhuri Gupta](https://linkedin.com/in/pankhuri-gupta-b56160401)

---

⭐ If you find this project useful, consider giving it a star!
