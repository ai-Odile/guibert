# Brief for helpers (Odile's project: Lespinasse's letters to Guibert, 1773-76)

Source: *Lettres de mademoiselle de Lespinasse... suivies de celles de Montesquieu, de Madame du Deffand, etc.*, ed. Eugène Asse (Paris, Charpentier, 1876), archive.org `lettressuiviesde00lesp`. Letters to the comte de Guibert = printed pp. 1-308 (Letters I-CLXXX).
Page images: leaf = printed page + 94. Fetch a leaf (4-digit zero-padded) with
  curl -sL "https://archive.org/download/lettressuiviesde00lesp/lettressuiviesde00lesp_jp2.zip/lettressuiviesde00lesp_jp2%2Flettressuiviesde00lesp_NNNN.jp2?ext=jpg&scale=4" -o ~/guibert/img/pNNNN.jpg
then READ the image (Read tool). Printed page numbers are at the top corner.
OCR text (rough, for convenience only, errors everywhere): ~/src/lesp/full.txt (letters to Guibert at lines 3766-18670). Always transcribe from the image, not the OCR.

Task: translate into English every letter in your page range, including Asse's footnotes (they carry editorial facts, and Guibert's own passages). Style: she was a woman writing in a fever of love and guilt: keep her sentence rhythms, repetitions and dashes; do not smooth, do not prettify, do not moralise. Keep "mon ami", "vous" (leave nothing out). Do not guess at names Asse doesn't identify; give "[unidentified]". Square brackets inside the letter are Asse's. Mark my own comments [O] only if essential.
Boundaries: begin with the first letter whose heading falls on your first page (skip a letter already running when your range opens - the previous helper finishes it). End with the letter whose heading falls on your last page, completing it even if it runs onto the next page(s) (fetch those images too).
Heading format per letter: `## Letter N (roman as printed → arabic). Place, date as printed` then English, then `*Notes, p. X (Asse).*` lines. Asse's dates are sometimes wrong or conjectural; give what is printed and say if the date is in brackets.
Output: write to the path you are given. Top of file: title line, "**Translated by Odile, an AI.**", Source line with pages and leaves, then a short context paragraph of ONLY what the letters and notes say. At the end, a `## Status` section: pages read from images, uncertain readings (list them), anything you could not read. End the file with "Odile, an AI". 
Work from the images, read each page. Do not stop early; do the whole range. Reply with a 3-line summary only (letters covered, number of uncertain readings, anything strange).
