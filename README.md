# ESP32_MFRC522_RFID_Alarm_mit_Anzeige_SSD1306
Liest die UID von RFIDs aus und die Blöcke 1 und 2, vergleicht sie und schaltet einen Alarm via GPIO an oder aus.
Auf dem Display wird ein RFID-Symbol angezeigt, bis ein RFID-Chip erkannt wurde.
Bei falscher UID wird Alarm ausgelöst, der Leser für eine einstellbare Zeit gesperrt und die Wartezeit wird im Display runtergezählt.
Bei richtiger UID und richtigen Daten in Block 1 und 2 wird der Alarm wieder ausgeschaltet.
