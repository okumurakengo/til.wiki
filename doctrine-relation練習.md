```php
class Category
{
    // ...

    public function __construct()
    {
        $this->products = new ArrayCollection();
    }

    // ...

    /**
     * @return Collection|Product[]
     */
    public function getProducts(): Collection
    {
        return $this->products;
    }

    public function addProduct(Product $product): self
    {
        if (!$this->products->contains($product)) {
            $this->products[] = $product;
            $product->setCategory($this);
        }

        return $this;
    }

    public function removeProduct(Product $product): self
    {
        if ($this->products->contains($product)) {
            $this->products->removeElement($product);
            // set the owning side to null (unless already changed)
            if ($product->getCategory() === $this) {
                $product->setCategory(null);
            }
        }

        return $this;
    }
}
```

```php
class Product
{

    // ...

    public function getCategory(): ?Category
    {
        return $this->category;
    }

    public function setCategory(?Category $category): self
    {
        $this->category = $category;

        return $this;
    }
}
```

```php
        $category = new Category();
        $category->setName('Computer Peripherals');

        $product = new Product();
        $product->setName('Keyboard');
        $product->setPrise(19.99);
        $product->setCategory($category);

        $entityManager = $this->getDoctrine()->getManager();
        $entityManager->persist($category);
        $entityManager->persist($product);
        $entityManager->flush();
```

---

```php
    public function findOneByIdJoinedToCategory($productId)
    {
        $entityManager = $this->getEntityManager();

        $query = $entityManager->createQuery(
            'SELECT p, c
            FROM App\Entity\Product p
            INNER JOIN p.category c
            WHERE p.id = :id'
        )->setParameter('id', $productId);

        return $query->getOneOrNullResult();
    }
```

```sql
SELECT 
    p0_.id AS id_0,
    p0_.name AS name_1,
    p0_.prise AS prise_2,
    c1_.id AS id_3,
    c1_.name AS name_4,
    p0_.category_id AS category_id_5
FROM product p0_
        INNER JOIN category c1_ ON p0_.category_id = c1_.id
WHERE
    p0_.id = 1;
```