# 100 Days of Python

My solutions and projects from Dr. Angela Yu's **100 Days of Code: The Complete Python Pro Bootcamp** on Udemy. Each day builds on the last, going from basic syntax to games, automation, web scraping and full-stack web apps.

> **Analogy:** Think of this repo as a gym log. Early days are warm-ups (variables, loops), the middle is strength training (OOP, APIs, scraping), and the capstones are the real lifts (full web apps).

---

## What's Inside

| Area | Days / Folders | What I built |
| --- | --- | --- |
| **Fundamentals** | `day1.py` to `day16.py` | Variables, conditionals, loops, functions, data structures, and small programs such as higher-lower game and a coffee machine (`game_data_day14.py`, `menu_day_15.py`) |
| **Object-Oriented Python** | `day17/`, `day_18` to `day_19` | Quiz game with classes, turtle graphics basics |
| **Games with Turtle** | `snake_game_day_20_21/`, `pong_day_22/`, `day_23_turtle_crossing_capstone/` | Snake, Pong and Turtle Crossing |
| **Files, APIs and Automation** | `day_25` to `day_39` | CSV/data handling, API requests, SMTP email (`day_33_(smtp email example)/`), flight status project (`day_39_flight_status/`) |
| **Web Scraping and Automation** | `day_45_web_scraping_movie_list/`, `day_46_billboards/`, `day_47_amazon/`, `day_48_selenium/`, `day_53_capstone/` | BeautifulSoup scraping, Selenium browser automation, scraping capstone |
| **Web Development with Flask** | `day_54_backend_flask/`, `day_55_flask/`, `day_57_webdev_python/`, `html-forms-flask/`, `wt-forms-flask/` | Flask routing, templates, forms and WTForms |
| **Databases and APIs** | `day_64`, `day_66_flask_api/`, `day_67`, `day_68` | REST API with Flask, database-backed apps, authentication |
| **Full-stack project** | `fullstack_flask_crud_library/` | Library management app with full CRUD (Flask + database) |

---

## Skills Practised
- Python fundamentals, OOP and file handling
- Working with REST APIs and sending email with SMTP
- Web scraping (BeautifulSoup) and browser automation (Selenium)
- Flask web development: routing, Jinja templates, forms, REST APIs
- Database-backed CRUD applications and basic authentication
- Writing clean, modular code and using Git/GitHub

---

## Running a Project

```bash
# 1. Clone the repository
git clone https://github.com/Dikshyant-Lamsal/100_days_of_python.git
cd 100_days_of_python

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install what the project needs (examples)
pip install requests beautifulsoup4 selenium flask flask-wtf flask-sqlalchemy

# 4. Run any day
python day1.py
python fullstack_flask_crud_library/main.py
```

Some projects need API keys or credentials (email, flight data, etc.). These are not included, so add your own through environment variables.

---

## Certificate
Completed on Udemy, instructor Dr. Angela Yu (2025).

---

## Author
**Dikshyant Lamsal**: B.E. in Artificial Intelligence & Machine Learning, CMR Institute of Technology, Bengaluru
GitHub: [Dikshyant-Lamsal](https://github.com/Dikshyant-Lamsal)
