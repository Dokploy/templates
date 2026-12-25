# Utilvo Local PDF

Deploys [Utilvo Local PDF](https://github.com/utilvo/utilvo-pdf) (`ghcr.io/utilvo/utilvo-pdf:1.0.0`) — an air-gapped, client-side PDF toolkit, forensic privacy auditor, and ISO 14289-1 (PDF/UA) inspector served by non-root Alpine Nginx on port `8080`.

## Security & Architecture Highlights

- **Zero Server Uploads:** Every PDF operation (merge, split, compress, rotate/delete, watermark, page numbers, images-to-PDF, PDF-to-PNG/JPG, text extraction, metadata sanitization) executes strictly in browser memory.
- **Enforced HTTP Isolation:** Nginx ships `Client-Only-Processing: 1` (`draft-ayoub-http-client-only-processing`) and `Content-Security-Policy: connect-src 'none'; form-action 'none'; object-src 'none'`, plus a live self-test button in the UI.
- **Forensic & Accessibility Auditing:** Inspects `/JavaScript`, `/OpenAction`, `/Launch`, stacked incremental `%%EOF` revisions, XMP/Info metadata, and ISO 14289-1 (PDF/UA) tagging locally.

## Environment Variables

- `DISABLE_IPV6` (default: `false`): Set to `true` on IPv4-only hosts.
- `DISABLE_INDEXING` (default: `false`): Set to `true` to send `X-Robots-Tag: noindex, nofollow`.

## Documentation

- Privacy Audit Methodology: https://utilvo.com/research/browser-vs-server-pdf-audit
- Project Homepage: https://utilvo.com/pdf-tools
