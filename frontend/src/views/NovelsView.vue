<!-- views/NovelsView.vue -->
<template>
  <div class="novels-container">
    <h2 class="page-title">小说列表</h2>

    <el-row :gutter="20">
      <el-col :span="24">
        <el-card>
          <div class="novels-header">
            <div class="novels-filters">
              <el-select v-model="perPage" placeholder="每页显示" @change="handlePerPageChange">
                <el-option :value="10" label="10条/页" />
                <el-option :value="20" label="20条/页" />
                <el-option :value="50" label="50条/页" />
              </el-select>
            </div>
            <el-button type="primary" @click="router.push('/upload')">添加小说</el-button>
          </div>

          <el-form :inline="true" class="novels-query" @submit.prevent>
            <el-form-item label="标题">
              <el-input v-model="filters.title" placeholder="输入标题关键字" clearable />
            </el-form-item>
            <el-form-item label="状态">
              <el-select v-model="filters.status" placeholder="全部" clearable>
                <el-option v-for="s in statusOptions" :key="s" :label="s" :value="s" />
              </el-select>
            </el-form-item>
            <el-form-item label="标签">
              <el-select
                v-model="filters.tags"
                multiple
                filterable
                allow-create
                default-first-option
                collapse-tags
                collapse-tags-tooltip
                placeholder="可多选/可输入"
                clearable
              />
            </el-form-item>
            <el-form-item label="品类">
              <el-select
                v-model="filters.category"
                filterable
                allow-create
                default-first-option
                placeholder="全部"
                clearable
              >
                <el-option v-for="c in categoryOptions" :key="c" :label="c" :value="c" />
              </el-select>
            </el-form-item>
            <el-form-item label="最近更新">
              <el-date-picker
                v-model="filters.updatedRange"
                type="daterange"
                range-separator="至"
                start-placeholder="开始日期"
                end-placeholder="结束日期"
                value-format="YYYY-MM-DD"
                clearable
              />
            </el-form-item>
            <el-form-item>
              <el-button type="primary" @click="handleSearch">查询</el-button>
              <el-button @click="handleReset">重置</el-button>
            </el-form-item>
          </el-form>

          <el-table
            v-loading="novelStore.isLoading"
            :data="novelStore.novels"
            style="width: 100%"
            @row-click="handleRowClick"
          >
            <el-table-column width="80">
              <template #default="{ row }">
                <div class="novel-cover">
                  <el-image
                    :src="row.cover_image_url || '/api/novels/' + row.id + '/cover'"
                    fit="cover"
                    :preview-src-list="row.cover_image_url ? [row.cover_image_url] : []"
                    fallback-src="https://via.placeholder.com/60x80/e6a23c/ffffff?text=封面"
                  />
                </div>
              </template>
            </el-table-column>

            <el-table-column prop="title" label="标题" min-width="200">
              <template #default="{ row }">
                <router-link :to="'/novel/' + String(row.id)" class="novel-title">
                  {{ row.title }}
                </router-link>
              </template>
            </el-table-column>

            <el-table-column prop="author" label="作者" min-width="120" />

            <el-table-column prop="status" label="状态" width="100">
              <template #default="{ row }">
                <el-tag :type="getStatusTag(row.status)">
                  {{ row.status || '未知' }}
                </el-tag>
              </template>
            </el-table-column>

            <el-table-column prop="total_chapters" label="章节数" width="100" />

            <el-table-column prop="category" label="品类" width="160">
              <template #default="{ row }">
                {{ row.category || '-' }}
              </template>
            </el-table-column>

            <el-table-column label="标签" min-width="150">
              <template #default="{ row }">
                <div class="novel-tags">
                  <template v-if="row.tags">
                    <el-tag
                      v-for="tag in row.tags.split('|')"
                      :key="tag"
                      size="small"
                      effect="plain"
                      class="novel-tag"
                    >
                      {{ tag }}
                    </el-tag>
                  </template>
                  <span v-else>-</span>
                </div>
              </template>
            </el-table-column>

            <el-table-column label="最近更新" width="180">
              <template #default="{ row }">
                {{ formatDate(row.last_crawled_at) }}
              </template>
            </el-table-column>

            <el-table-column label="操作" width="260" fixed="right">
              <template #default="{ row }">
                <div class="row-actions">
                  <el-button size="small" type="primary" @click.stop="openCategoryDialog(row)">
                    品类
                  </el-button>
                  <el-button
                    size="small"
                    type="success"
                    :loading="!!downloading[String(row.id)]"
                    @click.stop="downloadFromList(row, 'txt')"
                  >
                    下载
                  </el-button>
                  <el-button
                    size="small"
                    type="danger"
                    :loading="!!deleting[String(row.id)]"
                    @click.stop="deleteFromList(row)"
                  >
                    删除
                  </el-button>
                </div>
              </template>
            </el-table-column>
          </el-table>

          <div class="novels-pagination">
            <el-pagination
              v-model:current-page="currentPage"
              :page-size="perPage"
              layout="total, prev, pager, next, jumper"
              :total="novelStore.pagination.total"
              @current-change="handlePageChange"
            />
          </div>

          <el-dialog v-model="categoryDialog.visible" title="品类设置" width="420px">
            <el-form label-width="60px">
              <el-form-item label="书名">
                <el-input :model-value="categoryDialog.title" disabled />
              </el-form-item>
              <el-form-item label="品类">
                <el-select
                  v-model="categoryDialog.category"
                  filterable
                  allow-create
                  default-first-option
                  placeholder="请选择或输入"
                  clearable
                >
                  <el-option v-for="c in categoryOptions" :key="c" :label="c" :value="c" />
                </el-select>
              </el-form-item>
            </el-form>
            <template #footer>
              <el-button @click="categoryDialog.visible = false">取消</el-button>
              <el-button type="primary" :loading="categoryDialog.saving" @click="saveCategory">
                保存
              </el-button>
            </template>
          </el-dialog>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, reactive } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage, ElMessageBox } from 'element-plus'
