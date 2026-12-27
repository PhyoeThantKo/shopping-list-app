# Shopping List App

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)

A shopping list app for adding, viewing, and removing grocery items synced with Firebase Realtime Database, built while learning Dart & Flutter.

## Screenshots

| Grocery List | Add New Item |
|:---:|:---:|
| ![Grocery List](screenshots/grocery_list.png) | ![Add New Item](screenshots/new_item.png) |

## Features

- View groceries with color-coded categories and quantities
- Add new items using a validated form with name, quantity, and category dropdown
- Sync items with Firebase Realtime Database (`GET`, `POST`, `DELETE`)
- Return the newly created item to the list screen to avoid an extra `GET` request
- Swipe to delete items with optimistic UI updates and rollback on failure
- Loading and sending spinners, disabled buttons while submitting, and error handling

## What I Learned

New concepts I picked up while building this app:

| Concept | Used for |
|---|---|
| `Form`, `TextFormField`, `DropdownButtonFormField` | Building structured user input screens |
| `Map.entries` & `value: category.value` | Populating dropdown items from the categories map |
| `GlobalKey<FormState>` | Validating and resetting all form fields together |
| `onSaved` vs `onChanged` | Saving text/number fields and tracking dropdown selection |
| Passing data back (`Navigator.push` / `pop`) | Returning a newly added `GroceryItem` without an extra `GET` |
| HTTP `POST` (`http` & `dart:convert`) | Sending JSON grocery items to Firebase Realtime Database |
| HTTP `GET` & transforming JSON | Fetching saved items in `initState()` and mapping them to models |
| Loading & sending states | Showing spinners and disabling buttons during network calls |
| Error handling (`statusCode >= 400` & `try / catch`) | Catching server errors and network/DNS exceptions |
| HTTP `DELETE` & rollback | Optimistically removing swiped items and re-inserting them on error |

## Tech

- Flutter & Dart
- Firebase Realtime Database (REST API via `http` package)
- State management with `setState`

## Run It

```bash
git clone https://github.com/PhyoeThantKo/shopping-list-app.git
cd shopping-list-app
flutter pub get
flutter run
```
