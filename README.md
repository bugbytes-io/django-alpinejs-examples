# Introduction to Alpine JS

Pair **Django** with **Alpine JS** to create client-side interactivity for your web application.  
In this guide, you’ll learn how to install Alpine JS, use its directives, and extend it with tools such as **HTMX**.  

---

## What is Alpine JS?
**Alpine JS** is a lightweight JavaScript framework for building fast and interactive interfaces.  
It gives you the power of modern JS frameworks (like Vue or React) but with a much smaller footprint.

---

## Getting Started

### Prerequisites
Make sure you have the following installed:
- **Python** (3.x)
- **VS Code** (or any other code editor)

### Installation Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/bugbytes-io/django-alpinejs-examples

2. **Create a Virtual Environment**
    On Windows:
    ```bash
    python -m venv venv

    On Mac/Linux:
    ```bash
    python3 -m venv venv

3. **Activate the Virtual Environment**
    On Windows:
    ```bash
    venv\Scripts\activate

    On Mac/Linux:
    ```bash
    source venv/bin/activate

4. **Install the dependencies**
    ```bash
    pip install -r requirements.txt

5. **Run the development server**
    ```bash
    python manage.py runserver

6. **Install alpine**
    - Script tag
    ```bash
    <script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>

    
Use the official Alpine JS documentation to learn about the core features to build interactive interfaces for your Frontends.
```bash
https://alpinejs.dev/