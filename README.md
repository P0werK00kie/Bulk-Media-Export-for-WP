# 📦 Bulk Media Export for WordPress

**Select a bunch of files from your Media Library. Click one button. Get a single ZIP.**

WordPress makes it easy to upload hundreds of files and oddly hard to get them back out. Bulk Media Export fixes that: pick the images, PDFs, videos, audio or documents you want and download them all at once. No FTP, no hunting through `wp-content/uploads`, no clicking "Download" 200 times.

![WordPress](https://img.shields.io/badge/WordPress-5.0%2B%20%7C%20tested%20to%207.2-21759b?logo=wordpress)
![PHP](https://img.shields.io/badge/PHP-7.4%20%E2%80%93%208.5-777bb4?logo=php)
![License](https://img.shields.io/badge/license-MIT-green)

---

## ✨ Features

- 🖼️ **A dedicated Bulk Export screen** at **Media → Bulk Export**, with a thumbnail grid, checkboxes, search and a file-type filter.
- ⚡ **A "Download as ZIP" bulk action** right inside the regular Media Library.
- 📁 **Any file type works**: images, PDFs, audio, video, documents and more.
- 🔁 **No overwritten files**: if two files share a name, the copies are renamed automatically (`photo.jpg`, `photo-1.jpg`, …).
- 🔒 **Safe by default**: only users who can upload media (the `upload_files` capability) can export, and every request is nonce-protected.
- 🪶 **Lightweight**: plain PHP, vanilla JavaScript and CSS. No dependencies, no build step, no settings page.

---

## 🚀 Installation

Pick whichever method suits you. Both take about a minute.

### Option A: Upload through WordPress (easiest, no FTP needed)

1. On this GitHub page, click the green **Code** button, then **Download ZIP**.
   *Don't unzip it.* WordPress wants the ZIP file itself.
2. Log in to your WordPress admin and go to **Plugins → Add New Plugin**.
3. Click **Upload Plugin** at the top of the page.
4. Click **Choose File**, select the ZIP you downloaded (it will be named something like `Bulk-Media-Export-for-WP-main.zip`), then click **Install Now**.
5. When it finishes, click **Activate Plugin**.

That's it. Skip ahead to [Using it](#-using-it).

### Option B: Manual install (FTP, SFTP, SSH or Git)

1. Get the plugin files, either by:
   - **Git:**
     ```bash
     cd wp-content/plugins
     git clone https://github.com/P0werK00kie/Bulk-Media-Export-for-WP.git bulk-media-export
     ```
   - **Download:** click **Code → Download ZIP**, unzip it, and rename the folder from `Bulk-Media-Export-for-WP-main` to `bulk-media-export` (optional, but tidier).
2. Make sure the folder sits directly inside `wp-content/plugins/`, so the main file is at:
   ```
   wp-content/plugins/bulk-media-export/bulk-media-export.php
   ```
3. In WordPress, go to **Plugins**, find **Bulk Media Export** and click **Activate**.

> **Tip:** If the plugin doesn't appear in your list, the folder is probably nested one level too deep (e.g. `plugins/bulk-media-export/Bulk-Media-Export-for-WP-main/`). Move the files up so `bulk-media-export.php` is directly inside the plugin folder.

### Updating

Deactivate and delete the old version under **Plugins**, then install the new one with either option above. Your media is never touched, because the plugin only reads files.

---

## 🧭 Using it

### The Bulk Export screen (recommended)

1. Go to **Media → Bulk Export**.
2. Narrow things down with the **file-type filter** or the **search box** if you like.
3. Click thumbnails to select them. **Select all (loaded)** and **Select none** are there to save time, and **Load more** brings in older items (60 at a time).
4. Click **Export ZIP**. Your download starts straight away, named `media-export-YYYY-MM-DD-HHMMSS.zip`.

### From the Media Library

1. Go to **Media → Library** and switch to the **list view** (the ☰ icon near the top).
2. Tick the items you want.
3. Choose **Download as ZIP** from the **Bulk actions** dropdown and click **Apply**.

---

## 📋 Requirements

| | |
|---|---|
| **WordPress** | 5.0 or newer (tested up to 7.2) |
| **PHP** | 7.4 or newer (8.3+ recommended, up to 8.5) |
| **PHP extension** | `ZipArchive`, already enabled on almost every host |
| **User permission** | `upload_files` (Administrators, Editors and Authors have it by default) |

---

## ❓ FAQ

**I get "The PHP ZipArchive extension is required on this server."**
Your host has the `zip` PHP extension turned off. Most control panels (cPanel, Plesk and others) let you enable it under *PHP extensions*, or your host's support can switch it on in a few minutes.

**Very large exports time out or fail.**
The ZIP is built on your server before it downloads, so thousands of files or several gigabytes at once can hit your host's time or disk limits. Export in smaller batches, or ask your host to raise `max_execution_time`.

**Does it change or delete anything?**
No. It's read-only: it copies existing files into a temporary ZIP, sends it to you and then deletes the temporary file.

**Does it export resized thumbnails too?**
No, only the original uploaded file for each item.

**Who can use it?**
Anyone with the `upload_files` capability, the same permission WordPress uses for the Media Library itself. Everyone else gets a permission error.

---

## 🗂️ Project structure

```
bulk-media-export/
├── bulk-media-export.php     # Plugin bootstrap
├── includes/
│   ├── bulk-action.php       # Media Library "Download as ZIP" bulk action
│   ├── export.php            # Shared ZIP-building download handler
│   └── picker-page.php       # Bulk Export admin page + AJAX media listing
└── assets/
    ├── picker.css            # Bulk Export page styles
    └── picker.js             # Bulk Export page behavior (grid, selection, export)
```

---

## 🤝 Contributing

Found a bug or have an idea? [Open an issue](https://github.com/P0werK00kie/Bulk-Media-Export-for-WP/issues) or send a pull request. Contributions are welcome.

## 📄 License

Released under the [MIT License](LICENSE).
