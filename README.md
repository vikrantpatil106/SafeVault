# 🔐 SafeVault

A secure ASP.NET Core 8 Web API implementing industry-standard application security practices across three activities:

- **Activity 1** – Input Validation & SQL Injection Prevention
- **Activity 2** – Authentication & Authorization (JWT + RBAC)
- **Activity 3** – Debugging & Resolving Security Vulnerabilities (XSS, headers, CORS)

---

## Project Structure

```
SafeVault/
├── src/
│   ├── Controllers/
│   │   ├── AuthController.cs        # Register / Login (JWT)
│   │   └── VaultController.cs       # CRUD + RBAC enforcement
│   ├── Data/
│   │   ├── AppDbContext.cs          # EF Core context (parameterised queries)
│   │   └── DbSeeder.cs              # Roles + admin user seed
│   ├── Middleware/
│   │   └── SecurityHeadersMiddleware.cs  # CSP, HSTS, X-Frame-Options, etc.
│   ├── Models/
│   │   └── Models.cs                # ApplicationUser, VaultEntry, DTOs
│   ├── Services/
│   │   ├── InputSanitizer.cs        # Whitelist validation, XSS/SQL defence
│   │   ├── TokenService.cs          # JWT generation
│   │   └── VaultService.cs          # Business logic + ownership checks
│   ├── Program.cs                   # App bootstrap, DI, pipeline
│   ├── appsettings.json
│   └── SafeVault.csproj
├── tests/
│   ├── InputSanitizerTests.cs       # 16 tests – Activity 1
│   ├── TokenServiceTests.cs         # 5 tests  – Activity 2
│   ├── SecurityHeadersMiddlewareTests.cs  # 6 tests – Activity 3
│   └── SafeVault.Tests.csproj
├── docs/
│   └── SECURITY_SUMMARY.md          # Vulnerability report
├── SafeVault.sln
└── .gitignore
```

---

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)

### Run the API

```bash
cd src
dotnet run
```

Swagger UI: `https://localhost:5001/swagger`

### Run Tests

```bash
dotnet test
```

---

## Security Features

### Activity 1 – Input Validation & SQL Injection Prevention

| Layer | Mechanism |
|---|---|
| Input validation | Whitelist regex — only safe characters allowed |
| SQL injection | EF Core parameterised LINQ (no raw SQL) + keyword blacklist |
| XSS prevention | Regex blocks `<script>`, `onerror=`, `javascript:` |
| Output encoding | `HttpUtility.HtmlEncode()` on all stored text |
| Length limits | 200 chars (titles), 5000 chars (content) |

### Activity 2 – Authentication & Authorization

| Feature | Implementation |
|---|---|
| Authentication | JWT Bearer tokens, HMAC-SHA256, 60-min expiry |
| Password policy | ≥12 chars, upper + lower + digit + special required |
| Brute-force protection | Lockout after 5 failures for 15 minutes |
| Role-Based Access Control | `AdminOnly` and `UserOrAdmin` policies |
| IDOR prevention | OwnerId ownership check on every vault query |

### Activity 3 – Security Fixes

| Header / Fix | Purpose |
|---|---|
| `X-Frame-Options: DENY` | Clickjacking prevention |
| `Content-Security-Policy` | XSS mitigation, blocks inline scripts |
| `X-Content-Type-Options: nosniff` | MIME-sniffing prevention |
| `Strict-Transport-Security` | Forces HTTPS for 1 year |
| `Referrer-Policy` | Limits referrer info leakage |
| Server header removed | Hides technology fingerprint |

---

## API Endpoints

### Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create user account |
| POST | `/api/auth/login` | Authenticate, receive JWT |

### Vault (requires Bearer token)

| Method | Endpoint | Role | Description |
|---|---|---|---|
| GET | `/api/vault` | User/Admin | List own entries |
| GET | `/api/vault/{id}` | User/Admin | Get single entry |
| POST | `/api/vault` | User/Admin | Create entry |
| PUT | `/api/vault/{id}` | User/Admin | Update entry |
| DELETE | `/api/vault/{id}` | User/Admin | Delete entry |
| GET | `/api/vault/admin/health` | Admin only | Health check |

---

## Copilot Assistance

Microsoft Copilot was used to:
- Generate the `InputSanitizer` class with SQL keyword detection and XSS regex patterns
- Scaffold JWT token generation with role claims and zero clock-skew configuration
- Identify and generate the `SecurityHeadersMiddleware` against the OWASP Secure Headers checklist
- Write test skeletons for all three activities

See [`docs/SECURITY_SUMMARY.md`](docs/SECURITY_SUMMARY.md) for the full vulnerability report.

---

## License

MIT
