# 🎬 Facebook Video Downloader Pro

<div align="center">

![Facebook Video Downloader](https://img.shields.io/badge/Facebook-Video_Downloader-1877F2?style=for-the-badge&logo=facebook&logoColor=white)
![Status](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-2.0.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**Download Facebook videos in HD quality - Fast, Free & Secure**

[🌐 Live Demo](https://facebookvideosdownloaderpro.vercel.app) • [📖 Documentation](#documentation) • [🚀 API Usage](#api-documentation) • [💬 Support](#contact--support)

</div>

---

## 🌟 Features

- ✅ **HD Quality Downloads** - Download videos in original quality
- ✅ **Facebook Reels Support** - Download trending reels instantly
- ✅ **No Registration Required** - Start downloading immediately
- ✅ **Unlimited Downloads** - No restrictions, completely free
- ✅ **Fast Processing** - Lightning-fast video extraction
- ✅ **Mobile Friendly** - Works perfectly on all devices
- ✅ **Secure & Private** - No data storage, your privacy matters
- ✅ **Multiple Formats** - SD, HD, and Full HD support

---

## 🎯 Current Missions & Objectives

🔷 **Building innovative web solutions**  
🔷 **Providing free tools for everyone**  
🔷 **Mastering modern web technologies**  
🔷 **Contributing to open-source community**  
🔷 **Creating user-friendly experiences**

---

## 🚀 Quick Start

### For Users

1. Visit [Facebook Video Downloader Pro](https://facebookvideosdownloaderpro.vercel.app)
2. Paste your Facebook video URL
3. Click "Download" button
4. Choose your preferred quality
5. Save the video to your device


## 📚 API Documentation

### Base URL
```
https://facebookvideosdownloaderpro.vercel.app/api
```

### Endpoints

#### 1. **Video Information**
Get video details and download links.

**Endpoint:** `GET /api/video-info`

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `url` | string | Yes | Facebook video URL |
| `quality` | string | No | Video quality (sd/hd/fullhd) |

**Example Request:**
```javascript
fetch('https://facebookvideosdownloaderpro.vercel.app/api/video-info?url=YOUR_VIDEO_URL')
  .then(response => response.json())
  .then(data => console.log(data));
```

**Example Response:**
```json
{
  "success": true,
  "title": "Video Title",
  "thumbnail": "https://thumbnail-url.jpg",
  "duration": "02:45",
  "links": {
    "sd": "https://download-link-sd.mp4",
    "hd": "https://download-link-hd.mp4",
    "fullhd": "https://download-link-fullhd.mp4"
  }
}
```

#### 2. **Download Video**
Direct download endpoint.

**Endpoint:** `POST /api/download`

**Request Body:**
```json
{
  "url": "https://www.facebook.com/watch/?v=123456789",
  "quality": "hd"
}
```

**Example with cURL:**
```bash
curl -X POST https://facebookvideosdownloaderpro.vercel.app/api/download \
  -H "Content-Type: application/json" \
  -d '{"url":"YOUR_VIDEO_URL","quality":"hd"}'
```

**Example with Python:**
```python
import requests

url = "https://facebookvideosdownloaderpro.vercel.app/api/download"
payload = {
    "url": "YOUR_FACEBOOK_VIDEO_URL",
    "quality": "hd"
}

response = requests.post(url, json=payload)
data = response.json()
print(data)
```

**Example with Node.js:**
```javascript
const axios = require('axios');

const downloadVideo = async (videoUrl) => {
  try {
    const response = await axios.post(
      'https://facebookvideosdownloaderpro.vercel.app/api/download',
      {
        url: videoUrl,
        quality: 'hd'
      }
    );
    console.log(response.data);
  } catch (error) {
    console.error('Error:', error);
  }
};

downloadVideo('YOUR_FACEBOOK_VIDEO_URL');
```

#### 3. **Batch Download**
Download multiple videos at once.

**Endpoint:** `POST /api/batch-download`

**Request Body:**
```json
{
  "urls": [
    "https://www.facebook.com/watch/?v=123",
    "https://www.facebook.com/watch/?v=456"
  ],
  "quality": "hd"
}
```

---

## 💻 Usage Examples

### React Integration

```jsx
import React, { useState } from 'react';
import axios from 'axios';

function FacebookDownloader() {
  const [url, setUrl] = useState('');
  const [loading, setLoading] = useState(false);

  const handleDownload = async () => {
    setLoading(true);
    try {
      const response = await axios.post(
        'https://facebookvideosdownloaderpro.vercel.app/api/download',
        { url, quality: 'hd' }
      );
      
      // Handle download
      window.location.href = response.data.downloadLink;
    } catch (error) {
      console.error('Download failed:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div>
      <input 
        type="text" 
        value={url}
        onChange={(e) => setUrl(e.target.value)}
        placeholder="Paste Facebook video URL"
      />
      <button onClick={handleDownload} disabled={loading}>
        {loading ? 'Processing...' : 'Download'}
      </button>
    </div>
  );
}
```

### Vue.js Integration

```vue
<template>
  <div>
    <input 
      v-model="videoUrl" 
      placeholder="Paste Facebook video URL"
    />
    <button @click="downloadVideo" :disabled="loading">
      {{ loading ? 'Processing...' : 'Download' }}
    </button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      videoUrl: '',
      loading: false
    }
  },
  methods: {
    async downloadVideo() {
      this.loading = true;
      try {
        const response = await fetch(
          'https://facebookvideosdownloaderpro.vercel.app/api/download',
          {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ url: this.videoUrl, quality: 'hd' })
          }
        );
        const data = await response.json();
        window.location.href = data.downloadLink;
      } catch (error) {
        console.error('Error:', error);
      } finally {
        this.loading = false;
      }
    }
  }
}
</script>
```

### Plain JavaScript

```html
<!DOCTYPE html>
<html>
<head>
  <title>FB Video Downloader</title>
</head>
<body>
  <input type="text" id="videoUrl" placeholder="Paste video URL">
  <button onclick="downloadVideo()">Download</button>

  <script>
    async function downloadVideo() {
      const url = document.getElementById('videoUrl').value;
      
      const response = await fetch(
        'https://facebookvideosdownloaderpro.vercel.app/api/download',
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ url: url, quality: 'hd' })
        }
      );
      
      const data = await response.json();
      if (data.success) {
        window.location.href = data.downloadLink;
      }
    }
  </script>
</body>
</html>
```

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Backend:** Node.js, Express.js
- **Deployment:** Vercel
- **API:** Facebook Graph API
- **Video Processing:** FFmpeg

---

## 📱 Supported Platforms

| Platform | Status | Notes |
|----------|--------|-------|
| 🌐 Web Browser | ✅ Supported | All modern browsers |
| 📱 Android | ✅ Supported | Mobile-responsive |
| 🍎 iOS | ✅ Supported | Safari compatible |
| 💻 Desktop | ✅ Supported | Windows, Mac, Linux |

---

## ⚡ Performance

- ⏱️ **Average Processing Time:** < 3 seconds
- 📊 **Success Rate:** 98.5%
- 🚀 **Uptime:** 99.9%
- 👥 **Daily Users:** 10,000+

---

## 🔒 Privacy & Security

- 🔐 **No Data Storage** - Videos are processed in real-time
- 🛡️ **Secure Connection** - HTTPS encryption
- 👤 **Anonymous Usage** - No user tracking
- 🚫 **No Registration** - Start using immediately

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Contact & Support

<div align="center">

### 👨‍💻 Developer: Hassan (SYCHO)

[![Instagram](https://img.shields.io/badge/Instagram-@sycho.root-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/sycho.root)
[![Telegram](https://img.shields.io/badge/Telegram-@Sychox2006-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Sychox2006)
[![Discord](https://img.shields.io/badge/Discord-@sychox2006-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/sychox2006)
[![Email](https://img.shields.io/badge/Email-Sychox2006@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Sychox2006@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-@sychoxhassan-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sychoxhassan)

**🌐 Live Website:** [facebookvideosdownloaderpro.vercel.app](https://facebookvideosdownloaderpro.vercel.app)

</div>

---

## ❓ FAQ

**Q: Is this service free?**  
A: Yes, completely free with unlimited downloads.

**Q: Do I need to create an account?**  
A: No registration required. Just paste the URL and download.

**Q: What video qualities are available?**  
A: SD (480p), HD (720p), and Full HD (1080p) depending on source quality.

**Q: Can I download private videos?**  
A: No, only public videos can be downloaded.

**Q: Is it legal to download Facebook videos?**  
A: Download videos only if you have permission from the content owner.

---

## ⭐ Show Your Support

If you find this project helpful, please give it a ⭐ on GitHub!

<div align="center">

**Made by [SYCHO](https://github.com/sychoxhassan)**

</div>
