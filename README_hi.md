# Hexo - तेज़, सरल और शक्तिशाली ब्लॉग फ्रेमवर्क

<p align="center">
  <a href="https://hexo.io">
    <img src="https://github.com/hexojs/logo/raw/master/hexo-logo-avatar.png" alt="Hexo logo" width="100" height="100">
  </a>
</p>

<p align="center">एक तेज़, सरल और शक्तिशाली ब्लॉग फ्रेमवर्क</p>

<p align="center">
  <a href="https://www.npmjs.com/package/hexo"><img src="https://img.shields.io/npm/v/hexo.svg" alt="npm version"></a>
  <a href="https://github.com/hexojs/hexo/actions/workflows/tester.yml"><img src="https://github.com/hexojs/hexo/actions/workflows/tester.yml/badge.svg" alt="Build Status"></a>
  <a href="https://coveralls.io/github/hexojs/hexo?branch=master"><img src="https://coveralls.io/repos/github/hexojs/hexo/badge.svg?branch=master" alt="Coverage Status"></a>
</p>

## Hexo क्या है?

Hexo एक तेज़, सरल और शक्तिशाली ब्लॉग फ्रेमवर्क है। आप Markdown (या अन्य मार्कअप भाषाओं) में अपने पोस्ट लिखते हैं और Hexo सेकंडों में सुंदर थीम के साथ स्टैटिक फाइलें जेनरेट करता है।

## मुख्य विशेषताएं

- **बेहद तेज़ जेनरेशन** - Node.js की शक्ति से सैकड़ों फाइलें सेकंडों में बनती हैं
- **Markdown समर्थन** - GitHub Flavored Markdown और अधिकांश Octopress प्लगइन्स का समर्थन
- **वन-कमांड परिनियोजन** - GitHub Pages, Heroku आदि पर आसानी से deploy करें
- **शक्तिशाली प्लगइन सिस्टम** - सुविधाओं को बढ़ाने के लिए npm पैकेज इंस्टॉल करें
- **सुंदर थीम** - EJS, Pug, और Stylus के साथ, बहुत सारी थीम उपलब्ध हैं

## इंस्टॉलेशन

### आवश्यकताएं

Hexo इंस्टॉल करने से पहले, आपको निम्न चीज़ें इंस्टॉल करनी होंगी:

- [Node.js](http://nodejs.org/) (कम से कम Node.js 14.x की आवश्यकता है, नवीनतम LTS संस्करण की सिफारिश की जाती है)
- [Git](http://git-scm.com/)

यदि आपका कंप्यूटर पहले से ही इन्हें पूरा करता है, तो बधाई हो! बस npm के साथ Hexo इंस्टॉल करें:

```bash
$ npm install -g hexo-cli
```

### नया प्रोजेक्ट बनाना

एक बार Hexo इंस्टॉल हो जाने के बाद, निम्न कमांड चलाकर एक फ़ोल्डर में Hexo को इनिशियलाइज़ करें:

```bash
$ hexo init <folder>
$ cd <folder>
$ npm install
```

एक बार इनिशियलाइज़ हो जाने के बाद, आपका प्रोजेक्ट फ़ोल्डर इस तरह दिखेगा:

```
.
├── _config.yml
├── package.json
├── scaffolds
├── source
|   ├── _drafts
|   └── _posts
└── themes
```

### कॉन्फ़िगरेशन

`_config.yml` फाइल में आप अपनी साइट की सेटिंग्स कॉन्फ़िगर कर सकते हैं। अधिकांश सेटिंग्स यहाँ विस्तार से बताई गई हैं: [कॉन्फ़िगरेशन](https://hexo.io/docs/configuration.html)

## बुनियादी उपयोग

### नया पोस्ट बनाना

```bash
$ hexo new "मेरा नया पोस्ट"
```

अधिक जानकारी: [लेखन](https://hexo.io/docs/writing.html)

### सर्वर शुरू करना

```bash
$ hexo server
```

अधिक जानकारी: [सर्वर](https://hexo.io/docs/server.html)

### स्टैटिक फाइलें जेनरेट करना

```bash
$ hexo generate
```

अधिक जानकारी: [जेनरेटिंग](https://hexo.io/docs/generating.html)

### रिमोट साइट्स पर परिनियोजन

```bash
$ hexo deploy
```

अधिक जानकारी: [परिनियोजन](https://hexo.io/docs/deployment.html)

## सामान्य कमांड्स

```bash
$ hexo new "पोस्ट का नाम"       # नया पोस्ट बनाता है
$ hexo new page "पेज का नाम"    # नया पेज बनाता है
$ hexo generate                  # स्टैटिक फाइलें जेनरेट करता है
$ hexo server                    # लोकल सर्वर शुरू करता है
$ hexo deploy                    # वेबसाइट को deploy करता है
$ hexo clean                     # कैश फाइल और जेनरेट की गई फाइलें साफ करता है
```

### शॉर्टकट कमांड्स

```bash
$ hexo g   # hexo generate
$ hexo s   # hexo server
$ hexo d   # hexo deploy
```

## थीम्स

Hexo शक्तिशाली थीमिंग सिस्टम प्रदान करता है। आप आसानी से थीम बदल सकते हैं या अपनी खुद की थीम बना सकते हैं।

### थीम इंस्टॉल करना

```bash
$ git clone https://github.com/theme-name/theme-name.git themes/theme-name
```

फिर `_config.yml` में थीम को enable करें:

```yaml
theme: theme-name
```

अधिक थीम्स यहाँ खोजें: [Hexo थीम्स](https://hexo.io/themes/)

## प्लगइन्स

Hexo में शक्तिशाली प्लगइन सिस्टम है। आप npm से विभिन्न प्लगइन्स इंस्टॉल कर सकते हैं।

### लोकप्रिय प्लगइन्स

- `hexo-generator-feed` - RSS फीड जेनरेट करता है
- `hexo-generator-sitemap` - साइटमैप जेनरेट करता है
- `hexo-deployer-git` - Git के माध्यम से deploy करता है
- `hexo-renderer-markdown-it` - Markdown रेंडरिंग के लिए

प्लगइन इंस्टॉल करना:

```bash
$ npm install hexo-plugin-name --save
```

## संसाधन और सहायता

### दस्तावेज़ीकरण

- [आधिकारिक दस्तावेज़ीकरण](https://hexo.io/docs/) - विस्तृत गाइड और API दस्तावेज़
- [API दस्तावेज़](https://hexo.io/api/) - डेवलपर्स के लिए API रेफरेंस

### समुदाय

- [GitHub](https://github.com/hexojs/hexo) - मुद्दों की रिपोर्ट करें और योगदान दें
- [Google Group](https://groups.google.com/forum/#!forum/hexo) - चर्चा और सहायता
- [Gitter Chat](https://gitter.im/hexojs/hexo) - रियल-टाइम चैट
- [Twitter](https://twitter.com/hexojs) - नवीनतम अपडेट

### योगदान

हम सभी प्रकार के योगदान का स्वागत करते हैं। आप निम्न तरीकों से मदद कर सकते हैं:

- बग रिपोर्ट करें
- नई सुविधाओं का सुझाव दें
- कोड में सुधार करें
- दस्तावेज़ीकरण में सुधार करें
- अनुवाद में मदद करें

## लाइसेंस

[MIT](https://github.com/hexojs/hexo/blob/master/LICENSE)

---

<p align="center">
  Made with ❤️ by Hexo Team and Contributors<br>
  हिंदी अनुवाद: Hexo समुदाय
</p>