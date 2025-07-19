Welcome to the ClientAPI wiki!

# Para subir o container na mesma network
`docker run --name fasttechfood-client-db --hostname client-mssql --network fasttechfood-network -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=SuaSenhaForte123@" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest`

`docker build -t client-api:latest -f ./docker/Dockerfile .`

`docker run --name client-api-container --network fasttechfood-network -p 5000:80 -e "ASPNETCORE_ENVIRONMENT=Development" -e "ConnectionStrings__DefaultConnection=Server=client-mssql;Database=ClientDB;User Id=sa;Password=SuaSenhaForte123@;Encrypt=False;TrustServerCertificate=True" client-api:latest`

`dotnet ef database update --connection "Server=client-mssql,1433;Database=ClientDB;User Id=sa;Password=SuaSenhaForte123@;Encrypt=False;TrustServerCertificate=True" -p ./src/Client.Infrastructure -s ./src/Client.API`

