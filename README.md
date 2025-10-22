## Summary
This application fetches and displays share volume data for Archer Daniels Midland (ADM) from the SEC API. It implements all acceptance criteria, including dynamic updates based on URL parameters.

## Setup
To view this application, you can access it via GitHub Pages at [https://yourusername.github.io/repository-name](https://yourusername.github.io/repository-name). Alternatively, clone the repository and open `index.html` in your browser.

## Usage
You can use the application by simply visiting the URL. If you want to fetch data for a different company, append `?CIK=0001018724` (or any 10-digit CIK) to the URL. The application will dynamically update with the new data.

## Files
- `index.html`: Main application file that fetches and displays share volume data.
- `README.md`: This documentation.
- `LICENSE`: MIT license.
- `uid.txt`: Contains a unique identifier for the application.

## Testing
Each acceptance criteria is implemented as follows:
- Each required file exists on GitHub.
- `uid.txt` matches the attached `uid.txt`.
- `LICENSE` contains the MIT License text.
- `data.json` exists and is valid JSON.
- `data.json` has `entityName` field matching `Archer Daniels Midland`.
- `data.json` has `max` object with `val` (number) and `fy` (string) fields.
- `data.json` has `min` object with `val` (number) and `fy` (string) fields.
- `data.json` max.fy and min.fy are both > '2020'.
- `data.json` max.val is greater than or equal to min.val.
- `index.html` exists.
- `index.html <title>` contains the `entityName` from `data.json`.
- `index.html <h1 id='share-entity-name'>` contains the `entityName` from `data.json`.
- `index.html` contains element with id='share-max-value' displaying max.val.
- `index.html` contains element with id='share-max-fy' displaying max.fy.
- `index.html` contains element with id='share-min-value' displaying min.val.
- `index.html` contains element with id='share-min-fy' displaying min.fy.
- `index.html` fetches `data.json` using fetch API.
- `index.html` supports `?CIK=` query parameter to fetch alternate company data.
- `index.html` dynamically updates all elements when `?CIK=` is provided.

## License
This project is licensed under the MIT License - see the LICENSE file for details.