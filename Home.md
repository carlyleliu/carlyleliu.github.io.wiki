# Hexo + Next + Github Page

## Install Hexo
```bash
npm install hexo-cli -g
hexo init blog
cd blog
npm install
hexo server
```

## Install npm package
```bash
# 使用pandoc渲染器
npm un hexo-renderer-marked
npm i hexo-renderer-pandoc

npm un hexo-renderer-pandoc
npm i hexo-renderer-markdown-it-plus

npm install hexo-deployer-git
sudo apt-get install pandoc

npm install prism
```

## Install Plugin
```bash
# 搜索
npm install hexo-generator-search --save

# 字数统计
npm i --save hexo-wordcount
npm install hexo-word-counter

# 添加 emoji 表情支持
npm install hexo-filter-github-emojis

npm i remark-prism
```