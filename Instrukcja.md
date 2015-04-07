## Spis treści
- [Przygotowanie](#przygotowanie)
- [Konfiguracja](#konfiguracja)
- [Rozpoczęcie z Gii](#rozpocz%C4%99cie-z-gii)
  - [Tworzenie modeli](#1-tworzenie-modeli)
  - [Tworzenie kontrolerów](#2-tworzenie-kontroler%C3%B3w)
- [Wyjaśnienie pojęć](#wyja%C5%9Bnienie-poj%C4%99%C4%87)

***

## Przygotowanie
> **Elementy, które przygotujemy:**
 - Serwer HTTP w tym wypadku Apache2, dostępny w ramach UsbWebServer
 - Interpreter PHP w wesji min 5.4, dostępny w ramach UsbWebServer
 - Serwer baz danych MySQL, dostępny w ramach UsbWebServer
 - Narzędzie PHPMyAdmin umożliwiające zarządzanie bazami danych na serwerze MySQL, dostępne w ramach UsbWebServer
 - Szkielet aplikacji Yii 2.0

1. Należy przygotować http server zawierający interpreter PHP w wersji min. 5.4
  1. Pobieramy UsbWebServer w wersji 5.6 (wersja ta zawiera PHP w wersji 5.4.17, co wystarczy do wykonania naszej aplikacji)
  1. Wypakowujemy :package: plik z serwerem w dowolnym miejscu (zaleca się aby nazwa folderu nie zawierała spacji, a pełna ścieżka była jak najkrótsza)
  1. Uruchamiamy usbwebserver.exe, wybieramy język
  1. Na zakładce Settings/Ustawienia zmieniamy port serwera baz danych z 3307 na 3306 (tj. domyślny port dla serwera MySQL)
  1. Zatwierdzamy zmiany przyciskiem Save/Zapisz (serwer powinien się zrestartować, zajmuje to zwykle mniej niż sekundę)
1. Należy pobrać i rozpakować szkielet aplikacji Yii 2.0
  1. Pobieramy "Yii 2 with advanced application template" ze strony :globe_with_meridians: http://www.yiiframework.com
  1. Wypakowujemy :package: archiwum zawierające szkielet aplikacji (można użyć programu 7-zip lub innego)
  1. Przenosimy wypakowany folder (tj. advanced), do folderu odpowiedzialnego za przechowywanie stron 
internetowych (tj. :file_folder: katalog root w folderze z serwerem)
1. Należy stworzyć strukturę bazy danych na wybranym serwerze baz danych (w tej instrukcji będziemy używać MySQL dostarczonego z serwerem UsbWebServer)
  - Do stworzenia struktury bazy danych MySQL można użyć narzędzia phpmyadmin, które jest wbudowane w serwer UsbWebServer. Aby je uruchomić, wystarczy wybrać przycisk PHPMyAdmin z panelu zarządzania serwerem.

***

## Konfiguracja
> :exclamation: **Założenia:**
 - Folder zawierający serwer nazywa się **MojSerwer** i jest na dysku C:\\.
 - Został zmieniony domyślny port MySQL z 3307 na **3306**.
 - Został zmieniony domyślny port HTTP z 8080 na **8088**.
 - Folder zawierający szkielet aplikacji nazywa się **Aplika** i jest w katalogu :file_folder: C:\\**MojSerwer**\\root.
 - Dalszy ciąg instrukcji będzie zakładał, że obecnie przebywamy w katalogu z naszą aplikacją (tj. :file_folder: C:\\**MojSerwer**\\root\\**Aplika**).
 - Adres pod jakim jest dostępna aplikacja to :globe_with_meridians: http://localhost:**8088**/**Aplika**.

1. Sprawdzamy czy na pewno nasz serwer spełnia wszystkie **podstawowe** wymagania Yii.
  1. W tym celu otwieramy stronę :globe_with_meridians: http://localhost:**8088**/**Aplika**/requirements.php
  1. Na stronie powinien zostać wyświetlony komunikat w ramce _"Your server configuration satisfies the minimum requirements by this application."_
  1. :no_entry: W przypadku błędu dostaniemy jego opis w czerwonej ramce. Jest to równoznaczne z brakiem możliwości użycia Yii na tym serwerze.
  1. :warning: Pozostałe ostrzeżenia nie są istotne dla naszej aplikacji, dotyczą często modułów wspierających języki Chiński, Japoński czy Rosyjski.
1. Konfigurujemy dostęp do serwera baz danych
  1. Otwieramy plik zawierający konfigurację połączenia (tj. :file_folder: environments\\dev\\common\\config\\main-local.php)
  1. Wpisujemy nazwę naszej bazy danych, nazwę użytkownika oraz hasło. (**info** jeśli używamy serwera UsbWebServer, to domyślny użytkownik i hasło są wypisane na stronie logowania do phpmyadmin)
  1. Zapisujemy plik z konfiguracją
1. Inicjalizujemy środowisko w aplikacji
  1. Otwieramy konsolę (terminal/cmd)
  1. Przechodzimy do :file_folder: katalogu z aplikacją
  1. Definiujemy położenie pliku **php.exe**
    - ``set PHP_COMMAND=C:\MojSerwer\php\php.exe``
  1. Uruchamiamy skrypt init.bat poleceniem
    - ``init.bat``
  1. Wybieramy środowisko projektowe (tj. Development)
    - ``0``
  1. Zatwierdzamy wybór
    - ``yes``
1. Sprawdzamy czy środowisko zostało poprawnie zainicjowane poprzez otworzenie naszej strony z aplikacją w przeglądarce
  - :globe_with_meridians: http://localhost:**8088**/**Aplika**/frontend/web/

***

## Rozpoczęcie z Gii
### 1. Tworzenie modeli
> Modele będziemy tworzyć przy pomocy narzędzia Gii, którego dokumentacja jest na stronie http://www.yiiframework.com/doc-2.0/guide-tool-gii.html

1. Otwieramy naszą ulubioną przeglądarkę
1. Przechodzimy na stronę: :globe_with_meridians: http://localhost:**8088**/**Aplika**/frontend/web/?r=gii
1. Wybieramy **Model Generator**
1. Podajemy nazwę tabeli dla której chcemy wygenerować model (pole **Table Name**)
  - Można użyć znaku * aby wygenerować wszystkie modele
1. Poprawiamy przestrzeń nazw na **common\\models** (pole **Namespace**)
1. Zaznaczamy pole **Enable I18N**, jeśli chcemy aby nasza aplikacja obsługiwała wiele języków
1. Następnie klikamy przycisk **Preview**, celem wygenerowania podglądu zmian
 - Po wygenerowaniu podglądu mamy możliwość podejrzenia pliku poprzez kliknięcie w jego nazwę
1. Zmiany zatwierdzamy klikając **Generate**

### 2. Tworzenie kontrolerów
> Kontrolery będziemy tworzyć przy pomocy narzędzia Gii, którego dokumentacja jest na stronie http://www.yiiframework.com/doc-2.0/guide-tool-gii.html

1. Otwieramy naszą ulubioną przeglądarkę
1. Przechodzimy na stronę: :globe_with_meridians: http://localhost:**8088**/**Aplika**/frontend/web/?r=gii
1. Wybieramy "CRUD Generator"
1. Podajemy pełną nazwę modelu (pole **Model Class**)
  - np. ```common\models\Samolot```
1. Wpisujemy nazwę modelu wyszukiwania (pole **Search Model Class**)
  - np. ```common\models\SamolotSearch``` lub ```frontend\models\SamolotSearch```
  - :information_source: Model wyszukiwania zostanie utworzony automatycznie
  - :information_source: To pole jest opcjonalne
1. Podajemy pełną nazwę kontrolera (pole **Controller Class**)
  - np. ```frontend\controllers\SamolotController```
1. Zaznaczamy pole **Enable I18N**, jeśli chcemy aby nasza aplikacja obsługiwała wiele języków
1. Następnie klikamy przycisk **Preview**, celem wygenerowania podglądu zmian
 - Po wygenerowaniu podglądu mamy możliwość podejrzenia pliku poprzez kliknięcie w jego nazwę
1. Zmiany zatwierdzamy klikając **Generate**

***

## Wyjaśnienie pojęć
### Środowiska aplikacji
W naszej aplikacji są dwa środowiska (rodzaje konfiguracji). Production (prod) - środowisko produkcyjne, gdy publikujemy naszą aplikację oraz Development (dev) - środowisko projektowe, gdy dopiero tworzymy nasz projekt.

### Model
Klasa zawierająca definicję pewnej struktury danych. Może reprezentować rekord tabeli z bazy danych. Głównym zadaniem jest składowanie danych oraz weryfikacja tych danych.
- :green_book: Więcej informacji: http://www.yiiframework.com/doc-2.0/guide-structure-models.html

### Kontroler
Klasa zawierająca zbiór funkcji nazywanych akcjami. Akcje odpowiadają za pobieranie i przetwarzanie danych w aplikacji. Dodatkowo wynikiem działania, każdej z akcji powinno być zlecenie wyświetlenia określonego widoku, bądź przekierowanie na inną stronę. Odpowiada również za przekazanie danych do widoku w postaci modeli, bez którego niemożliwe jest wyświetlenie danych z bazy danych.
- :green_book: Więcej informacji: http://www.yiiframework.com/doc-2.0/guide-structure-controllers.html

### Widok
Plik PHP zawierający kod HTML połączony ze wstawkami z języka PHP (tj. elementami kodu ujętymi w znaczniki ```<?php``` ```?>``` lub ```<?=``` ```?>```. Umożliwia wyświetlenie danych z modeli na stronie internetowej.
- :green_book: Więcej informacji: http://www.yiiframework.com/doc-2.0/guide-structure-views.html