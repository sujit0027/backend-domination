# ☁️ Cloudinary — Complete Setup & Usage Guide

> **Copy-paste ready documentation.**
> Multer ke saath full integration, upload/update/delete support.
> Bas `.env` mein apni keys daalo aur use karo.

---

## 📦 Step 1 — Install

```bash
npm install cloudinary multer dotenv
```

---

## 🔐 Step 2 — `.env` File

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

> **Keys kahan milengi?**
> [cloudinary.com](https://cloudinary.com) → Login → Dashboard → API Keys section

---

## ⚡ Step 3 — Load `.env`

App entrypoint mein `.env` load karo:

```js
import dotenv from 'dotenv';
dotenv.config();
```

Ya agar CommonJS hai:

```js
require('dotenv').config();
```

---

## ⚙️ Step 4 — Cloudinary Connection File

Ek baar banao, poore project mein import karo.

```js
// src/config/cloudinary.connection.js

import { v2 as cloudinary } from 'cloudinary';

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

export default cloudinary;
```

---

## 📁 Step 5 — Multer Setup (Memory Storage)

> **Kyun memory storage?**
> File disk pe save nahi hoti — seedha RAM mein `buffer` ban kar Cloudinary pe jati hai.

```js
// src/middleware/multer.middleware.js

import multer from 'multer';

const storage = multer.memoryStorage();
export const upload = multer({
  storage,
  limits: { fileSize: 5 * 1024 * 1024 },
  fileFilter: (req, file, cb) => {
    if (file.mimetype.startsWith('image/')) {
      cb(null, true);
    } else {
      cb(new Error('sirf image files allowed hai!', false));
    }
  },
});
```

---

## 🔧 Step 6 — Cloudinary Service Helpers

Option 1: helper with stream conversion.

```js
// src/utils/cloudinaryHelpers.js

import { Readable } from 'stream';

export const bufferToStream = (buffer) => {
  const readable = new Readable();
  readable.push(buffer);
  readable.push(null);
  return readable;
};
```

Option 2: direct `.end(req.file.buffer)` without helper.

---

## 🚀 Step 7 — CRUD Usage Examples

### 1) Create / Upload

```js
import express from 'express';
import cloudinary from './src/config/cloudinary.connection.js';
import { upload } from './src/middleware/multer.middleware.js';
import { bufferToStream } from './src/utils/cloudinaryHelpers.js';

const app = express();

app.post('/api/posts', upload.single('image'), async (req, res) => {
  try {
    if (!req.file) return res.status(400).json({ error: 'koi file nahi mila' });

    const stream = bufferToStream(req.file.buffer);
    const result = await new Promise((resolve, reject) => {
      const uploadStream = cloudinary.uploader.upload_stream(
        {
          folder: 'practise_uploads',
          resource_type: 'image',
        },
        (error, result) => {
          if (error) reject(error);
          else resolve(result);
        }
      );
      stream.pipe(uploadStream);
    });

    res.json({
      message: 'Image upload ho gyi!',
      url: result.secure_url,
      public_id: result.public_id,
      width: result.width,
      height: result.height,
      format: result.format,
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### 2) Update / Replace Image

```js
app.put('/api/posts/:id', upload.single('image'), async (req, res) => {
  try {
    const postId = req.params.id;
    const existingPost = await Post.findById(postId);
    if (!existingPost) return res.status(404).json({ error: 'Post nahi mila' });

    if (req.file) {
      await cloudinary.uploader.destroy(existingPost.image.public_id);

      const stream = bufferToStream(req.file.buffer);
      const result = await new Promise((resolve, reject) => {
        const uploadStream = cloudinary.uploader.upload_stream(
          { folder: 'practise_uploads', resource_type: 'image' },
          (error, result) => {
            if (error) reject(error);
            else resolve(result);
          }
        );
        stream.pipe(uploadStream);
      });

      existingPost.image = {
        public_id: result.public_id,
        url: result.secure_url,
        format: result.format,
        bytes: result.bytes,
      };
    }

    existingPost.title = req.body.title || existingPost.title;
    await existingPost.save();

    res.json({ message: 'Post updated ho gya', post: existingPost });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### 3) Delete Image + Record

```js
app.delete('/api/posts/:id', async (req, res) => {
  try {
    const postId = req.params.id;
    const existingPost = await Post.findById(postId);
    if (!existingPost) return res.status(404).json({ error: 'Post nahi mila' });

    await cloudinary.uploader.destroy(existingPost.image.public_id);
    await Post.findByIdAndDelete(postId);

    res.json({ message: 'Post aur image dono delete ho gaye' });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

---

## 🗂️ Recommended Folder Structure

```text
src/
  config/
    cloudinary.connection.js
    mongoose.connection.js
  controllers/
    auth.controller.js
    post.controller.js
  middleware/
    auth.middleware.js
    multer.middleware.js
    error.middleware.js
  models/
    owner.model.js
    post.model.js
  routes/
    auth.routes.js
    post.routes.js
  services/
    auth.services.js
    cloudinary.services.js
    post.services.js
  utils/
    apiResponse.js
    cloudinaryHelpers.js
```

---

## 💡 Extra Improvements

- `post.model.js` mein `image` object store karo:
  - `public_id`
  - `secure_url`
  - `format`
  - `bytes`
- Use auth middleware so sirf owner hi update/delete kar sake.
- Add centralized error handling middleware.
- Validate `req.file` and response messages clearly.

---

## ✅ Notes

- `upload.single('image')` ka field name client-side form mein same hona chahiye.
- `public_id` save karna zaroori hai takay update aur delete sahi se ho.
- Cloudinary ka `destroy()` call use karo jab asset remove karna ho.
- Agar disk storage nahi chahiye, memory storage best choice hai.
