# Mongoose.gg - League of Legends improvement tracker

> The only LoL improvement tracker built for duos and teams, powered by AI coaching that turns your stats into actionable goals you can actually achieve.

This project helps players (solo, duo, and full teams) understand their performance with rich match analytics, timeline-derived metrics, and AI goal recommendations.

![League of Legends solo dashboard screenshot](image.png)

## 1st time install

#### Git
##### Mac:
use homebrew if on mac: 
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
```
brew install git
```

##### Windows:
Download git installer

##### Linux Fedora:
```
sudo dnf install git-all
```

##### Set git user (from terminal)
```
git config --global user.name anon

git config --global user.email anon.anonsen@pm.me
```
#### Node.js
Download and install Node.js 26 LTS (the version CI uses): https://nodejs.org/en/download

#### Install Visual Studio code
https://code.visualstudio.com/download

##### VS Code Extensions
Git Graph

Markdown Preview

Vue

Github actions

C# Dev Kit

## In Visual Studio:
Git clone https://github.com/mongoose84/mongoose.gg.git

The file structure contains a server and a client part.

## .NET SDK
##### Windows:
Download .NET 10.0 SDK installer

##### Linux Fedora:
```
sudo dnf install dotnet-sdk-10.0
```

#### Client (standalone app)
**Clientis a completely separate Vue 3 + Vite application, independent of the legacy client.**

- Location: `client/` 
- Style: Mongoose.gg design system (dark, purple for good / orange for needs work, Clash Display + Satoshi, champion art). See `.github/specs/ui-ux.spec.md` §2 and `.claude/skills/mongoose-design/`.
- Rollout: Develop locally until the solo dashboard is ready, then ship.
- The app will have its own `package.json`, `node_modules`, and complete build setup.

##### Install and run Client
from root
```
cd client
```
```
npm install
```
```
npm run dev
```
```
npm run test:unit
```

Playwright tests:
```
$env:Auth__AutoVerifyEmail = "true"
$env:RateLimiting__Enabled = "false"
$env:Email__DevMode = "true"
dotnet run (server)

npx playwright test (client)
```

Note: E2E tests automatically create and delete a test user via global setup/teardown.
The test user is linked to a hardcoded Riot account configured in `client/e2e/global-setup.js`.

#### Server part
from root
```
cd server/Mongoose.Api
```

##### Riot API Key
Get your API key from the [Riot Developer Portal](https://developer.riotgames.com/).

**.NET user-secrets (recommended for local development)**
```bash
# from server/ directory
dotnet user-secrets init  # only needed once
dotnet user-secrets set "Riot:ApiKey" "RGAPI-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

##### Database connection string (local)
Set via user-secrets:
```bash
# user-secrets (from server/)
dotnet user-secrets set "ConnectionStrings:Database_production" "Server=...;Password=...;"
dotnet user-secrets set "ConnectionStrings:Database_test" "Server=...;Password=...;"
```

##### Email Encryption Key
Emails are encrypted at rest in the database. Generate a key and set it via user-secrets:
```bash
# Generate a new key (run once, save the output securely!)
openssl rand -base64 32

# Set via user-secrets (from server/)
dotnet user-secrets set "Security:EncryptionSecret" "your-generated-key-here"
```

**⚠️ Important:** Store this key securely! If lost, encrypted emails cannot be recovered. If leaked, emails can be decrypted.

##### Build and run

build and run the application
```
dotnet build
dotnet run

dotnet publish -c Release -r win-x86 --self-contained true 
```
Make sure to also use the web.config file in the publish folder for IIS hosting.

This will create all the files needed in the folder /bin/Release/publish

##### Run locally without email (debug mode)
No SMTP setup needed. Start the server with email sending disabled and new registrations auto-verified:
```powershell
# PowerShell, from server/Mongoose.Api
$env:Auth__AutoVerifyEmail = "true"
$env:Email__DevMode = "true"
dotnet run
```
```bash
# bash, from server/Mongoose.Api
Auth__AutoVerifyEmail=true Email__DevMode=true dotnet run
```
- `Email__DevMode=true`: emails are not sent. The server logs a warning with hashed recipient and code values instead, so you can't read verification or reset codes from the log.
- `Auth__AutoVerifyEmail=true`: new accounts are marked verified when they register, so you can log in right away without a code.
- Optional: `RateLimiting__Enabled=false` turns off auth rate limits if you register or log in many times in a row.

**⚠️ Never enable `Auth:AutoVerifyEmail` in production.**

Password reset can't be completed in this mode, because the reset code is never delivered.

###### SMPTP Settings
Set the SMTP settings in appsettings.json or via user-secrets:
```bash 
# From server/ directory, set via user-secrets:
dotnet user-secrets set "Email:SmtpHost" "smtp.yourdomain.com"
dotnet user-secrets set "Email:SmtpPort" "587"
dotnet user-secrets set "Email:SmtpUsername" "noreply@yourdomain.com"
dotnet user-secrets set "Email:SmtpPassword" "your-smtp-password"
dotnet user-secrets set "Email:FromEmail" "noreply@yourdomain.com"
```

##### Run server tests
```
cd server
dotnet test
```