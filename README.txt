# Deployment Instructions (HTML/CSS/PHP Version)

This version of the project uses standard HTML, CSS, and JS. It is compatible with virtually all web hosting platforms, including cPanel, GoDaddy, Bluehost, etc.

## How to Deploy

1.  **Locate the Files**: All your website files are in the `client` folder.
    *   `index.html`
    *   `about.html`
    *   `contact.html`
    *   `collection.html`
    *   `css/` folder
    *   `js/` folder
    *   `images/` folder

2.  **Upload**:
    *   Log into your hosting control panel (e.g., cPanel).
    *   Open **File Manager**.
    *   Go to `public_html`.
    *   Upload all the files listed above.

## Using PHP

If you want to add backend functionality (like sending emails):
1.  Rename the `.html` files to `.php` (e.g., `contact.html` -> `contact.php`).
2.  You can now add PHP code inside `<?php ... ?>` tags.
3.  For example, to process the contact form, you can create a `contact_process.php` file on your server to handle the `POST` request.

## Editing Content

*   To change text or images, simply right-click the `.html` file and edit it with a text editor (Notepad, TextEdit, or VS Code).
*   To change colors or fonts, edit `css/style.css` or the Tailwind config inside the `<head>` of each file.
