# POWERSHELL_BUGLOG.md
Node: v24.6.0
OS: Windows 11
Symptoms seen:
- npm.ps1 `$MyInvocation.Statement` errors
- ESM “require is not defined” when running copy-dist.js (fixed by .cjs)
- 404 at `/` until client build + copy to server/public
- ENOLOCK/EUSAGE on `npm ci` before first `npm install`
What works now:
- GET /healthz ok:true on port 3001
Recent commands:
- (paste your actual last commands here)
