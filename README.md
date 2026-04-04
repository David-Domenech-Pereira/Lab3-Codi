# Lab 3 – Data Store (QueryBuilder, Caché APCu i Redis) - Solució

Aqui el codi solucionat dels exercicis pas a pas.

El codi que heu de fer servir el teniu aquí: https://github.com/Sistemes-de-comerc-electronic/Lab3

Al moodle veureu un enllaç per Github Classroom on us farà una versió del codi que heu de fer servir. No és el codi final, sinó el codi que heu de modificar per fer els exercicis.

---

## Fer consultes a BD

Totes les consultes que es facin a BD s'han de posar dins dels repositoris de les diferents entitats.

### QueryBuilder

Symfony fa servir un mecanisme que es diu **QueryBuilder**, que ens permet fer consultes directament sobre els atributs dels objectes, sense pensar en les taules.

Exemple: volem obtenir els cotxes amb `id > 1`.

Al `CarRepository.php`:

```php
public function findCarsWithIdGreater(int $value): array
{
    $qb = $this->createQueryBuilder('c');
    $qb->where($qb->expr()->gt('c.id', ':value'));
    $qb->setParameter('value', $value);
    return $qb->getQuery()->getResult();
}
```

> Per conveni els mètodes dins dels repositoris comencen amb `find...()`.

Al controlador:

```php
#[Route('/hello/demo', name: 'app_hello_demo')]
public function helloDemo(): Response
{
    $allCars = $this->carRepository->findCarsWithIdGreater(1);

    return $this->render(
        'demo/hello_demo.html.twig',
        ['cars' => $allCars]
    );
}
```

> Existeixen mètodes heretats del pare (`ServiceEntityRepository`) com `findBy()`, `find()`, `findAll()` que ja estan disponibles sense implementar-los.

---

## Com guardem a BD

En Symfony per guardar entitats cal diferenciar 2 coses:

- **`persist()`** → Afegeix l'entitat al context de persistència (no va a BD encara)
- **`flush()`** → Envia els canvis del context de persistència a BD

Si heu d'actualitzar moltes entitats, feu varis `persist()` i un sol `flush()` al final. És més eficient.

Implementació al repository:

```php
public function save(Car $entity, bool $flush = false): void
{
    $this->getEntityManager()->persist($entity);
    if ($flush) {
        $this->getEntityManager()->flush();
    }
}
```

Modificar i guardar una entitat existent:

```php
$car2 = $this->carRepository->find(2);
$car2->setName('Super Toyota');
$this->carRepository->save($car2, true);
```

Crear una entitat nova:

```php
$newCar = new \App\Entity\Car();
$newCar->setName('BMW');
$this->carRepository->save($newCar, true);
```

---

## Caché

Si fem una consulta a BD en un endpoint públic hem d'aplicar caché, perquè sinó multiplicarem exponencialment les consultes a BD.

### Instal·lació

```bash
composer require symfony/cache
```

### APCu

La APCu és una caché que es guarda en la memòria RAM del propi servidor. Si el contenidor (Docker) mor, es perd tot el contingut.

Creem un servei genèric `src/Service/CacheManager.php`:

```php
<?php

namespace App\Service;

use Symfony\Component\Cache\Adapter\ApcuAdapter;

class CacheManager
{
    private $cacheAdapter;

    public function __construct()
    {
        $this->cacheAdapter = new ApcuAdapter();
    }

    public function get(string $key)
    {
        return $this->cacheAdapter->getItem($key)->get();
    }

    public function set(string $key, $value, int $ttl = 3600): void
    {
        $cacheItem = $this->cacheAdapter->getItem($key);
        $cacheItem->set($value);
        $cacheItem->expiresAfter($ttl);
        $this->cacheAdapter->save($cacheItem);
    }
}
```

Ús al controlador (patró cache-aside):

```php
$allCars = $this->cacheManager->get('all_cars');
if (!$allCars) {
    $allCars = $this->carRepository->findCarsWithIdGreater(2);
    $this->cacheManager->set('all_cars', $allCars);
}
```

> **Proveu:** Un cop teniu guardat a la caché, què passa si canvieu el nom a BD?

---

### Redis

Redis permet una caché accessible per diverses instàncies. És MOLT recomanable posar sempre un **TTL** a les claus. No s'ha de fer servir com a alternativa a la BD.

#### Instal·lació

```bash
composer require predis/predis
```

#### Aixecar Redis amb Docker

```bash
docker run -d -p 6379:6379 redis
```

#### Configuració `.env`

```dotenv
REDIS_DSN=redis://localhost:6379
```

#### Servei `RedisCacheManager`

```php
<?php

namespace App\Service;

use Symfony\Component\Cache\Adapter\RedisAdapter;

class RedisCacheManager
{
    private $cache;

    public function __construct()
    {
        $this->cache = RedisAdapter::createConnection($_ENV['REDIS_DSN']);
    }

    public function get(string $key): ?string
    {
        return $this->cache->get($key);
    }

    public function set(string $key, string $value, int $ttl = 3600): void
    {
        $this->cache->setex($key, $ttl, $value);
    }

    public function queue(string $key, string $value): void
    {
        $this->cache->rpush($key, $value);
    }

    public function dequeue(string $key): ?string
    {
        return $this->cache->lpop($key);
    }
}
```

> **Important:** Redis guarda strings. Feu servir `json_encode` i `json_decode` per guardar objectes complexos.

Exemple amb un objecte JSON:

```php
$carsInfo = $this->cacheManager->get('carsInfo');
if (!$carsInfo) {
    $carsInfo = [
        'number_cars'     => count($this->carRepository->findAll()),
        'number_of_toyota' => count($this->carRepository->findCarsWithIdGreater(2)),
    ];
    $this->cacheManager->set('carsInfo', json_encode($carsInfo));
} else {
    $carsInfo = json_decode($carsInfo, true);
}
```

---

## Exercicis

1. Implementeu el mètode `findCarsWithIdGreater(int $value)` al `CarRepository` i proveu-lo al controlador.

2. Creeu un cotxe nou des del controlador i comproveu que apareix a BD.

3. Feu servir la caché **APCu**: guardeu el llistat de cotxes a la caché. Comproveu que si canvieu un nom a BD mentre hi ha caché activa, la vista no s'actualitza fins que expira.

4. Substituïu la APCu per **Redis**: instal·leu Docker, aixequeu un contenidor Redis i feu servir el `RedisCacheManager`.

5. Feu un endpoint nou que retorni quants cotxes amb nom "Toyota" teniu a la BD, fent servir Redis com a caché.
