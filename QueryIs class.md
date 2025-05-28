# QueryIs class

This class is needed to create custom WHERE queries that cannot be created due to Repository limitations.
It works very simply: when QueryIs is encountered in the WHERE block, the contents of the object are placed after the column name in the SQL query.
For example, if the object's content is "IS NULL", then "columnName = 123" will be replaced with "columnName IS NULL"

```typescript
@Table()
@NamedTable('test_tab')
export class TestTable extends Module {

    @AutoIncrementId()
    id!: number;

    @Column({ type: ColumnType.VARCHAR(64), index: true, notNull: true })
    user_id!: string;

    @Column({ type: ColumnType.DATETIME, index: true })
    deletedAt!: Date | QueryIs;

}

const repository = new Repository(TestTable, TestResult);
await repository.find({ deletedAt: QueryIs.NOT_NULL }) // SELECT * FROM test_tab WHERE deletedAt IS NOT NULL
```

And by creating your own instances you can receive custom requests

