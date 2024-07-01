## 关于 pandoc exited with code null 的解决方案
```bash
npm remove --save hexo-renderer-pandoc
```

## fatal: in unpopulated submodule '.deploy_git’
```bash
rm -rf .deploy_git
npm install hexo-deployer-git --save
```

## deploy失败
```bash
rm -rf .deploy_git
hexo g
hexo d
```