Hier wird die API beschrieben, die der Backend-Server zur Verfügung stellt:

## User

> /user/<user_id>[?update=[password|display_name|total_score]]

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt Daten zum Nutzer zur user_id zurück |
| POST | xxx | password, token, display_name | fügt einen neuen Nutzer mit user_id, password, display_name und Token des aktuellen Gerätes hinzu |
| PATCH | update=password | new_password, old_password | ändert das Passwort des Nutzer userid zum new_password, wenn ol_password zum aktuellen Passwort passt |
| PATCH | update=display_name | display_name | ändert den Anzeigenamen |
| PATCH | update=total_score | score | addiert score zum Globalen-Score von userid |

> /user/<user_id>/login

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| PATCH | xxx | password, token | zum Einloggen eines Users mit user_id (User wird automatisch an allen anderen Geräten ausgeloggt) |

> /user/<user_id>/logout

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| PATCH | xxx | xxx | zum Ausloggen eines Users mit user_id |

> /user/<user_id>/<geräte_token>

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | Checkt, ob User mit user_id zum Geräte-Token passt |

## Session

> /session

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt alle Sessions zurück |

> /session/by_user/<session_id>

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt zwei Session-Listen zurück: sessions_i_participate, sessions_to_participate |

> /session/result/<session_id>

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt die Ergebnisse der Session mit den Display-Name zurück |

> /session/<session_id>[?update=[add-user|set-score|close]]

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt Session mit session_id zurück |
| POST | xxx | category, private (bool), password, run-time(int), user | erstellt eine session mit Namen (session_id) (nur hier wird der Name der Session zum ansprechen genutzt) und einer Laufzeit von run-time in Stunden und einem Admin user |
| PATCH | update=add-user | user, password | fügt einen Nutzer user zu einer Session mit Session-Passwort (password) hinzu |
| PATCH | update=set-score | user, score | setzt den Session-Punktestand eines Nutzers user |
| PATCH | update=close | user | schließt Session, wenn User Session-Admin

## Category

> /category

| HTTP-Verb | Query | Body-Felder (form-data) | Beschreibung |
| ------------- |------------- | ------------- | ------------- |
| GET | xxx | xxx | gibt alle Kategorien zurück |

# Fehler- und Status-Codes

Beschreibung der Codes für Fehler- und Statusmeldungen.

## User

**Nachrichten**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| PW_CHANGED_SUCCESS | pw_changed_success | Passwort wurde geändert |
| DISPLAY_NAME_CHANGED_SUCCESS | display_name_changed_success | Anzeigename wurde geändert |
| SCORE_ADDED_SUCCESS | score_added_success | Score zum Userscore addiert |
| USER_REGISTERED_SUCCESS | user_registered_success | User wurde registriert |
| USER_LOGIN_SUCCESS | user_login_success | User hat sich erfolgreich eingeloggt |
| USER_LOGOUT_SUCCESS | user_logout_success | User hat sich erfolgreich ausgeloggt |
| USER_TOKEN_CORRECT | user_token_correct | User und Geräte-Token stimmen überein |

**Fehler**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| NOT_EXISTING_USER | not_existing_user | User existiert nicht |
| NO_DISPLAY_NAME | no_display_name | User hat keinen Anzeigenamen |
| NO_PW | no_pw | Kein Passwort übergeben |
| OLD_PW_MISMATCH | old_pw_missmatch | Passwort stimmt nicht mit altem Passwort überein |
| NO_VALID_UPDATE_PARAM | no_valid_update_param | Kein gültiger Parameter in der Anfrage |
| USER_ALREADY_EXISTING | user_already_existing | User kann nicht registriert werden -> existiert bereits |
| USER_TOKEN_NOT_CORRECT | user_token_not_correct | User und Geräte-Token stimmen nicht überein |

## Session

**Nachrichten**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| USER_ADDED_SUCCESS | user_added_success | User wurde der Session hinzugefügt |
| SCORE_SET_SUCCESS | score_set_success | Session Punktestand des Users gesetzt |
| SESSION_CREATED_SUCCESS | session_created_success | Session wurde erstellt |

**Fehler**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| NO_MATCHING_CATEGORY | no_matching_categroy | Übergebene Kategorie existiert nicht |
| TYPE_MISMATCH | type_missmatch | Ein falscher Datentyp wurde übergeben |
| TOO_MANY_QUESTIONS | too_many_questions | Die maximal erlaubte Anzahl von Fragen wurde überschritten |
| NO_PW_FOR_PRIVATE_SESSION | no_pw_for_private_session | Es wurde kein Passwort für eine private Session vergeben |
| PERMISSION_DENIED | permission_denied | Zugriff verweigert |
| USER_NOT_FOUND | user_not_found | Nutzer konnte nicht gefunden werden |
| SESSION_ALREADY_CLOSED | session_already_closed | Session ist bereits geschlossen |

## Fragen

**Fehler**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| ANSWER_COUNT_INVALID | answer_count_invalid | Die Anzahl der falschen Antworten ist nicht korrekt |

## Kategorien

**Nachrichten**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| CATEGORY_ADDED_SUCCESS| category_added_success| Kategorie wurde erfolgreich hinzugefügt |

**Fehler**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| CATEGORY_ALREADY_EXISTS| category_exits_already| Kategorie, die hinzugefügt werden soll, existiert bereits |

## User und Session

**Fehler**

| Name | Code | Beschreibung |
| ---- | ---- | ------------ |
| PW_MISMATCH | pw_missmatch | Das eingegebene Passwort ist nicht korrekt |