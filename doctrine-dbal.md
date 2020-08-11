# Introduction

https://www.doctrine-project.org/projects/doctrine-dbal/en/2.10/reference/introduction.html#introduction

DBAL
database abstraction & access layer
データベース抽象化・アクセスレイヤー

# Architecture

https://www.doctrine-project.org/projects/doctrine-dbal/en/2.10/reference/architecture.html#architecture

DBALはPDOの上に薄い層を重ねたものです。

PDOとPDOStatement
Doctrine\DBAL\Connection と Doctrine\DBAL\Statement
Doctrine\DBAL\Driver\Connection と Doctrine\DBAL\Driver\Statement をラップしている

Doctrine\DBAL\Connection or a Doctrine\DBAL\Statement
は、基礎となるドライバの実装に何を追加するのでしょうか？拡張機能には、SQL ロギング、イベント、ポータブルな方法でのトランザクション分離レベルの制御などがあります。

DBAL ドライバは 3 つのインタフェースで定義

Doctrine\DBAL\Driver, Doctrine\DBAL\Driver\Connection and Doctrine\DBAL\Driver\Statement. 

具体的なドライバの実装は、これら 3 つのインターフェイスの実装クラスを提供しなければなりません。
DBAL は、異なる RDBMS 層の責任を完全に分離したいくつかの異なるパッケージに分離されています。

## Drivers
