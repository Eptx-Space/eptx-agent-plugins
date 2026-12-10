---
name: remove-backgrounds
description: >-
  Remove the background of one or many local images with the Eptx tools and save
  the cutouts to disk. Use when the user asks to cut out, isolate, or remove the
  background from photos, product shots or a folder of images.
---
Use the Eptx MCP tools (`get_account`, `estimate_cost`, `create_upload`,
`remove_background`, `get_result`).

1. Call `get_account` once to see the balance and the price per image. For more
   than a few files, call `estimate_cost` with the count and tell the user the total
   before starting.
2. For each local file:
   - call `create_upload`, then upload the file with the curl command it returns
     (`curl -sS -X PUT --data-binary @<path> "<upload_url>"`). Never paste image
     bytes into the chat.
   - call `remove_background` with `image_upload_id`, the options the user asked for
     (`format`, `crop`, `crop_margin`, `bg_color`, `size`), and `idempotency_key`
     set to the file's path so a retry never pays twice.
   - save `download_url` with `curl -sS -o <name>-cutout.<ext> "<download_url>"`
     next to the original unless the user chose another folder.
3. If a call returns an error, read `structuredContent.error.fix`, correct the call
   and retry. Don't retry a `bad_param` unchanged. On `insufficient_credits`, stop
   and give the user the `top_up_url`.
4. Finish with a short summary: files done, files skipped and why, credits spent,
   balance left.
