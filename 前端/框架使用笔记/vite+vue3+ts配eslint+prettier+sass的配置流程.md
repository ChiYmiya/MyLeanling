# vite+vue3+ts配eslint+prettier+sass的配置流程

## 创建vite+vue3+ts框架

```
使用 NPM:
$ npm init vite@latest
使用 Yarn:
$ yarn create vite
使用 PNPM:
$ pnpm create vite
然后按照提示操作即可！(选择vue，vue-ts)
```

## 配置别名

进入配置文件 vite.config.ts

```tsx
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'
const resolve = (dir: string) => path.join(__dirname, dir)
​
export default defineConfig({
    plugins: [vue()],
    resolve: {
        alias: {
            '@': resolve('src'),
        }
    }
})
```

'path'需要安装，npm install @types/node --save-dev

全部过程，[体验vite + vue3 + ts搭建项目的全过程 - 掘金 (juejin.cn)](https://juejin.cn/post/6973288527802925092)
