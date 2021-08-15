Penambahan Module Baru
====
1. Bikin direktori baru di dalam direktori src. Misalnya untuk modul ```Foo```:
```sh
$ mkdir src/Foo
```

2. Tambahkan class baru di dalam direktori tersebut di atas dengan menggunakan ****ModuleInterface*** dan *ModuleTrait*:

```php
namespace EOffice\Foo;

use EOffice\Contracts\Support\ModuleInterface;
use EOffice\Core\ModuleTrait;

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
    EOffice\Resource\ResourceModule,
    ...
    EOffice\Foo\FooModule::class,
]
```

Penambahan model baru
====

1. Buat unit tests untuk model baru tersebut:
```php
// file: tests/unit/Foo/Model/Bar.php

namespace Tests\EOffice\Foo\Model;

use EOffice\Testing\TestCase;


class Bar extends TestCase
{
    use InteractsWithResourceProperties;

    public function getTestProperties()
    {
    }
}
```
