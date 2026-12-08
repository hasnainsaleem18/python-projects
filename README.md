# Python Projects

Small beginner to intermediate Python programs covering console logic, Tkinter GUIs, public APIs, email automation and web scraping.

## Projects
| Path | What it does | Uses |
|---|---|---|
| `Caesar_cipher.py` | Encodes or decodes text with a Caesar shift (letters only; spaces and symbols are dropped) | console |
| `password_generator/easy_level.py` | Builds a password from chosen counts of letters, numbers and symbols, in that order | `random` |
| `password_generator/hard_level.py` | Same, with the characters shuffled | `random` |
| `quizzler-app-start/` | 10-question true/false quiz with a Tkinter window, score and colour feedback | Open Trivia DB |
| `kanye-quotes/` | Button that shows a random Kanye West quote | Tkinter, api.kanye.rest |
| `habbit_tracker/` | Posts today's cycling distance to a Pixela graph | Pixela API |
| `stock-news/` | Compares Tesla's last two closing prices and fetches three headlines if the move exceeds 4% | Alpha Vantage, NewsAPI |
| `birthday-wisher-extrahard-start/` | Emails a templated birthday letter | pandas, SMTP |
| `issoverhead/` | Checks every minute whether the ISS is overhead at night and sends an email | Open Notify, sunrise-sunset, SMTP |
| `web-scrapping-py-files/` | Four scraping tasks on a practice game store (assignment PDFs included) | requests, BeautifulSoup |

### Web scraping tasks
1. Print the first game card's title and price.
2. List the first two free games.
3. List three games priced between $5 and $30.
4. Export those three games to `games_data.xml`.

## Run
```bash
pip install requests pandas beautifulsoup4
cd quizzler-app-start && python main.py
```
Run each program from inside its own folder, since several load files by relative path.

## Setup and known issues
- `stock-news`, `habbit_tracker`: use your own API keys and tokens.
- `birthday-wisher-extrahard-start`, `issoverhead`: add your email details; `issoverhead` also needs your latitude and longitude.
- These two email scripts are unfinished practice work. The birthday script opens templates without the `letter_templates/` path and overwrites the template it uses. The ISS script needs numeric coordinates and compares a datetime with an hour number.
- The scraping scripts depend on an external practice site that may no longer be online.
