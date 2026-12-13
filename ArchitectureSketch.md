```mermaid
flowchart TD
    Browser["Visitor Browser"]
    Server["Flask Server<br/>compose() route"]
    Layout["LAYOUT card template<br/>(Jinja from_string)"]
    Page["home.html<br/>form, your card, recent notes"]

    Browser -->|"POST / with To, From, Note"| Server
    Server -->|"Fills in recipient, sender, note"| Layout
    Layout -->|"Card HTML"| Page
    Page -->|"HTML Response"| Browser
```

- **Stored vs. rendered:** Nothing you type is stored. There is no database, so a card only exists in the response to your form post. The only stored content is the two example notes, which are hard-coded in `app.py`.

- **Fields on the card:** All three fields end up on the card. **To** becomes "Dear ___,", **Note** becomes the body, and **From** becomes the "— ___" signature.

- **Example notes vs. your note:** The example notes are rendered by `home.html` with normal `{{ }}` placeholders, so their text is always treated as plain text. Your note was built differently: `app.py` pasted it into the `LAYOUT` template code and then rendered that with `from_string`.

- **What `app.py` does with the note:** Before the patch, it replaced the word `NOTE` in `LAYOUT` with your text, so any `{{ }}` in your note ran as Jinja code (for example `{{ config.DESK_CODE }}` printed the desk code). After the patch, `LAYOUT` has a fixed `{{ note }}` placeholder, and the note is passed in as an escaped value, so it is shown exactly as typed.
