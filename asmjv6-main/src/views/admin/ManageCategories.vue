<template>
  <div class="admin-categories-page p-4 p-md-5 custom-scrollbar animate__animated animate__fadeIn">
    
    <div class="d-flex justify-content-between align-items-center mb-5 flex-wrap gap-4 border-bottom-gold pb-4">
      <div class="d-flex align-items-center">
        <div class="royal-logo-circle me-3 shadow-sm d-flex align-items-center justify-content-center">
          <i class="bi bi-tags-fill gold-text fs-4"></i>
        </div>
        <div>
          <h2 class="luxury-title mb-0">QUẢN LÝ <span class="gold-text-gradient">DANH MỤC</span></h2>
          <p class="text-muted small mb-0 fw-bold letter-spacing-2 system-font mt-1" style="font-size: 11px;">PHÂN LOẠI TUYỆT TÁC ĐỒNG HỒ</p>
        </div>
      </div>
    </div>

    <div v-if="errorMessage" class="alert custom-alert-danger shadow-sm rounded-3 mb-4 d-flex align-items-center animate__animated animate__shakeX">
      <i class="bi bi-exclamation-triangle-fill fs-5 me-3"></i>
      <span class="fw-bold letter-spacing-1 small text-uppercase system-font">{{ errorMessage }}</span>
      <button type="button" class="btn-close ms-auto shadow-none" @click="errorMessage = ''"></button>
    </div>

    <div v-if="successMessage" class="alert custom-alert-success shadow-sm rounded-3 mb-4 d-flex align-items-center animate__animated animate__fadeInDown">
      <i class="bi bi-check-circle-fill fs-5 me-3"></i>
      <span class="fw-bold letter-spacing-1 small text-uppercase system-font">{{ successMessage }}</span>
      <button type="button" class="btn-close ms-auto shadow-none" @click="successMessage = ''"></button>
    </div>

    <div class="row g-5">
      
      <div class="col-lg-4">
        <div class="card border-0 shadow-sm rounded-4 sticky-top bg-white" style="top: 100px; z-index: 1;">
          <div class="card-header bg-fdf py-4 border-bottom-gold px-4 rounded-top-4">
            <h6 class="luxury-title fw-bold mb-0 text-dark text-uppercase letter-spacing-1">
              <i :class="form.id ? 'bi bi-pencil-square gold-text' : 'bi bi-plus-circle gold-text'" class="me-2 fs-5"></i>
              <span>{{ form.id ? 'Cập nhật phân loại' : 'Tạo phân loại mới' }}</span>
            </h6>
          </div>
          <div class="card-body p-4 p-lg-5 system-font">
            <form @submit.prevent="saveCategory">
              <div class="mb-4">
                <label class="r-label">Tên danh mục</label>
                <input type="text" v-model="form.name" class="r-input" placeholder="Ví dụ: Đồng hồ Cơ, Thể thao..." required>
              </div>
              <div class="d-grid gap-3 mt-5">
                <button type="submit" class="btn btn-royal-gold rounded-pill fw-bold py-3 text-uppercase letter-spacing-1 shadow-sm" :disabled="isSubmitting">
                  <span v-if="isSubmitting" class="spinner-border spinner-border-sm me-2"></span>
                  <span v-else><i class="bi bi-check2-circle me-2"></i>{{ isSubmitting ? 'Đang xử lý...' : 'LƯU HỒ SƠ' }}</span>
                </button>
                <button type="button" v-if="form.id" @click="resetForm" class="btn btn-light rounded-pill fw-bold text-uppercase letter-spacing-1 py-2 text-muted border">
                  HỦY THAO TÁC
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>

      <div class="col-lg-8">
        <div class="categories-area">
          
          <div v-if="isLoading" class="text-center py-5 my-5 text-muted bg-white rounded-4 shadow-sm border border-gold-subtle">
            <div class="spinner-royal mb-3"></div>
            <p class="mt-3 fw-bold text-uppercase letter-spacing-1 small system-font gold-text">Đang tải cấu trúc dữ liệu...</p>
          </div>

          <div class="table-responsive px-2 pb-3" v-else>
            <table class="table luxury-card-table align-middle mb-0">
              <thead>
                <tr>
                  <th class="ps-4">MÃ ĐỊNH DANH</th>
                  <th>TÊN PHÂN LOẠI</th>
                  <th class="text-center">SỐ LƯỢNG MẪU</th>
                  <th class="text-end pe-4">HÀNH ĐỘNG</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="cat in categories" :key="cat.id!" class="product-row animate__animated animate__fadeInUp">
                  
                  <td class="ps-4 py-3">
                    <span class="id-badge shadow-sm">ID: {{ cat.id }}</span>
                  </td>
                  
                  <td class="py-3">
                    <h6 class="fw-bold text-dark system-font fs-6 mb-0 title-hover">{{ cat.name }}</h6>
                  </td>
                  
                  <td class="text-center py-3">
                    <span class="status-pill bg-marble-light system-font">
                      <strong class="gold-text fs-6 me-1">{{ cat.productCount || 0 }}</strong> 
                      <span class="text-muted small">Sản phẩm</span>
                    </span>
                  </td>

                  <td class="text-end pe-4 py-3">
                    <div class="d-flex justify-content-end gap-2 action-btns">
                      <button @click="editCategory(cat)" class="btn-r btn-r-edit shadow-sm" title="Chỉnh sửa">
                        <i class="bi bi-pencil-square"></i>
                      </button>
                      <button @click="cat.id && handleDelete(cat.id)" class="btn-r btn-r-delete shadow-sm" title="Xóa">
                        <i class="bi bi-trash"></i>
                      </button>
                    </div>
                  </td>

                </tr>

                <tr v-if="categories.length === 0">
                  <td colspan="4" class="text-center py-5">
                    <div class="py-5 d-flex flex-column align-items-center bg-white rounded-4 border shadow-sm">
                      <i class="bi bi-tags display-4 gold-text opacity-25 d-block mb-3"></i>
                      <p class="text-muted fst-italic mb-0 system-font">Hệ thống chưa có danh mục nào.</p>
                    </div>
                  </td>
                </tr>

              </tbody>
            </table>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue';
