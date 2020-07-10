https://symfony.com/doc/current/doctrine.html

- insert

```php
        /** @var \Doctrine\Bundle\DoctrineBundle\Registry $registry */
        $registry = $this->getDoctrine();
        /** @var \Doctrine\ORM\EntityManager $entityManager */
        $entityManager = $registry->getManager();

        $product = new Product();
        $product->setName('Keyboard');
        $product->setPrise(1999);

        // \Doctrine\ORM\EntityManager::persist
        $entityManager->persist($product);

        // \Doctrine\ORM\EntityManager::flush
        $entityManager->flush();
```

- select

```php
        /** @var \Doctrine\Bundle\DoctrineBundle\Registry $registry */
        $registry = $this->getDoctrine();
        /** @var \App\Repository\ProductRepository $productRepository */
        $productRepository = $registry->getRepository(Product::class);

        // \Doctrine\ORM\EntityRepository::find
        /** @var Product|null $product */
        $product = $productRepository->find($id);

        /** @var Product|null $product */
        $product = $productRepository->findOneBy(['name' => 'Keyboard']);

        /** @var Product[] $products */
        $products = $productRepository->findBy(['name' => 'Keyboard']);

        /** @var Product[] $products */
        $products = $productRepository->findAll();
```

- update

```php
        /** @var \Doctrine\Bundle\DoctrineBundle\Registry $registry */
        $registry = $this->getDoctrine();
        /** @var \Doctrine\ORM\EntityManager $entityManager */
        $entityManager = $registry->getManager();
        /** @var \App\Repository\ProductRepository $productRepository */
        $productRepository = $entityManager->getRepository(Product::class);

        /** @var Product|null $product */
        $product = $productRepository->find($id);
        $product->setName('New product name!!!');

        $entityManager->flush();
```

- delete

```php
        /** @var \Doctrine\Bundle\DoctrineBundle\Registry $registry */
        $registry = $this->getDoctrine();
        /** @var \Doctrine\ORM\EntityManager $entityManager */
        $entityManager = $registry->getManager();
        /** @var \App\Repository\ProductRepository $productRepository */
        $productRepository = $entityManager->getRepository(Product::class);

        /** @var Product|null $product */
        $product = $productRepository->find($id);
        $entityManager->remove($product);

        $entityManager->flush();
```

---

- insert
  - Registry→ EntityManager→insert
- selectだけしたいときは、
  - Registry→Repository→select
- 更新したいときは
  - Registry→ EntityManager→Repository→select→update
- 削除　
  - Registry→ EntityManager→Repository→select→delete

---

```php
        /** @var \Doctrine\Bundle\DoctrineBundle\Registry $registry */
        $registry = $this->getDoctrine();
        /** @var \App\Repository\ProductRepository $productRepository */
        $productRepository = $registry->getRepository(Product::class);

        /** @var Product[] $products */
        $products = $productRepository->findAllGreaterThanPrise(1500);



    public function findAllGreaterThanPrise(int $prise): array
    {
        /** @var \Doctrine\ORM\EntityManager $entityManager */
        $entityManager = $this->getEntityManager();

        /** @var \Doctrine\ORM\Query $query */
        $query = $entityManager->createQuery(
            'SELECT p
            FROM App\Entity\Product p
            WHERE p.prise > :prise
            ORDER BY p.prise ASC'
        )->setParameter('prise', $prise);

        // returns an array of Product objects
        return $query->getResult();
    }

    // ---

    public function findAllGreaterThanPrise(int $prise, $includeUnavailableProducts = true): array
    {
        /** @var \Doctrine\ORM\QueryBuilder $qb */
        $qb = $this->createQueryBuilder('p')
            ->where('p.prise > :prise')
            ->setParameter('prise', $prise)
            ->orderBy('p.prise', 'ASC');

        if (!$includeUnavailableProducts) {
            $qb->andWhere('p.available = TRUE');
        }

        /** @var \Doctrine\ORM\Query $query */
        $query = $qb->getQuery();

        return $query->execute();
    }

    // ...

    public function findAllGreaterThanPrise(int $prise): array
    {
        /** @var \Doctrine\ORM\EntityManager $entityManager */
        $entityManager = $this->getEntityManager();
        /** @var \Doctrine\DBAL\Connection $conn */
        $conn = $entityManager->getConnection();

        $sql = '
            SELECT * FROM product p
            WHERE p.prise > :prise
            ORDER BY p.prise ASC
            ';
        /** @var \Doctrine\DBAL\Statement $stmt */
        $stmt = $conn->prepare($sql);
        $stmt->execute(['prise' => $prise]);

        // returns an array of arrays (i.e. a raw data set)
        return $stmt->fetchAll();
    }
```

```
Registry
  └ -> ProductRepository::getEntityManager() -> EntityManager::createQuery() -> Query::getResult() -> Product[]
  └ -> ProductRepository::createQueryBuilder() -> QueryBuilder::getQuery() -> Query::execute() -> Product[]
  └ -> ProductRepository::getEntityManager() -> EntityManager::getConnection() -> Connection::prepare() -> Statement::fetchAll() -> Product[]
```