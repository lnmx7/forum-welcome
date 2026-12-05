# Auto Welcome Reply on Forum Channel Posts

> An event that automatically replies to every new post in a chosen forum channel with a welcome message and guidelines (write the problem details, close the post when solved). Good for support servers.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/forum-welcome)

**Language:** JavaScript  
`Discord` `Discord.js` `Events` `Forum` `Threads` `threadCreate` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `threadCreate.js` file inside the `events` folder
2. Change `PUT_FORUM_ID_HERE` to the forum channel ID (right-click the channel → Copy ID, with Developer Mode on)
3. Make sure the bot can see the channel and send in posts (Send Messages in Posts)
4. Start the bot with the {{Run command}} and create a post to test it

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `threadCreate.js` داخل مجلد `events`
2. غيّر `PUT_FORUM_ID_HERE` إلى آيدي روم المنتدى (كليك يمين على الروم ← نسخ المعرّف، مع تفعيل وضع المطور)
3. تأكد أن البوت يقدر يشوف الروم ويرسل في المنشورات (Send Messages in Posts)
4. شغّل البوت عن طريق {{أمر التشغيل}} وأنشئ منشوراً للتجربة

## 💻 Code

See [`threadCreate.js`](threadCreate.js).

## 📝 بالعربي

**كود رد ترحيب تلقائي على منشورات روم المنتدى (Forum)**

حدث يرد تلقائياً على أي منشور جديد في روم منتدى محدد برسالة ترحيب وإرشادات (اكتب تفاصيل المشكلة، أغلق المنشور إذا انحلت). مناسب لسيرفرات الدعم.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/forum-welcome/releases)
