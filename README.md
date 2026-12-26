# Mr. or Ms. | Name Gender Lookup

A Web Programming course project built with HTML, CSS, and vanilla JavaScript. Enter a name to see the gender association and probability returned by the Genderize API. You can also save your own answer and compare it with the API result when you look up the same name again.

## Run locally

From the repository root, start a static web server. With Python 3 installed, run:

```bash
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000) in your browser. The app has no build step or package dependencies. Live lookups require internet access to Genderize.

## Try it

1. Enter a name such as `Alex` and click **submit**. The **prediction** panel displays the API’s gender label and probability. The radio buttons are optional for a lookup.
2. Select **male** or **female** and click **save**. The app stores your selection in the browser and displays it under **saved answer**, alongside the API result.
3. Reload the page and submit the same name to retrieve your answer. Choose a different option and save again to update it, or click **clear** to delete that name’s entry.

## How it works

- **API lookup.** JavaScript’s Fetch API sends the entered name to Genderize and reads the `gender` and `probability` fields from the JSON response. The probability describes a statistical association for the name.
- **Browser storage.** Each saved answer uses the exact input as its `localStorage` key. Capitalization and spaces matter, so `Alex` and `alex` have separate entries. Saved answers persist across reloads in the same browser on the same origin.
- **Form feedback.** The input accepts up to 255 English letters and spaces. Temporary messages appear for an invalid input, a missing radio selection when saving, or a lookup that returns no gender.
- **Interface.** CSS Flexbox places the form and results side by side in a translucent panel over a full-page photograph. The panel fades in when the page loads.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Form, prediction panel, saved answer, and feedback messages |
| `script.js` | Input validation, API requests, and browser storage |
| `styles.css` | Layout, typography, and animations |
| `images/background.jpg` | Page background |
| `LICENSE` | MIT license |