import { useNovelStore } from '../store'
import api from '../api'
import type { NovelSummary } from '../api'

const router = useRouter()
const novelStore = useNovelStore()

const currentPage = ref(1)
const perPage = ref(10)
const downloading = reactive<Record<string, boolean>>({})
const deleting = reactive<Record<string, boolean>>({})

const statusOptions = ['连载中', '已完结', '未知']
const categoryOptions = [
  '男频-传统玄幻',
  '男频-东方仙侠',
  '男频-动漫衍生',
  '男频-都市高武',
  '男频-都市脑洞',
  '男频-都市日常',
  '男频-都市修真',
  '男频-都市种田',
  '男频-抗战谍战',
  '男频-科幻末世',
  '男频-历史古代',
  '男频-历史脑洞',
  '男频-男频衍生',
]

const filters = reactive({
  title: '',
  status: '',
  tags: [] as string[],
  category: '',
  updatedRange: [] as string[],
})

const buildListFilters = () => {
  const updated_after =
    Array.isArray(filters.updatedRange) && filters.updatedRange.length === 2
      ? String(filters.updatedRange[0] || '')
      : ''
  const updated_before =
    Array.isArray(filters.updatedRange) && filters.updatedRange.length === 2
      ? String(filters.updatedRange[1] || '')
      : ''
  return {
    title: filters.title,
    status: filters.status,
    tags: filters.tags,
    category: filters.category,
    updated_after,
    updated_before,
  }
}

const categoryDialog = reactive({
  visible: false,
  saving: false,
  novelId: '',
  title: '',
  category: '',
})

// 获取小说列表
const fetchNovels = async () => {
  await novelStore.fetchNovels(currentPage.value, perPage.value, buildListFilters())
}

// 处理页码变化
const handlePageChange = (page: number) => {
  currentPage.value = page
  fetchNovels()
}

// 处理每页条数变化
const handlePerPageChange = () => {
  currentPage.value = 1
  fetchNovels()
}

const handleSearch = () => {
  currentPage.value = 1
  fetchNovels()
}

const handleReset = () => {
  filters.title = ''
  filters.status = ''
  filters.tags = []
  filters.category = ''
  filters.updatedRange = []
  currentPage.value = 1
  fetchNovels()
}

