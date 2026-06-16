# 📁 Multer — Personal Reference Doc

> File upload handling ke liye Express middleware.
> Cloudinary ke saath milake use karna — yahi best combo hai.

---

## 📦 Installation

```bash
npm install multer
```

---

## 🧠 Pehle Samjho — DiskStorage vs MemoryStorage

| | DiskStorage | MemoryStorage |
|---|---|---|
| **File kahan jaati hai** | Server ki hard disk pe | RAM (buffer) mein |
| **Kab use karo** | Large files, processing baad mein | Cloudinary/S3 direct upload |
| **Disk usage** | Haan, cleanup karni padti hai | Nahi |
| **Speed** | Thoda slow | Fast |
| **Photographer_Studio mein** | ❌ Avoid | ✅ Use karo |

---

## ⚙️ Setup — 2 Tarike

### Option A: MemoryStorage (Cloudinary ke saath — RECOMMENDED)

```js
// middleware/multer.js

import multer from "multer";

const storage = multer.memoryStorage(); // File RAM mein aayegi as Buffer

const fileFilter = (req, file, cb) => {
  const allowedTypes = ["image/jpeg", "image/png", "image/webp", "image/gif"];

  if (allowedTypes.includes(file.mimetype)) {
    cb(null, true);  // Accept karo
  } else {
    cb(new Error("Sirf image files allowed hain (jpg, png, webp, gif)"), false);
  }
};

export const upload = multer({
  storage,
  fileFilter,
  limits: {
    fileSize: 5 * 1024 * 1024, // 5MB max
  },
});
```

---

### Option B: DiskStorage (local disk pe save karna ho toh)

```js
import multer from "multer";
import path from "path";

const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, "./uploads"); // Yeh folder exist karna chahiye
  },
  filename: (req, file, cb) => {
    const ext = path.extname(file.originalname);          // .jpg
    const name = path.basename(file.originalname, ext);   // photo
    const unique = Date.now() + "-" + Math.round(Math.random() * 1e9);
    cb(null, `${name}-${unique}${ext}`);  // photo-1234567890.jpg
  },
});

export const upload = multer({ storage });
```

---

## 🛣️ Route Mein Use Karna

```js
// routes/photo.routes.js
import express from "express";
import { upload } from "../middleware/multer.js";
import { uploadPhoto } from "../controllers/photo.controller.js";

const router = express.Router();

// Single file
router.post("/upload", upload.single("photo"), uploadPhoto);

// Multiple files (max 5)
router.post("/upload-many", upload.array("photos", 5), uploadPhoto);

// Multiple fields
router.post("/upload-mixed", upload.fields([
  { name: "avatar", maxCount: 1 },
  { name: "gallery", maxCount: 4 }
]), uploadPhoto);

export default router;
```

---

## 🎮 Controller Mein req.file Access Karna

### Single file ke liye (`upload.single`)

```js
// controllers/photo.controller.js

export const uploadPhoto = async (req, res) => {
  try {
    // req.file — single file object
    console.log(req.file);
    /*
    {
      fieldname: "photo",
      originalname: "my-photo.jpg",
      mimetype: "image/jpeg",
      size: 245000,             // bytes
      buffer: <Buffer ...>      // MemoryStorage mein milega
      path: "./uploads/..."     // DiskStorage mein milega
    }
    */

    if (!req.file) {
      return res.status(400).json({ error: "Koi file nahi mili" });
    }

    // Cloudinary pe upload (MemoryStorage use karte ho toh)
    const b64 = `data:${req.file.mimetype};base64,${req.file.buffer.toString("base64")}`;
    const result = await cloudinary.uploader.upload(b64, {
      folder: "my-project/photos",
    });

    res.status(201).json({
      message: "Upload ho gaya!",
      url: result.secure_url,
      publicId: result.public_id,
    });

  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
```

---

### Multiple files ke liye (`upload.array`)

```js
export const uploadMany = async (req, res) => {
  // req.files — array hota hai
  if (!req.files || req.files.length === 0) {
    return res.status(400).json({ error: "Koi files nahi mili" });
  }

  const uploadPromises = req.files.map((file) => {
    const b64 = `data:${file.mimetype};base64,${file.buffer.toString("base64")}`;
    return cloudinary.uploader.upload(b64, { folder: "my-project/gallery" });
  });

  const results = await Promise.all(uploadPromises);
  const urls = results.map((r) => ({ url: r.secure_url, publicId: r.public_id }));

  res.status(201).json({ message: "Sab upload ho gaye!", photos: urls });
};
```

---

## ❌ Error Handling (Multer Errors)

Multer ke errors Express ke normal error handler mein alag tarike se aate hain:

```js
// routes mein ya app.js mein
router.post("/upload", (req, res, next) => {
  upload.single("photo")(req, res, (err) => {
    if (err instanceof multer.MulterError) {
      // Multer specific error
      if (err.code === "LIMIT_FILE_SIZE") {
        return res.status(400).json({ error: "File bahut badi hai (max 5MB)" });
      }
      return res.status(400).json({ error: err.message });
    } else if (err) {
      // Custom fileFilter error (jo humne throw ki)
      return res.status(400).json({ error: err.message });
    }
    // Sab theek hai — controller pe jaao
    next();
  });
}, uploadPhoto);
```

---

## 🔗 Full Flow — Multer + Cloudinary Together

```
Frontend (FormData)
       ↓
   Express Route
       ↓
   Multer Middleware  ← file validate + parse karta hai
       ↓
   req.file.buffer   ← RAM mein file hai
       ↓
   Cloudinary Upload ← buffer → Cloudinary
       ↓
   DB Save           ← secure_url + public_id store karo
       ↓
   Response to Frontend
```

---

## 📬 Frontend Se Request Kaise Karein

```js
// Vanilla JS
const formData = new FormData();
formData.append("photo", fileInput.files[0]); // "photo" = field name in multer

const res = await fetch("/api/photos/upload", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${token}`, // Agar auth hai
    // Content-Type mat lagao — browser automatically multipart/form-data set karta hai
  },
  body: formData,
});
```

> ⚠️ **Important:** `Content-Type: "multipart/form-data"` manually mat lagao — browser khud lagata hai boundary ke saath. Manually set karne se upload break ho jaata hai.

---

## ⚠️ Common Mistakes

```js
// ❌ GALAT — MemoryStorage use karo DiskStorage nahi (Cloudinary ke liye)
// Disk pe save kiya, phir Cloudinary pe upload kiya, phir delete kiya — unnecessary!

// ✅ SAHI — MemoryStorage → directly Cloudinary

// ❌ GALAT — req.file check nahi kiya
const result = await cloudinary.uploader.upload(req.file.buffer); // req.file undefined crash!

// ✅ SAHI
if (!req.file) return res.status(400).json({ error: "File required" });

// ❌ GALAT — Content-Type header manually set kiya
headers: { "Content-Type": "multipart/form-data" } // boundary missing → broken upload

// ✅ SAHI — Headers mein sirf Authorization daalo, Content-Type mat daalo
```

---

## 📋 Multer Error Codes Reference

| Code | Matlab |
|---|---|
| `LIMIT_FILE_SIZE` | File size limit cross ho gaya |
| `LIMIT_FILE_COUNT` | `array()` mein max count cross |
| `LIMIT_FIELD_KEY` | Field name too long |
| `LIMIT_UNEXPECTED_FILE` | Expected field name match nahi hua |

---

*Last updated: 2025 | Stack: Node.js + Express + Multer + Cloudinary + MongoDB*
