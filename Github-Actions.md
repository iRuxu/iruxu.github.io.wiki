# 创建文件
.github/workflows/$name.yml

# 指定任务
1.自建任务  
2.亦可使用他人的仓库（仓库下有action.yml）  

## Github Pages
https://github.com/JamesIves/github-pages-deploy-action  
生成github key：Settings >> Developer settings >> Personal access tokens  

## Aliyun OSS
https://github.com/manyuanrong/setup-ossutil  
需在阿里云OSS生成AccessKey ID和AccessKey Secret  

# secrets
不能明文显示的内容，可以存放在项目的secrets中  
通过$name调用作为变量  