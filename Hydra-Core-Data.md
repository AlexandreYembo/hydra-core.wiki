This library has an abstract implementation of DbContext where extends the behavior by implementing the Mediator Handler after Save a data in database.

### How to use?
You can create a new Context and implement ```HydraDbContext```, in the follow example:
```c#
  public class ExampleContext: HydraDbContext
  {
        //It is a kind of factory that will be configure the context on Startup.cs
        public ExampleContext(DbContextOptions<ExampleContext> options) : base(options, null){ }

        public DbSet<ExampleData> ExampleData {get; set; }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
                //Does not need to add map for each element, new EF supports
                //It will find all entities and mapping defined on DbSet<TEntity> via reflection
            modelBuilder.ApplyConfigurationsFromAssembly(typeof(ExampleContext).Assembly);
            
            base.OnModelCreating(modelBuilder);
        }
   }
```