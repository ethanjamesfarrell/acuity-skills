# Catalogue field guide and retrieval

Use `get_library_stats` for the current release and verified record count. For direct public fallback, resolve `https://assets.acuity.institute/library/catalogues/public-latest.json` to its immutable `catalogueUrl`. The public catalogue uses a root `books` array.

## Schema (optional fields may be absent)

- Identity: `id`, `title`, `subtitle`, `author`, `translator`, `kind`, `editionNote`.
- Discovery: `description`, `shortDescription`, `tags`, `collection`, `categoryKey`, `categoryPath`, `categoryLabel`, `language`, `period`, `order`.
- Source: `sourceMetadata` (may include `alternate_titles`, `tradition`, `culture`, `region`, `source_language`, `text_language`, `date_range`, `provenance`, `transcription`, `tags`, `motifs`, `figures`), `sourceUrl`, `sourceBodySha256`.
- Rights: `rights`, `rightsMetadata` or source-level rights (status, jurisdiction, license URL, full-text permission, notes), `trademark`. Missing fields are unknown, not permission. Do not confuse a source licence with distribution or trademark terms.
- Public files: `assets[]` with `format`, `url`, `bytes`, `sha256`, `visibility`. Check public visibility; use only actual matching public assets. Some records also have `pdf`, `epub`, `markdown`, or `pptx`; cross-check against `assets` when present. `capabilities` flags describe availability, not URLs. `overviews[]` may include `sourceBookIds`, `imageOnly`, `pages`, separate public assets, and title. `audio` may hold YouTube metadata. Do not count nested overviews as separate top-level records without evidence.

## Search

Normalize case, Unicode and accents for matching, retain original display spelling. Search exact stable ID, exact title and alternate titles first. Next weigh title/author/translator matches, then tags and sourceMetadata tags, tradition, motifs and figures, then descriptions. Expand synonyms only as search terms (e.g., Daoist/Taoist, Hermetic/Hermetism); do not treat inferred synonyms as catalogued tags. Apply collection, language, period, kind and format constraints before ranking. Report counts only if complete records have been processed. Separate distinct editions even when titles match. In partial web mode search for title or phrase within the manifest and check the public index for each shortlisted record. Use catalogue evidence for availability, not generic knowledge.

## Source-reading workflow

For full-document analysis, resolve a stable record ID, select a public asset and verify rights and retrievability. Prefer Markdown for text; PDF can support page citations; EPUB may require supported extraction. A public file link is not evidence that the file was read. Never send a user to an invented asset URL. In a host with file access, limit retrieval to the specific chosen asset and work in sections rather than dumping complete long texts into context. Preserve edition identification throughout follow-up turns. If only metadata is retrieved, label it as such. Offer upload of the selected file when retrieval is unavailable. Never infer page locations from approximate text matches.

## Example fixture for testing (catalogue-listed, not confirmed downloadable in the development chat)

`tao-te-ching-legge`: Tao Te Ching, Laozi, James Legge translation; English, Sacred Texts / Daoist. The metadata identifies Project Gutenberg #216 and US public-domain status with jurisdiction caveat. Formats listed: PDF, EPUB, Markdown. Verify URLs against the manifest before giving a download link. This is an example, not an embedded copy of the collection.
