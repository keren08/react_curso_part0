
# 0.4: Nuevo diagrama de nota

    sequenceDiagram
        participant browser
        participant server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
        activate server
        server-->>browser: RESPONSE HTML
        deactivate server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
        activate server
        server--> browser: RESPONSE file css
        deactivate server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
        activate server
        server-->browser: RESPONSE script js
        deactivate server


        Note right of browser: The JS code is executed to obtain the JSON file with the list of notes.

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
        activate server
        server-->>browser: [{"content": "Svo","date": "2025-12-15T09:09:13.698Z"},, ... ]
        deactivate server

        Note right of browser: The JS code is executed and adds the list of notes to the DOM.


        browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
        activate server
        server-->>browser: RESPONSE status code 302
        deactivate server

        Note right of browser: The 302 status code triggers a redirect on the page to add a new task, which reloads the page and retrieves the css, js, and html files again.

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes
        activate server
        server-->>browser: RESPONSE HTML
        deactivate server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
        activate server
        server--> browser: RESPONSE file css
        deactivate server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
        activate server
        server-->browser: RESPONSE script js
        deactivate server


        Note right of browser: The JS code is executed to obtain the JSON file with the list of notes.

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
        activate server
        server-->>browser: [{"content": "hello","date": "2025-12-15T09:14:28.183Z"},, ... ]
        deactivate server

        Note right of browser: The JS code is executed to obtain the JSON file with the list of notes, including the new one.
        