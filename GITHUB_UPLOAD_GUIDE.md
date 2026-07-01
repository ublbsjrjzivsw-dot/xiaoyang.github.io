# GitHub 上传和发布说明

## 推荐上传方式

推荐使用 GitHub Desktop 上传整个项目文件夹。

不要用 GitHub 网页一个个手动传文件，因为这个项目必须保留文件夹结构，尤其是：

- `.github/workflows/deploy.yml`
- `public`
- `src`
- `scripts`

如果 `.github` 这个隐藏文件夹没有上传，GitHub Pages 不会自动发布。

## 需要上传的内容

上传项目根目录里的这些内容：

- `.github`
- `.gitignore`
- `.npmrc`
- `GITHUB_UPLOAD_GUIDE.md`
- `README.md`
- `PRODUCT.md`
- `index.html`
- `package.json`
- `pnpm-lock.yaml`
- `pnpm-workspace.yaml`
- `public`
- `scripts`
- `src`
- `tsconfig.json`
- `tsconfig.node.json`
- `vite.config.ts`

## 不要上传的内容

这些是本地缓存或构建产物，不要上传：

- `.git`
- `.agents`
- `.pnpm-store`
- `node_modules`
- `dist`
- `.vite`
- `vite-5291.log`
- `vite-5291.err.log`
- 其他 `.log` 文件

项目里的 `.gitignore` 已经帮你排除了这些内容。

## GitHub Desktop 上传步骤

1. 打开 GitHub Desktop。
2. 选择 `File` -> `Add local repository...`。
3. 选择这个项目文件夹：`C:\Users\lll\Documents\New project 2`。
4. 如果提示不是 Git 仓库，选择创建仓库。
5. 填写仓库名，例如 `central-axis-site`。
6. 点击 `Publish repository`。
7. 如果希望任何人都能看到，发布时不要勾选 `Keep this code private`。

## 开启网站访问

上传后在 GitHub 仓库页面操作：

1. 进入 `Settings`。
2. 左侧点击 `Pages`。
3. `Source` 选择 `GitHub Actions`。
4. 回到 `Actions` 页面，等待 `Deploy to GitHub Pages` 运行完成。

完成后会生成一个公开网址，通常类似：

```text
https://你的用户名.github.io/仓库名/
```

如果仓库名是 `你的用户名.github.io`，网址通常是：

```text
https://你的用户名.github.io/
```

## 注意

- 本项目已经处理了 GitHub Pages 的路径问题，普通仓库名也可以发布。
- GitHub 单文件最大限制是 100MB；当前项目素材已检查，最大文件约 24MB，可以上传。
- 如果网页里图片、视频或模型不显示，优先检查 `public` 文件夹是否完整上传。
