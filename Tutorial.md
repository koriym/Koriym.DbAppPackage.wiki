# DbAppPackageチュートリアル


このチュートリアルでは以下の４つのSQLファイルを使ったToDoアプリのデータベースアクセスをWeb APIとして利用可能にします。

```sql
insert into task (title, created, completed) values(:title, :created, :completed);
select * from task;
select * from task where id =: id;
update task set completed = 1 where id =: id;
```

# インストール

`dev-api`スケルトンをcomposerインストールします。

```
composer create-project bear/skeleton Koriym.MyTodo dev-api
```

ベンダー名とパッケージ名を入力します。

```
What is the vendor name ?

(MyVendor):Koriym

What is the project name ?

(MyProject):Todo
```

# データベース

`.env`ファイルを設定してデータベース接続を設定します。`DB_DSN`のフォーマットは[PDO](http://php.net/manual/ja/pdo.connections.php)です。環境に合わせて適宜変更します。

```
DB_DSN=mysql:host=localhost;dbname=task
DB_USER=root
DB_PASS=
DB_READ=
```

スレイブDBを利用する場合は複数のサーバーリストをカンマ区切りで`DB_READ`に設定します。（例: slave1.example.com,slave2.example.com)

データベースを作成します。（`sqlite`の場合は必要ありません）


```
php bin/create_db.php
```

[Phinx](http://docs.phinx.org/en/latest/)でマイグレーションファイルの生成を行います。

```
php vendor/bin/phinx create -c var/db/phinx.php MyNewMigration  
```

作成されたマイグレーション編集します。

`var/db/20160222042911_my_new_migration.php`


```php
<?php

use Phinx\Migration\AbstractMigration;
use Phinx\Db\Adapter\MysqlAdapter;

class MyNewMigration extends AbstractMigration
{
    public function change()
    {
        // create the table
        $table = $this->table('task');
        $table->addColumn('title', 'string', ['limit' => 100])
            ->addColumn('completed', 'text', ['limit' => MysqlAdapter::INT_TINY])
            ->addColumn('created', 'datetime')
            ->create();
    }
}
```

マイグレーションファイルの詳細はマニュアルの[Writing Migrations](http://docs.phinx.org/en/latest/migrations.html)をご覧ください。

# ルーティング

`GET /task/1`のWebリクエストを`Task`クラスの`onGet($id)`メソッドにルートするためにルートファイルを編集します。

`var/conf/aura.route.php`

```
<?php
/** @var $router \BEAR\Package\Provide\Router\AuraRoute */
$router->route('/task', '/task/{id}');

```

`POST`や`PATCH`もそれぞれ`onPost()`、`onPatch()`メソッドにルートされます。

# SQL

SQLフィイルを`/var/db/sql`に設置します。

`var/db/sql/task_list.sql`

```sql
select * from task;
```
`var/db/sql/task_item.sql`

```sql
select * from task where id=:id;
```

`var/db/sql/task_insert.sql`

```
insert into task (title, created, completed) values(:title, :created, :completed);

```

`var/db/sql/task_update.sql`

```
update task set completed = 1 where id=:id;
```

`var/db/sql/delete_task.sql`

```sql
delete from task where id = :id;
```

# リソース

SQLを実行するリソースクラスを作成します。

`/src/Resource/App/Task.php`

```php
class Task extends ResourceObject
{
    use AuraSqlInject;
    use NowInject;
    use QueryLocatorInject;

    public function onGet($id = null)
    {
        $this->body = $id ?
            $this->pdo->fetchAssoc($this->query['task_item'], ['id' => $id]) :
            $this->pdo->fetchAssoc($this->query['task_list']);

        return $this;
    }

    public function onPost($title)
    {
        $this->pdo->perform($this->query['insert_task'], ['title' => $title, 'created' => $this->now]);
        // last ID
        $id = $this->pdo->lastInsertId('id');
        $this->code = 201;
        $this->headers['Location'] = "/task?id={$id}";

        return $this;
    }

    public function onPatch($id)
    {
        $this->pdo->perform($this->query['update_task'], ['id' => $id]);
        
        return $this;
    }

    public function onDelete($id)
    {
        $this->pdo->perform($this->query['delete_task'], ['id' => $id]);

        return $this;
    }
}
```

# 実行

アプリケーションは完成しました。まずはリソースをコンソールでアクセスしてみます。

```
$ php bootstrap/api.php options /task
$ php bootstrap/api.php post '/task?title=run'
$ php bootstrap/api.php patch /task/1
$ php bootstrap/api.php get /task/1
```

次に同じリソースをWebでアクセスしするためにWebサーバーをスタートさせます。

```
php -S 127.0.0.1:8080 bootstrap/api.php 
```

`curl`コマンドでアクセスします。


```
curl -i -X OPTIONS http://127.0.0.1:8080/task
curl -i -X POST --form "title=mail" http://127.0.0.1:8080/task
curl -i -X PATCH http://127.0.0.1:8080/task/1
curl -i -X GET http://127.0.0.1:8080/task/1
```

[次のTutorial #2へ](https://github.com/koriym/Koriym.DbAppPackage/wiki/Tutorial-%232)