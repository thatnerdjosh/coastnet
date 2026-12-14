# Coastnet

ASP.NET Core API on .NET 10.

## Run

From the API directory:

```bash
cd apps/LedgerApi
dotnet run --launch-profile http
```

## Health

```bash
curl http://localhost:5279/health
```

`GET /health` returns HTTP 200 and `{"status":"ok"}`.
