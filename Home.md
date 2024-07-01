# Hexo + Next + Github Page

## Install 
```bash
npm install hexo-cli -g
hexo init blog
cd blog
npm install
hexo server
```

## 关于 pandoc exited with code null 的解决方案
```bash
npm remove --save hexo-renderer-pandoc
```

## fatal: in unpopulated submodule '.deploy_git’
```bash
rm -rf .deploy_git
npm install hexo-deployer-git --save
```