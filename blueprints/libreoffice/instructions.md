# LibreOffice

Deploy, then open the generated domain and sign in to the web desktop:

- User: `abc`
- Password: the `PASSWORD` value Dokploy generated for this deployment — find it in the template's environment variables in Dokploy (Environment tab of the deployed compose).

The full LibreOffice suite (Writer, Calc, Impress, Draw, Base and Math) runs inside the browser session. Your home folder and LibreOffice profile persist in the `/config` volume, so documents you save in the desktop's home directory survive redeploys. The image is large (about 2.5 GB), so the first deploy takes longer than most templates.
