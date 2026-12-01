# Etapa 1: Compilación con SDK .NET Core 3.1
FROM ://microsoft.com AS builder
WORKDIR /src
COPY webapi.csproj ./
RUN dotnet restore
COPY . .
RUN dotnet publish -c Release -o /app/publish

# Etapa 2: Runtime ligero ASP.NET Core 3.1
FROM ://microsoft.com
WORKDIR /app
COPY --from=builder /app/publish .
ENV ASPNETCORE_URLS=http://0.0.0
EXPOSE 80
ENTRYPOINT ["dotnet", "webapi.dll"]
