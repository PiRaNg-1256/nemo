# Nemo

## Description
Nemo is a campus lost-and-found web application built with **Flask** and **SQLite**. It helps students report lost or found items, look for possible matches, send claim messages, and lets campus admins manage listings in one place.

## Features and Usage
* **Browse, search, and filter** open lost/found items by keyword, type (`lost` or `found`), and category on the home page (`/`).
* **Report an item** at `/report` (lost or found). After submitting, you receive an **8-character secret code**—save this code so you can manage your post later.
* **View item details and possible matches** at `/items/<id>`.
* **Submit a claim message** on an open item at `/items/<id>/claim`.
* **Manage an item** at `/items/<id>/manage` using its secret code to view submitted claims or mark the item as returned.
* **Public JSON API** at `/api/items` (supports the same `kind`, `category`, and `q` query filters).
* **PIN-protected admin dashboard** at `/admin` to view claim counts, delete items (`/admin/items/<id>/delete`), and export all items as CSV (`/admin/export.csv`).

## Setup (from a fresh laptop)
1. **Clone the repository and enter the folder:**
   ```bash
   git clone [https://github.com/PiRaNg-1256/nemo.git](https://github.com/PiRaNg-1256/nemo.git)
   cd nemo