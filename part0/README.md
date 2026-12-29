# part 0

0.1-0.3 were just reading stuff so nothing to submit for those here.

## 0.4 new note diagram

so when u write a note on the normal notes page and hit save this is what happens:

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML page
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: js file
    deactivate server

    Note right of browser: browser runs main.js and asks the server for the notes json

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: json array of notes
    deactivate server

    Note right of browser: browser draws the notes on the page

    Note over browser: user types a new note and clicks save

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    activate server
    Note right of server: server saves the new note from the form data
    server-->>browser: 302 redirect to /exampleapp/notes
    deactivate server

    Note right of browser: browser follows the redirect so the whole notes page reloads

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
    activate server
    server-->>browser: HTML page again
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: css file again
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: js file again
    deactivate server

    Note right of browser: browser runs main.js again and fetches the notes json again

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: updated json array with the new note
    deactivate server

    Note right of browser: browser renders the notes again, now with the new note included
```

## 0.5 single page app diagram

and this is just opening the spa version of the notes app:

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
    activate server
    server-->>browser: HTML page
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate server
    server-->>browser: js file
    deactivate server

    Note right of browser: browser runs spa.js and that fetches the notes json

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: json array of notes
    deactivate server

    Note right of browser: browser renders the notes with the dom api, no full page reload
```

## 0.6 new note in single page app diagram

now making a new note in the spa:

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note over browser: user types a new note and clicks save

    Note right of browser: spa.js handler creates the note object, pushes it to the notes list and redraws the list

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    Note right of browser: request has Content-Type application/json and the new note is in the body as json
    Note right of server: server saves the new note
    server-->>browser: 201 created, message note created
    deactivate server

    Note right of browser: browser stays on the same page, no redirect, no reload and no new data.json fetch
```
