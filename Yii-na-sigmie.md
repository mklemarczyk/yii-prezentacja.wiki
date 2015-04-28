### Możliwe jest skonfigurowanie swojego projektu na Sigmie
- W katalogu domowym, należy utworzyć folder **public_html**.
- W folderze public_html należy umieścić folder z projektem (e.g. folder o nazwie advanced)
- Pobrać z repo skrypt `yii_chmod.sh`, nadać mu prawa do wykonywania 700 i uruchomić (`./yii_chmod.sh`).
- Projekt jest dostępny pod adresem: `http://sigma.inf.ug.edu.pl/~(login na sigmie)/advanced/`

### Konfiguracja bazy danych
- Należy poprawić dane dostępu do bazy danych w pliku `environments\dev\common\config\main-local.php`
- Zainicjować środowisko z terminala na sigmie, `./init`.
- :warning: Nie można polecenia `./init` wykonać przez WinSCP.
- Ponowanie uruchamiamy skrypt ustalający prawa do plików `yii_chmod.sh`

#### Przykładowa konfiguracja:
```php
        'db' => [
            'class' => 'yii\db\Connection',
            'dsn' => 'pgsql:host=localhost;dbname=(login na sigmie)',
            'username' => '(login na sigmie)',
            'password' => '(haslo na sigmie)',
            'charset' => 'utf8',
        ],
```

### Migracja bazy danych ma PostgeSQL (opcjonalnie)
- :green_book: http://www.yiiframework.com/doc-2.0/guide-db-migrations.html
- :blue_book: http://www.yiiframework.com/doc-2.0/yii-db-schema.html
- Tworzymy nowy plik w katalogu `console\migrations` o nazwie `m150101_185401_create_tables.php` (Można do tego celu użyć polecenia `./yii migration/create create_tables`, które utworzy dla nas plik migracji.

#### Definiujemy strukturę bazy danych zgodnie z formatem:
```php
<?php
use yii\db\Schema;
use yii\db\Migration;

class m150101_185401_create_tables extends Migration
{
    public function safeUp()
    {
        $this->createTable('{{użytkownik}}', [
            'id' => Schema::TYPE_PK,
            'imie' => Schema::TYPE_STRING . ' NOT NULL',
            'nazwisko' => Schema::TYPE_STRING . ' NOT NULL',
            'data_rejestracji' => Schema::TYPE_DATE . ' NOT NULL',
        ]);

        $this->createTable('{{post}}', [
            'id' => Schema::TYPE_PK,
            'tytul' => Schema::TYPE_STRING . ' NOT NULL',
            'tresc' => Schema::TYPE_TEXT,
            'uzytkownik_id' => Schema::TYPE_INTEGER,
        ]);
        
        $this->addForeignKey('FK_post_uzytkownik', '{{post}}', 'uzytkownik_id', '{{użytkownik}}', 'id');
    }

    public function safeDown()
    {
        $this->dropTable('{{post}}');
        $this->dropTable('{{użytkownik}}');
    }
}
```
- Aby uruchomić migrację należy uruchomić `./yii migrate`

:warning: Note: Instrukcja nie została jeszcze przetestowana. Proszę o komentarze w issue.