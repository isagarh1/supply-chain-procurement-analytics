# Publish this project to GitHub

The ZIP contains a complete local repository folder. It has not been published to a GitHub account.

## Create the remote repository

1. Sign in to GitHub and select **New repository**.
2. Use the repository name `supply-chain-procurement-analytics`.
3. Set visibility to Public only if the dataset and report are cleared for public sharing.
4. Do not initialize the remote with a README, licence or `.gitignore`; those files are already included here.

## Push from Windows PowerShell

Extract the ZIP. In PowerShell, change into the extracted `supply-chain-procurement-analytics` folder and run:

```powershell
git init -b main
git add .
git commit -m "Add supply chain procurement analytics project"
git remote add origin https://github.com/<YOUR_USERNAME>/supply-chain-procurement-analytics.git
git push -u origin main
```

Replace `<YOUR_USERNAME>` with your GitHub username. Git must be installed and authenticated before pushing.

## Before making the repository public

- Confirm that the supplier and buyer names and all supplied sample data may be published.
- Confirm that the PBIX does not expose private file paths, credentials or confidential business data.
- Add screenshots of the Overview, Supplier | Procurement and Logistics pages. `assets/home-navigation.png` is only the embedded Home-page navigation artwork, not screenshots of those analytical pages.
- Verify DAX measure definitions and source refresh paths in Power BI Desktop.
