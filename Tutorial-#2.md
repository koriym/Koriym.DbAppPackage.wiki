次は`SQL`を直接組み立てるのではなく`SQL`をクエリービルダーを使って組み立ててみます。

```php
use BEAR\Resource\ResourceObject;
use Koriym\Now\NowInject;
use Koriym\QueryLocator\QueryLocatorInject;
use Koriym\QueryLocator\QueryLocatorInterface;
use Ray\AuraSqlModule\AuraSqlDeleteInject;
use Ray\AuraSqlModule\AuraSqlInject;
use Ray\AuraSqlModule\AuraSqlInsertInject;
use Ray\AuraSqlModule\AuraSqlUpdateInject;

class Task2 extends ResourceObject
{
    use AuraSqlInject;
    use AuraSqlInsertInject;
    use AuraSqlDeleteInject;
    use AuraSqlUpdateInject;
    use NowInject;
    use QueryLocatorInject;

    public function __construct(QueryLocatorInterface $query)
    {
        $this->query = $query;
    }

    /**
     * @param string $id
     */
    public function onGet($id = null)
    {
        $this->select
            ->cols([
                'title',
                'completed',
                'created'
            ])
            ->from('task');
        if ($id) {
            $this->select
                ->where('id = :id')
                ->bindValue(['id', $id]);
        }
    }

    /**
     * @param string $title
     */
    public function onPost($title)
    {
        $this->insert
            ->into('task')
            ->cols([
                'title' => $title,
                'created' => $this->now
            ]);
        $statement = $this->insert->getStatement();
        $value = $this->insert->getBindValues();
        $this->pdo->perform($statement, $value);
        $id = $this->pdo->lastInsertId($this->insert->getLastInsertIdName('id'));
        $this->code = 201;
        $this->headers['Location'] = "/task?id={$id}";

        return $this;
    }

    /**
     * @param string $id
     *
     * @return $this
     */
    public function onPatch($id)
    {
        $this->update
            ->table('task')
            ->cols([
                'completed' => true
            ])
            ->where('id = :id')
            ->bindValue('id', $id);
        $this->pdo->perform($this->update->getStatement(), $this->update->getBindValues());
        // affected row
        // $rows = $this->pdo->perform($this->update->getStatement(), $this->update->getBindValues());
        // $this->headers['x-affected-rows'] = $rows;
        return $this;
    }

    /**
     * @param $id
     *
     * @return $this
     */
    public function onDelete($id)
    {
        $this->delete
            ->from('task')
            ->where('id = :id')
            ->bindValue('id', $id);
        $this->pdo->perform($this->update->getStatement(), $this->update->getBindValues());

        return $this;
    }
}

```
[Tutorial](/koriym/Koriym.DbAppPackage/wiki/Tutorial)と同じアクセスをすると同じ結果になります。