import api from '@/api/index';

// Interface chuẩn
interface Category {
  id: number | null;
  name: string;
  productCount?: number; // Thêm trường này để mapping với API mới
}

const categories = ref<Category[]>([]);
const isSubmitting = ref(false);
const isLoading = ref(true);

// State quản lý thông báo (Thay cho param.error và param.success bên Thymeleaf)
const errorMessage = ref('');
const successMessage = ref('');

const form = reactive<Category>({
  id: null,
  name: ''
});

const fetchCategories = async () => {
  isLoading.value = true;
  try {
    const res = await api.get<Category[]>('/admin/categories');
    categories.value = res.data;
  } catch (e) {
    console.error(e);
    errorMessage.value = "Lỗi khi lấy dữ liệu danh mục.";
  } finally {
    isLoading.value = false;
  }
};

onMounted(fetchCategories);

const resetForm = () => {
  form.id = null;
  form.name = '';
  errorMessage.value = '';
  successMessage.value = '';
};

const editCategory = (cat: Category) => {
  form.id = cat.id;
  form.name = cat.name;
  errorMessage.value = '';
  successMessage.value = '';
};

const saveCategory = async () => {
  isSubmitting.value = true;
  errorMessage.value = '';
  try {
    await api.post('/admin/categories', form);
    successMessage.value = form.id ? "Cập nhật danh mục thành công!" : "Thêm danh mục thành công!";
    resetForm();
    await fetchCategories();
  } catch (error) {
    errorMessage.value = "Có lỗi xảy ra khi lưu danh mục.";
  } finally {
    isSubmitting.value = false;
  }
};

