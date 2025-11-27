SQLite and JSON Practical

This Android application demonstrates how to retrieve person data in JSON format from an online API, display it, and store it locally using SQLite.

AIM

Develop an Android application that retrieves person data in JSON format from an internet API and stores the retrieved data in an SQLite database.

Features

Fetches person data from a remote JSON API.

Parses JSON data and displays it in a RecyclerView.

Stores fetched data into a local SQLite database.

Supports light and dark themes.

Lets users switch between:

Network data

Local SQLite data

Users can delete individual records from both the UI and SQLite database.

Theory
What is JSON Data?

JSON (JavaScript Object Notation) is a lightweight format for storing and transferring data. It uses key–value pairs and is widely used in APIs.
In Android, JSON data is typically handled using libraries like:

JSONObject

JSONArray

GSON / Moshi (optional)

JSON makes it easy to transport structured data from a server to an app.

What is SQLite?

SQLite is a lightweight, built-in database system used for storing structured data in Android apps.
It is:

Local (stored inside the device)

Fast and efficient

Suitable for offline storage

In Android, SQLite is commonly managed using:

SQLiteOpenHelper

SQLiteDatabase

Why Store API Data in SQLite?

Storing API data locally allows the app to:

Work offline

Load data quickly

Avoid repeated network calls

Keep user data safe even after closing the app

How JSON–SQLite Workflow Works

App fetches JSON data from the internet.

JSON is parsed into Kotlin/Java model objects.

Parsed data is inserted into SQLite.

RecyclerView displays:

API data (fresh)

or SQLite data (local), based on user selection

How to Use
1. Launch the App

The app first loads data from the local SQLite database.

2. Fetch From Network

Tap “Nw Db” in the toolbar to get fresh JSON data from the API.
This data will:

Display on the screen

Be saved into SQLite

3. Fetch From SQLite

Tap “SQLite Db” in the toolbar to view previously stored data.

4. Delete a Record

Tap the trash icon next to any person’s entry to remove it from:

The list

The SQLite database
![image alt](https://github.com/sriramkrishnakadiyam/MAD_23012531027_PRACTICAL7/blob/021d392f0c6f8894dc4ab0de095e9c0861a4484e/Screenshot%202025-11-27%20144034.png)
