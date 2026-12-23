# File tool contracts

Every file goes the same way: presigned with `presign-upload`, stored, attached by `blob_id`, then
readable after the virus scan. Documents come back byte for byte on every module.

## The upload

| Step | Detail |
|---|---|
| `presign-upload` | Takes `filename` and `content_type` (`type/subtype`). Answers `url`, `fields` and `id`. The signature lasts about an hour. An unaccepted type is refused with `invalid_content_type`. |
| Storage POST | Multipart to `url`: every entry of `fields` unchanged, then the file last as `file`. `204` on success. The `Content-Disposition` field contains semicolons: send it as a plain form value, not as a file parameter. `403` = a field was altered or the signature expired. Up to 1 GB. |
| Reference | `{"blob_id": "<id>"}` — an object, not a bare string. An `id` attaches once; a reused one is refused (`422` on single writes). |

## Per tool: where the file goes, where it comes back

| Tool | Write field | Read it back from | Before the scan ends |
|---|---|---|---|
| `create-news-post` / `update-news-post` | `cover_picture`, `attachments[]` | `get-news-post`: `cover_picture.download_url` (`is_default` false), `attachments[].download_url` | default cover with `is_default: false`; `download_url` null |
| — embedded image | `<img src="<url>/<fields.key>">` in `content` | `uploads[]` lists it; the `src` is rewritten to a signed link | `src` can be empty |
| `create-event` / `update-event` | `cover_picture`, `logo`, `attachments[]` | `get-event`: `cover_picture.download_url`, `logo.download_url`, `attachments[].download_url` | `null` on the create answer, real within seconds |
| `duplicate-network-event` | — | copies cover, logo and attachments | — |
| `create-forum-discussion` (+ update, bulk) | `cover_picture`, `uploads[]` (images, videos), `attachments[]` (documents) | `get-forum-discussion`: each entry's **`metadata.url`** (there is no `download_url` on forum files) | `metadata.url` null |
| `create-organization` (+ update, `bulk-create-or-update-organizations`) | `logo`, `cover_picture`, `cover_picture_small` | `get-organization`: `logo.download_url`, `cover_picture.download_url` | `logo` null, covers on the default image |
| `create-media-file` (+ update, `bulk-create-media-files`) | `file` or `external_url` (a link), `thumbnail` | `get-media-file`: `download_url`, `thumbnail_url`, `preview_url` | `download_url` null |
| `create-media-folder` / `update-media-folder` (+ `bulk-create-media-folders`) | `cover` | `get-media-folder`: `cover_image_url` | null |

## What a read gives you

- **Images** (covers, logos, uploads, embedded images) are re-encoded and served as compressed
  **WebP**: same dimensions, smaller and lossy. A 1600 px cover read back at about 140 KB from a
  245 KB JPEG, and at about 34 KB after a second copy — when copied from the WebP link.
- **The original image is kept:** `original_url` on news covers, event cover and logo, organization
  images, and forum discussion, post and comment files; `download_url` on news attachments, news
  `uploads[]` (an embedded `<img>` names its entry with `data-upload-id`) and Media center files.
  Copy from these to keep full quality.
- **Documents** are served exactly as uploaded.
- **Every link is signed.** File links last about a month; the `src` of an embedded image in a read
  lasts a couple of hours. Download promptly; never store a read link elsewhere.

## Bulk tools

| Tool | Items | Behaviour |
|---|---|---|
| `bulk-create-news-posts` | 1–100 | Per item, answers 207 with created and failed counts, `results[]` and `errors[]` by index; a reused upload fails that item only (`blob_already_used`); no member notification |
| `bulk-create-media-files` | 1–100 | Per item, 207 |
| `bulk-create-media-folders` | 1–100 | Per item, 207; a folder created in the batch cannot parent another in the same batch |
| `bulk-create-forum-discussions` | 1–500 | Per item, 207; notifications off by default |
| `bulk-create-or-update-organizations` | 1–500 | Per item: an item with an id updates, without creates |

## Other behaviour

- Moving a Media center file or folder: `parent_id` on `update-media-file` / `update-media-folder`
  (same library; a folder moves with its subtree).
- `update-event`: `attachments_ids_to_keep` omitted or null keeps all, `[]` removes all, a list
  keeps only those (ids from `attachments[].id`).
- A `blob_id` already attached, sent again as an event `logo`, is refused with a bare server error
  (500 rather than 422); the event is unchanged.
- The original of an image (`original_url` on an event cover, `download_url` of a news `uploads[]`
  entry) keeps its format and dimensions but is re-encoded, not byte for byte. A PDF attachment
  comes back byte for byte.
- A news embedded image: the create answer rewrites the `src` to a relative
  `/storage/<upload id>/download` link with `data-upload-id`; a read a few seconds later gives the
  signed WebP link. A news post with no cover reads `is_default: true`.
- A news embedded `src` that is not a fresh upload key is saved as written, with no error and no
  `uploads[]` entry: a link to another site, a link read from another community, and a
  `/storage/<id>/download` link whose file belongs to another community. Such an `<img>` has no
  `data-upload-id` in the answer.
- An upload POST built by hand (standard-library multipart, every field as a plain form value, file
  last) answers `204`, for images and documents alike.
- `update-forum-discussion`: `uploads_ids_to_keep` and `attachments_ids_to_keep` choose which
  existing files survive.
- A news body over 64 KB is stored whole.
