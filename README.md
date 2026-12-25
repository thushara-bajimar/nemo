# Nemo

Nemo is a local lost-and-found web application built with Flask and SQLite. Students can report lost or found items, search listings, submit claims, and mark items as returned.

## Features

- Report lost or found items
- Filter listings by kind, category, and search text
- Suggest possible matches
- Submit private claim messages
- Manage an item using its secret code
- Mark an item as returned
- Access an administrator area with a PIN
- Export listings as CSV
- JSON endpoint at `/api/items`

## Screenshot

![Nemo homepage](docs/images/home.png)

## Requirements

- Python 3.10 or newer
- Windows, macOS, or Linux

## Setup

From the project directory:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create a local environment file:

```powershell
Copy-Item .env.example .env
```

Update `.env` before starting the app:

```env
SECRET_KEY=change-this-to-a-long-random-text
ADMIN_PIN=1234
PORT=5050
HIDE_AFTER_DAYS=30
```

- `SECRET_KEY` signs Flask sessions.
- `ADMIN_PIN` protects the admin area.
- `PORT` sets the local server port.
- `HIDE_AFTER_DAYS` hides listings that have not been active for this number of days.

Create the SQLite database:

```powershell
python setup_db.py --sample
```

The `--sample` option adds example listings. To create an empty database, run:

```powershell
python setup_db.py
```

To delete and recreate the database:

```powershell
python setup_db.py --reset --sample
```

## Run

```powershell
python run.py
```

Open <http://127.0.0.1:5050/>.

## Usage

- Use **Report an item** to add a lost or found listing.
- Save the secret code displayed after reporting. It is required to view claims and mark the item as returned.
- Open `/admin` and enter `ADMIN_PIN` to manage listings and download `nemo-items.csv`.

## Testing

Run the test suite with:

```powershell
python -m unittest discover -s tests
```

## Project structure

```text
nemo/
  app/
    admin.py       Admin routes and CSV export
    db.py          SQLite connection and database helpers
    items.py       Listing, claim, and API routes
    matcher.py     Possible-match logic
    templates/     HTML templates
  data/
    sample_items.csv
  tests/
  run.py           Application entry point
  setup_db.py      Database setup script
  requirements.txt Python dependencies
```

## Data and configuration

The SQLite database is stored at `nemo.db` and is created locally. `.env` and `nemo.db` are intentionally ignored by Git.

This app is intended for local development or a trusted internal network. It does not provide production authentication or rate limiting.

## License

This project is licensed under the [MIT License](LICENSE).
