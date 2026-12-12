# Letter: Server-side template injection in the note field

**Location:** The `compose()` route and the `LAYOUT` template in `app.py`.

**Problem:** The note you type is pasted directly into the Jinja template code before it is rendered. So if the note has Jinja syntax like `{{ ... }}`, the server runs it instead of just showing it.

**Impact:** Anyone can make the server print values it should keep private. A note of `{{ config.DESK_CODE }}` shows the desk code `LETTER-8830`, and `{{ config.SECRET_KEY }}` shows the app's secret key. Template injection like this can also be pushed further to run code on the server.

**Live Demo:** https://letter-patched.onrender.com

## Steps to reproduce:

1. Run the original, unpatched application locally and open http://localhost:3000.
2. Type `Jordan` in **To** and `Maya` in **From**.
3. In **Note**, type `{{ 7*7 }}` and click **Set the note**.
4. Observe that the card says `49` instead of `{{ 7*7 }}`. The server did the math.
5. Now set a note of `{{ config.DESK_CODE }}`.
6. Observe that the card shows the hidden desk code `LETTER-8830`.

**Expected behavior:** The card should show exactly what was typed. `{{ 7*7 }}` should appear as `{{ 7*7 }}`, not `49`.

**Observed behavior before the patch:**

![Before patch screenshot 1](before-1.png)

![Before patch screenshot 2](before-2.png)

Before the patch, the note `{{ 7*7 }}` showed up on the card as `49`, and the note `{{ config.DESK_CODE }}` showed up as `LETTER-8830`.

**Cause:** `compose()` builds the template with `LAYOUT.replace("NOTE", note)`, so the user's note becomes part of the template code. Jinja then runs anything inside `{{ }}` when it renders the card. The recipient and sender are safe because they are passed in as values, but the note is not.

## Code Examples

### Vulnerable Code (Before Patch)
```python
LAYOUT = """
<article class="letter">
  <p class="dear">Dear {{ recipient }},</p>
  <div class="body">
NOTE
  </div>
  <p class="sign">— {{ sender }}</p>
</article>
"""
...
    source = LAYOUT.replace("NOTE", note)  # Unsafe: user text becomes template code
    try:
        rendered = app.jinja_env.from_string(source).render(
            recipient=escape(recipient),
            sender=escape(sender),
        )
```

If the note is `{{ config.DESK_CODE }}`, the template that Jinja renders becomes:

```html
<div class="body">
{{ config.DESK_CODE }}
</div>
```

Jinja treats that as a real expression and fills in the value from the app's config, `LETTER-8830`.

### Patched Code (After Fix)
```python
LAYOUT = """
<article class="letter">
  <p class="dear">Dear {{ recipient }},</p>
  <div class="body">
    <p>{{ note }}</p>
  </div>
  <p class="sign">— {{ sender }}</p>
</article>
"""
...
    # The note is passed in as a value, not pasted into the template code,
    # so Jinja shows {{ ... }} as plain text instead of running it.
    try:
        rendered = app.jinja_env.from_string(LAYOUT).render(
            recipient=escape(recipient),
            sender=escape(sender),
            note=escape(note),
        )
```

Now the template never changes. The note is handed to Jinja as a value, the same way the recipient and sender already were, so Jinja just prints it as text. `{{ config.DESK_CODE }}` shows up on the card exactly as typed.

**Fix:**
- Removed `LAYOUT.replace("NOTE", note)`, so the note is no longer pasted into the template code
- Changed `NOTE` in `LAYOUT` to a normal `{{ note }}` placeholder
- Passed the note into `render()` as an escaped value, like the recipient and sender

**Observed behavior after the patch:**

![After patch screenshot 1](after-1.png)

![After patch screenshot 2](after-2.png)

After the patch, the note `{{ config.DESK_CODE }}` shows on the card as plain text and the desk code is not revealed. A normal note still sets as a card like before.

## Exact test requests

Set these as the **Note** with any To and From.

**Math check (expected after patch: shows `{{ 7*7 }}`, not `49`):**
```
{{ 7*7 }}
```

**Desk code (expected after patch: shows the text, not `LETTER-8830`):**
```
{{ config.DESK_CODE }}
```

**Secret key (expected after patch: shows the text, not the key):**
```
{{ config.SECRET_KEY }}
```

## Hosted testing

On the hosted patched site, setting a note of `{{ 7*7 }}` shows `{{ 7*7 }}` on the card instead of `49`. Notes of `{{ config.DESK_CODE }}` and `{{ config.SECRET_KEY }}` are also shown as plain text, so the desk code and secret key stay hidden. A normal thank-you note still sets as a card, and an empty note still shows the "required" message.

## Normal functionality checks:

| Test | Actual result |
|---|---|
| `{{ 7*7 }}` as the note | Shown as `{{ 7*7 }}`, not `49`. |
| `{{ config.DESK_CODE }}` as the note | Shown as text; the desk code is not revealed. |
| `{{ config.SECRET_KEY }}` as the note | Shown as text; the key is not revealed. |
| Normal note with `!`, `%` and `&` | Card is set normally. |
| `{{ broken` (unfinished braces) | Shown as text instead of the "could not be laid out" error. |
| Empty note | Still shows "Recipient, sender, and a note are required." |
| Home page, recent notes, `/health` | All still load. |

## Summary

The template injection in Letter has been patched. The note is now treated as plain text instead of template code, so the server no longer runs anything typed into it.

**Key improvements:**
- User notes are never pasted into the template code
- `{{ }}` in a note is shown as text instead of being run
- The desk code and secret key can't be read through the note
- Normal notes still look the same

**Other issues noticed (not patched):**
- The app falls back to hard-coded values for `SECRET_KEY` (`letter-dev-secret`) and `DESK_CODE` if they aren't set as environment variables.
- Before the patch, HTML typed in the note (like `<b>bold</b>`) was also shown as real HTML. Escaping the note in the patch fixes this too.

**Verification status:**

I ran the original and patched versions in Docker and sent each test note above to both. The original revealed `49`, `LETTER-8830` and the secret key; the patched version showed all of them as plain text, and normal notes still worked.
