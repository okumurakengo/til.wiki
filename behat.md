https://docs.behat.org/en/latest/quick_start.html

```
vendor/bin/behat --init

vendor/bin/behat
```

DATABASE_URLがない時の対処法

behat.yml

```yml
default:
    suites:
        default:
            contexts:
                - App\Tests\Behat\DemoContext

    extensions:
        FriendsOfBehat\SymfonyExtension:
            bootstrap: tests/bootstrap.php
```