// 处理行点击
const handleRowClick = (row: NovelSummary) => {
  router.push(`/novel/${String(row.id)}`)
}

const openCategoryDialog = (row: NovelSummary) => {
  categoryDialog.novelId = String(row.id)
  categoryDialog.title = row.title || String(row.id)
  categoryDialog.category = (row as any).category || ''
  categoryDialog.visible = true
}

const saveCategory = async () => {
  const id = categoryDialog.novelId
  if (!id) return
  categoryDialog.saving = true
  try {
    const response = await api.Novels.update(id, { category: categoryDialog.category || null })
    if ('error' in response) {
      ElMessage.error(response.error)
      return
    }
    ElMessage.success('品类已更新')
    categoryDialog.visible = false
    await fetchNovels()
  } catch {
    ElMessage.error('更新失败，请重试')
  } finally {
    categoryDialog.saving = false
  }
}

const downloadFromList = async (row: NovelSummary, format: 'txt' | 'epub') => {
  const id = String(row.id)
  downloading[id] = true
  try {
    const response = await api.Novels.fetchNovelFile(id, format)
    if ('error' in response) {
      ElMessage.error(response.error)
      return
    }
    const { blob, filename } = response
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    link.download = filename || `${row.title || 'novel'}.${format}`
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)
    ElMessage.success('下载开始')
  } catch {
    ElMessage.error('下载失败，请重试')
  } finally {
    downloading[id] = false
  }
}

const deleteFromList = async (row: NovelSummary) => {
  const id = String(row.id)
  try {
    await ElMessageBox.confirm(
      `确定删除「${row.title || id}」吗？将同时删除章节、任务、词云和本地导出文件。`,
      '删除确认',
      {
        type: 'warning',
        confirmButtonText: '删除',
        cancelButtonText: '取消',
      },
    )
  } catch {
    return
  }

  deleting[id] = true
  try {
    const response = await api.Novels.deleteNovel(id)
    if ('error' in response) {
      ElMessage.error(response.error)
      return
    }
    ElMessage.success('删除成功')
    await novelStore.fetchNovels(currentPage.value, perPage.value, buildListFilters())
    if (currentPage.value > 1 && novelStore.novels.length === 0) {
      currentPage.value -= 1
      await novelStore.fetchNovels(currentPage.value, perPage.value, buildListFilters())
    }
  } catch {
    ElMessage.error('删除失败，请重试')
  } finally {
    deleting[id] = false
  }
}

// 获取状态标签类型
const getStatusTag = (
  status: string | null,
): '' | 'success' | 'warning' | 'info' | 'danger' | 'primary' => {
  if (!status) return ''

  if (status.includes('完结')) return 'success'
  if (status.includes('连载')) return 'primary'
  return 'info'
}

// 格式化日期
const formatDate = (dateStr: string | null): string => {
  if (!dateStr) return '-'

  try {
    const date = new Date(dateStr)
    return date.toLocaleString('zh-CN', {
      year: 'numeric',
      month: '2-digit',
      day: '2-digit',
      hour: '2-digit',
      minute: '2-digit',
    })
  } catch (e) {
    return dateStr
  }
}

// 监听页面变化
watch([currentPage, perPage], () => {
  fetchNovels()
})

onMounted(() => {
  fetchNovels()
})
</script>

<style scoped>
.novels-container {
  padding-bottom: 20px;
}

.page-title {
  margin-bottom: 20px;
}

.novels-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.novels-filters {
  display: flex;
  gap: 10px;
}

.novels-query {
  margin-bottom: 12px;
}

.novels-pagination {
  margin-top: 20px;
  display: flex;
  justify-content: center;
}

.novel-cover {
  width: 60px;
  height: 80px;
  overflow: hidden;
  border-radius: 4px;
}

.novel-title {
  color: #409eff;
  text-decoration: none;
  font-weight: bold;
}

.novel-title:hover {
  text-decoration: underline;
}

.novel-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.novel-tag {
  margin-right: 0;
}

.row-actions {
  display: flex;
  gap: 8px;
}
</style>
