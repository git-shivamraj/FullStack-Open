# Part 0

## 0.4 New note

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note over browser: I type a note and click Save
    browser->>server: POST /exampleapp/new_note (note text)
    activate server
    Note right of server: Server saves the note and makes its date
    server-->>browser: 302 redirect to /exampleapp/notes
    deactivate server

    browser->>server: GET /exampleapp/notes
    activate server
    server-->>browser: HTML page
    deactivate server

    browser->>server: GET /exampleapp/main.css
    activate server
    server-->>browser: CSS
    deactivate server

    browser->>server: GET /exampleapp/main.js
    activate server
    server-->>browser: JavaScript
    deactivate server

    Note right of browser: JavaScript asks for the notes
    browser->>server: GET /exampleapp/data.json
    activate server
    server-->>browser: Notes as JSON, including the new note
    deactivate server

    Note right of browser: Browser shows the notes
```

## 0.5 Opening the SPA

```mermaid
sequenceDiagram
    participant browser
    participant server

    browser->>server: GET /exampleapp/spa
    activate server
    server-->>browser: HTML page
    deactivate server

    browser->>server: GET /exampleapp/main.css
    activate server
    server-->>browser: CSS
    deactivate server

    browser->>server: GET /exampleapp/spa.js
    activate server
    server-->>browser: JavaScript
    deactivate server

    Note right of browser: spa.js asks for the notes
    browser->>server: GET /exampleapp/data.json
    activate server
    server-->>browser: Notes as JSON
    deactivate server

    Note right of browser: Browser puts the notes on the page
```

## 0.6 New note in the SPA

```mermaid
sequenceDiagram
    participant browser
    participant server

    Note over browser: I type a note and click Save
    Note right of browser: JavaScript makes a note with the text and date, then shows it on the page
    browser->>server: POST /exampleapp/new_note_spa (note as JSON)
    activate server
    server-->>browser: 201 Created
    deactivate server

    Note right of browser: The page stays open, no reload
```
