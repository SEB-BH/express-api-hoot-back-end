# Configure image upload

## Configure Cloudinary

Create `config/cloudinary.js`:

```js
const cloudinary = require('cloudinary').v2

cloudinary.config({
    cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
    api_key: process.env.CLOUDINARY_API_KEY,
    api_secret: process.env.CLOUDINARY_API_SECRET,
})

module.exports = cloudinary
```

## Configure Multer

Create `middleware/upload.js`:

```js
const multer = require('multer')

const storage = multer.memoryStorage()

const upload = multer({
    storage,
    limits: { fileSize: 5 * 1024 * 1024 },
    fileFilter: (req, file, callback) => {
        if (file.mimetype.startsWith('image/')) {
            callback(null, true)
        } else {
            callback(new Error('Please upload an image file.'), false)
        }
    },
})

module.exports = upload
```

`memoryStorage()` keeps the upload in memory just long enough to send it to Cloudinary. The API does not permanently store image files on the server.

## Add an upload helper

At the top of `controllers/hoots.js`, import the model and Cloudinary, then add this helper:

```js
const Hoot = require('../models/hoot')
const cloudinary = require('../config/cloudinary')

const uploadImage = (fileBuffer) => {
    return new Promise((resolve, reject) => {
        const uploadStream = cloudinary.uploader.upload_stream(
            { folder: 'hoot' },
            (error, result) => {
                if (error) reject(error)
                else resolve(result)
            }
        )

        uploadStream.end(fileBuffer)
    })
}
```

The Promise lets us `await uploadImage(req.file.buffer)` inside a controller.
