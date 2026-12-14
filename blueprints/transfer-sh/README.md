# Transfer.sh

Easy file sharing with a web upload page and command-line uploads (`curl --upload-file ./file.txt https://your-domain/file.txt`).

No login or setup: open the assigned domain to upload from the browser, or upload from the terminal. Uploaded files are kept in the `transfer-data` volume. Anyone who can open the domain can upload and download, so only expose it where that is acceptable.
