# Ringkasan Khutbah Jum'at — post generator

A small web app that turns this week's khutbah into an Instagram Story image (1080 × 1920) in about two minutes. Pick a design, type the summary, add the khutbah photo, and download.

![The app: design choices on the left, live preview on the right](images/1-overview.png)

- **One file, no install.** Everything is in `ringkasan-khutbah.html`.
- **Works on phone and computer** in Chrome, Safari, Edge or Firefox.
- **Private.** The photo and text stay on your device. Nothing is uploaded anywhere.

---

## Opening the app

| Where | How |
|---|---|
| Computer | Double-click `ringkasan-khutbah.html`. It opens in your browser. |
| Phone | Send the file to yourself (WhatsApp, Google Drive), then open it in **Chrome** or **Safari**. Don't use the browser built into WhatsApp or Instagram: downloads may not work there. |
| As a website | Drag the file onto [Netlify Drop](https://app.netlify.com/drop), or put it on GitHub Pages, renamed to `index.html`. You get a link you can share. |

> It needs internet only for the two fonts (Lexend and Courgette). Offline it still works, with a plainer font.

---

## Making a post

### 1. Pick a design

Tap one of the five designs. The small previews already show your photo and text, so you can compare them before choosing.

![Pilih desain: five design thumbnails](images/2-pick-design.png)

| Design | Look |
|---|---|
| **Lengkung** | Dark green, arch-shaped cream card, blurred photo behind |
| **Gelombang** | Clear photo on top, cream wave panel below |
| **Terang** | Bright cream look, photo faint in the background |
| **Kartu kaca** | Full sharp photo, frosted cream card at the bottom |
| **Bingkai** | Full photo inside a thin cream frame, text on the photo |

### 2. Add the khutbah photo

Under **Foto khutbah**, tap **Pilih atau tarik foto ke sini** and choose the photo. On a computer you can also drag the photo onto the box, or copy it and press **Ctrl+V**.

![Foto khutbah: upload box with the chosen photo](images/3-upload-photo.png)

To use a different photo, upload again. To remove it, tap **Hapus foto**.

### 3. Fill in the summary

![Isi ringkasan: the form](images/4-fill-form.png)

| Field | What to write |
|---|---|
| **Tanggal** | Date of the khutbah. It starts on the coming Friday. |
| **Khatib** | The khatib's name, e.g. `Ust. Ahmad` |
| **Masjid** | The masjid's name |
| **Tema khutbah** | The theme or title of the khutbah |
| **Poin ringkasan** | The main points, **one point per line**, up to 5. Numbers and dashes at the start are removed automatically. |
| **Kutipan ayat atau hadits** | Optional. One ayat or hadith quoted in the khutbah. Leave it empty to hide the quote box. |
| **Sumber kutipan** | Where the quote is from, e.g. `QS. Al-Kautsar: 2` |

Tips:
- **Short points read best.** One or two sentences each. If the text is long, the app shrinks the font so it still fits.
- **Any field can be left empty.** It is simply left out of the image.
- **The form starts with sample text.** **Kosongkan** clears the summary fields; **Isi contoh** puts the sample back.
- **Your text is remembered** in this browser, so next week you only change what's new.

### 4. Adjust the look (optional)

Open **Pengaturan lain** at the bottom of the form.

![Pengaturan lain: account name, username, hashtag and photo sliders](images/5-more-settings.png)

| Setting | What it does |
|---|---|
| **Nama akun** | Name shown at the top (default `Pemuda Ngabarin`) |
| **Username** | Your Instagram handle, e.g. `@pemudangabarin` (empty = hidden) |
| **Tagar** | Hashtag at the bottom (default `#JumatBerkah`) |
| **Blur foto** | How blurry the background photo is. Each design remembers its own setting. |
| **Gelap lapisan** | How strong the green (or cream) layer over the photo is. More = text easier to read. |
| **Geser kiri–kanan / atas–bawah** | Moves the photo if the important part (e.g. the khatib) is cut off |

### 5. Download

Check the preview under **Hasil & unduh**, then tap:

![Download buttons](images/6-download.png)

- **Unduh PNG**: best quality.
- **JPG**: smaller file, good for sending on WhatsApp.

The file is named after the date, e.g. `ringkasan-khutbah-2026-12-18.png`.

**Download not working?** Tap **Tidak bisa mengunduh? Simpan manual** under the preview. The finished image appears; **long-press it** (phone) or **right-click → Save image** (computer).

---

## Example result

Made with the **Gelombang** design and a sample photo:

![Example output image](images/8-result.png)

---

## Questions

**The photo is cropped wrong.** Use **Geser kiri–kanan** and **Geser atas–bawah** in *Pengaturan lain*.

**The text is hard to read on my photo.** Raise **Gelap lapisan**, or raise **Blur foto** so the background is calmer.

**I don't see my photo in the downloaded image.** Make sure the photo shows next to **Hapus foto** before you download. Some iPhone photos (HEIC) may not open; take a screenshot of the photo and upload that instead.

**Can I make a square or 4:5 feed post?** Not yet. The app makes 9:16 Story images only.
