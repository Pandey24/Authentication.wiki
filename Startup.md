### Startup.cs

Configure startup.cs
        public void ConfigureServices(IServiceCollection services)
        {

            services.AddDbContext<CosmosDbContext>(options => options.UseCosmos(Configuration.GetSection("CosmosDb:AccountEndpoint").Value,
             Configuration.GetSection("CosmosDb:AccountKey").Value,
            databaseName: Configuration.GetSection("CosmosDb:DatabaseName").Value));
         }