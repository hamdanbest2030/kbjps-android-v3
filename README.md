# KB-JPS Frontend (GitHub Pages Safe)

## Cara deploy GitHub Pages
1. Upload **semua fail** dalam zip ini terus ke **root repo**.
2. GitHub → Repo → Settings → Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /(root)
3. Buka URL GitHub Pages.

## Nota
- Semua link/asset guna `./` + `<base href="./">` untuk elak masalah bila repo berada dalam subfolder.
- Jika ada masalah cache, buat hard refresh (Ctrl+F5) atau clear cache browser.
