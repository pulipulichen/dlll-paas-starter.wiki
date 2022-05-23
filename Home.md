# How to start

1. [Development with GitLab](Development-with-GitLab)
2. [Local development](Local-Development)

Please ask questions in [issues](issues).

----


1. `npm i`
2. `npm run dev_build_up` 啟動本機測試
3. 開啟結果網頁 http://localhost:8080/
4. 開啟管理網頁 http://localhost:8000/
5. 修改檔案 (大部分動作都要重新啟動本機測試 )
  a. app: 原始程式碼
  b. deploy/Dockerfile: 主要伺服器 (需重新啟動本機測試)
  c. data: 備份檔案
6. push到Gitlab
7. 查看K8S上的結果

----

@TODO
- HPA 0
- python連線到資料庫的方法
- node.js連線到資料庫的方法

## Gitlab CI無法存取private的問題
https://quay.nccu.syntixi.dev/repository/dlll/gitlab-to-deploy-pudding?tab=settings 
https://quay.nccu.syntixi.dev/repository/dlll/gitlab-to-argocd-pudding?tab=settings
需要改成private
