## 🧱 Architecture
```js
📦client
 ├─ 📂android // android app src, create & update by capacitor.js
 ├─ 📁dist // webpack for production, create & update by vue.js
 ├─ 📂public // static ressources
 │  ├─ 🖼️favicon.ico
 │  ├─ 📂img // andoid & ios favicon
 │  ├─ 📜index.html
 │  └─ 📜robots.txt
 ├─ 📂src
 │  ├─ 📂api // server api wrapper
 │  ├─ 📂assets // icon & image
 │  ├─ 📂components // vue component (for use many time in views)
 │  ├─ 📂node-editor // Rete.js node editor
 │  │  ├─ 📂components // Rete node
 │  │  ├─ 📂controls // Rete node controller (value input)
 │  │  ├─ 📜customMenu.vue // custome Rete menu
 │  │  └─ 📜customNode.vue // custome Rete node
 │  ├─ 📂plugin // global instance for vue (eg: notification)
 │  ├─ 📂router // vue url route definition
 │  ├─ 📂store // vue global data storage
 │  ├─ 📂style // global style rules (with static install of daisyUI)
 │  ├─ 📂views // vue views
 │  ├─ 📜App.vue // vue main view
 │  ├─ 📜main.js // app js root
 │  ├─ 📜plugins.js // vue plugins register
 │  ├─ 📜register-components.js // vue components register
 │  └─ 📜registerServiceWorker.js // config for pwa
 ├─ 📜.eslintrc.js // eslint config (for cli & vscode extension)
 ├─ 📜.prettierrc.json // prettier config (vscode beautifier extension)
 ├─ 📜babel.config.js // babel config (js transcompiler)
 ├─ 📜capacitor.config.json // capacitor config (use for generate android/ios project) 
 ├─ 📜Dockerfile.android // dockerfile builder for create client.apk
 ├─ 📜Dockerfile.nginx // dockerfile server for expose webapp
 ├─ 📜nginx.conf // nginx config for nginx docker server (see above)
 ├─ 📜package-lock.json // lock version of all js dependencies
 ├─ 📜package.json // project description & js dependencies (see scripts field for npm cmd)
 ├─ 📜postcss.config.js // postcss vue config (for add tailwindcss)
 ├─ 📜tailwind.config.js // tailwindcss config (css framework)
 └─ 📜vue.config.js // vue project config
```
---