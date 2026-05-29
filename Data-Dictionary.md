### Database Data Dictionary: `GameReviews.db`

#### 1. Table: `USERS`
Stores registered user accounts, profiles, and encrypted credentials.

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique identifier automatically assigned to each user. |
| `username` | TEXT | NOT NULL, UNIQUE | The unique display name / handle used by a user to log into the application. |
| `password` | TEXT | NOT NULL | Salted cryptographic hash string representing the user's password (generated via Werkzeug). |

---

#### 2. Table: `GAMES`
Tracks the games catalog available for users to select, view, and review.

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Internal system primary key identifying each specific row. |
| `game_id` | INTEGER | NOT NULL | Global index/catalog tracking ID used for external asset or API referencing. |
| `Title` | TEXT | NOT NULL | The official display name of the video game (e.g., "Elden Ring"). |
| `Genre` | TEXT | NOT NULL | The primary taxonomy/gameplay style tag assigned to the game (e.g., "RPG"). |

---

#### 3. Table: `REVIEWS`
Stores individual review texts, numerical metrics, and metadata submitted by application users.

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | INTEGER | PRIMARY KEY, AUTOINCREMENT | Unique tracking serial value assigned to each distinct review text entry. |
| `game_id` | INTEGER | FOREIGN KEY -> `GAMES(id)` | Maps and locks the submitted review card directly to its parent game entity. |
| `user_id` | INTEGER | FOREIGN KEY -> `USERS(id)` | Bridges and attributes authorship tracking back to the posting user's record. |
| `date` | TEXT | NOT NULL | Timestamp date text tracking when the user drafted/submitted the post (`YYYY-MM-DD`). |
| `review_text` | TEXT | NOT NULL | The core narrative text paragraph detailing the player's written opinions and feedback. |
| `rating` | INTEGER | NOT NULL, CHECK (1-5) | Numeric integer score evaluation defining the visual star assets (1 to 5 stars). |
| `total_hours_played`| REAL | NOT NULL | Precision float rating reflecting the user's total career play-time metric (e.g., `42.5`). |