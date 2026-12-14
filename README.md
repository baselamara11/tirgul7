# תרגול 7: שרת ואפליקציה

שרת פתקים ב־FastAPI ואפליקציית Flutter שמדברת איתו. בתרגול הוספתי **מחיקת פתק**, גם בשרת וגם באפליקציה.

## מבנה התיקיות

| תיקייה | מה יש בה |
|---|---|
| `server/` | השרת (FastAPI). `main.py`, `run.py`, `requirements.txt` |
| `notes_app/` | אפליקציית Flutter. הקוד ב־`notes_app/lib/` |

## מה הוספתי

**R1 · השרת** (`server/main.py`)
נקודת קצה `DELETE /notes/{note_id}`:
- אם הפתק קיים: מוחקת אותו ומחזירה `200` עם `{"deleted": note_id}`.
- אם אין פתק כזה: מחזירה `404` עם `"אין פתק כזה"`.

**R2 · האפליקציה** (`notes_app/lib/api.dart`)
פונקציה `deleteNote(int id)` ששולחת `http.delete` לשרת, וזורקת שגיאה אם הסטטוס אינו `200`.

**R3 · האפליקציה** (`notes_app/lib/main.dart`)
- כפתור פח (`Icons.delete_outline`) בכל שורה ברשימה.
- הפונקציה `_delete` מוחקת בשרת, ורק אחרי הצלחה מסירה את הפתק מהמסך.
- אם השרת לא זמין: מופיעה הודעה "המחיקה נכשלה. השרת רץ?" והפתק נשאר.

## איך מריצים

**השרת**
```
cd server
py run.py        # Windows
python3 run.py   # Mac / WSL
```
Swagger: http://127.0.0.1:8000/docs

**האפליקציה** (כשהשרת רץ)
```
cd notes_app
flutter pub get
flutter run -d chrome
```
