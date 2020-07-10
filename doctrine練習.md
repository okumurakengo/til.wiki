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
