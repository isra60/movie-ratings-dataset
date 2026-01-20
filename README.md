# Movie Ratings Dataset

Public dataset of movie ratings for personal use.

## 📦 Latest Release

Download the latest dataset from [Releases](https://github.com/USER/movie-ratings-dataset/releases/latest):

- `ratings.sqlite` - SQLite database with movie ratings
- `manifest.json` - Metadata and verification info

## 📊 Dataset Schema

```sql
CREATE TABLE ratings (
    tmdb_id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    rating REAL NOT NULL,
    updated_at INTEGER NOT NULL  -- Unix timestamp
);
```

## 🚀 Usage

### Flutter/Dart

```dart
import 'package:sqflite/sqflite.dart';

final db = await openDatabase('ratings.sqlite');
final result = await db.query(
  'ratings',
  where: 'tmdb_id = ?',
  whereArgs: ['27205'],
);
```

### Python

```python
import sqlite3

conn = sqlite3.connect('ratings.sqlite')
cursor = conn.cursor()
cursor.execute('SELECT * FROM ratings WHERE tmdb_id = ?', ('27205',))
```

## 📝 Updates

Check `manifest.json` for the latest version and SHA256 hash.

## ⚠️ License

This dataset is for personal use only. Do not redistribute.
