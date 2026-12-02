# Player Auction + Match Scorecard (Flask)

    pip install -r requirements.txt
    python app.py

Open http://127.0.0.1:5000

Pages: Dashboard, Teams, Players, Matches, Leaders, Data, Watch (audience screen), Live auction.
Live sync: bids and results are stored on the server; other devices update by polling.

Deploy (Render Web Service):
  build   pip install -r requirements.txt
  start   gunicorn app:app --workers 2 --threads 4
  env     SECRET_KEY=<long random text>, DATABASE_URL=<Neon/Postgres connection string>
