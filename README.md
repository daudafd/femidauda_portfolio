# Femi Dauda — Technical Business Analyst Portfolio

Static site (one `index.html` + CV PDF). Edited locally, pushed to GitHub, and
automatically uploaded to the cPanel host (`femidauda.kosibound.com`) by a
GitHub Actions FTP workflow.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The complete portfolio page (self-contained; fonts load from Google Fonts) |
| `Femi-Dauda-BA-CV.pdf` | CV opened by the **Download CV** button |
| `.github/workflows/deploy.yml` | Runs on every push to `main` and FTP-uploads the site |

## One-time setup (about 15 minutes)

### 1. Create the repository on GitHub
1. Go to https://github.com/new
2. Repository name: `femida-portfolio` (or any name you like)
3. Keep it **public** (free Actions minutes); do **not** add a README, `.gitignore`, or license — the repo already has them.
4. Click **Create repository**.

### 2. Add your FTP secrets (never paste the password into code)
In the new GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**

| Secret name | Value (from cPanel → FTP Accounts) |
| --- | --- |
| `FTP_HOST` | FTP server address shown in cPanel (e.g. `ftp.kosibound.com`, the server hostname, or the shared IP from cPanel right sidebar) |
| `FTP_USERNAME` | Full login as cPanel builds it, e.g. `femidauda_portfolio@femidauda.kosibound.com` |
| `FTP_PASSWORD` | The password you set on the Add FTP Account page (Very Strong) |
| `FTP_DIR` | Use `/` — FTP paths are relative to the account's home folder, not absolute server paths |

> **Important cPanel directory setting:** on the Add FTP Account page, set
> **Directory** to the subdomain root, i.e.
> `/home/kosibound/femidauda.kosibound.com` — do **not** leave it at the
> default `.../femidauda.kosibound.com/femidauda_portfolio`, otherwise the site
> publishes at `femidauda.kosibound.com/femidauda_portfolio/` instead of the
> main URL. If you already created it with the subfolder, edit the account and
> change the Directory to the root before running the deploy.

### Back up the old site before the first deploy
In cPanel → **File Manager**, open `femidauda.kosibound.com`:
1. Create a folder named `old-site-backup`.
2. Move the existing old files and folders (e.g. `css`, `js`, `img`, `dfdportfolio`, `files`, `lib`, `scss`) into it.
3. Rename any old homepage file (`index.html` / `index.php`) to `index-old.backup` so the new `index.html` becomes the default page.
4. Keep `.well-known` and `cgi-bin` in place.

### 3. Push this folder to GitHub
Open a terminal inside this folder and run:

```bash
git init
git add .
git commit -m "Initial portfolio: BA-focused site with CV and FTP deploy workflow"
git branch -M main
git remote add origin https://github.com/daudafd/femida-portfolio.git
git push -u origin main
```

On the first push, GitHub Actions runs automatically. Watch it under the repo's
**Actions** tab — a green tick means the files were uploaded. If it fails, check
the secret values (most failures are the remote directory path or an FTP port
blocked by the host; ask your host whether plain FTP port 21 or FTPS port 990 applies).

## Everyday editing loop

1. Open `index.html` in your editor (VS Code recommended).
2. Make the change and save.
3. In the terminal:

```bash
git add .
git commit -m "Short description of the change"
git push
```

4. Wait for the Actions tick (usually 20–60 seconds), then hard-refresh the live
   site (Ctrl+F5) to bypass browser cache.

No command line? Install **GitHub Desktop**: clone the repo, edit the file, then
use **Commit to main** → **Push origin**.

## Troubleshooting

- **Old design still showing:** browser cache — hard refresh; also clear the cPanel/CDN cache if one exists.
- **Action fails with login error:** recheck `FTP_USERNAME` / `FTP_PASSWORD`; cPanel FTP passwords are separate from your cPanel/webmail password.
- **Files land in the wrong folder:** correct `FTP_DIR`; it must match the subdomain document root in cPanel.
- **cPanel later enables SSH:** the workflow can be switched to rsync/SSH, but FTP deployment works today with no SSH or Composer requirements.
