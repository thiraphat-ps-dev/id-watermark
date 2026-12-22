# ID Copy Watermark · ลายน้ำสำเนาบัตร

Put "For … only" across a photo of an ID card or document, cover the details the recipient does not need, and save it as a picture or a PDF. The page is in Thai, with an English switch.

**Live:** https://thiraphat-ps-dev.github.io/id-watermark/

ใส่ข้อความ "ใช้สำหรับ…เท่านั้น" บนรูปบัตรประชาชนหรือเอกสาร ปิดข้อมูลที่ไม่จำเป็น แล้วบันทึกเป็นรูปหรือ PDF ก่อนส่งให้คนอื่น รูปอยู่ในเครื่องของคุณ ไม่ถูกอัปโหลด

One HTML file. No build step, no dependencies. A Content-Security-Policy in the page blocks network requests from its code, so the picture has nowhere to go.

## What it does

- **Watermark** with the purpose, the recipient and today's date (Buddhist year in Thai), repeated across the whole picture. Strength, size, density and colour can be changed.
- **Black bars** drawn by finger, mouse or keyboard. They are painted into the saved picture; the original pixels are not in the file.
- **Up to 10 pictures**, for example the front and back of a card, saved one by one or together as an A4 PDF.
- **Share** straight to another app on phones that support it.
- **Metadata is dropped.** The picture is encoded again, so the camera's EXIF data, including location, is not copied.

## Limits

- A watermark lowers the risk of a copy being reused. It does not stop every forgery, and image editing tools can remove some watermarks.
- HEIC photos open only in browsers that can decode them, such as Safari. Elsewhere, convert them to JPG first.
- Pictures are scaled down to 2400 pixels on the long side.

## How it was checked

In Chromium, at desktop and phone sizes: drawing, moving and deleting bars, rotating a picture with its bars, a photo with EXIF orientation, a file that cannot be read, and the saved JPEG and two-page PDF opened again. Not tested on a physical phone, in Safari or in Firefox.

## License

MIT
