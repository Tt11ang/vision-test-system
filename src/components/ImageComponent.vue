<template>
  <div class="image-component">
    <el-upload
      class="image-uploader"
      action="#"
      :auto-upload="false"
      :on-change="handleImageChange"
    >
      <template #default>
        <img v-if="imageUrl" :src="imageUrl" class="uploaded-image" />
        <div v-else class="upload-placeholder">
          <div class="upload-text">点击上传图片</div>
        </div>
      </template>
    </el-upload>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const imageUrl = ref('')

const handleImageChange = (file) => {
  // 这里可以处理图片上传逻辑
  // 暂时使用本地预览
  imageUrl.value = URL.createObjectURL(file.raw)
}
</script>

<style scoped>
.image-component {
  width: 100%;
}

.image-uploader {
  width: 100%;
}

.uploaded-image {
  width: 100%;
  max-height: 300px;
  object-fit: cover;
  border-radius: 4px;
}

.upload-placeholder {
  width: 100%;
  height: 200px;
  border: 1px dashed #d9d9d9;
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s;
}

.upload-placeholder:hover {
  border-color: #1890ff;
}

.upload-text {
  margin-top: 10px;
  font-size: 14px;
  color: #999;
}
</style>