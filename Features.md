# Jotty Feature History

This document lists all major features added since the app's initial baseline (v1.0.0 Stable Beta), organized by release version.

## **[1.9.2](https://github.com/fccview/jotty/releases/tag/1.9.2)**

** Features**
* **Archive:** Allow checklist/notes to be archived (only from sidebar from now). Once archived they will be available in `profile -> archive`
* **New settings:** Add settings in `profile->settings` to set how frequent you want autosave to happen. Autosave can still be disabled from the browser session settings modal, but also enabled/disabled persistently from your settings.

** New api endpoints**

`/api/note` - POST
`/api/user` - GET
`/api/{username}/user` - GET (only for Admin)
`/api/categories` - GET


## **[1.9.1](https://github.com/fccview/jotty/releases/tag/1.9.1)**

* **Security Update:** Keep image/file/video cache on private for private serving data and keep it public for truly public image (e.g. favicon)

## **[1.9.0](https://github.com/fccview/jotty/releases/tag/1.9.0)**

**Notes & Editor Features**
* **Image and File Paste:** Allows copying and pasting of images and files from the clipboard into the editor.
* **Image and File Drag/Drop:** Allows drag and drop of images and files directly into the editor.
* **Video Embedding (Beta):** Added a 'Videos' tab to the file upload and allows **embedding of videos** within notes.
* **Public Video Support:** Added `SERVE_PUBLIC_VIDEOS=yes` environment variable to enable videos in public notes (security feature).
* **Image Resizing:** Clicking on images shows an overlay to **resize** them.
* **Text Colour Extension:** Added text colour formatting options to the editor.
* **Advanced Table Options:** Added advanced table features, including shortcuts and a toolbar for manipulation.
* **Slash Command Extension:** Allows typing `/` in the editor to quickly select an action.
* **Quick Edit Bubble:** Selecting text shows a bubble for on-the-fly editing options.
* **Filterable Notes Page:** Added a dedicated page (`/notes`) to view and **filter all notes**.
* **Default Editor Setting:** Users can choose their **default editing view** (view or edit mode).
* **View Mode Setting:** Users can set a note to **open in view mode** by default.

**Checklist & Task Management Features**
* **Checklist Children/Sub-Items:** Added the ability to create **checklist children** (sub-tasks).
* **Restyled Checklist View:** UI was updated to accommodate children.
* **Completed Task Filter:** Added a filter to the checklist view to **only show completed lists/tasks**.
* **Filterable Checklists/Tasks Pages:** Added dedicated pages (`/checklists`, `/tasks`) to view and **filter all lists and tasks**.
* **Subtasks and Description (Kanban):** Added **subtasks and task description** to Kanban items (beta).
* **Session Tracking Info (Kanban):** Shared items show last updated/user info and user avatars in time sessions.
* **Manual Session Time:** Added the ability to **manually enter session time** (in minutes) to tasks.

**General & UI/UX Features**
* **New Version Notification:** Added a prompt to **notify users of new versions**.
* **Version Visibility:** Shows the latest version on the login/registration screen and admin panel.
* **Pinning to Homepage:** Added the ability to **pin checklists/notes to the homepage**.
* **Pinned Item Re-ordering:** Pinned checklists/notes can be **re-ordered by drag/drop** on desktop.
* **Max Upload Size:** Allows the admin to set the **maximum file upload size** in admin settings.

## **[1.8.1](https://github.com/fccview/jotty/releases/tag/1.8.1)**
* Added **compact mode toggle for notes** in the settings modal.
* New users can **choose a persisting theme** that stays across multiple sessions.
* Ability to set the **initial landing page** (Notes, Checklist, or Last Visited).
* Option to choose if a note's table should be saved as **HTML or Markdown**.


## **[1.8.0](https://github.com/fccview/jotty/releases/tag/1.8.0)**
* **Rebranding:** Application name changed from rwMarkable to **Jotty!**.
* **Web Presence:** Launched a **new website** (jotty.page).
* Added **new themes/logo** (including fccview and b/w themes).
* Added **legacy themes** for rwMarkable lovers.
* Show **note/checklist title in the browser tab title**.
* Ability to **change the font within notes**.


