# Sri Ranganatha Swamy Temple — Somanahalli

Static site for the village Vishnu temple in Somanahalli, Karnataka (PIN 577138).

- Maps: https://maps.app.goo.gl/Bs7399wC6rYi3NFL6
- Coordinates: 13.4797705, 76.162863

## Local preview

```bash
python3 -m http.server 8080
```

Open http://localhost:8080

## Replace photos

Drop your temple photos into `images/` and update paths in `index.html`.
Current gallery uses Wikimedia Commons stand-ins (not the village’s own photos).

## Free hosting

```bash
npx --yes surge . ranganatha-somanahalli.surge.sh
```

Or drag the folder onto [https://app.netlify.com/drop](https://app.netlify.com/drop).
