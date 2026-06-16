# ☁️ Cloudinary — Personal Reference Doc

> Yeh file meri personal reference hai. Jab bhi Cloudinary use karna ho future mein,
> yahan se dekh lena — setup se lekar use tak sab kuch hai.

---

## 📦 Installation

```bash
npm install cloudinary
```

---

## 🔐 .env Setup

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

> **Kahan milega?** → [cloudinary.com](https://cloudinary.com) → Dashboard → API Keys

---

## ⚙️ cloudinary.connection.js

Yeh file ek baar bana aur poore project mein import kar.

```js
// lib/cloudinary.connection.js

import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

export default cloudinary;
```

> **Import kaise karein?**
> ```js
> import cloudinary from "../lib/cloudinary.connection.js";
> ```

---

## 📤 Image Upload — 3 Tarike

### 1. File Path se Upload (local file)

```js
const result = await cloudinary.uploader.upload("./uploads/photo.jpg", {
  folder: "my-project/photos",  // Cloudinary mein folder
});

console.log(result.secure_url); // Public URL mil gayi
```

---

### 2. Buffer se Upload (Multer ke saath best combo)

Jab Multer `memoryStorage` use kare (file disk pe save nahi hoti, directly RAM mein hoti hai):

```js
// Buffer ko base64 string mein convert karo
const base64String = `data:${file.mimetype};base64,${file.buffer.toString("base64")}`;

const result = await cloudinary.uploader.upload(base64String, {
  folder: "my-project/photos",
  resource_type: "auto", // image/video/raw — auto detect
});

console.log(result.secure_url);
```

---

### 3. Stream se Upload (large files ke liye)

```js
import { Readable } from "stream";

const uploadStream = (buffer) => {
  return new Promise((resolve, reject) => {
    const stream = cloudinary.uploader.upload_stream(
      { folder: "my-project" },
      (error, result) => {
        if (error) reject(error);
        else resolve(result);
      }
    );
    Readable.from(buffer).pipe(stream);
  });
};

// Usage:
const result = await uploadStream(req.file.buffer);
console.log(result.secure_url);
```

---

## 🗑️ Image Delete

```js
// public_id chahiye — jo upload result mein milta hai
await cloudinary.uploader.destroy("my-project/photos/photo123");
```

> **Tip:** `result.public_id` hamesha database mein save karo — delete ke liye zaroori hai.

---

## 🔄 Image Transform (URL mein hi)

Cloudinary ka magic — URL mein hi transformations daal do:

```js
const url = cloudinary.url("my-project/photos/photo123", {
  width: 400,
  height: 400,
  crop: "fill",        // fill | fit | thumb | scale
  quality: "auto",     // auto optimize karta hai
  fetch_format: "auto" // WebP/AVIF automatically serve karta hai
});
```

Ya directly URL mein likho:
```
https://res.cloudinary.com/your-cloud/image/upload/w_400,h_400,c_fill/my-project/photos/photo123.jpg
```

---

## 📋 Upload Result Object — Kya Kya Milta Hai

```js
{
  public_id: "my-project/photos/photo123",   // <- DB mein save karo (delete ke liye)
  secure_url: "https://res.cloudinary.com/...", // <- Frontend ko do
  url: "http://...",                          // HTTP version (avoid karo)
  format: "jpg",
  width: 1920,
  height: 1080,
  bytes: 245000,                              // File size in bytes
  created_at: "2025-01-01T00:00:00Z",
  resource_type: "image"
}
```

---

## ✅ Useful Options — Upload Ke Time

| Option | Kya Karta Hai | Example |
|---|---|---|
| `folder` | Cloudinary mein folder | `"projects/gallery"` |
| `resource_type` | Type specify karo | `"image"` / `"video"` / `"auto"` |
| `public_id` | Custom ID do | `"user_123_avatar"` |
| `overwrite` | Same ID pe overwrite | `true` |
| `transformation` | Upload pe hi transform | `[{ width: 800 }]` |
| `tags` | Tags lagao | `["portfolio", "2025"]` |

---

## ⚠️ Common Mistakes

```js
// ❌ GALAT — Credentials hardcode mat karo
cloudinary.config({ api_secret: "abc123xyz" });

// ✅ SAHI — Hamesha .env se lo
cloudinary.config({ api_secret: process.env.CLOUDINARY_API_SECRET });

// ❌ GALAT — public_id DB mein nahi save kiya
const result = await cloudinary.uploader.upload(file);
// Ab delete kaise karoge?

// ✅ SAHI — public_id save karo
const result = await cloudinary.uploader.upload(file);
await Photo.create({ url: result.secure_url, publicId: result.public_id });
```

---

## 🗂️ Folder Structure (My Project Convention)

```
cloudinary/
├── project-name/
│   ├── photos/          ← user uploaded images
│   ├── thumbnails/      ← processed thumbnails
│   └── avatars/         ← profile pictures
```

---

*Last updated: 2025 | Stack: Node.js + Express + Multer + MongoDB*
