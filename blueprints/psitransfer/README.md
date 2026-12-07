# PsiTransfer

Runs [PsiTransfer](https://github.com/psi-4ward/psitransfer) - a
simple, open-source self-hosted file sharing solution. The template
deploys the official image (`ghcr.io/psi-4ward/psitransfer:v2.4.6`)
with uploaded files on a persistent volume.

Tested on Dokploy: deployed live and verified - the upload/download
interface loaded over HTTPS on its Dokploy domain.

## First run

1. Open the domain and drop files in - uploads and share links work
   out of the box, there is no account system.
2. Set an expiry and, for sensitive files, a download password on
   each transfer.

Note: the upload page is open to anyone who can reach the domain -
that is PsiTransfer's design. Run it behind authentication (or on a
private network) if uploads should not be public.

## Secrets & data

No accounts and no generated secrets. Uploaded files live in the
`psitransfer-data` volume until their expiry removes them.
