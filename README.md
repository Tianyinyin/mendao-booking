# 门道上门喂养预约页（GitHub Pages）

这是一个纯静态网页，可直接部署到 GitHub Pages。客户填写表单后，浏览器会生成并下载一份 JSON 预约文件。

## 部署步骤

1. 在 GitHub 新建一个仓库，例如 `mendao-booking`。
2. 将本目录中的 `index.html` 上传到仓库根目录。
3. 打开仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 **Save**。
6. 等待 GitHub Pages 部署完成，访问 GitHub Pages 提供的网址测试。

## 重要说明

- 这是前端独立版本，不连接门道现有后台，也没有云端数据库。
- 预约内容只在客户浏览器中生成 JSON 下载文件；不会自动发送给工作人员。
- 客户需要主动把下载的 JSON 文件发送给门道工作人员。
- JSON 文件包含姓名、电话和详细地址等个人信息，请限制访问和妥善保存。
- `booking_id` 为每次提交生成的唯一编号；数据结构带有 `schema_version`，便于未来编写导入程序。
- GitHub Pages 只托管网页文件，不会替你收集客户提交的数据。

## 本地预览

直接用浏览器打开 `index.html` 即可。
