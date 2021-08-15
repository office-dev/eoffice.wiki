# Penambahan Module Baru

1. Bikin direktori baru di dalam direktori src. Misalnya untuk modul ```Foo```:
```sh
$ mkdir src/Foo
```

2. Tambahkan class baru di dalam direktori tersebut di atas dengan menggunakan ****ModuleInterface*** dan *ModuleTrait*:

```php
namespace EOffice\Foo;

use EOffice\Contracts\Support\ModuleInterface;
use EOffice\Core\Application\ModuleTrait;

// Modul harus menggunakan interface ModulE Interface
class FooModule implements ModuleInterface
{
    // Module Harus menggunakan ModuleTrait
    use ModuleTrait;
}

```

3. Daftarkan module baru tersebut ke dalam file ```config/modules.php```:
```php
return [
    EOffice\User\UserModule::class,
    EOffice\Passport\PassportModule::class,
    EOffice\Resource\ResourceModule::class,
    EOffice\Organization\OrganizationModule::class,
    EOffice\Foo\FooModule::class,
]
```

# Penambahan Model Baru

1. Buat unit tests untuk model baru tersebut. Misalnya saja untuk model baru di dalam Module ```Foo```, dengan nama model ```Bar```:
```php
// file: tests/unit/Foo/Model/BarTest.php

namespace Tests\EOffice\Foo\Model;

use EOffice\Foo\Model\Bar;
use EOffice\Testing\TestCase;
use EOffice\Testing\Concerns\InteractsWithResourceProperties;

/**
 * @covers \EOffice\User\Model\User
 */
class BarTest extends TestCase
{
    // gunakan InteractsWithResourceProperties untuk memudahkan pengetesan properti
    use InteractsWithResourceProperties;

    public function getPropertiesToTests(): array
    {
         return [
             // test property nomor
             ['nomor', 'contoh-nomor],
             ['tanggalMasuk', new \DateTimeImmutable()],
             ['tanggalSurat', new \DateTimeImmutable()],
             ['perihal', 'contoh perihal']
         ]
    }

    protected function getResourceClassName(): string
    {
        return Bar::class;
    }
}
```

***Jangan lupa*** untuk menambahkan fungsi ```getResourceClassName``` dengan mereturn nama kelas model yang sedang di tes.

2. Buat class baru di dalam direktori model:
```php
// file: src/Foo/Model/Bar.php

namespace EOffice\Foo\Model;

class Bar
{
    protected string $id;
    protected string $nomor;
    protected ?\DateTimeInterface $tanggalMasuk = null;
    protected ?\DateTimeInterface $tanggalSurat = null;
    protected string $perihal = null;
}

```
Jika anda menggunakan **phpstorm** gunakan fasilitas **Getters and Setters** dengan menekan tombol ```alt``` + ```insert```


3. Pastikan Unit Tests untuk model anda berhasil:
```php
$ php ./vendor/bin/phpunit tests/unit/Foo/Model/BarTest.php
```

4. Agar dapat dikenali oleh ```doctrine```, konfigurasikan model anda dengan format xml:
```xml
<!-- file: src/Foo/Resources/doctrine/Bar.orm.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<doctrine-mapping xmlns="http://doctrine-project.org/schemas/orm/doctrine-mapping"
                  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                  xsi:schemaLocation="http://doctrine-project.org/schemas/orm/doctrine-mapping
                  http://doctrine-project.org/schemas/orm/doctrine-mapping.xsd">

    <entity name="EOffice\Foo\Model\Bar">
        <id name="id">
            <generator strategy="UUID"/>
        </id>
        <field name="nomor"/>
        <field name="tanggalMasuk" type="datetime"/>
        <!-- dst -->
    </entity>
</doctrine-mapping>
```