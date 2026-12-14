# Jet Client

Jet Client is a single-page, browser-based AI workspace with three
modes: **Games**, **Chatbot**, and **Code**. The interface is designed
for desktop and mobile browsers and is currently delivered as one
self-contained HTML file.

## Features

### AI modes

  Mode      Provider            Model
  --------- ------------------- -----------------------------
  Games     OpenRouter          `meta/muse-ember-1.1:free`
  Chatbot   Google Gemini API   `gemini-3.1-flash-lite`
  Code      OpenRouter          `recursive/flint-v1.1:free`

Each mode uses a different system prompt to guide the assistant's
responses.

### Chat workspace

-   Start a new conversation.
-   Automatically save conversations in the browser's local storage.
-   Browse, search, reopen, pin, rename, and delete saved conversations.
-   Export saved conversations as a JSON file.
-   Switch between dark and light themes.
-   Use quick-prompt suggestions.
-   Responsive layout for smaller screens.

**Storage note:** conversations are saved in the current browser on the
current device. They are not synced between devices or user accounts.
Clearing the browser's site data can remove locally saved conversations.

### Generated games in Code mode

When Code mode returns a complete HTML game using the expected response
format, Jet Client displays it in a rounded game card.

-   The card displays the generated game's title.
-   Select the card to open and run the game in a new browser tab.
-   Use the download control on the card to save the game as an `.html`
    file.
-   Long-press the card (or use the context-menu action) to open the
    source-code viewer.
-   Copy the generated source from the code viewer.

For automatic game-card detection, the model response should begin with
a title line and include a complete HTML document in an `html` fenced
code block:

``` text
GAME_TITLE: Example Game
```

``` html
<!doctype html>
<html lang="en">
  <!-- Complete, self-contained game document -->
</html>
```

The game must include its own CSS and JavaScript if it needs them. A
complete HTML document is required for the game-card detector to
recognise it.

### Sign-in interface

The interface includes sign-in entry points for:

-   Google
-   GitHub
-   Email and password

**Firebase Authentication is not connected yet.** These are integration
placeholders only; they do not currently create accounts or authenticate
users. Configure Firebase Authentication and connect the provider
actions before relying on sign-in.

## Run locally

1.  Download `jet-client-updated.html`.
2.  Open the file in a modern browser.
3.  Select **Games**, **Chatbot**, or **Code**.
4.  Enter a message and press the paper-plane send button.

An internet connection is required for AI requests. Depending on browser
security settings, opening the file directly may limit some browser
features. If that happens, serve the file from a local development
server instead.

## API configuration

The HTML file currently contains client-side API configuration for the
Gemini and OpenRouter requests.

**Security warning:** API keys placed in browser JavaScript are visible
to anyone who can inspect the page or access the HTML file. Do not
publish this version or share it with other people. For a public
deployment, move API requests to a server-side endpoint, keep provider
keys in server-side environment variables, and add appropriate
authentication, rate limits, and usage controls.

The API keys are intentionally not documented in this README. If a key
has been shared or exposed, revoke or rotate it in the provider's
dashboard.

## Firebase setup status

Firebase is intended for authentication, but the current file only
contains the sign-in interface and placeholder interactions.

Before enabling real sign-in:

1.  Create a Firebase project.
2.  Register the web app and configure its Firebase web settings.
3.  Enable the Google, GitHub, and Email/Password providers in Firebase
    Authentication.
4.  Configure the authorised domains and GitHub OAuth application
    details as required by Firebase.
5.  Add the Firebase SDK and initialise Firebase using your project's
    configuration.
6.  Replace the placeholder provider and email form handlers with
    Firebase Authentication calls.
7.  Decide how conversations should be associated with authenticated
    users. For cross-device sync, store chat records in a database such
    as Cloud Firestore and apply security rules so each user can access
    only their own records.

Do not treat the current local-storage chat history as cloud backup.

## Project structure

The current project is intentionally simple:

``` text
Jet-Client/
└── jet-client-updated.html
```

The HTML file contains the page structure, styling, and client-side
JavaScript. Generated game downloads are separate HTML files created in
the browser.

## Current limitations

-   Firebase sign-in is not active until you complete the integration.
-   Saved chats are local to one browser/device; there is no cloud
    synchronisation yet.
-   API keys are currently client-side and are not suitable for a public
    release.
-   AI responses and generated game quality depend on provider
    availability, model behaviour, network access, and API limits.
-   Generated games run in a separate browser tab and may be affected by
    popup or download restrictions.

## License

No licence has been specified for this project. Add a `LICENSE` file
before distributing it if you want to grant others explicit reuse
permissions.
