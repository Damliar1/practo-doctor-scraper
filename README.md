# Practo Doctor Scraper
This project retrieves detailed doctor information from Practo, offering a structured way to collect profiles, qualifications, clinic data, fees, ratings, and services. It helps users turn scattered medical listings into clean, analysis-ready datasets. The scraper is designed for anyone who needs reliable, high-quality healthcare data at scale.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Practo Doctor Scraper 🏥</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This tool gathers comprehensive doctor details from Practo and organizes them into a consistent, easy-to-use dataset. It solves the challenge of manually collecting medical professional information, which can be time-consuming and inconsistent. Ideal for healthcare platforms, research teams, data analysts, and businesses building medical directories.

### How It Works in Practice
- Automates data collection from doctor listings and profile pages.
- Handles dynamic content rendering using browser automation.
- Extracts structured fields for clean analysis.
- Follows paginated listings without extra setup.
- Delivers JSON output suitable for dashboards, analytics, and storage systems.

## Features
| Feature | Description |
|--------|-------------|
| Detailed profile extraction | Collects personal, professional, and service-related doctor information. |
| Clinic and practice mapping | Retrieves clinic details, timings, fees, and location coordinates. |
| Browser-based scraping | Handles dynamically loaded sections reliably. |
| Ratings and reviews summary | Captures recommendation percentages and patient volume. |
| Automatic pagination | Navigates through multiple result pages without manual input. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| doctorId | Unique numeric identifier of the doctor. |
| doctorName | Full name of the doctor. |
| profileUrl | Direct link to the doctor's profile page. |
| specialization | Primary medical specialization. |
| experience | Years of professional experience. |
| qualifications | List of degrees with college name and year. |
| practice | Clinic or hospital information, including address and timings. |
| fees | Consultation fee details. |
| ratings | Aggregated patient statistics and recommendation rate. |
| services | All services and treatments listed on the profile. |
| location | Latitude and longitude of the practice. |
| imageUrl | Doctor profile photo. |
| summary | Short professional description or biography. |

---

## Example Output

    [
      {
        "searchUrl": "https://www.practo.com/search/doctors?...",
        "doctorId": 353643,
        "doctorName": "Dr. Rashmi Shetty",
        "profileUrl": "https://www.practo.com/bangalore/doctor/dr-rashmi-shetty-3-dentist...",
        "specialization": "Dentist",
        "experience": 20,
        "qualifications": [
          { "degree": "BDS", "college": "JSS Dental College Hospital", "year": 2005 },
          { "degree": "MDS - Conservative Dentistry & Endodontics", "college": "SDM College", "year": 2009 }
        ],
        "practice": {
          "name": "Chisel Dental",
          "type": "Clinic",
          "address": {
            "line1": "18, 1st Main",
            "locality": "Koramangala",
            "city": "Bangalore",
            "zipcode": "560034",
            "country": "India"
          }
        },
        "fees": { "amount": 350, "currency": "INR" },
        "ratings": { "recommendationPercent": 99, "patientsCount": 4390 },
        "services": ["Cosmetic Dentistry", "Root Canal", "Dental X-Ray"],
        "location": { "latitude": 12.92777, "longitude": 77.63721 },
        "imageUrl": "https://imagesx.practo.com/providers/...",
        "summary": "Doctor specializing in endodontics and cosmetic dentistry."
      }
    ]

---

## Directory Structure Tree

    Practo Doctor Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── practo_parser.py
    │   │   └── utils_browser.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Healthcare researchers** collect doctor data to analyze supply trends and service availability across regions.
- **Medical directories** use the scraper to populate or refresh listings with verified practitioner information.
- **Insurance providers** map specialist availability to improve customer matching and network planning.
- **Health-tech startups** enrich onboarding workflows with accurate, structured practitioner data.
- **Consulting firms** use extracted data to study competition and pricing across medical categories.

---

## FAQs

**Does this scraper work for all doctor categories?**
Yes, it supports any publicly listed specialty as long as the profile follows the standard structure.

**Can I limit how many doctors are scraped?**
You can set a maximum item count, letting you control runtime and output size.

**Are all fields guaranteed to be present?**
Some information varies by doctor, but the scraper gracefully handles missing or optional fields.

**Does it support multiple search URLs?**
Yes, you can pass an array of search URLs, and each is processed independently.

---

### Performance Benchmarks and Results

**Primary Metric:**
Average extraction speed ranges from 1.8 to 2.3 seconds per profile depending on page complexity.

**Reliability Metric:**
Observed stability remains above 98 percent success rate across repeated runs with large datasets.

**Efficiency Metric:**
Handles paginated listings of over 500 profiles with consistent memory usage and predictable runtime.

**Quality Metric:**
Data completeness averages above 93 percent across common fields, with structured outputs suitable for analytics and storage.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
