Hier wird die API beschrieben, die der Backend-Server zur Verfügung stellt:

## User

> /user/<userid>[?update=[password|display_name|total_score]]

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt Daten zum Nutzer zur userid zurück |
| POST | xxx | password | fügt einen neuen Nutzer mit userid und password hinzu |
| UPDATE | update=password | new_password, old_password | ändert das Passwort des Nutzer userid zum new_password, wenn ol_password zum aktuellen Passwort passt |
| UPDATE | update=display_name | display_name | ändert den Anzeigenamen |
| UPDATE | update=total_score | score | addiert score zum Globalen-Score von userid |

## Session

> /session

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt alle Sessions zurück |

> /session/<session_name>[?update=[add-user|set-score|close]]

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt Session mit session_name zurück |
| POST | xxx | category, private (bool), password, run-time(int) | erstellt Session mit session_name und einer Laufzeit von run-time in Stunden |
| PATCH | update=add-user | user, password | fügt einen Nutzer user zu einer Session mit Session-Passwort (password hinzu |
| PATCH | update=set-score | user, score | setzt den Session-Punktestand eines Nutzers user |
| PATCH | update=close | user | schließt Session, wenn User Session-Admin