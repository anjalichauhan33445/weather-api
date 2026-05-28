# Weather API using Flask
A simple REST API built using Flask and Pandas that provides historical weather data for different stations using the ECAD dataset.

## Features
- Get temperature data for a specific date
- Get all available records for a station
- Get yearly weather data
- Dynamic API routes
- HTML homepage showing available stations
- Uses real climate datasets

---
### Homepage
![Homepage](screenshots/home-page.png)

### Outputs for different endpoints
![Result](screenshots/url_endpoints_output.png)

## Tech Stack
- Python
- Flask
- Pandas
- HTML

---

## Project Structure

```bash
weather-api-flask/
│
├── data_small/
│   ├── stations.txt
│   ├── TG_STAID000010.txt
│   └── ...
│
├── templates/
│   └── home.html
│
├── main.py
├── .gitignore
└── README.md

```
## Author
- Anjali Chauhan
- Second-year BTech CSE (AI/ML)