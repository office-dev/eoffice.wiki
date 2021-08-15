Penambahan Module Baru
====
1. Bikin direktori modul di direktori src. Misalnya untuk modul ```Foo```:
```sh
$ mkdir src/Foo
```

2. Tambahkan class baru di dalam direktori tersebut di atas dengan menggunakan *ModuleInterface* dan *ModuleTrait*:

```php
namespace EOffice\Foo;

use EOffice\Contracts\Support\ModuleInterface;
use EOffice\Core\ModuleTrait;

class FooModule implements ModuleInterface
{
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