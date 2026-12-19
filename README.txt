# Masoumeh Tafvizi · Personal Portfolio

[Portfolio](https://masoumehtafvizi.github.io/) · [LinkedIn](https://www.linkedin.com/in/masoumeh-tafvizi/) · [GitHub](https://github.com/MasoumehTafvizi)

I’m a Computer Engineering graduate from Politecnico di Torino based in Turin, Italy. I build web applications and use Python and SQL to prepare data for reporting. This portfolio brings together my software development and data engineering work through eight interactive demos.

Choose **Software** or **Data** on the homepage to change the introduction, bring a relevant project to the top, and download the corresponding CV.

[Software Developer CV](./Software-CV.pdf) · [Data Engineer CV](./Data-CV.pdf)

## Featured projects

Each demo runs in the browser. Follow the project links for the original implementations.

| Project | What to try |
| --- | --- |
| [ShopOps](https://github.com/MasoumehTafvizi/shopops-ecommerce) | Adjust the stock of a table lamp and watch the storefront change from in stock to low stock or sold out. |
| [Medallion Lakehouse](https://github.com/MasoumehTafvizi/databricks-medallion-lakehouse-pipeline) | Follow a sample sale from a raw CSV row through the Bronze, Silver and Gold layers to a revenue figure. |
| [Local AI Chatbot](https://github.com/MasoumehTafvizi/20-Chat-Bot-Llama) | Ask about ETL or APIs, then ask for an example. The scripted preview remembers the topic and can stream its reply. |
| [Website Availability Checker](https://github.com/MasoumehTafvizi/14-Website-Availability-Checker) | Run simulated checks and compare a successful response, a missing page and a timeout. |
| [Currency Converter](https://github.com/MasoumehTafvizi/12-Currency-Converter) | Convert between EUR, USD and GBP using sample rates, then swap the currencies. |
| [YouTube Downloader](https://github.com/MasoumehTafvizi/11-YouTube-Downloader) | Choose a video quality and start or cancel a simulated download. No file is saved. |
| [Monty Hall Simulator](https://github.com/MasoumehTafvizi/05-Monty-Hall-Simulator) | Play a round, then compare staying and switching across up to 10,000 randomized trials. |
| [Number to Words](https://github.com/MasoumehTafvizi/13-Number-To-Word) | Enter an integer from 0 to 999 to see its English spelling. |

## Run locally

Download and extract the repository, then open `index.html` in a browser. Keep the portrait and both PDFs in the same folder. No package installation, build step or API key is required.

To serve the site over localhost with Python 3, run this command from the repository root.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000). Press **Ctrl+C** in the terminal to stop the server.

## How the site works

- **HTML, CSS and vanilla JavaScript** live in [index.html](./index.html). The portrait and CVs are separate files.
- **Intersection Observer** replays text and project animations when sections return to view. The site respects reduced-motion preferences.
- **Canvas** draws the animated wireframe in the About section.
- **Intl.DateTimeFormat** displays Turin’s local time using the Europe/Rome time zone.

## Updating the portfolio

Edit the `projects` and `details` arrays in `index.html` together. The demos reference cards by position, so check their assignments and the displayed project count when adding or reordering projects.

Replace `portrait.webp`, `Data-CV.pdf` or `Software-CV.pdf` using the same filenames. Before publishing, check that each CV contains only contact details intended for public access.

## Deploy with GitHub Pages

Keep `index.html` and its three assets at the root of the `main` branch. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/ (root)**, then save. GitHub Pages publishes subsequent changes pushed to that branch.

## Design inspiration

The typography, scroll animations and circular contact button were inspired by [Victor Olufemi’s portfolio](https://www.olufemivictor.com/).
