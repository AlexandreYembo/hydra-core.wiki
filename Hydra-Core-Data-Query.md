This project is specific to implement Queries to use CQRS Pattern.

### How to use?
You can create your repository class and then implement the interface as you can see in the code:
```c#
 public class MyQueryRepository : IMyQueryRepository
    {
        private readonly IQueryRepository _queryRepository;

        public MyQueryRepository(IQueryRepository queryRepository)
        {
            _queryRepository = queryRepository;
        }

        public async Task<PagedResult<ExampleEntity>> GetAllProducts(int pageSize, int pageIndex, string query = null)
        {
            var sql = @$"SELECT * FROM Products 
                    WHERE (@Name IS NULL OR Name LIKE '%' + @Name + '%')
                    ORDER BY [Name]
                    OFFSET {pageSize * (pageIndex -1)} ROWS
                    FETCH NEXT {pageSize} ROWS ONLY
                    SELECT COUNT(Id) FROM Products
                    WHERE (@Name IS NULL OR Name LIKE '%' + @Name + '%')";
            return await _queryRepository.GetAsync<ExampleEntity>(pageSize, pageIndex, sql, query);            
        }
    }
```

Also you must need to register the dependency injection of the query class. You can simply call the extension:
```c#
services.RegisterQueryRepository();

```