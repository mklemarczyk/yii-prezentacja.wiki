## Przygotowanie
1. Należy przygotować http server zawierający interpreter PHP w wersji min. 5.4
  1. Pobieramy UsbWebServer w wersji 5.6 (wersja ta zawiera PHP w wersji 5.4.17, co wystarczy do wykonania naszej aplikacji)
  1. Wypakowujemy plik z serwerem w dowolnym miejscu (zaleca się aby nazwa folderu nie zawierała spacji, a pełna ścieżka była jak najkrótsza)
  1. Uruchamiamy usbwebserver.exe, wybieramy język
  1. Na zakładce Settings/Ustawienia zmieniamy port serwera baz danych z 3307 na 3306 (tj. domyślny port dla serwera MySQL)
  1. Zatwierdzamy zmiany przyciskiem Save/Zapisz (serwer powinien się zrestartować, zajmuje to zwykle mniej niż sekundę)
1. Należy pobrać i rozpakować szkielet aplikacji Yii 2.0
  1. Pobieramy "Yii 2 with advanced application template" ze strony http://www.yiiframework.com
  1. Wypakowujemy archiwum zawierające szkielet aplikacji (można użyć programu 7-zip lub innego)
  1. Przenosimy wypakowany folder (tj. advanced), do folderu odpowiedzialnego za przechowywanie stron 
internetowych (tj. katalog root w folderze z serwerem)
1. Należy stworzyć strukturę bazy danych na wybranym serwerze baz danych (w tej instrukcji będziemy używać MySQL dostarczonego z serwerem UsbWebServer)
  - Do stworzenia struktury bazy danych MySQL można użyć narzędzia phpmyadmin, które jest wbudowane w serwer UsbWebServer. Aby je uruchomić, wystarczy wybrać przycisk PHPMyAdmin z panelu zarządzania serwerem.

## Konfiguracja
> **Założenia:** Folder zawierający serwer nazywa się **MojSerwer** i jest na dysku C:\\. Został zmieniony domyślny port MySQL z 3307 na **3306**. Został zmieniony domyślny port HTTP z 8080 na **8088**. Folder zawierający szkielet aplikacji nazywa się **Aplika** i jest w katalogu C:\\**MojSerwer**\\root. Dalszy ciąg instrukcji będzie zakładał, że obecnie przebywamy w katalogu z naszą aplikacją (tj. C:\\**MojSerwer**\\root\\**Aplika**). Adres pod jakim jest dostępna aplikacja to http://localhost:**8088**/**Aplika**.

1. Konfigurujemy dostęp do serwera baz danych
  1. **Dla MySQL**
    1. Otwieramy plik 

## Rozpoczęcie