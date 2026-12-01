FROM mcr.microsoft.com/dotnet/sdk:3.1 AS build
WORKDIR /src
COPY webapi.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release --no-restore -o /out
FROM mcr.microsoft.com/dotnet/aspnet:3.1
WORKDIR /app
COPY --from=build /out .
ENV ASPNETCORE_URLS=http://+:5000
ENTRYPOINT ["dotnet","webapi.dll"]
