# Welcome to the DarkBot Guide Wiki!

**We will show you here how to add custom language and as well as maintain whole update process.**

## 1. Required apps

1. Github account
2. Visual Studio Code (https://code.visualstudio.com/Download)
3. Github Desktop (https://central.github.com/deployments/desktop/desktop/latest/win32)

## 2. Fork DarkBot Guide

**1. Click Fork -> Create a new fork**

![Fork #1](https://i2.paste.pics/981de857ddd815596743c0705765ce86.png)

**2. Click** *Create fork*

![Fork #2](https://i2.paste.pics/b829732d77057d5ffd502e69d120607b.png)

3. Open it in Github Desktop

![Fork #2](https://i2.paste.pics/1694c9b99b340f2c10488aff6fe54ffe.png)

4. Click *Open in Visual Studio*

**Here click first option.**

![](https://i2.paste.pics/588a894d38483fde5bef2433ab9e59af.png)

## 3. Adding different language to Guide

1. Check **ALL** files and folders to understand how it works
2. Open *next.config.js* and add the language you will translate/write the guide into

![](https://i2.paste.pics/577b232dc8d12b354cc5d3b3ee600976.png)

3. Same for theme.config.tsx

![](https://i2.paste.pics/74a9b3a2af3b6429536e02511c082420.png)

4. Add _meta.[YOUR_LANGUAGE].json


![](https://i2.paste.pics/673dae02c9ff6dd046d656ce11f3a12a.png)

5. In folders you should add _meta.[YOUR_LANGUAGE].json too

![](https://i2.paste.pics/cd27650b2cc29b3148633b636dde3482.png)

**As I found out - ALL files must be the same name but with a different language, otherwise the darkbot guide will be dropped down or you will see PAGE NOT FOUND.**

## 4. Pull Request

**When you're done, check this website how to pull request.**

https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request