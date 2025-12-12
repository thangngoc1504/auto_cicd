# Hướng dẫn Setup CI/CD trên các Platform

## 📋 Tổng quan

Hầu hết các platform CI/CD đều tự động phát hiện file config và chạy pipeline. Tuy nhiên, một số platform cần setup ban đầu.

---

## 🐙 GitHub Actions

### ✅ Không cần setup gì thêm!

GitHub Actions **tự động phát hiện** file `.github/workflows/*.yml` và chạy workflow.

**Các bước:**
1. ✅ Push code lên GitHub repository
2. ✅ Vào tab **Actions** để xem workflow đang chạy
3. ✅ Xong!

**Lưu ý:**
- Workflow sẽ tự động chạy khi push vào branch `main`, `master`, hoặc `develop`
- Không cần enable Actions (đã bật mặc định)
- Không cần cấu hình gì thêm

---

## 🦊 GitLab CI

### ✅ Không cần setup gì thêm!

GitLab CI **tự động phát hiện** file `.gitlab-ci.yml` và chạy pipeline.

**Các bước:**
1. ✅ Push code lên GitLab repository
2. ✅ Vào tab **CI/CD > Pipelines** để xem pipeline đang chạy
3. ✅ Xong!

**Lưu ý:**
- Pipeline sẽ tự động chạy khi push code
- Nếu pipeline không chạy, kiểm tra Settings > CI/CD > General pipelines đã bật chưa

---

## 🔷 Azure DevOps

### ⚠️ Cần setup pipeline lần đầu

Azure DevOps cần bạn **tạo pipeline** và chọn file config.

**Các bước:**

1. **Tạo repository trên Azure DevOps**
   - Vào project của bạn
   - Tạo repository mới hoặc dùng repository có sẵn

2. **Push code lên Azure DevOps**
   ```bash
   git remote add azure https://dev.azure.com/your-org/your-project/_git/your-repo
   git push azure main
   ```

3. **Tạo Pipeline:**
   - Vào **Pipelines** > **New Pipeline**
   - Chọn **Azure Repos Git** (hoặc GitHub nếu bạn dùng GitHub)
   - Chọn repository của bạn
   - Chọn **Existing Azure Pipelines YAML file**
   - Chọn file `azure-pipelines.yml` từ branch `main`
   - Click **Run**

4. **Sau lần đầu:**
   - Pipeline sẽ tự động chạy khi push code
   - Không cần setup lại

**Lưu ý:**
- Cần có Azure DevOps account và project
- Pipeline sẽ tự động trigger sau lần setup đầu tiên

---

## ⭕ CircleCI

### ⚠️ Cần kết nối repository lần đầu

**Các bước:**

1. **Đăng ký CircleCI:**
   - Vào https://circleci.com
   - Đăng nhập bằng GitHub/GitLab/Bitbucket

2. **Kết nối repository:**
   - Vào **Projects** > **Add Project**
   - Chọn repository của bạn
   - Click **Set Up Project**

3. **Chọn config file:**
   - CircleCI sẽ tự động phát hiện file `.circleci/config.yml`
   - Click **Start Building**

4. **Sau lần đầu:**
   - Pipeline sẽ tự động chạy khi push code
   - Không cần setup lại

**Lưu ý:**
- Cần có CircleCI account (free plan có sẵn)
- Pipeline sẽ tự động trigger sau khi kết nối

---

## 🐳 Docker Build (Tùy chọn)

Nếu bạn muốn push Docker image lên registry, cần setup thêm:

### GitHub Actions - Docker Hub

1. **Tạo Docker Hub account** (nếu chưa có)
2. **Thêm Secrets vào GitHub:**
   - Vào repository > **Settings** > **Secrets and variables** > **Actions**
   - Thêm secret: `DOCKER_USERNAME` và `DOCKER_PASSWORD`
3. **Cập nhật workflow** để push image:
   ```yaml
   - name: Build and push Docker image
     uses: docker/build-push-action@v5
     with:
       push: true
       tags: docker.io/${{ secrets.DOCKER_USERNAME }}/your-image:latest
   ```

### GitLab CI - Container Registry

1. **GitLab tự động có Container Registry**
2. **Không cần setup gì thêm**
3. **Image sẽ được push vào:** `registry.gitlab.com/your-username/your-repo`

---

## 📊 So sánh Setup

| Platform | Setup lần đầu | Tự động chạy sau setup |
|----------|---------------|------------------------|
| GitHub Actions | ❌ Không cần | ✅ Có |
| GitLab CI | ❌ Không cần | ✅ Có |
| Azure DevOps | ⚠️ Cần tạo pipeline | ✅ Có |
| CircleCI | ⚠️ Cần kết nối repo | ✅ Có |

---

## 🎯 Khuyến nghị

**Cho người mới bắt đầu:**
- ✅ **GitHub Actions** - Dễ nhất, không cần setup gì
- ✅ **GitLab CI** - Dễ thứ hai, không cần setup gì

**Cho doanh nghiệp:**
- ✅ **Azure DevOps** - Tích hợp tốt với Microsoft ecosystem
- ✅ **GitLab CI** - Có self-hosted option

---

## ❓ Troubleshooting

### Pipeline không chạy?

**GitHub Actions:**
- Kiểm tra file `.github/workflows/ci.yml` có đúng syntax không
- Kiểm tra branch name có trong `branches: [ main, master, develop ]` không
- Vào Settings > Actions > General > kiểm tra "Allow all actions"

**GitLab CI:**
- Kiểm tra file `.gitlab-ci.yml` có đúng syntax không
- Vào Settings > CI/CD > General pipelines > kiểm tra đã enable chưa

**Azure DevOps:**
- Kiểm tra đã tạo pipeline chưa
- Kiểm tra file `azure-pipelines.yml` có đúng syntax không

---

## 📝 Checklist Setup

- [ ] Code đã được push lên repository
- [ ] File CI/CD config đã có trong repository
- [ ] (Azure DevOps) Đã tạo pipeline và chọn file config
- [ ] (CircleCI) Đã kết nối repository với CircleCI
- [ ] Pipeline đã chạy thành công lần đầu

---

**Kết luận:** Hầu hết các platform đều tự động phát hiện và chạy pipeline. Chỉ Azure DevOps và CircleCI cần setup ban đầu một lần.

