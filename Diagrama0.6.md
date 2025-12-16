# 0.6: Nuevo diagrama de nota

    sequenceDiagram
        participant browser
        participant server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa
        activate server
        server-->>browser: RESPONSE HTML
        deactivate server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
        activate server
        server--> browser: RESPONSE file css
        deactivate server

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
        activate server
        server-->browser: RESPONSE script js
        deactivate server


        Note right of browser: The JS code is executed to obtain the JSON file with the list of notes.

        browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
        activate server
        server-->>browser: [{"content": "hello","date": "2025-12-15T09:14:28.183Z"},, ... ]
        deactivate server

        Note right of browser: The JS code is executed and adds the list of notes to the DOM.


        browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
        activate server
        server-->>browser: RESPONSE status code 201 {"message":"note created"}
        deactivate server

        Note right of browser: With status code 201, the JS calls the redrawNotes function to display the list with the new note.
        