## **[1.7.0](https://github.com/fccview/jotty/releases/tag/1.7.0)**
* Added the ability to use the **Tab key in a codeblock** (like an IDE).
* **Unlimited sub list items** by tabbing in the editor.
* Added **Masonry layout for latest notes**.
* Ability to **enable/disable markdown preview** from settings (for Masonry layout).
* Added a **whole range of keyboard shortcuts** for the app and note editors.
* Added support for **custom syntax**.
* Added a **Help icon to the header** that opens a modal with tutorials.


## **[1.6.0](https://github.com/fccview/jotty/releases/tag/1.6.0)**
* **Security:** Added environment variables (SERVE_PUBLIC_IMAGES, SERVE_PUBLIC_FILES) to **control public access to uploaded files/images** on shared notes.
* **Export:** **Export checklists/notes/users or the entire data folder** (via UI).
* **Mobile Experience:** **Improved overall mobile layout** to look and feel more like a native app.
* **Mobile UI:** **Open sidebar swiping** from left to right on mobile (toggleable).
* **Profile:** **Enhanced profile** with **avatar upload feature** and display.
* **API:** **Export API implementation** for programmatic data export.


## **[1.5.1](https://github.com/fccview/jotty/releases/tag/1.5.1)**
* Allows **expand/collapse all categories** (quality of life improvement).
* **Kanban board improvements:** timer persists if status is moved, reorder vertically, and drag/drop by grabbing the whole card.


## **[1.5.0](https://github.com/fccview/jotty/releases/tag/1.5.0)**
* **Organization:** Added **subfolder functionality** for both notes and categories.
* **Organization:** **Reorder notes within categories** with drag/drop.
* **Authentication:** **SSO Support (OIDC)** officially implemented (tested with Authentik & Auth0).
* **UI/UX:** Ability to **resize the sidebar** on a device-by-device basis.
* **PWA Customization:** Ability to **customize name/description/icon** for the PWA and Google search results (via settings).
* **Sharing:** Added **social share** for notes/checklists.
* **Backend:** On save, uses the **category/note title as the filename** to enhance reordering.


## **[1.4.0](https://github.com/fccview/jotty/releases/tag/1.4.0)**
* **Notes:** Improved code block on notes; now shows **syntax highlighting** and allows selecting common coding languages.
* **Notes:** Added **table component** to notes to create tables with an easy-to-use UI.
* **Notes:** Prompts to **save or discard a note** when navigating away from it.
* **Notes:** **Autosave notes** every 15 seconds (can be disabled via settings).
* **Notes:** Added **table of content** that can be toggled on/off on notes.
* **Notes:** Add **file uploader** to notes (not just images).
* **Checklists:** Ability to **edit/delete tasks** when in the **Kanban view** for checklists.
* **Checklists:** Added **check/uncheck all** to checklists.
* **Sharing:** Refactored sharing to allow **public sharing** on top of private sharing.
* **Admin:** Empowered admin to navigate to any checklist/note via the admin content section.
* **Customization:** Prioritized **custom emoji** if they override default ones.


## **[1.3.0](https://github.com/fccview/jotty/releases/tag/1.3.0)**
* **Checklists:** **Kanban board and simple time management** for checklists.
* **UI/UX:** Overall **UI cleanup** (more consistent spacing, restyle of checklist pages).


## **[1.2.0](https://github.com/fccview/jotty/releases/tag/1.2.0)**
* **Checklists:** Allow creating checklist items via **clipboard paste of big text lists**.
* **Notes:** Added **image support for notes** (both uploading and external links).
* **Notes:** Added **exporting notes as PDF**.
* **API:** Added **API support and API key generation/regeneration**.
* **Deployment:** Added **support for arm64**.
* **Deployment:** Added support for **specific pinned versions** and latest.


## **[1.1.0](https://github.com/fccview/jotty/releases/tag/1.1.0)**
* **Admin:** Added functionality to **change user passwords** from the admin dashboard.
* **UI/UX:** Added **toast notifications** on UI for some modal confirmation forms.