const handleDelete = async (id: number) => {
  if (confirm('Cảnh báo: Bạn có chắc chắn muốn xóa danh mục này?')) {
    errorMessage.value = '';
    successMessage.value = '';
    try {
      await api.delete(`/admin/categories/${id}`);
      successMessage.value = "Đã xóa danh mục thành công.";
      await fetchCategories();
    } catch (err: any) {
      // [LOGIC ĐÃ THÊM]: Bắt đúng lỗi không cho xóa nếu có sản phẩm bên trong
      errorMessage.value = err.response?.data?.message || "Không thể xóa danh mục này vì đang có tuyệt tác bên trong!";
    }
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Montserrat:wght@400;500;600;700;800&display=swap');
@import url('https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css');

/* ==========================================
   BẠCH KIM SANG TRỌNG (WHITE MARBLE & GOLD)
========================================== */
.admin-categories-page {
  background-color: #fdfaf5; /* Nền kem nhạt quý tộc */
  min-height: 100vh;
}

/* ĐỒNG BỘ FONT CHỮ */
.luxury-title { font-family: 'Cinzel', serif; }
.system-font { font-family: 'Montserrat', sans-serif; }

.gold-text-gradient {
  background: linear-gradient(135deg, #B38728 0%, #D4AF37 50%, #AA771C 100%);
  -webkit-background-clip: text; -webkit-text-fill-color: transparent;
}
.gold-text { color: #B38728 !important; }
.border-bottom-gold { border-bottom: 2px solid rgba(179, 135, 40, 0.15); }
.border-gold-subtle { border-color: rgba(179, 135, 40, 0.2) !important; }
.letter-spacing-1 { letter-spacing: 1px; }
.letter-spacing-2 { letter-spacing: 2px; }

/* HEADER ICON */
.royal-logo-circle {
  width: 45px; height: 45px; border: 2px solid #D4AF37;
  border-radius: 50%; background: #fff;
}

/* ALERTS */
.custom-alert-success { background: #fdfbf7; border: 1px solid #D4AF37; border-left: 4px solid #D4AF37; color: #B38728; }
.custom-alert-danger { background: #fff5f5; border: 1px solid #dc3545; border-left: 4px solid #8b0000; color: #8b0000; }

/* BẢNG DỮ LIỆU - DẠNG THẺ (CARD-STYLE TABLE) */
.luxury-card-table { border-collapse: separate; border-spacing: 0 12px; margin-top: -12px; }
.luxury-card-table thead th { 
  font-family: 'Montserrat', sans-serif;
  font-size: 11px; color: #888; font-weight: 700; letter-spacing: 1px; text-transform: uppercase;
  padding: 0 15px 12px 15px; border: none; background: transparent;
}
.luxury-card-table tbody tr { background-color: #fff; transition: all 0.3s ease; border-radius: 12px; }
.product-row { box-shadow: 0 2px 8px rgba(0,0,0,0.03); }
.product-row:hover { transform: translateY(-4px); box-shadow: 0 10px 25px rgba(179, 135, 40, 0.1) !important; z-index: 1; position: relative; }
.luxury-card-table td { padding: 18px 15px; border-top: 1px solid transparent; border-bottom: 1px solid transparent; }
.luxury-card-table td:first-child { border-left: 3px solid transparent; border-top-left-radius: 12px; border-bottom-left-radius: 12px; }
.luxury-card-table tr:hover td:first-child { border-left-color: #D4AF37; }
.luxury-card-table td:last-child { border-right: 1px solid transparent; border-top-right-radius: 12px; border-bottom-right-radius: 12px; }

/* TRONG BẢNG */
.id-badge {
  background: #D4AF37; color: #fff; display: inline-block;
  font-size: 11px; padding: 4px 10px; border-radius: 6px; font-weight: 800;
}
.title-hover { transition: color 0.3s; }
.product-row:hover .title-hover { color: #B38728 !important; }

/* TRẠNG THÁI / SỐ LƯỢNG */
.status-pill { 
  font-size: 12px; 
  padding: 6px 16px; 
  border-radius: 50px; 
  display: inline-flex; 
  align-items: center;
  justify-content: center;
  gap: 6px;
  white-space: nowrap; 
}
.bg-marble-light { background: #fdfbf7; border: 1px solid #e8dcc4; }

/* NÚT THAO TÁC (CIRCULAR) */
.btn-r {
  width: 36px; height: 36px; border-radius: 50%; border: 1px solid #eee;
  background: #fff; color: #666; transition: 0.3s; display: inline-flex; align-items: center; justify-content: center;
}
.btn-r:hover { transform: scale(1.1); color: #fff; border-color: transparent; }
.btn-r-edit:hover { background: #007bff; }
.btn-r-delete:hover { background: #dc3545; }

/* NÚT GOLD CHÍNH & FORM */
.btn-royal-gold {
  background: linear-gradient(135deg, #D4AF37 0%, #AA771C 100%);
  color: #fff !important; border: none; font-weight: 700; transition: all 0.4s;
  font-size: 13px;
}
.btn-royal-gold:hover:not(:disabled) {
  transform: translateY(-2px); box-shadow: 0 6px 15px rgba(179, 135, 40, 0.4) !important;
}
.bg-fdf { background: #fdfbf7; }

.r-label { font-size: 11px; font-weight: 800; color: #888; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; display: block; }
.r-input {
  width: 100%; background: #fcfcfc; border: 1px solid #e0e0e0; padding: 14px 15px;
  border-radius: 8px; font-size: 14px; transition: 0.3s;
}
.r-input:focus { border-color: #D4AF37; background: #fff; outline: none; box-shadow: 0 0 0 0.25rem rgba(212, 175, 55, 0.15); }

/* SPINNER */
.spinner-royal { width: 40px; height: 40px; border: 3px solid #eee; border-top-color: #D4AF37; border-radius: 50%; animation: spin 1s linear infinite; margin: 0 auto; }
@keyframes spin { to { transform: rotate(360deg); } }

/* Scrollbar đẹp */
.custom-scrollbar::-webkit-scrollbar { width: 6px; }
.custom-scrollbar::-webkit-scrollbar-track { background: #f1f1f1; }
.custom-scrollbar::-webkit-scrollbar-thumb { background: #D4AF37; border-radius: 10px; }
</style>